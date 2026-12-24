# for

> Bir komutu birkaç kez çalıştır.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#Looping-Constructs>.

- Komut satırı parametreleri üzerinde yinele:

`for {{değişken}}; do {{echo $değişken}}; done`

- Belirtilen öğelerin her biri için verilen komutları çalıştır:

`for {{değişken}} in {{öğe1 öğe2 ...}}; do {{echo "Döngü çalıştırıldı"}}; done`

- Belirli bir sayı aralığı üzerinde yinele:

`for {{değişken}} in {{{başlangıç..bitiş..adım}}}; do {{echo "Döngü çalıştırıldı"}}; done`

- Belirli bir dosya listesi üzerinde yinele:

`for {{değişken}} in {{yol/dosya1 yol/dosya2 ...}}; do {{echo "Döngü çalıştırıldı"}}; done`

- Belirli bir dizin listesi üzerinde yinele:

`for {{değişken}} in {{yol/dizin1/ yol/dizin2/ ...}}; do {{echo "Döngü çalıştırıldı"}}; done`

- Her dizinde belirli bir komutu çalıştır:

`for {{değişken}} in */; do (cd "${{değişken}}" || continue; {{echo "Döngü çalıştırıldı"}}) done`

- C tarzı bir `for` döngüsü kullan:

`for (({{i=0; i<10; i++}})); do {{echo $i}}; done`
