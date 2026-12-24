# reboot

> Sistemi yeniden başlat.
> Daha fazla bilgi için: <https://manned.org/reboot.8>.

- Sistemi yeniden başlat:

`reboot`

- Sistemi kapat (`poweroff` ile aynıdır):

`reboot {{[-p|--poweroff]}}`

- Tüm süreçleri sonlandırıp işlemciyi kapatarak sistemi durdur (`halt` ile aynıdır):

`reboot --halt`

- Sistem yöneticisiyle (system manager) iletişim kurmadan hemen yeniden başlat:

`reboot {{[-f|--force]}}`

- Sistemi yeniden başlatmadan wtmp kapanış kaydını yaz:

`reboot {{[-w|--wtmp-only]}}`
