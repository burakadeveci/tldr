# test

> Dosya türlerini denetle ve değerleri karşılaştır.
> Koşul doğruysa 0, yanlışsa 1 döndürür.
> Ayrıca bakınız: `[`.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/test-invocation.html>.

- Belirtilen değişkenin belirtilen dizeye eşit olup olmadığını sına:

`test "{{$MY_VAR}}" = "{{/bin/zsh}}"`

- Belirtilen değişkenin boş olup olmadığını sına ([z]ero length, sıfır uzunluk):

`test -z "{{$GIT_BRANCH}}"`

- Bir dosyanın ([f]ile) var olup olmadığını sına:

`test -f "{{yol/dosya}}"`

- Bir dizinin ([d]irectory) var olmadığını sına:

`test ! -d "{{yol/dizin}}"`

- A doğruysa B'yi, hata durumunda ise C'yi yap (A başarısız olsa bile C'nin çalışabileceğine dikkat et):

`test {{koşul}} && {{echo "doğru"}} || {{echo "yanlış"}}`

- `test` komutunu bir koşul ifadesinde kullan:

`if test -f "{{yol/dosya}}"; then echo "File exists"; else echo "File does not exist"; fi`

- Yardımı görüntüle:

`help test`
