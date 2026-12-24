# declare

> Değişkenler tanımla ve onlara öznitelikler ver.
> Ayrıca bakınız: `alias`.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-declare>.

- Belirtilen değerle bir dize değişkeni tanımla:

`declare {{değişken}}="{{değer}}"`

- Belirtilen değerle bir tam sayı değişkeni tanımla:

`declare -i {{değişken}}="{{değer}}"`

- Belirtilen değerle bir dizi değişkeni tanımla:

`declare -a {{değişken}}=({{öğe_a öğe_b öğe_c}})`

- Belirtilen değerle bir ilişkisel dizi değişkeni tanımla:

`declare -A {{değişken}}=({{[anahtar_a]=öğe_a [anahtar_b]=öğe_b [anahtar_c]=öğe_c}})`

- Belirtilen değerle salt okunur bir dize değişkeni tanımla:

`declare -r {{değişken}}="{{değer}}"`

- Bir fonksiyonun içinde belirtilen değerle global bir değişken tanımla:

`declare -g {{değişken}}="{{değer}}"`

- Bir fonksiyon tanımını yazdır:

`declare -f {{fonksiyon_adı}}`

- Bir değişken tanımını yazdır:

`declare -p {{değişken_adı}}`
