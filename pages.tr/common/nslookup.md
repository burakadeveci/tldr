# nslookup

> Çeşitli alan adı kayıtları için ad sunucularını sorgula.
> Ayrıca bakınız: `dig`, `resolvectl`, `host`.
> Daha fazla bilgi için: <https://manned.org/nslookup>.

- Alan adının IP adresi (A kaydı) için sisteminin varsayılan ad sunucusunu sorgula:

`nslookup {{example.com}}`

- Alan adının NS kaydı için belirtilen ad sunucusunu sorgula:

`nslookup -type=NS {{example.com}} {{8.8.8.8}}`

- Bir IP adresinin tersine sorgusunu (PTR kaydı) yap:

`nslookup -type=PTR {{54.240.162.118}}`

- TCP protokolünü kullanarak mevcut tüm (ANY) kayıtları sorgula:

`nslookup -vc -type=ANY {{example.com}}`

- TCP protokolünü kullanarak alan adının tüm bölge dosyası (bölge aktarımı) için belirtilen ad sunucusunu sorgula:

`nslookup -vc -type=AXFR {{example.com}} {{ad_sunucusu}}`

- Alan adının posta sunucusunu (MX kaydı), işlemin ayrıntılarını göstererek sorgula:

`nslookup -type=MX -debug {{example.com}}`

- Alan adının TXT kaydı için belirtilen ad sunucusunu belirli bir port numarası üzerinden sorgula:

`nslookup -port={{port_numarası}} -type=TXT {{example.com}} {{ad_sunucusu}}`
