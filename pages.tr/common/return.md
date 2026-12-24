# return

> Bir fonksiyondan çık.
> `source` ile çalıştırılırsa bir betikten de çıkabilir.
> Ayrıca bakınız: `exit`.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-return>.

- Bir fonksiyondan erken çık:

`{{fonksiyon_adı}}() { {{echo "Buraya ulaşılır"}}; return; {{echo "Buraya ulaşılmaz"}}; }`

- Fonksiyonun dönüş değerini belirt:

`{{fonksiyon_adı}}() { return {{çıkış_kodu}}; }`
