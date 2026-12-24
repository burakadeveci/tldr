# tcpdump

> Bir ağdaki trafiğin dökümünü al.
> Daha fazla bilgi için: <https://www.tcpdump.org/manpages/tcpdump.1.html>.

- Kullanılabilir ağ arayüzlerini listele:

`tcpdump {{[-D|--list-interfaces]}}`

- Belirli bir arayüzün trafiğini yakala:

`sudo tcpdump {{[-i|--interface]}} {{eth0}}`

- Tüm TCP trafiğini yakala ve içeriğini ([A]SCII) konsolda göster:

`sudo tcpdump -A tcp`

- Bir ana bilgisayardan gelen veya ona giden trafiği yakala:

`sudo tcpdump host {{www.example.com}}`

- Belirli bir arayüz, kaynak, hedef ve hedef portuna ait trafiği yakala:

`sudo tcpdump {{[-i|--interface]}} {{eth0}} src {{192.168.1.1}} and dst {{192.168.1.2}} and dst port {{80}}`

- Bir ağın trafiğini yakala:

`sudo tcpdump net {{192.168.1.0/24}}`

- 22 numaralı port üzerindeki trafik dışında tüm trafiği yakala ve bir döküm dosyasına yaz ([w]rite):

`sudo tcpdump -w {{yol/döküm_dosyası.pcap}} port not 22`

- Belirtilen bir döküm dosyasından oku ([r]ead):

`tcpdump -r {{yol/döküm_dosyası.pcap}}`
