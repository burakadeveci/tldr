# source

> Bir dosyadaki komutları geçerli kabukta çalıştır.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-source>.

- Belirtilen dosyanın içeriğini değerlendir:

`source {{yol/dosya}}`

- Bir dosyayı argümanlarla değerlendir:

`source {{yol/dosya}} {{argüman1 argüman2 ...}}`

- Bir dosyayı `$PATH` içinde ara ve değerlendir:

`source {{dosya}}`

- Bir dosyayı belirtilen dizinler kümesinde ara ve değerlendir:

`source -p {{yol/dizin1:yol/dizin2:...}} {{dosya}}`

- Belirtilen dosyanın içeriğini değerlendir (`source` yerine `.` de kullanılabilir):

`. {{yol/dosya}}`
