# truncate

> Bir dosyanın boyutunu belirtilen boyuta küçült veya büyüt.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/truncate-invocation.html>.

- Mevcut bir dosyanın boyutunu 10 GB olarak ayarla veya belirtilen boyutta yeni bir dosya oluştur:

`truncate {{[-s|--size]}} 10G {{yol/dosya}}`

- Dosya boyutunu 50 MiB büyüt ve eklenen kısmı boşluklarla (sıfır baytları olarak okunur) doldur:

`truncate {{[-s|--size]}} +50M {{yol/dosya}}`

- Dosyanın sonundaki verileri silerek dosyayı 2 GiB küçült:

`truncate {{[-s|--size]}} -2G {{yol/dosya}}`

- Dosyanın içeriğini boşalt:

`truncate {{[-s|--size]}} 0 {{yol/dosya}}`

- Dosyanın içeriğini boşalt, ancak dosya yoksa oluşturma:

`truncate {{[-s|--size]}} 0 {{[-c|--no-create]}} {{yol/dosya}}`
