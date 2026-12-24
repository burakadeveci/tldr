# netstat

> Açık bağlantılar, açık soket portları vb. ağla ilgili bilgileri görüntüle.
> Ayrıca bakınız: `ss`.
> Daha fazla bilgi için: <https://manned.org/netstat>.

- Tüm portları listele:

`netstat {{[-a|--all]}}`

- Dinlemedeki tüm portları listele:

`netstat {{[-l|--listening]}}`

- Dinlemedeki TCP portlarını listele:

`netstat {{[-t|--tcp]}}`

- PID'leri ve program adlarını görüntüle:

`netstat {{[-p|--program]}}`

- Bilgileri sürekli olarak listele:

`netstat {{[-c|--continuous]}}`

- Yönlendirmeleri listele ve IP adreslerini ana bilgisayar adlarına çözümleme:

`netstat {{[-rn|--route --numeric]}}`

- Dinlemedeki TCP ve UDP portlarını listele (root isen kullanıcı ve süreç bilgisiyle birlikte):

`netstat {{[-tulpne|--tcp --udp --listening --program --numeric --extend]}}`
