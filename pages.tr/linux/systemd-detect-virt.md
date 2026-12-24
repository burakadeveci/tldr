# systemd-detect-virt

> Sanallaştırılmış bir ortamda çalışılıp çalışılmadığını algıla.
> Daha fazla bilgi için: <https://www.freedesktop.org/software/systemd/man/latest/systemd-detect-virt.html>.

- Algılanabilen sanallaştırma teknolojilerini listele:

`systemd-detect-virt --list`

- Sanallaştırmayı algıla, sonucu yazdır ve bir sanal makinede veya konteynerde çalışırken sıfır, aksi halde sıfırdan farklı bir durum kodu döndür:

`systemd-detect-virt`

- Hiçbir şey yazdırmadan sessizce denetle:

`systemd-detect-virt {{[-q|--quiet]}}`

- Yalnızca konteyner sanallaştırmasını algıla:

`systemd-detect-virt {{[-c|--container]}}`

- Yalnızca donanım sanallaştırmasını algıla:

`systemd-detect-virt {{[-v|--vm]}}`

- Bir `chroot` ortamında olunup olunmadığını algıla:

`systemd-detect-virt {{[-r|--chroot]}}`
