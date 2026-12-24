# passwd

> Bir kullanıcının şifresini değiştir.
> Ayrıca bakınız: `chpasswd`.
> Daha fazla bilgi için: <https://manned.org/passwd>.

- Geçerli kullanıcının şifresini etkileşimli olarak değiştir:

`passwd`

- Belirtilen kullanıcının şifresini değiştir:

`sudo passwd {{kullanıcı_adı}}`

- Kullanıcının geçerli durumunu al:

`passwd {{[-S|--status]}}`

- Hesabın şifresini boş yap (belirtilen hesabı şifresiz hâle getirir):

`passwd {{[-d|--delete]}}`

- Şifreyi programlı olarak ayarla (kurulum betikleri için idealdir):

`yes {{şifre}} | passwd`
