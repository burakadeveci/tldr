# stat

> Dosya ve dosya sistemi bilgilerini görüntüle.
> Ayrıca bakınız: `file`.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/stat-invocation.html>.

- Belirtilen dosyanın boyut, izinler, oluşturulma tarihi ve erişim tarihi gibi özelliklerini görüntüle:

`stat {{yol/dosya}}`

- Belirtilen dosyanın özelliklerini, yalnızca etiketsiz ham sonuç verisini göstererek görüntüle:

`stat {{[-t|--terse]}} {{yol/dosya}}`

- Belirtilen dosyanın bulunduğu dosya sistemi hakkındaki bilgileri görüntüle:

`stat {{[-f|--file-system]}} {{yol/dosya}}`

- Yalnızca sekizlik dosya izinlerini göster:

`stat {{[-c|--format]}} "%a %n" {{yol/dosya}}`

- Belirtilen dosyanın sahibini ve grubunu göster:

`stat {{[-c|--format]}} "%U %G" {{yol/dosya}}`

- Belirtilen dosyanın boyutunu bayt cinsinden göster:

`stat {{[-c|--format]}} "%s %n" {{yol/dosya}}`
