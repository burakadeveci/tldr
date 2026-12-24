# useradd

> Yeni bir kullanıcı oluştur.
> Ayrıca bakınız: `users`, `userdel`, `usermod`.
> Daha fazla bilgi için: <https://manned.org/useradd>.

- Yeni bir kullanıcı oluştur:

`sudo useradd {{kullanıcı_adı}}`

- Belirtilen kullanıcı kimliğiyle yeni bir kullanıcı oluştur:

`sudo useradd {{[-u|--uid]}} {{kullanıcı_kimliği}} {{kullanıcı_adı}}`

- Belirtilen kabukla yeni bir kullanıcı oluştur:

`sudo useradd {{[-s|--shell]}} {{yol/kabuk}} {{kullanıcı_adı}}`

- Ek gruplara üye olan yeni bir kullanıcı oluştur (arada boşluk olmadığına dikkat et):

`sudo useradd {{[-G|--groups]}} {{grup1,grup2,...}} {{kullanıcı_adı}}`

- Varsayılan ev dizinine sahip yeni bir kullanıcı oluştur:

`sudo useradd {{[-m|--create-home]}} {{kullanıcı_adı}}`

- Ev dizini şablon dizinindeki dosyalarla doldurulmuş yeni bir kullanıcı oluştur:

`sudo useradd {{[-k|--skel]}} {{yol/şablon_dizini}} {{[-m|--create-home]}} {{kullanıcı_adı}}`

- Ev dizini olmayan yeni bir sistem kullanıcısı oluştur:

`sudo useradd {{[-r|--system]}} {{kullanıcı_adı}}`
