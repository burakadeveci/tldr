# ipconfig

> Windows'un ağ yapılandırmasını görüntüle ve yönet.
> Daha fazla bilgi için: <https://learn.microsoft.com/windows-server/administration/windows-commands/ipconfig>.

- Tüm ağ bağdaştırıcılarını listele:

`ipconfig`

- Ağ bağdaştırıcılarının ayrıntılı bir listesini göster:

`ipconfig /all`

- Bir ağ bağdaştırıcısının IP adreslerini yenile:

`ipconfig /renew {{bağdaştırıcı}}`

- Bir ağ bağdaştırıcısının IP adreslerini serbest bırak:

`ipconfig /release {{bağdaştırıcı}}`

- Yerel DNS önbelleğini göster:

`ipconfig /displaydns`

- Yerel DNS önbelleğindeki tüm verileri sil:

`ipconfig /flushdns`
