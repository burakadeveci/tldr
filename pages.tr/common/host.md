# host

> Alan adı sunucusunu sorgula.
> Ayrıca bakınız: `dig`, `resolvectl`, `nslookup`.
> Daha fazla bilgi için: <https://manned.org/host>.

- Bir alan adının A, AAAA ve MX kayıtlarını sorgula:

`host {{alan_adı}}`

- Bir alan adının belirli bir kaydını (CNAME, TXT, ...) sorgula:

`host -t {{kayıt_türü}} {{alan_adı}}`

- Bir IP adresinin tersine sorgusunu yap:

`host {{ip_adresi}}`

- Sorgulanacak alternatif bir DNS sunucusu belirt:

`host {{alan_adı}} {{8.8.8.8}}`
