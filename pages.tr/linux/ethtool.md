# ethtool

> Ağ arayüz denetleyicisi (NIC, Network Interface Controller) parametrelerini görüntüle ve değiştir.
> Daha fazla bilgi için: <https://manned.org/ethtool>.

- Bir arayüzün geçerli ayarlarını görüntüle:

`ethtool {{eth0}}`

- Bir arayüzün sürücü bilgilerini görüntüle:

`ethtool {{[-i|--driver]}} {{eth0}}`

- Bir arayüzün desteklediği tüm özellikleri görüntüle:

`ethtool {{[-k|--show-features]}} {{eth0}}`

- Bir arayüzün ağ kullanım istatistiklerini görüntüle:

`ethtool {{[-S|--statistics]}} {{eth0}}`

- Bir arayüzdeki bir veya daha fazla LED'i 10 saniye boyunca yakıp söndür:

`ethtool {{[-p|--identify]}} {{eth0}} 10`

- Verilen bir arayüz için bağlantı hızını, çift yönlülük (duplex) kipini ve parametrelerin otomatik anlaşmasını (auto-negotiation) ayarla:

`ethtool {{[-s|--change]}} {{eth0}} speed {{10|100|1000}} duplex {{half|full}} autoneg {{on|off}}`
