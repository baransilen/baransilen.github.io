---
title: "Paralel Sorgularda Gerçek DOP Nasıl Okunur?"
date: 2026-11-28
draft: false
description: "Bir SQL ifadesine yazılan paralellik derecesi ile çalışma anındaki derece her zaman aynı değildir. Bu yazıda hint yazım hataları, DOP'u belirleyen ayarlar ve gerçek DOP'un çalışma planından nasıl okunacağı ele alınmaktadır."
etiketler: ["oracle", "performans", "paralel-sorgu"]
---

Paralel çalışan bir SQL ifadesinin performansı değerlendirilirken ilk sorulması gereken soru, ifadenin gerçekte kaç paralel süreçle çalıştığıdır. Hint içinde yazılan paralellik derecesi (DOP), tablo tanımındaki derece ve veritabanı parametreleri birbirini etkiler. Sonuç olarak çalışma anındaki DOP, beklenenden düşük de yüksek de olabilir.

Beklenen ile gerçekleşen DOP arasındaki fark fark edilmediğinde iki tür hata yapılır. DOP beklenenden düşükse sorgu yavaş kalır ve neden yavaş olduğu anlaşılmaz. Beklenenden yüksekse sorgu, aynı anda çalışan diğer işlerin paralel süreçlerini, belleğini ve TEMP alanını tüketir.

## DOP'u belirleyen kaynaklar

Bir ifadenin DOP'u, öncelik sırası sürüme ve ayarlara göre değişmekle birlikte genel olarak şu kaynaklardan belirlenir:

| Kaynak | Örnek | Etkisi |
|---|---|---|
| İfade düzeyinde hint | `/*+ PARALLEL(8) */` | İfadenin tamamı için DOP 8 istenir |
| Nesne düzeyinde hint | `/*+ PARALLEL(t 8) */` | Yalnızca `t` takma adlı tablo için DOP 8 istenir |
| Tablo veya index tanımı | `ALTER TABLE t PARALLEL 8` | Hint yoksa nesne üzerindeki işlemler bu dereceyle yapılabilir |
| Oturum ayarı | `ALTER SESSION FORCE PARALLEL QUERY PARALLEL 8` | Oturumdaki sorgular bu dereceye zorlanır |
| Otomatik DOP | `parallel_degree_policy = AUTO / ADAPTIVE` | DOP'u optimizer hesaplar |
| Üst sınır | `parallel_degree_limit` | Hesaplanan DOP bu değerle sınırlanır |
| Çalışma anı kaynakları | `parallel_max_servers`, Resource Manager | Yeterli paralel süreç yoksa DOP düşürülür (downgrade) |

## Hint yazımındaki tuzaklar

Oracle, hatalı yazılmış bir hint için hata vermez; hint'i sessizce yok sayar ya da beklenenden farklı yorumlar. Bu nedenle küçük bir yazım farkı DOP'u tamamen değiştirebilir.

**1. Parantezsiz derece.** Aşağıdaki iki yazım aynı şey değildir:

```sql
SELECT /*+ PARALLEL(4) */ ...   -- DOP 4 istenir
SELECT /*+ PARALLEL 4 */  ...   -- 4, hint'in parametresi olarak okunmaz
```

İkinci yazımda `4` değeri hint'e ait sayılmaz. Uygulamada ifade, parametresiz `PARALLEL` hint'i yazılmış gibi çalışır; bu durum aşağıda anlatılan `dop_reason` değeriyle doğrulanabilir. Parametresiz `PARALLEL` hint'inde ise DOP'u veritabanı hesaplar. Bu hesaplama, sistemin CPU sayısına bağlı olarak yüksek bir değer üretebilir ve DOP `parallel_degree_limit` sınırına kadar çıkabilir. Sonuçta DOP 4 ile çalışması beklenen bir ifade, örneğin DOP 32 ile çalışır.

**2. Yorum işaretindeki boşluk.** Hint'in tanınması için `/*` ile `+` arasında boşluk olmamalıdır:

```sql
SELECT /*+ PARALLEL(8) */ ...   -- hint
SELECT /* +PARALLEL(8) */ ...   -- sıradan bir yorum, etkisi yok
```

**3. Yanlış takma ad.** Nesne düzeyindeki hint, sorguda kullanılan takma adı (alias) ister. Tablo `FROM satis s` şeklinde yazılmışsa `PARALLEL(satis 8)` dikkate alınmaz; doğru yazım `PARALLEL(s 8)` olur.

