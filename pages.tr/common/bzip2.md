# bzip2

> Blok sıralamalı bir dosya sıkıştırıcısı.
> Ayrıca bakınız: `bzcat`, `bunzip2`, `bzip2recover`.
> Daha fazla bilgi için: <https://manned.org/bzip2>.

- Bir dosyayı sıkıştır:

`bzip2 {{yol/sıkıştırılacak_dosya}}`

- Bir dosyayı aç:

`bzip2 {{[-d|--decompress]}} {{yol/sıkıştırılmış_dosya.bz2}}`

- Bir dosyayı `stdout`'a aç:

`bzip2 {{[-dc|--decompress --stdout]}} {{yol/sıkıştırılmış_dosya.bz2}}`

- Arşiv dosyasının içindeki her dosyanın bütünlüğünü sına:

`bzip2 {{[-t|--test]}} {{yol/sıkıştırılmış_dosya.bz2}}`

- İşlenen her dosyanın sıkıştırma oranını ayrıntılı bilgilerle göster:

`bzip2 {{[-v|--verbose]}} {{yol/sıkıştırılmış_dosyalar}}`

- Bir dosyayı var olan dosyaların üzerine yazarak aç:

`bzip2 {{[-f|--force]}} {{yol/sıkıştırılmış_dosya.bz2}}`

- Yardımı görüntüle:

`bzip2 {{[-h|--help]}}`
