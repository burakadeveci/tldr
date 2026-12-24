# select

> Menüler oluşturmak için Bash yerleşik yapısı.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-select>.

- Tek tek kelimelerden bir menü oluştur:

`select {{kelime}} in {{elma portakal armut muz}}; do echo ${{kelime}}; done`

- Başka bir komutun çıktısından bir menü oluştur:

`select {{satir}} in $({{komut}}); do echo ${{satir}}; done`

- `select` için istem dizesini belirt ve geçerli dizinden bir dosya veya klasör seçmek için bir menü oluştur:

`PS3="{{Bir dosya seç: }}"; select {{dosya}} in *; do echo ${{dosya}}; done`

- Bir Bash dizisinden bir menü oluştur:

`{{meyveler}}=({{elma portakal armut muz}}); select {{kelime}} in ${{{meyveler[@]}}}; do echo ${{kelime}}; done`
