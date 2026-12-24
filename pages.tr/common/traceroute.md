# traceroute

> Paketlerin ağdaki bir ana bilgisayara giderken izlediği yolu yazdır.
> Ayrıca bakınız: `mtr`.
> Daha fazla bilgi için: <https://manned.org/traceroute>.

- Bir ana bilgisayara giden yolu izle:

`traceroute {{example.com}}`

- IP adresi ve ana bilgisayar adı eşlemesini devre dışı bırak:

`traceroute -n {{example.com}}`

- Yanıt için bekleme süresini saniye cinsinden belirt:

`traceroute {{[-w|--wait]}} {{0.5}} {{example.com}}`

- Atlama (hop) başına sorgu sayısını belirt:

`traceroute {{[-q|--queries]}} {{5}} {{example.com}}`

- Yoklama paketinin boyutunu bayt cinsinden belirt:

`traceroute {{example.com}} {{42}}`

- Hedefe kadar olan MTU değerini belirle:

`traceroute --mtu {{example.com}}`

- Yol izleme için UDP yerine ICMP kullan:

`traceroute {{[-I|--icmp]}} {{example.com}}`
