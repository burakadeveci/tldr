# rmmod

> Linux çekirdeğinden modül kaldır.
> Ayrıca bakınız: `kmod`.
> Daha fazla bilgi için: <https://manned.org/rmmod>.

- Bir modülü çekirdekten kaldır:

`sudo rmmod {{modül_adı}}`

- Bir modülü çekirdekten kaldır ve ayrıntılı bilgi görüntüle:

`sudo rmmod --verbose {{modül_adı}}`

- Bir modülü çekirdekten kaldır ve hataları `stderr` yerine syslog'a gönder:

`sudo rmmod --syslog {{modül_adı}}`

- Yardımı görüntüle:

`rmmod --help`

- Sürümü görüntüle:

`rmmod --version`
