# free

> Sistemdeki boş ve kullanılan bellek miktarını görüntüle.
> Daha fazla bilgi için: <https://manned.org/free>.

- Sistem belleğini KiB cinsinden görüntüle:

`free`

- Belleği bayt/KiB/MiB/GiB cinsinden görüntüle (1024'ün kuvvetleri):

`free -{{b|k|m|g}}`

- Belleği en uygun okunabilir birimlerle görüntüle (KiB/MiB/GiB vb.):

`free {{[-h|--human]}}`

- Belleği, 1000'in kuvveti olan en uygun okunabilir birimle görüntüle (kB/MB/GB vb.):

`free {{-h|--human}} --si`

- Çıktıyı her 2 saniyede bir yenile:

`free {{[-s|--seconds]}} 2`
