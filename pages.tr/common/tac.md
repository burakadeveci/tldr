# tac

> Dosyaları satırları ters sırada olacak şekilde görüntüle ve birleştir.
> Ayrıca bakınız: `cat`.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/tac-invocation.html>.

- Belirtilen dosyaları ters sırada birleştir:

`tac {{yol/dosya1 yol/dosya2 ...}}`

- `stdin`'i ters sırada görüntüle:

`{{cat yol/dosya}} | tac`

- Belirli bir ayırıcı kullan:

`tac {{[-s|--separator]}} {{ayırıcı}} {{yol/dosya1 yol/dosya2 ...}}`

- Ayırıcı olarak belirli bir `regex` kullan:

`tac {{[-r|--regex]}} {{[-s|--separator]}} {{ayırıcı}} {{yol/dosya1 yol/dosya2 ...}}`

- Ayırıcıyı her alanın sonuna değil başına ekle:

`tac {{[-b|--before]}} {{[-s|--separator]}} {{ayırıcı}} {{yol/dosya1 yol/dosya2 ...}}`
