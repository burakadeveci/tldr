# lshw

> Donanım yapılandırmaları hakkındaki ayrıntılı bilgileri root kullanıcısı olarak listele.
> Ayrıca bakınız: `inxi`, `hwinfo`, `dmidecode`.
> Daha fazla bilgi için: <https://ezix.org/project/wiki/HardwareLiSter>.

- X11 grafik arayüzünü başlat (varsa):

`sudo lshw -X`

- Tüm donanımı tablo biçiminde listele:

`sudo lshw -short`

- Birden fazla donanım sınıfını (tüm diskler ve depolama denetleyicileri) tablo biçiminde listele:

`sudo lshw {{[-c|-class]}} disk {{[-c|-class]}} storage -short`

- Tüm ağ arayüzlerini bir HTML/XML/JSON dosyasına kaydet:

`sudo lshw {{[-c|-class]}} network -{{html|xml|json}} >interfaces{{.html|.xml|.json}}`

- Ağ arayüzlerini hassas bilgileri (IP adresleri, seri numaraları vb.) göstermeden listele:

`sudo lshw {{[-c|-class]}} network -sanitize`

- Belirli bir donanım sınıfını listele:

`sudo lshw {{[-c|-class]}} {{system|bridge|memory|processor|address|storage|disk|tape|bus|network|display|input|printer|multimedia|communication|power|volume|generic}}`
