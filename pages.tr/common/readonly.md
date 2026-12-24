# readonly

> Salt okunur kabuk değişkenleri ayarla.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-readonly>.

- Salt okunur bir değişken ayarla:

`readonly {{değişken_adı}}={{değer}}`

- Bir değişkeni salt okunur olarak işaretle:

`readonly {{mevcut_değişken}}`

- Tüm salt okunur değişkenlerin adlarını ve değerlerini `stdout`'a yazdır ([p]rint):

`readonly -p`
