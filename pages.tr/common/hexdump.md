# hexdump

> Dosya içeriğini onaltılık, ondalık, sekizlik veya ASCII olarak görüntüle.
> Döküm dosyalarını, ikili verileri veya hata ayıklama çıktısını incelemek için kullanışlıdır.
> Ayrıca bakınız: `hexyl`, `od`, `xxd`.
> Daha fazla bilgi için: <https://manned.org/man/freebsd/hexdump.1>.

- Yinelenen satırları `*` ile değiştirerek bir dosyanın onaltılık gösterimini yazdır:

`hexdump {{yol/dosya}}`

- Girdi konumunu (offset) onaltılık olarak ve ASCII gösterimini iki sütun halinde görüntüle:

`hexdump -C {{yol/dosya}}`

- Bir dosyanın onaltılık gösterimini görüntüle, ancak girdinin yalnızca belirli sayıda baytını yorumla:

`hexdump -C -n {{bayt_sayısı}} {{yol/dosya}}`

- Yinelenen satırları gizleme (ayrıntılı mod):

`hexdump -v {{yol/dosya}}`

- Çıktıyı printf benzeri bir biçim dizesiyle biçimlendir:

`hexdump -e '{{öğe_biçimi}} .. {{bitiş_biçimi}}' {{yol/dosya}}`
