# mktemp

> Geçici bir dosya veya dizin oluştur.
> Daha fazla bilgi için: <https://man.openbsd.org/mktemp.1>.

- Boş bir geçici dosya oluştur ve mutlak yolunu yazdır:

`mktemp`

- `$TMPDIR` ayarlanmamışsa özel bir dizin kullan (varsayılan platforma bağlıdır, ancak genellikle `/tmp` olur):

`mktemp -p /{{yol/geçici_dizin}}`

- Özel bir yol şablonu kullan (`X`'ler rastgele alfasayısal karakterlerle değiştirilir):

`mktemp {{/tmp/ornek.XXXXXXXX}}`

- Özel bir dosya adı şablonu kullan:

`mktemp -t {{ornek.XXXXXXXX}}`

- Boş bir geçici dizin oluştur ve mutlak yolunu yazdır:

`mktemp -d`
