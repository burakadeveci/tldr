# zypper

> SUSE ve openSUSE paket yönetim aracı.
> Diğer paket yöneticilerindeki eşdeğer komutlar için bkz: <https://wiki.archlinux.org/title/Pacman/Rosetta>.
> Daha fazla bilgi için: <https://en.opensuse.org/SDB:Zypper_manual>.

- Kullanılabilir paketlerin ve sürümlerin listesini eşitle:

`sudo zypper {{[ref|refresh]}}`

- Yeni bir paket kur:

`sudo zypper {{[in|install]}} {{paket}}`

- Bir paketi kaldır:

`sudo zypper {{[rm|remove]}} {{paket}}`

- Kurulu paketleri mevcut en yeni sürümlere yükselt:

`sudo zypper {{[up|update]}}`

- Anahtar kelimeyle paket ara:

`zypper {{[se|search]}} {{anahtar_kelime}}`

- Yapılandırılmış depolarla ilgili bilgileri göster:

`zypper {{[lr|repos]}} --sort-by-priority`