**4. Hint'in konumu.** Hint, ilgili ifadenin anahtar kelimesinden hemen sonra gelmelidir (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`). `CREATE TABLE ... AS SELECT` ifadesinde `SELECT` içindeki hint sorgu tarafını paralelleştirir. Tablonun paralel oluşturulması ise `CREATE TABLE` cümlesindeki `PARALLEL` ifadesiyle belirlenir. DML işlemlerinin paralel çalışması için ayrıca paralel DML'in etkinleştirilmesi gerekir (`ALTER SESSION ENABLE PARALLEL DML` ya da 12c ve sonrasında `ENABLE_PARALLEL_DML` hint'i).

Oracle 19c ve sonrasında kullanılmayan ya da hatalı hint'ler, çalışma planının hint raporu bölümünde gösterilir:

```sql
SELECT *
  FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('&sql_id', NULL, 'TYPICAL +HINT_REPORT'));
```

## Planlanan DOP'un okunması

Optimizer'ın ifade için belirlediği DOP ve bu derecenin nedeni, `v$sql_plan` görünümündeki `other_xml` sütununda saklanır:

```sql
SELECT sql_id,
       child_number,
       plan_hash_value,
       EXTRACTVALUE(XMLTYPE(other_xml), '/other_xml/info[@type="dop"]')        dop,
       EXTRACTVALUE(XMLTYPE(other_xml), '/other_xml/info[@type="dop_reason"]') dop_reason
  FROM v$sql_plan
 WHERE sql_id = '&sql_id'
   AND other_xml IS NOT NULL;
```

`dop_reason` sütunu, derecenin nereden geldiğini açıklar. Sık görülen değerler şunlardır:

| `dop_reason` | Anlamı |
|---|---|
| `hint` | DOP, hint'te yazılan değerden gelmiştir |
| `table property` | DOP, tablo veya index tanımındaki dereceden gelmiştir |
| `degree limit` | Hesaplanan DOP, `parallel_degree_limit` ile sınırlanmıştır |

`degree limit` değeri, özellikle "DOP 4 yazdım, neden 32 ile çalıştı?" sorusunun cevabıdır: veritabanı daha yüksek bir derece hesaplamış ve üst sınıra indirmiştir. Bu durumda hint yazımı kontrol edilmelidir.

Aynı bilgi, `DBMS_XPLAN.DISPLAY_CURSOR` çıktısının "Note" bölümünde de "Degree of Parallelism is ... because of ..." şeklinde görülebilir.

## Çalışma anındaki DOP'un okunması

Planlanan DOP, ifadenin çalıştığı anda kullanılan DOP ile aynı olmayabilir. İfade başladığında yeterli paralel süreç yoksa Oracle dereceyi düşürür ya da ifadeyi seri çalıştırır. İfade hâlâ çalışıyorsa, istenen ve gerçekleşen derece `v$px_session` görünümünden okunabilir:

```sql
SELECT qcsid,
       server_group,
       server_set,
       MAX(req_degree) istenen_dop,
       MAX(degree)     gerceklesen_dop,
       COUNT(*)        surec_sayisi
  FROM v$px_session
 WHERE qcsid = &qc_sid
   AND sid <> qcsid
 GROUP BY qcsid, server_group, server_set;
```

`istenen_dop` ile `gerceklesen_dop` farklıysa ifade düşürülmüş bir dereceyle çalışmaktadır. Sistem genelinde bu durumun ne sıklıkta yaşandığı `v$sysstat` görünümündeki sayaçlardan izlenebilir:

```sql
SELECT name, value
  FROM v$sysstat
 WHERE name LIKE 'Parallel operations%';
```

"Parallel operations downgraded ..." ile başlayan satırlar, örnek yeniden başlatıldığından beri kaç paralel işlemin düşürüldüğünü gösterir.

## Sonuç

- Hint'te yazılan DOP, ifadenin gerçekte o dereceyle çalıştığını garanti etmez.
- Hatalı yazılmış hint'ler hata üretmez; sessizce yok sayılır ya da farklı yorumlanır. `PARALLEL 4` ile `PARALLEL(4)` aynı şey değildir.
- Planlanan DOP ve nedeni `v$sql_plan.other_xml` içindeki `dop` ve `dop_reason` değerlerinden okunmalıdır.
- Çalışma anında düşürülen DOP `v$px_session` üzerinden, sistem genelindeki düşürmeler ise `v$sysstat` üzerinden izlenmelidir.
- 19c ve sonrasında `+HINT_REPORT` biçimi, yok sayılan hint'leri doğrudan gösterir.
