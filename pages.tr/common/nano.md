# nano

> Metin düzenleyici. Geliştirilmiş bir `pico` klonu.
> Ayrıca bakınız: `pico`, `rnano`.
> Daha fazla bilgi için: <https://nano-editor.org/dist/latest/nano.html>.

- Belirtilen dosyaları aç ve bir önceki kapatıldıktan sonra sıradaki dosyaya geç:

`nano {{yol/dosya1 yol/dosya2 ...}}`

- Düzenleyiciyi yapılandırma dosyalarını kullanmadan başlat:

`nano {{[-I|--ignorercfiles]}}`

- Bir dosyayı aç ve imleci belirtilen satır ve sütuna yerleştir:

`nano +{{satır}},{{sütun}} {{yol/dosya}}`

- Bir dosyayı aç ve yumuşak satır kaydırmayı etkinleştir:

`nano {{[-S|--softwrap]}} {{yol/dosya}}`

- Bir dosyayı aç ve yeni satırları önceki satırın girintisiyle girintile:

`nano {{[-i|--autoindent]}} {{yol/dosya}}`

- Bir dosyayı aç ve kaydederken bir yedek dosya (`yol/dosya~`) oluştur:

`nano {{[-B|--backup]}} {{yol/dosya}}`

- Bir dosyayı kısıtlı modda aç (yani komut satırında belirtilmeyen dosyalar okunmaz/yazılmaz):

`nano {{[-R|--restricted]}} {{yol/dosya}}`

- nano'dan çık:

`<Ctrl x>`
