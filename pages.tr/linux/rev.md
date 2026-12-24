# rev

> Bir metin satırını veya bir dosyayı ters çevir.
> Daha fazla bilgi için: <https://manned.org/rev>.

- Terminale yazılan metni ters çevir:

`rev`

- "hello" metin dizesini ters çevir:

`echo "hello" | rev`

- Bir dosyanın tamamını ters çevir ve `stdout`'a yazdır:

`rev {{yol/dosya}}`

- Satır ayırıcı olarak '\0' kullan (sıfır sonlandırma):

`rev {{[-0|--zero]}} {{yol/dosya}}`

- Yardımı görüntüle:

`rev {{[-h|--help]}}`

- Sürümü görüntüle:

`rev {{[-V|--version]}}`
