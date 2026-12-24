# swapon

> Aygıtları ve dosyaları takas (swap) için etkinleştir.
> Not: `yol/dosya` normal bir dosyayı ya da bir takas bölümünü gösterebilir.
> Daha fazla bilgi için: <https://manned.org/swapon.8>.

- Takas bilgilerini göster:

`swapon`

- Belirtilen takas alanını etkinleştir:

`sudo swapon {{yol/dosya}}`

- `noauto` seçeneğine sahip olanlar dışında `/etc/fstab` dosyasında belirtilen tüm takas alanlarını etkinleştir:

`sudo swapon {{[-a|--all]}}`

- Bir takas bölümünü etiketiyle etkinleştir:

`sudo swapon -L {{etiket}}`
