# unset

> Kabuk değişkenlerini veya fonksiyonlarını kaldır.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-unset>.

- Değişkeni kaldır; değişken yoksa aynı adlı fonksiyonu kaldır:

`unset {{değişken}}`

- Değişkenleri kaldır:

`unset -v {{değişken1 değişken2 ...}}`

- Fonksiyonu kaldır:

`unset -f {{fonksiyon_adı1 fonksiyon_adı2}}`
