# basenc

> Bir dosyayı veya `stdin`'i belirtilen bir kodlamayla kodla ya da kodunu çöz ve `stdout`'a yaz.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/basenc-invocation.html>.

- Bir dosyayı Base64 kodlamasıyla kodla:

`basenc --base64 {{yol/dosya}}`

- Base64 ile kodlanmış bir dosyanın kodunu çöz:

`basenc {{[-d|--decode]}} --base64 {{yol/dosya}}`

- `stdin`'den gelen veriyi 42 sütunlu Base32 kodlamasıyla kodla:

`{{komut}} | basenc --base32 {{[-w|--wrap]}} 42`

- `stdin`'den gelen veriyi Base32 kodlamasıyla kodla:

`{{komut}} | basenc --base32`
