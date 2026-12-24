# caffeinate

> macOS'un uyku moduna geçmesini engelle.
> Daha fazla bilgi için: <https://keith.github.io/xcode-man-pages/caffeinate.8.html>.

- Ekranın uyku moduna geçmesini engelle:

`caffeinate -d`

- 1 saat (3600 saniye) boyunca uyku moduna geçmeyi engelle:

`caffeinate -u -t 3600`

- Bir süreç çatalla (fork), içinde "make" çalıştır ve o süreç çalıştığı sürece uykuyu engelle:

`caffeinate -i make`

- Belirtilen PID'ye sahip süreç tamamlanana kadar uyku moduna geçmeyi engelle:

`caffeinate -w {{süreç_kimliği}}`

- Diskin uyku moduna geçmesini engelle (çıkmak için `<Ctrl c>` kullan):

`caffeinate -m`
