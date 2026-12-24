# zstd

> Dosyaları Zstandard sıkıştırmasıyla sıkıştır veya aç.
> Daha fazla bilgi için: <https://manned.org/zstd>.

- Bir dosyayı `.zst` son ekli yeni bir dosyaya sıkıştır:

`zstd {{yol/dosya}}`

- Bir dosyayı aç:

`zstd {{[-d|--decompress]}} {{yol/dosya.zst}}`

- `stdout`'a aç:

`zstd {{[-d|--decompress]}} {{[-c|--stdout]}} {{yol/dosya.zst}}`

- Bir dosyayı sıkıştırma düzeyini belirterek sıkıştır (1=en hızlı, 19=en yavaş, 3=varsayılan):

`zstd -{{1..19}} {{yol/dosya}}`

- Bir dosyayı ultra hızlı bir sıkıştırma düzeyiyle sıkıştır (1=varsayılan):

`zstd --fast={{1..131072}} {{yol/dosya}}`

- Daha fazla bellek kullanarak (hem sıkıştırma hem açma için) daha yüksek sıkıştırma düzeylerinin (22'ye kadar) kilidini aç:

`zstd --ultra -{{1..22}} {{yol/dosya}}`

- Çalışan iş parçacığı sayısını fiziksel işlemci çekirdeği sayısına ayarla:

`zstd {{[-T|--threads]}} 0`
