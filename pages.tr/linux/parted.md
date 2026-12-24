# parted

> Bir bölüm düzenleme programı.
> Ayrıca bakınız: `parted.interactive`, `cfdisk`, `partprobe`.
> Daha fazla bilgi için: <https://www.gnu.org/software/parted/manual/parted.html#Invoking-Parted>.

- Tüm blok aygıtlarındaki bölümleri listele:

`sudo parted {{[-l|--list]}}`

- Belirtilen etiket türünde yeni bir bölüm tablosu oluştur:

`sudo parted {{/dev/sdX}} mklabel {{aix|amiga|bsd|dvh|gpt|loop|mac|msdos|pc98|sun}}`

- 500MiB'lık bir önyükleme bölümü içeren yeni bir `gpt` bölüm tablosu oluştur ve kalan alanı sistem bölümüne ver (`--script` kullanıcıdan onay isteyen istemleri atlar):

`sudo parted {{/dev/sdX}} {{[-s|--script]}} mklabel gpt mkpart "{{önyükleme_bölümü_adı}}" 0% 500MiB mkpart "{{sistem_bölümü_adı}}" 500MiB 100%`

- Bir bölümün önyükleme (boot) bayrağını aç:

`sudo parted {{/dev/sdX}} set {{1}} boot on`

- Belirtilen disk seçili olarak etkileşimli modu başlat:

`sudo parted {{/dev/sdX}}`

- Yardımı görüntüle:

`parted {{[-h|--help]}}`
