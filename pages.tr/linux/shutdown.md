# shutdown

> Sistemi kapat ve yeniden başlat.
> Ayrıca bakınız: `poweroff`.
> Daha fazla bilgi için: <https://manned.org/shutdown.8>.

- Sistemi hemen kapat ([h]alt):

`shutdown -h now`

- Hemen yeniden başlat:

`shutdown {{[-r|--reboot]}} now`

- 5 dakika sonra yeniden başlat:

`shutdown {{[-r|--reboot]}} +5 &`

- Saat 13:00'te kapat (24 saatlik biçimi kullanır):

`shutdown -h 13:00`

- Bekleyen bir kapatma/yeniden başlatma işlemini iptal et ([c]ancel):

`shutdown -c`
