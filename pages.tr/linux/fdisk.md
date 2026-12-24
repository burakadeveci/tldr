# fdisk

> Bir depolama sürücüsündeki bölüm tablolarını ve bölümleri yönet.
> Ayrıca bakınız: `partprobe`, `parted`, `cfdisk`.
> Daha fazla bilgi için: <https://manned.org/fdisk>.

- Bölümleri listele:

`sudo fdisk {{[-l|--list]}}`

- Etkileşimli bölüm düzenleyicisini başlat:

`sudo fdisk {{/dev/sdX}}`

- Bir yardım menüsü ([m]enu) aç:

`<m>`

- Bölüm ([p]artition) tablosunu görüntüle:

`<p>`

- Yeni ([n]ew) bir bölüm oluştur:

`<n>`

- Silinecek ([d]elete) bir bölüm seç:

`<d>`

- Yapılan değişiklikleri yaz ([w]rite):

`<w>`

- Yapılan değişikliklerden vazgeç ve çık ([q]uit):

`<q>`
