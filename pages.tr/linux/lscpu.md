# lscpu

> İşlemci (CPU) mimarisi hakkında bilgi görüntüle.
> Daha fazla bilgi için: <https://manned.org/lscpu>.

- Tüm işlemciler hakkında bilgi görüntüle:

`lscpu`

- Bilgileri bir tablo halinde görüntüle:

`lscpu {{[-e|--extended]}}`

- Yalnızca çevrimiçi işlemciler hakkındaki bilgileri bir tablo halinde görüntüle:

`lscpu {{[-e|--extended]}} {{[-b|--online]}}`

- Yalnızca çevrimdışı işlemciler hakkındaki bilgileri bir tablo halinde görüntüle:

`lscpu {{[-e|--extended]}} {{[-c|--offline]}}`

- İşlemci önbellekleri hakkındaki ayrıntıları görüntüle:

`lscpu {{[-C|--caches]}}`

- Bilgileri JSON biçiminde görüntüle:

`lscpu {{[-J|--json]}}`
