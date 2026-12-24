# ifconfig

> Ağ arayüzü yapılandırıcısı.
> Daha fazla bilgi için: <https://net-tools.sourceforge.io/man/ifconfig.8.html>.

- Bir arayüzün ağ ayarlarını görüntüle:

`ifconfig {{arayüz_adı}}`

- Devre dışı olanlar dahil tüm arayüzlerin ayrıntılarını görüntüle:

`ifconfig -a`

- Bir arayüzü devre dışı bırak:

`ifconfig {{arayüz_adı}} down`

- Bir arayüzü etkinleştir:

`ifconfig {{arayüz_adı}} up`

- Bir arayüze IP adresi ata:

`ifconfig {{arayüz_adı}} {{ip_adresi}}`
