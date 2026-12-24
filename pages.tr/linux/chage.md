# chage

> Kullanıcı hesabının ve şifresinin geçerlilik süresi bilgilerini değiştir.
> Daha fazla bilgi için: <https://manned.org/chage>.

- Kullanıcının şifre bilgilerini listele:

`chage {{[-l|--list]}} {{kullanıcı_adı}}`

- Şifrenin süresinin 10 gün içinde dolmasını etkinleştir:

`sudo chage {{[-M|--maxdays]}} 10 {{kullanıcı_adı}}`

- Şifrenin süresinin dolmasını devre dışı bırak:

`sudo chage {{[-M|--maxdays]}} -1 {{kullanıcı_adı}}`

- Hesabın son geçerlilik tarihini ayarla:

`sudo chage {{[-E|--expiredate]}} {{YYYY-AA-GG}} {{kullanıcı_adı}}`

- Kullanıcıyı bir sonraki oturum açışında şifresini değiştirmeye zorla:

`sudo chage {{[-d|--lastday]}} 0 {{kullanıcı_adı}}`

- Bir hesabı yeniden etkinleştir:

`sudo chage {{[-E|--expiredate]}} -1 {{kullanıcı_adı}}`
