# apk

> Alpine Linux paket yönetim aracı.
> Daha fazla bilgi için: <https://wiki.alpinelinux.org/wiki/Alpine_Package_Keeper>.

- Depo indekslerini güncelle ve tüm paketleri yükselt:

`apk upgrade {{[-U|--update-cache]}}`

- Yalnızca depo indekslerini güncelle:

`apk update`

- Yeni bir paket kur:

`apk add {{paket}}`

- Bir paketi kaldır:

`apk del {{paket}}`

- Ana bağımlılıkları değiştirmeden bir paketi onar/yeniden kur:

`apk fix {{paket}}`

- Adında bir anahtar kelime geçen paketleri ara ve sonuçları açıklamalarıyla listele:

`apk search {{[-v|--verbose]}} {{anahtar_kelime}}`

- Açıklamasında bir anahtar kelime geçen paketleri ara:

`apk search {{[-d|--description]}} {{anahtar_kelime}}`

- Belirli bir paket hakkında bilgi görüntüle:

`apk info {{paket}}`
