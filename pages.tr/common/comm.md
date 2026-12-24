# comm

> İki dosyada ortak olan satırları seç veya ele. Her iki dosya da sıralı olmalıdır.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/comm-invocation.html>.

- Sekmeyle ayrılmış üç sütun üret: yalnızca ilk dosyadaki satırlar, yalnızca ikinci dosyadaki satırlar ve ortak satırlar:

`comm {{dosya1}} {{dosya2}}`

- Yalnızca iki dosyada da ortak olan satırları yazdır:

`comm -12 {{dosya1}} {{dosya2}}`

- Dosyalardan birini `stdin`'den okuyarak yalnızca iki dosyada da ortak olan satırları yazdır:

`cat {{dosya1}} | comm -12 - {{dosya2}}`

- Yalnızca ilk dosyada bulunan satırları al ve sonucu üçüncü bir dosyaya kaydet:

`comm -23 {{dosya1}} {{dosya2}} >{{yalnızca_dosya1}}`

- Dosyalar sıralı değilken yalnızca ikinci dosyada bulunan satırları yazdır:

`comm -13 <(sort {{dosya1}}) <(sort {{dosya2}})`
