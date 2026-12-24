# resolvectl

> Alan adlarını, IPv4 ve IPv6 adreslerini, DNS kaynak kayıtlarını ve servisleri çözümle.
> Not: `systemd-resolved.service` çalışıyor olmalıdır.
> Ayrıca bakınız: `dig`, `nslookup`, `host`.
> Daha fazla bilgi için: <https://www.freedesktop.org/software/systemd/man/latest/resolvectl.html>.

- DNS ayarlarını göster:

`resolvectl`

- Bir veya daha fazla alan adının IPv4 ve IPv6 adreslerini çözümle:

`resolvectl query {{alan_adı1 alan_adı2 ...}}`

- Belirtilen bir IP adresinin alan adını al:

`resolvectl query {{ip_adresi}}`

- Tüm yerel DNS önbelleklerini temizle:

`resolvectl flush-caches`

- DNS istatistiklerini görüntüle (işlemler, önbellek ve DNSSEC kararları):

`resolvectl statistics`

- Bir alan adının MX kaydını al:

`resolvectl --legend {{no}} {{[-t|--type]}} MX query {{alan_adı}}`

- Bir SRV kaydını çözümle, örneğin `_xmpp-server._tcp gmail.com`:

`resolvectl service _{{servis}}._{{protokol}} {{ad}}`

- Bir TLS anahtarı al:

`resolvectl tlsa tcp {{alan_adı}}:443`
