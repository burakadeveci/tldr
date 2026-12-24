# swapoff

> Aygıtların ve dosyaların takas (swap) için kullanımını devre dışı bırak.
> Not: `yol/dosya` normal bir dosyayı ya da bir takas bölümünü gösterebilir.
> Daha fazla bilgi için: <https://manned.org/swapoff.8>.

- Belirtilen takas alanını devre dışı bırak:

`sudo swapoff {{yol/dosya}}`

- `/proc/swaps` içindeki tüm takas alanlarını devre dışı bırak:

`sudo swapoff {{[-a|--all]}}`

- Bir takas bölümünü etiketiyle devre dışı bırak:

`sudo swapoff -L {{etiket}}`
