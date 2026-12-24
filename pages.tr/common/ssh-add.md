# ssh-add

> `ssh-agent` içinde yüklü SSH anahtarlarını yönet.
> Anahtarların yüklenebilmesi için `ssh-agent`'ın çalışır durumda olduğundan emin ol.
> Daha fazla bilgi için: <https://man.openbsd.org/ssh-add>.

- `~/.ssh` içindeki varsayılan SSH anahtarlarını ssh-agent'a ekle:

`ssh-add`

- Belirtilen anahtarı `ssh-agent`'a ekle:

`ssh-add {{yol/özel_anahtar}}`

- Şu anda yüklü anahtarların parmak izlerini listele:

`ssh-add -l`

- Bir anahtarı `ssh-agent`'tan sil:

`ssh-add -d {{yol/özel_anahtar}}`

- Şu anda yüklü tüm anahtarları `ssh-agent`'tan sil:

`ssh-add -D`

- Bir anahtarı `ssh-agent`'a ve anahtar zincirine ekle:

`ssh-add -K {{yol/özel_anahtar}}`
