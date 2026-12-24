# ssh-keygen

> Kimlik doğrulama, şifresiz oturum açma ve başka amaçlar için kullanılan SSH anahtarları üret.
> Ayrıca bakınız: `ssh-copy-id`.
> Daha fazla bilgi için: <https://man.openbsd.org/ssh-keygen>.

- Etkileşimli olarak bir anahtar üret:

`ssh-keygen`

- 32 anahtar türetme işlevi turuyla bir ed25519 anahtarı üret ve anahtarı belirtilen dosyaya kaydet:

`ssh-keygen -f {{~/.ssh/dosya_adı}} -t ed25519 -a 32`

- Yorum olarak e-posta içeren 4096 bitlik bir RSA anahtarı üret:

`ssh-keygen -t rsa -b 4096 -C "{{yorum|e-posta}}"`

- Bir ana bilgisayarın anahtarlarını `known_hosts` dosyasından kaldır (bilinen bir ana bilgisayarın anahtarı yenilendiğinde yararlıdır):

`ssh-keygen -R {{uzak_ana_bilgisayar}}`

- Bir anahtarın parmak izini MD5 onaltılık biçiminde al:

`ssh-keygen -f {{~/.ssh/dosya_adı}} -l -E md5`

- Bir anahtarın şifresini değiştir:

`ssh-keygen -f {{~/.ssh/dosya_adı}} -p`

- Anahtar biçiminin türünü değiştir (örneğin OPENSSH biçiminden PEM'e); dosya yerinde yeniden yazılır:

`ssh-keygen -f {{~/.ssh/OpenSSH_özel_anahtarı}} -p -m PEM`

- Özel anahtardan açık anahtarı elde et:

`ssh-keygen -f {{~/.ssh/OpenSSH_özel_anahtarı}} -y`
