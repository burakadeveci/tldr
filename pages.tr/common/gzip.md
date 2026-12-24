# gzip

> Dosyaları `gzip` sıkıştırmasıyla (LZ77) sıkıştır/aç.
> Daha fazla bilgi için: <https://www.gnu.org/software/gzip/manual/gzip.html>.

- Bir dosyayı, yerine bir `gzip` arşivi koyarak sıkıştır:

`gzip {{yol/dosya}}`

- Bir dosyayı, yerine sıkıştırılmamış özgün hâlini koyarak aç:

`gzip {{[-d|--decompress]}} {{yol/dosya.gz}}`

- Sıkıştırılan her dosyanın adını ve küçülme yüzdesini görüntüle:

`gzip {{[-v|--verbose]}} {{yol/dosya}}`

- Bir dosyayı, özgün dosyayı koruyarak sıkıştır:

`gzip {{[-k|--keep]}} {{yol/dosya}}`

- Bir dosyayı, çıktı dosyasının adını belirterek sıkıştır:

`gzip {{[-c|--stdout]}} {{yol/dosya}} >{{yol/sıkıştırılmış_dosya.gz}}`

- Bir `gzip` arşivini, çıktı dosyasının adını belirterek aç:

`gzip {{[-cd|--stdout --decompress]}} {{yol/dosya.gz}} >{{yol/sıkıştırılmamış_dosya}}`

- Sıkıştırma düzeyini belirt. 1 en hızlısı (düşük sıkıştırma), 9 en yavaşı (yüksek sıkıştırma), 6 ise varsayılandır:

`gzip -{{1..9}} {{[-c|--stdout]}} {{yol/dosya}} >{{yol/sıkıştırılmış_dosya.gz}}`

- Sıkıştırılmış bir dosyanın içeriğini listele:

`gzip {{[-l|--list]}} {{yol/dosya.txt.gz}}`
