# systemd-analyze

> Sistem yöneticisini çözümle ve hatalarını ayıkla.
> Birimlerin (servisler, bağlama noktaları, aygıtlar, soketler) önyükleme sürecine ilişkin zamanlama ayrıntılarını göster.
> Daha fazla bilgi için: <https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html>.

- Son sistem başlangıç süresini yazdır:

`systemd-analyze`

- Çalışan tüm birimleri, başlatılmaları için geçen süreye göre sıralayarak listele:

`systemd-analyze blame`

- Önyükleme birimlerinin zaman açısından kritik zincirinin bir ağacını yazdır:

`systemd-analyze critical-chain`

- Her sistem servisinin ne zaman başladığını gösteren ve başlatılmaya harcadıkları süreyi vurgulayan bir SVG dosyası oluştur:

`systemd-analyze plot >{{yol/dosya.svg}}`

- Bir bağımlılık grafiği çiz ve onu bir SVG dosyasına dönüştür:

`systemd-analyze dot | dot -T {{svg}} >{{yol/dosya.svg}}`

- Çalışan birimlerin güvenlik puanlarını göster:

`systemd-analyze security`

- Tüm udev kurallarını yorumları göstermeden bir arada görüntüle:

`systemd-analyze cat-config udev/rules.d --tldr`
