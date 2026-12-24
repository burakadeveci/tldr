# local

> Yerel değişkenler tanımla ve onlara öznitelikler ver.
> Ayrıca bakınız: `declare`, `export`.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-local>.

- Belirtilen değerle bir dize değişkeni tanımla:

`local {{değişken}}="{{değer}}"`

- Belirtilen değerle bir tam sayı değişkeni tanımla:

`local -i {{değişken}}="{{değer}}"`

- Belirtilen değerle bir dizi değişkeni tanımla:

`local {{değişken}}=({{öğe_a öğe_b öğe_c}})`

- Belirtilen değerle bir ilişkisel dizi değişkeni tanımla:

`local -A {{değişken}}=({{[anahtar_a]=öğe_a [anahtar_b]=öğe_b [anahtar_c]=öğe_c}})`

- Belirtilen değerle salt okunur bir değişken tanımla:

`local -r {{değişken}}="{{değer}}"`

- Bu noktadan sonra değiştirilen `set` kabuk seçeneklerinin yalnızca geçerli fonksiyonun içinde geçerli olmasını sağla:

`local -`

- Yardımı görüntüle:

`local --help`
