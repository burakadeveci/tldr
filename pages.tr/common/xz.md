# xz

> XZ ve LZMA dosyalarını sıkıştır veya aç.
> Daha fazla bilgi için: <https://manned.org/xz>.

- Bir dosyayı XZ biçiminde sıkıştır:

`xz {{yol/dosya}}`

- Bir XZ dosyasını aç:

`xz {{[-d|--decompress]}} {{yol/dosya.xz}}`

- Bir dosyayı lzma kullanarak sıkıştır:

`xz {{[-F|--format]}} lzma {{yol/dosya}}`

- Bir LZMA dosyasını aç:

`xz {{[-d|--decompress]}} {{[-F|--format]}} lzma {{yol/dosya.lzma}}`

- Bir dosyayı aç ve `stdout`'a yaz (`--keep` seçeneğini de kapsar):

`xz {{[-d|--decompress]}} {{[-c|--stdout]}} {{yol/dosya.xz}}`

- Bir dosyayı sıkıştır ama özgün dosyayı silme:

`xz {{[-k|--keep]}} {{yol/dosya}}`

- Bir dosyayı en hızlı sıkıştırmayla sıkıştır:

`xz -0 {{yol/dosya}}`

- Bir dosyayı en iyi sıkıştırmayla sıkıştır:

`xz -9 {{yol/dosya}}`
