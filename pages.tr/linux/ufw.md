# ufw

> Karmaşık Olmayan Güvenlik Duvarı (Uncomplicated Firewall).
> Güvenlik duvarı yapılandırmasını kolaylaştırmayı amaçlayan bir `iptables` ön yüzü.
> `allow`, `enable`, `delete` gibi bazı alt komutların kendi kullanım dokümantasyonu vardır.
> Daha fazla bilgi için: <https://manned.org/ufw>.

- `ufw`'yi etkinleştir/devre dışı bırak:

`sudo ufw {{enable|disable}}`

- `ufw` kurallarını numaralarıyla birlikte göster:

`sudo ufw status numbered`

- Bu ana bilgisayarda 5432 portuna gelen trafiğe, servisi tanımlayan bir yorumla izin ver:

`sudo ufw allow 5432 comment "{{Servis}}"`

- Yalnızca 192.168.0.4 adresinden bu ana bilgisayardaki herhangi bir adrese, 22 portunda TCP trafiğine izin ver:

`sudo ufw allow proto tcp from 192.168.0.4 to any port 22`

- Bu ana bilgisayarda, 192.168.0/24 alt ağındaki herhangi bir IP'den gelen trafiğe 53 portu üzerinden, yalnızca eth0 arayüzünde izin ver:

`sudo ufw allow in on eth0 from 192.168.0.0/24 to any port 53`

- Bu ana bilgisayarda 80 portundaki trafiği reddet:

`sudo ufw deny 80`

- 8412:8500 aralığındaki portlara giden tüm UDP trafiğini reddet:

`sudo ufw deny proto udp from any to any port 8412:8500`

- Belirli bir kuralı sil. Kural numarası `ufw status numbered` komutuyla öğrenilebilir:

`sudo ufw delete {{kural_numarası}}`
