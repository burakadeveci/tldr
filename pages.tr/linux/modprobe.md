# modprobe

> Linux çekirdeğine modül ekle veya çekirdekten modül kaldır.
> Ayrıca bakınız: `lsmod`, `kmod`.
> Daha fazla bilgi için: <https://manned.org/modprobe>.

- Bir modülün çekirdeğe yüklenmesini simüle et:

`modprobe {{[-n|--dry-run]}} {{modül_adı}}`

- Bir modülü çekirdeğe yükle:

`sudo modprobe {{modül_adı}}`

- Birden fazla modül yükle:

`sudo modprobe {{[-a|--all]}} {{modül_adı1 modül_adı2 ...}}`

- Bir modülü çekirdekten kaldır:

`sudo modprobe {{[-r|--remove]}} {{modül_adı}}`

- Bir modülü ve ona bağımlı olanları çekirdekten kaldır:

`sudo modprobe {{[-r|--remove]}} --remove-holders {{modül_adı}}`

- Bir çekirdek modülünün bağımlılıklarını göster:

`sudo modprobe {{[-D|--show-depends]}} {{modül_adı}}`
