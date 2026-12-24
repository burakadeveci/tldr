# telnet

> telnet protokolünü kullanarak bir ana bilgisayarın belirtilen portuna bağlan.
> Daha fazla bilgi için: <https://manned.org/telnet>.

- Bir ana bilgisayarın varsayılan portuna telnet ile bağlan:

`telnet {{ana_bilgisayar}}`

- Bir ana bilgisayarın belirtilen portuna telnet ile bağlan:

`telnet {{ip_adresi}} {{port}}`

- [Etkileşimli] Bir telnet oturumundan çık:

`quit`

- Oturumu sonlandırmak için varsayılan kaçış karakteri birleşimini gönder:

`<Ctrl ]>`

- `telnet` komutunu, oturum sonlandırma karakteri "x" olacak şekilde başlat:

`telnet {{[-e|--escape]}} {{x}} {{ip_adresi}} {{port}}`

- Star Wars animasyonuna telnet ile bağlan:

`telnet {{towel.blinkenlights.nl}}`
