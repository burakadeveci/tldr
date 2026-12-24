# function

> Bir fonksiyon tanımla.
> Ayrıca bakınız: `declare`, `unset`.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#Shell-Functions>.

- Belirtilen adla bir fonksiyon tanımla:

`function {{func_name}} { {{echo "Fonksiyonun içeriği buraya"}}; }`

- `func_name` adlı bir fonksiyonu çalıştır:

`func_name`

- `function` anahtar sözcüğü olmadan bir fonksiyon tanımla:

`{{func_name}}() { {{echo "Fonksiyonun içeriği buraya"}}; }`

- Yardımı görüntüle:

`help function`
