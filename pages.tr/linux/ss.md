# ss

> Soketleri incelemek için bir araç.
> Daha fazla bilgi için: <https://manned.org/ss>.

- Tüm TCP/UDP/RAW/UNIX soketlerini göster:

`ss {{[-a|--all]}} {{--tcp|--udp|--raw|--unix}}`

- TCP soketlerini durumlarına göre filtrele (yalnızca belirtilen ya da belirtilen dışındakiler):

`ss {{state|exclude}} {{bucket|big|connected|synchronized|...}}`

- Yerel HTTPS portuna (443) bağlı tüm TCP soketlerini göster:

`ss {{[-t|--tcp]}} src :443`

- Yerel 8080 portunu dinleyen tüm TCP soketlerini göster:

`ss {{[-lt|--listening --tcp]}} src :8080`

- Uzak bir SSH portuna bağlı tüm TCP soketlerini süreçleriyle birlikte göster:

`ss {{[-pt|--processes --tcp]}} dst :ssh`

- Belirli kaynak ve hedef portlarında bağlı tüm UDP soketlerini göster:

`ss {{[-u|--udp]}} 'sport == :{{kaynak_portu}} and dport == :{{hedef_portu}}'`

- 192.168.0.0/16 alt ağında yerel olarak bağlı tüm TCP IPv4 soketlerini göster:

`ss {{[-4t|--ipv4 --tcp]}} src 192.168/16`

- Belirli bir hedef IP adresine ve porta sahip IPv4 veya IPv6 soket bağlantısını sonlandır:

`ss {{[-K|--kill]}} dst {{ip_adresi}} dport = {{port}}`
