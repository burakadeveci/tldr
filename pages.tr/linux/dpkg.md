# dpkg

> Debian paket yöneticisi.
> Diğer paket yöneticilerindeki eşdeğer komutlar için bkz: <https://wiki.archlinux.org/title/Pacman/Rosetta>.
> `deb` gibi bazı alt komutların kendi kullanım dokümantasyonu vardır.
> Daha fazla bilgi için: <https://manned.org/dpkg>.

- Bir paket kur:

`sudo dpkg {{[-i|--install]}} {{yol/dosya.deb}}`

- Bir paketi kaldır:

`sudo dpkg {{[-r|--remove]}} {{paket}}`

- Kurulu paketleri listele:

`dpkg {{[-l|--list]}} {{desen}}`

- Bir paketin içeriğini listele:

`dpkg {{[-L|--listfiles]}} {{paket}}`

- Yerel bir paket dosyasının içeriğini listele:

`dpkg {{[-c|--contents]}} {{yol/dosya.deb}}`

- Bir dosyanın hangi pakete ait olduğunu bul:

`dpkg {{[-S|--search]}} {{yol/dosya}}`

- Kurulu ya da önceden kaldırılmış bir paketi yapılandırmasıyla birlikte tamamen sil:

`sudo dpkg {{[-P|--purge]}} {{paket}}`
