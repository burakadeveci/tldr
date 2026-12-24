# write

> Oturum açmış belirli bir kullanıcının terminaline mesaj yaz (mesaj yazmayı durdurmak için `<Ctrl c>`).
> Sistemdeki tüm etkin kullanıcıların terminal kimliklerini bulmak için `who` komutunu kullan.
> Ayrıca bakınız: `mesg`.
> Daha fazla bilgi için: <https://manned.org/write.1p>.

- Belirli bir terminal kimliğindeki belirli bir kullanıcıya mesaj gönder:

`write {{kullanıcı_adı}} {{terminal_kimliği}}`

- `/dev/tty5` terminalindeki "testuser" kullanıcısına mesaj gönder:

`write testuser tty5`

- `/dev/pts/5` sözde terminalindeki "johndoe" kullanıcısına mesaj gönder:

`write johndoe pts/5`
