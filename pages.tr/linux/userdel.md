# userdel

> Bir kullanıcı hesabını sil veya bir kullanıcıyı bir gruptan çıkar.
> Ayrıca bakınız: `users`, `useradd`, `usermod`.
> Daha fazla bilgi için: <https://manned.org/userdel>.

- Bir kullanıcıyı sil:

`sudo userdel {{kullanıcı_adı}}`

- Başka bir kök dizindeki bir kullanıcıyı sil:

`sudo userdel {{[-R|--root]}} {{yol/başka_kök_dizin}} {{kullanıcı_adı}}`

- Bir kullanıcıyı ev dizini ve posta kutusuyla (mail spool) birlikte sil:

`sudo userdel {{[-r|--remove]}} {{kullanıcı_adı}}`
