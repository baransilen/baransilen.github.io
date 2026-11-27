---
title: "Paralel Sorgularda v$sql.elapsed_time Değeri Nasıl Yorumlanmalı?"
date: 2026-11-27
draft: false
description: "Paralel çalışan SQL ifadelerinde v$sql.elapsed_time değeri gerçek çalışma süresini değil, tüm süreçlerin toplam süresini gösterir. Bu yazıda değerin doğru yorumlanması ve gerçek sürenin lisans gerektirmeden ölçülmesi ele alınmaktadır."
etiketler: ["oracle", "performans", "paralel-sorgu"]
---

Oracle veritabanında bir SQL ifadesinin performansı değerlendirilirken çoğunlukla `v$sql` görünümündeki `elapsed_time` sütununa başvurulur. Seri çalışan ifadelerde bu değer, kullanıcının gözlemlediği süreye oldukça yakındır. Paralel çalışan ifadelerde ise durum farklıdır: `elapsed_time`, ifadenin gerçekte ne kadar sürede tamamlandığını değil, çalışmaya katılan tüm süreçlerin harcadığı sürelerin toplamını gösterir.

Bu fark özellikle seri ve paralel çalışan iki alternatifin karşılaştırıldığı durumlarda önem kazanır. Örneğin bir index'in performansa katkısı ölçülürken, index kullanan plan genellikle seri, tam tablo taraması yapan plan ise paralel çalışır. Bu iki planın `v$sql` değerleri doğrudan karşılaştırıldığında yanlış bir karara varılması olasıdır.

## elapsed_time neyi ölçer?

Oracle dokümantasyonuna göre `elapsed_time`, imlecin (cursor) ayrıştırma, çalıştırma ve fetch işlemleri için harcadığı süreyi mikrosaniye cinsinden tutar. İfade paralel çalıştırıldığında bu değer, **query coordinator ile tüm paralel çalışma sunucularının (PX server) sürelerinin toplamıdır**.

Dolayısıyla DOP 8 ile çalışan ve 60 saniyede tamamlanan bir sorguda, sekiz PX sürecinin her biri yaklaşık 60 saniye çalışmışsa `elapsed_time` yaklaşık 480 saniye olarak görünür. Çalışma planında üretici ve tüketici olmak üzere iki PX kümesi bulunuyorsa süreç sayısı 16'ya çıkabilir ve aradaki oran daha da büyüyebilir.

## Örnek bir karşılaştırma

Aynı sonucu üreten iki çalışma planı düşünülsün:

| Plan | Çalışma şekli | Gerçek süre | `v$sql.elapsed_time` |
|---|---|---|---|
| A: index ile erişim | Seri | 120 sn | ~120 sn |
| B: tam tablo taraması | Paralel, DOP 8 | 50 sn | ~400 sn |

`v$sql` değerlerine bakıldığında A planı üç kat daha hızlı görünmektedir. Gerçekte ise B planı iki kattan fazla daha kısa sürede tamamlanmaktadır. Yalnızca `v$sql` üzerinden yapılan bir değerlendirme, daha yavaş olan planın tercih edilmesine yol açar.

## Değerin birikimli olması

`elapsed_time` ayrıca birikimli bir değerdir. İmleç shared pool'da bulunduğu sürece her çalıştırmanın süresi mevcut değerin üzerine eklenir. Aynı ifade birden fazla kez çalıştırıldıysa görülen değer tüm çalıştırmaların toplamıdır.

Aynı durum AWR için de geçerlidir. `dba_hist_sqlstat.elapsed_time_delta` sütunu ve AWR raporundaki "SQL ordered by Elapsed Time" bölümü, paralel ifadeleri süreç toplamı üzerinden gösterir. Bu nedenle paralel ifadeler bu listelerde olduklarından daha maliyetli görünebilir.

## v$sql değerinin doğru okunması

Aşağıdaki sorgu, görülen değerin neden yüksek olduğuna dair ilk ipuçlarını verir:

```sql
SELECT sql_id,
       child_number,
       executions,
       px_servers_executions,
       ROUND(elapsed_time / 1e6)                          elapsed_sn,
       ROUND(cpu_time / 1e6)                              cpu_sn,
       ROUND(elapsed_time / 1e6 / NULLIF(executions, 0)) cal_basina_sn
  FROM v$sql
 WHERE sql_id = '&sql_id';
```

- `executions` değeri 1'den büyükse, görülen süre birden fazla çalıştırmanın toplamıdır.
- `px_servers_executions` değeri 0'dan büyükse ifade paralel çalışmıştır ve `elapsed_time` süreç toplamını gösterir. Bu durumda çalıştırma başına hesaplanan `cal_basina_sn` değeri de gerçek süreyi yansıtmaz.

## Gerçek sürenin lisans gerektirmeden ölçülmesi

**1. İstemci tarafında ölçüm.** En basit ve en güvenilir yöntemdir. SQL*Plus'ta aşağıdaki ayar ile her ifadenin süresi görüntülenebilir:

```sql
SET TIMING ON
```

PL/SQL ile çalışan süreçlerde başlangıç ve bitiş zamanlarının bir log tablosuna yazılması önerilir. Gece çalışan yükleme ve refresh süreçlerinde böyle bir kayıt mevcutsa, karşılaştırmalar bu kayıt üzerinden yapılmalıdır.

**2. Çalışma sırasında v$session üzerinden izleme.** İfade hâlâ çalışıyorsa, query coordinator ve PX oturumlarının tamamı aynı `sql_exec_start` değerini taşır:

```sql
SELECT sql_id,
       sql_exec_id,
       MIN(sql_exec_start)                              baslangic,
       ROUND((SYSDATE - MIN(sql_exec_start)) * 86400)  gecen_sn,
       COUNT(*)                                         oturum_sayisi
  FROM v$session
 WHERE sql_id = '&sql_id'
 GROUP BY sql_id, sql_exec_id;
```

`gecen_sn` sütunu, çalıştırmanın başlangıcından itibaren geçen gerçek süreyi verir. `oturum_sayisi` ise query coordinator dahil kaç sürecin çalıştığını gösterir ve `v$sql` değerinin gerçek süreye oranı hakkında yaklaşık bir fikir verir.

## Lisans gerektiren araçlar

Real-Time SQL Monitoring (Oracle Tuning Pack), bir çalıştırmanın gerçek süresini ve veritabanında harcanan toplam süreyi ayrı ayrı raporlar. Active Session History (Oracle Diagnostics Pack) üzerinden de `sql_exec_id` bazında ilk ve son örnek zamanı arasındaki fark hesaplanabilir. Her iki yöntem de Enterprise Edition üzerinde ek lisans gerektirdiğinden, kullanılmadan önce lisans durumunun kontrol edilmesi gerekir.

## Sonuç

- Paralel çalışan ifadelerde `v$sql.elapsed_time`, query coordinator ile tüm PX süreçlerinin toplam süresidir; gerçek çalışma süresi değildir.
- Değer birikimlidir; birden fazla çalıştırmanın toplamını içerebilir.
- Seri ve paralel çalışan alternatifler `v$sql` süreleri üzerinden karşılaştırılmamalıdır; aksi hâlde paralel alternatif olduğundan daha yavaş görünür.
- Performans kararlarında istemci tarafındaki ölçüm, sürecin kendi log kaydı ya da `v$session.sql_exec_start` esas alınmalıdır.
