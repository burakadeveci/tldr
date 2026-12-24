# namei

> Bir yol adını (sembolik bağlantı olabilir) bir uç noktaya (dosya/dizin/karakter aygıtı vb.) ulaşana kadar izle.
> Bu program, "too many levels of symbolic links" (çok fazla sembolik bağlantı düzeyi) sorunlarını bulmak için kullanışlıdır.
> Daha fazla bilgi için: <https://manned.org/namei>.

- Argüman olarak belirtilen yol adlarını çözümle:

`namei {{yol/a yol/b ...}}`

- Sonuçları uzun listeleme biçiminde görüntüle:

`namei {{[-l|--long]}} {{yol/a yol/b ...}}`

- Her dosya türünün kip bitlerini `ls` tarzında göster:

`namei {{[-m|--modes]}} {{yol/a yol/b ...}}`

- Her dosyanın sahibini ve grup adını göster:

`namei {{[-o|--owners]}} {{yol/a yol/b ...}}`

- Çözümlerken sembolik bağlantıları izleme:

`namei {{[-n|--nosymlinks]}} {{yol/a yol/b ...}}`
