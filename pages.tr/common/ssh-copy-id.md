# ssh-copy-id

> Açık anahtarını uzak bir makinenin authorized_keys dosyasına yükle.
> Daha fazla bilgi için: <https://manned.org/ssh-copy-id>.

- Anahtarlarını uzak makineye kopyala:

`ssh-copy-id {{kullanıcı_adı}}@{{uzak_ana_bilgisayar}}`

- Belirtilen açık anahtarı uzak makineye kopyala:

`ssh-copy-id -i {{yol/sertifika}} {{kullanıcı_adı}}@{{uzak_ana_bilgisayar}}`

- Belirtilen açık anahtarı belirli bir port üzerinden uzak makineye kopyala:

`ssh-copy-id -i {{yol/sertifika}} -p {{port}} {{kullanıcı_adı}}@{{uzak_ana_bilgisayar}}`
