# loginctl

> Systemd oturum açma yöneticisini yönet.
> Ayrıca bakınız: `lslogins`.
> Daha fazla bilgi için: <https://www.freedesktop.org/software/systemd/man/latest/loginctl.html>.

- Geçerli tüm oturumları yazdır:

`loginctl`

- Belirli bir oturumun tüm özelliklerini yazdır:

`loginctl show-session {{oturum_kimliği}} {{[-a|--all]}}`

- Belirli bir kullanıcının tüm özelliklerini yazdır:

`loginctl show-user {{kullanıcı_adı}}`

- Bir kullanıcının belirli bir özelliğini yazdır:

`loginctl show-user {{kullanıcı_adı}} {{[-p|--property]}} {{özellik_adı}}`

- Uzak bir ana bilgisayarda bir `loginctl` işlemi çalıştır:

`loginctl list-users {{[-H|--host]}} {{ana_bilgisayar_adı}}`

- Bir kullanıcının tüm oturumlarını kapat:

`loginctl terminate-user {{kullanıcı_adı}}`

- Yardımı görüntüle:

`loginctl {{[-h|--help]}}`
