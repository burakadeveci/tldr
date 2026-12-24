# diskutil

> Yerel diskleri ve birimleri (volume) yönetmek için yardımcı program.
> `partitiondisk` gibi bazı alt komutların kendi kullanım dokümantasyonu vardır.
> Daha fazla bilgi için: <https://keith.github.io/xcode-man-pages/diskutil.8.html>.

- Şu anda kullanılabilir tüm diskleri, bölümleri ve bağlanmış birimleri listele:

`diskutil list`

- Bir birimin dosya sistemi veri yapılarını onar:

`diskutil repairVolume {{/dev/disk}}`

- Bir birimin bağlantısını kaldır:

`diskutil unmountDisk {{/dev/disk}}`

- Bir CD/DVD'yi çıkar (önce bağlantısını kaldır):

`diskutil eject {{/dev/diskX}}`
