# dumpe2fs

> ext2/ext3/ext4 dosya sistemlerinin süper blok ve blok grubu bilgilerini yazdır.
> Bu komutu çalıştırmadan önce `umount aygıt` ile bölümün bağlantısını kes.
> Daha fazla bilgi için: <https://manned.org/dumpe2fs>.

- ext2, ext3 ve ext4 dosya sistemi bilgilerini görüntüle:

`dumpe2fs {{/dev/sdXN}}`

- Dosya sisteminde bozuk olarak ayrılmış blokları görüntüle:

`dumpe2fs -b {{/dev/sdXN}}`

- Tanınmayan özellik bayrakları olsa bile dosya sistemi bilgilerini görüntülemeye zorla:

`dumpe2fs -f {{/dev/sdXN}}`

- Yalnızca süper blok bilgilerini görüntüle, blok grubu tanımlayıcısı ayrıntılarını gösterme:

`dumpe2fs -h {{/dev/sdXN}}`

- Ayrıntılı grup bilgilerindeki blok numaralarını onaltılık biçimde yazdır:

`dumpe2fs -x {{/dev/sdXN}}`
