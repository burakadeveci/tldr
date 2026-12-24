# split

> Bir dosyayı parçalara böl.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/split-invocation.html>.

- Bir dosyayı, her parçada 10 satır olacak şekilde böl (son parça hariç):

`split {{[-l|--lines]}} 10 {{yol/dosya}}`

- Bir dosyayı 5 dosyaya böl. Dosya, her parça aynı boyutta olacak şekilde bölünür (son parça hariç):

`split {{[-n|--number]}} 5 {{yol/dosya}}`

- Bir dosyayı, her parçada 512 bayt olacak şekilde böl (son parça hariç; kilobayt için 512k, megabayt için 512m kullan):

`split {{[-b|--bytes]}} 512 {{yol/dosya}}`

- Bir dosyayı, satırları bölmeden her parçada en çok 512 bayt olacak şekilde böl:

`split {{[-C|--line-bytes]}} 512 {{yol/dosya}}`

- `stdin`'den gelen veriyi birden çok dosyaya böl:

`gzip {{[-cd|--stdout --decompress]}} {{yol/sıkıştırılmış_dosya.gz}} | split {{[-l|--lines]}} {{1000}} - {{yol/çıktı}}`
