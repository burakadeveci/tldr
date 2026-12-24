# seq

> `stdout`'a bir sayı dizisi yazdır.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/seq-invocation.html>.

- 1'den 10'a kadar bir dizi yazdır:

`seq 10`

- 10'dan 20'ye kadar bir dizi yazdır:

`seq 10 20`

- 5'ten 20'ye kadar her 3. sayıyı yazdır:

`seq 5 3 20`

- 10'dan 1'e doğru ters bir dizi yazdır:

`seq 10 -1 1`

- Çıktıyı yeni satır yerine boşlukla ayır:

`seq {{[-s|--separator]}} " " {{5 3 20}}`

- Çıktı genişliğini, gerektiğinde sıfırla doldurarak en az 4 basamak olacak şekilde biçimlendir:

`seq {{[-f|--format]}} "%04g" {{5 3 20}}`

- Tüm sayıları aynı genişlikte yazdır:

`seq {{[-w|--equal-width]}} {{5 3 20}}`
