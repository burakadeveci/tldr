# iw

> Kablosuz aygıtları göster ve yönet.
> Ayrıca bakınız: `nmcli`, `iwctl`.
> Daha fazla bilgi için: <https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html>.

- Kullanılabilir kablosuz ağları tara:

`iw dev {{wlanX}} scan`

- Açık bir kablosuz ağa katıl:

`iw dev {{wlanX}} connect {{ssid}}`

- Geçerli bağlantıyı kapat:

`iw dev {{wlanX}} disconnect`

- Geçerli bağlantı hakkında bilgi göster:

`iw dev {{wlanX}} link`

- Tüm fiziksel ve mantıksal kablosuz ağ arayüzlerini listele:

`iw dev`

- Tüm fiziksel donanım arayüzlerinin bütün kablosuz yeteneklerini listele:

`iw phy`

- Çekirdeğin geçerli kablosuz düzenleme alanı (regulatory domain) bilgilerini listele:

`iw reg get`

- Yardımı görüntüle:

`iw help`
