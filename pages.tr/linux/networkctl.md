# networkctl

> Ağ bağlantılarının durumunu sorgula.
> Ağ yapılandırmasını `systemd-networkd` kullanarak yönet.
> Daha fazla bilgi için: <https://www.freedesktop.org/software/systemd/man/latest/networkctl.html>.

- Mevcut bağlantıları durumlarıyla birlikte listele:

`networkctl`

- Genel bir ağ durumu göster:

`networkctl status`

- Ağ aygıtlarını etkinleştir:

`sudo networkctl up {{arayüz1 arayüz2 ...}}`

- Ağ aygıtlarını devre dışı bırak:

`sudo networkctl down {{arayüz1 arayüz2 ...}}`

- Dinamik yapılandırmaları yenile (örn. bir DHCP sunucusundan alınan IP adresleri):

`sudo networkctl renew {{arayüz1 arayüz2 ...}}`

- Yapılandırma dosyalarını (`.netdev` ve `.network`) yeniden yükle:

`sudo networkctl reload`

- Ağ arayüzlerini yeniden yapılandır (yapılandırmayı düzenlediysen önce `networkctl reload` çağırman gerekir):

`sudo networkctl reconfigure {{arayüz1 arayüz2 ...}}`
