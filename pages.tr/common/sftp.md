# sftp

> Güvenli dosya aktarım programı.
> SSH üzerinden ana bilgisayarlar arasında dosya kopyalamak için etkileşimli program.
> Etkileşimli olmayan dosya aktarımları için `scp` veya `rsync` komutuna bak.
> Daha fazla bilgi için: <https://manned.org/sftp>.

- Uzak bir sunucuya bağlan ve etkileşimli komut moduna gir:

`sftp {{uzak_kullanıcı}}@{{uzak_ana_bilgisayar}}`

- Farklı bir port kullanarak bağlan:

`sftp -P {{uzak_port}} {{uzak_kullanıcı}}@{{uzak_ana_bilgisayar}}`

- Önceden tanımlanmış bir ana bilgisayarı (`~/.ssh/config` içinde) kullanarak bağlan:

`sftp {{ana_bilgisayar}}`

- [Etkileşimli] Uzak dosyayı yerel sisteme aktar:

`get {{yol/uzak_dosya}}`

- [Etkileşimli] Yerel dosyayı uzak sisteme aktar:

`put {{yol/yerel_dosya}}`

- [Etkileşimli] Uzak dizini yerel sisteme özyinelemeli olarak aktar (`put` ile de çalışır):

`get -R {{yol/uzak_dizin}}`

- [Etkileşimli] Yerel makinedeki dosyaların listesini al:

`lls`

- [Etkileşimli] Uzak makinedeki dosyaların listesini al:

`ls`
