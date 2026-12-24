# mtr

> Matt's Traceroute: traceroute ve ping'i birleştiren araç.
> Ayrıca bakınız: `traceroute`, `ping`.
> Daha fazla bilgi için: <https://manned.org/mtr>.

- Bir ana bilgisayara traceroute yap ve aradaki tüm atlamalara (hop) sürekli ping at:

`mtr {{example.com}}`

- IP adresi ve ana bilgisayar adı eşlemesini devre dışı bırak:

`mtr {{[-n|--no-dns]}} {{example.com}}`

- Her atlamaya 10 kez ping attıktan sonra çıktı üret:

`mtr {{[-w|--report-wide]}} {{example.com}}`

- IPv4 veya IPv6 kullanımını zorla:

`mtr -4 {{example.com}}`

- Aynı atlamaya başka bir paket göndermeden önce belirli bir süre (saniye cinsinden) bekle:

`mtr {{[-i|--interval]}} {{10}} {{example.com}}`

- Her atlama için Autonomous System Number (ASN) değerini görüntüle:

`mtr {{[-z|--aslookup]}} {{example.com}}`

- Hem IP adresini hem de ters DNS adını görüntüle:

`mtr {{[-b|--show-ips]}} {{example.com}}`
