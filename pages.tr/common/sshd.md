# sshd

> Secure Shell Daemon - uzak makinelerin geçerli makinede güvenli biçimde oturum açmasını sağlar.
> Uzak makineler, komutları bu makinede çalıştırılıyormuş gibi çalıştırabilir.
> Daha fazla bilgi için: <https://man.openbsd.org/sshd>.

- Arka plan sürecini (daemon) arka planda başlat:

`sshd`

- sshd'yi ön planda çalıştır:

`sshd -D`

- Ayrıntılı çıktıyla çalıştır (hata ayıklama için):

`sshd -D -d`

- Belirli bir portta çalıştır:

`sshd -p {{port}}`
