# gpasswd

> `/etc/group` ve `/etc/gshadow` dosyalarını yönet.
> Daha fazla bilgi için: <https://manned.org/gpasswd>.

- Grup yöneticilerini tanımla:

`sudo gpasswd {{[-A|--administrators]}} {{kullanıcı1,kullanıcı2}} {{grup}}`

- Grup üyelerinin listesini ayarla:

`sudo gpasswd {{[-M|--members]}} {{kullanıcı1,kullanıcı2}} {{grup}}`

- Belirtilen grup için bir şifre oluştur:

`gpasswd {{grup}}`

- Belirtilen gruba bir kullanıcı ekle:

`gpasswd {{[-a|--add]}} {{kullanıcı}} {{grup}}`

- Belirtilen gruptan bir kullanıcıyı çıkar:

`gpasswd {{[-d|--delete]}} {{kullanıcı}} {{grup}}`
