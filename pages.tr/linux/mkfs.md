# mkfs

> Bir sabit disk bölümünde Linux dosya sistemi oluştur.
> Not: Bu komut kullanımdan kaldırıldı, bunun yerine `mkfs.ext4` gibi dosya sistemine özgü komutları kullan.
> Daha fazla bilgi için: <https://manned.org/mkfs>.

- Bir bölümde Linux ext2 dosya sistemi oluştur:

`sudo mkfs {{/dev/sdXY}}`

- Belirtilen türde bir dosya sistemi oluştur:

`sudo mkfs {{[-t|--type]}} {{ext4}} {{/dev/sdXY}}`

- Belirtilen türde bir dosya sistemi oluştur ve bozuk blokları denetle:

`sudo mkfs -c {{[-t|--type]}} {{ntfs}} {{/dev/sdXY}}`
