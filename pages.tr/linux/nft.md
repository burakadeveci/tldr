# nft

> Linux çekirdeğinin güvenlik duvarının sağladığı tabloları, zincirleri ve kuralları yapılandır.
> Nftables, iptables'ın yerini alır.
> Daha fazla bilgi için: <https://wiki.nftables.org/wiki-nftables/index.php/Main_Page>.

- Geçerli yapılandırmayı görüntüle:

`sudo nft list ruleset`

- "inet" ailesiyle "filter" adlı yeni bir tablo ekle:

`sudo nft add table {{inet}} {{filter}}`

- Gelen tüm trafiği kabul eden yeni bir zincir ekle:

`sudo nft add chain {{inet}} {{filter}} {{input}} \{ type {{filter}} hook {{input}} priority {{0}} \; policy {{accept}} \; \}`

- Birkaç TCP portunu kabul eden yeni bir kural ekle:

`sudo nft add rule {{inet}} {{filter}} {{input}} {{tcp}} {{dport \{ telnet, ssh, http, https \} accept}}`

- `192.168.0.0/24` alt ağından gelen tüm trafiği ana bilgisayarın genel IP adresine çeviren bir NAT kuralı ekle:

`sudo nft add rule {{nat}} {{postrouting}} ip saddr {{192.168.0.0/24}} {{masquerade}}`

- Kural tanıtıcılarını (handle) göster:

`sudo nft --handle --numeric list chain {{aile}} {{tablo}} {{zincir}}`

- Bir kuralı sil:

`sudo nft delete rule {{inet}} {{filter}} {{input}} handle {{3}}`

- Geçerli yapılandırmayı kaydet:

`sudo nft list ruleset >{{/etc/nftables.conf}}`
