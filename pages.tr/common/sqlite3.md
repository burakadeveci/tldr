# sqlite3

> Kendi kendine yeten, dosya tabanlı, gömülü bir SQL motoru olan SQLite 3 için arayüz.
> Daha fazla bilgi için: <https://sqlite.org/cli.html>.

- Yeni bir veritabanıyla etkileşimli bir kabuk başlat:

`sqlite3`

- Mevcut bir veritabanı üzerinde etkileşimli bir kabuk aç:

`sqlite3 {{yol/veritabanı.sqlite3}}`

- Bir veritabanı üzerinde bir SQL ifadesi çalıştır ve ardından çık:

`sqlite3 {{yol/veritabanı.sqlite3}} '{{SELECT * FROM bir_tablo;}}'`
