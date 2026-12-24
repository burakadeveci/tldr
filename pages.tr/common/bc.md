# bc

> Keyfi hassasiyetli bir hesap makinesi dili.
> Ayrıca bakınız: `dc`, `qalc`.
> Daha fazla bilgi için: <https://manned.org/bc>.

- Etkileşimli bir oturum başlat:

`bc`

- Standart matematik kütüphanesi etkin olarak etkileşimli bir oturum başlat:

`bc {{[-i|--interactive]}} {{[-l|--mathlib]}}`

- Bir ifadeyi hesapla:

`echo '{{5 / 3}}' | bc`

- Bir betiği çalıştır:

`bc {{yol/betik.bc}}`

- Bir ifadeyi belirtilen ölçekle (scale) hesapla:

`echo 'scale = {{10}}; {{5 / 3}}' | bc`

- `mathlib` kullanarak bir sinüs/kosinüs/arktanjant/doğal logaritma/üstel fonksiyon hesapla:

`echo '{{s|c|a|l|e}}({{1}})' | bc {{[-l|--mathlib]}}`

- Satır içi bir faktöriyel betiği çalıştır:

`echo "define factorial(n) { if (n <= 1) return 1; return n*factorial(n-1); }; factorial({{10}})" | bc`
