# join

> Sıralı iki dosyanın satırlarını ortak bir alan üzerinden birleştir.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/join-invocation.html>.

- İki dosyayı ilk (varsayılan) alan üzerinden birleştir:

`join {{yol/dosya1}} {{yol/dosya2}}`

- Alan ayırıcı olarak (boşluk yerine) virgül kullanarak iki dosyayı birleştir:

`join -t ',' {{yol/dosya1}} {{yol/dosya2}}`

- Birinci dosyanın 3. alanını ikinci dosyanın 1. alanıyla birleştir:

`join -1 {{3}} -2 {{1}} {{yol/dosya1}} {{yol/dosya2}}`

- Birinci dosyadaki eşleştirilemeyen her satır için bir satır üret:

`join -a {{1}} {{yol/dosya1}} {{yol/dosya2}}`

- `stdin`'den gelen bir dosyayı birleştir:

`cat {{yol/dosya1}} | join - {{yol/dosya2}}`
