# if

> Kabuk betiklerinde koşullu işlem yap.
> Ayrıca bakınız: `test`, `[`.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#Conditional-Constructs>.

- Koşul komutunun çıkış durumu sıfırsa belirtilen komutları çalıştır:

`if {{koşul_komutu}}; then {{echo "Koşul doğru"}}; fi`

- Koşul komutunun çıkış durumu sıfır değilse belirtilen komutları çalıştır:

`if ! {{koşul_komutu}}; then {{echo "Koşul doğru"}}; fi`

- Koşul komutunun çıkış durumu sıfırsa ilk belirtilen komutları, değilse ikinci belirtilen komutları çalıştır:

`if {{koşul_komutu}}; then {{echo "Koşul doğru"}}; else {{echo "Koşul yanlış"}}; fi`

- Bir dosyanın ([f]ile) var olup olmadığını denetle:

`if [[ -f {{yol/dosya}} ]]; then {{echo "Koşul doğru"}}; fi`

- Bir dizinin ([d]irectory) var olup olmadığını denetle:

`if [[ -d {{yol/dizin}} ]]; then {{echo "Koşul doğru"}}; fi`

- Bir dosya veya dizinin var olup olmadığını ([e]xists) denetle:

`if [[ -e {{yol/dosya_veya_dizin}} ]]; then {{echo "Koşul doğru"}}; fi`

- Bir değişkenin tanımlı olup olmadığını denetle:

`if [[ -n "${{değişken}}" ]]; then {{echo "Koşul doğru"}}; fi`

- Olası tüm koşulları listele (`test`, `[` için bir takma addır; ikisi de `if` ile sıkça kullanılır):

`man test`
