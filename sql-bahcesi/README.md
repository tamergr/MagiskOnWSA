# SQL Bahçesi — Oracle ile Türkçe SQL Eğitimi

SQLZoo'nun kanıtlanmış "dene, yanıl, öğren" yapısından esinlenen, tamamı özgün olarak
hazırlanmış Türkçe bir SQL eğitim sitesi. Tüm sorgular **Oracle Database**
(19c / 21c / 23ai) sözdizimiyle yazılmıştır.

## Kullanım

`index.html` tek başına çalışan bir sayfadır; herhangi bir tarayıcıda açmanız
yeterlidir. Sunucu, kurulum veya bağımlılık gerektirmez (yalnızca yazı tipleri
Google Fonts'tan yüklenir, çevrimdışıysa sistem yazı tiplerine düşer).

## İçerik

10 bölüm, 40 çözümlü örnek, 80 alıştırma:

1. **SELECT Temelleri** — SELECT/FROM/WHERE, `DUAL`, aritmetik, takma adlar, `||`, BETWEEN/IN/LIKE, DISTINCT
2. **Dünya Tablosundan SELECT** — ORDER BY, ROUND/TRUNC, dize fonksiyonları, AND/OR/NOT bulmacaları
3. **Nobel Ödülleri** — çoklu koşullar, kesme işareti kaçırma, CASE/DECODE ile özel sıralama
4. **İç İçe Sorgular** — alt sorgular, ALL/ANY, korelasyonlu alt sorgular, skaler alt sorgular
5. **SUM ve COUNT** — toplama fonksiyonları, GROUP BY, HAVING
6. **JOIN** — EURO 2024 verisiyle INNER JOIN, çoklu join, JOIN + GROUP BY
7. **Daha Fazla JOIN** — film veritabanı, zincirleme join, LEFT/RIGHT/FULL OUTER JOIN, EXISTS
8. **NULL Kullanımı** — üç değerli mantık, NVL/NVL2/COALESCE, NULLS FIRST/LAST
9. **Self JOIN** — İstanbul otobüs ağıyla aynı tabloyu kendisiyle birleştirme, aktarma bulmacaları
10. **Oracle'a Özgü Özellikler** — ROWNUM ve FETCH FIRST, tarih fonksiyonları, CONNECT BY, analitik (pencere) fonksiyonlar

## Özellikler

- Her alıştırmada gizlenebilir çözüm ve kısa açıklama
- "Bitirdim" işaretleriyle tarayıcıda saklanan ilerleme takibi (localStorage)
- SQL sözdizimi renklendirme, açık/koyu tema desteği, mobil uyumlu düzen
- Tüm örnek sonuç tabloları, gösterilen örnek veri kümelerinden birebir hesaplanmıştır

Sayfa yapısı [SQLZoo](https://sqlzoo.net)'dan esinlenmiştir; tüm anlatım, veri
kümeleri ve alıştırmalar özgündür. Oracle, Oracle Corporation'ın tescilli
markasıdır; bu proje Oracle ile bağlantılı değildir ve eğitim amaçlıdır.
