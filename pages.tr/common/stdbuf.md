# stdbuf

> Bir komutu, standart akışları için değiştirilmiş arabelleğe alma işlemleriyle çalıştır.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/stdbuf-invocation.html>.

- `stdin` arabellek boyutunu 512 KiB olarak değiştir:

`stdbuf {{[-i|--input]}} 512K {{komut}}`

- `stdout` arabelleğini satır arabellekli olarak değiştir:

`stdbuf {{[-o|--output]}} L {{komut}}`

- `stderr` arabelleğini arabelleksiz olarak değiştir:

`stdbuf {{[-e|--error]}} 0 {{komut}}`
