# trap

> Bir olay gerçekleştiğinde bir komut çalıştır.
> Daha fazla bilgi için: <https://manned.org/trap.1posix>.

- Komutları ve beklenen olayların adlarını listele:

`trap`

- Bir sinyal alındığında bir komut çalıştır:

`trap 'echo "Caught signal {{SIGHUP}}"' {{[HUP|SIGHUP]}}`

- Komutları kaldır:

`trap - {{[HUP|SIGHUP]}} {{[INT|SIGINT]}}`
