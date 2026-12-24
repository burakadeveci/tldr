# nmap

> Ağ keşif aracı ve güvenlik/port tarayıcısı.
> Bazı özellikler (örn. SYN taraması) yalnızca `nmap` root yetkileriyle çalıştırıldığında etkinleşir.
> Ayrıca bakınız: `hping3`, `masscan`, `naabu`, `rustscan`, `zmap`.
> Daha fazla bilgi için: <https://nmap.org/book/man.html>.

- Uzak bir ana bilgisayarın en yaygın 1000 portunu çeşitli ayrıntı ([v]erbosity) düzeyleriyle tara:

`nmap -v{{1|2|3}} {{ip_veya_ana_bilgisayar_adı}}`

- Tüm bir alt ağ ([s]ub[n]et) veya tek tek ana bilgisayarlar üzerinde çok agresif bir ping taraması çalıştır:

`nmap -T5 -sn {{192.168.0.0/24|ip_veya_ana_bilgisayar_adı1,ip_veya_ana_bilgisayar_adı2,...}}`

- Bir dosyadaki ana bilgisayarlar için işletim sistemi algılamayı, sürüm algılamayı, betik taramasını ve traceroute'u etkinleştir:

`sudo nmap -A -iL {{yol/dosya.txt}}`

- Belirli bir port ([p]ort) listesini tara (1'den 65535'e kadar tüm portlar için `-p-` kullan):

`nmap -p {{port1,port2,...}} {{ip_veya_ana_bilgisayar1,ip_veya_ana_bilgisayar2,...}}`

- Varsayılan NSE betiklerini kullanarak en yaygın 1000 portta servis ve sürüm algılaması yap ve sonuçları çıktı dosyalarına yaz (`-oA`):

`nmap -sC -sV -oA {{top-1000-ports}} {{ip_veya_ana_bilgisayar1,ip_veya_ana_bilgisayar2,...}}`

- Hedefleri `default and safe` NSE betiklerini kullanarak dikkatlice tara:

`nmap --script "default and safe" {{ip_veya_ana_bilgisayar1,ip_veya_ana_bilgisayar2,...}}`

- Standart 80 ve 443 portlarında ([p]ort) çalışan web sunucularını mevcut tüm `http-*` NSE betiklerini kullanarak tara:

`nmap --script "http-*" {{ip_veya_ana_bilgisayar1,ip_veya_ana_bilgisayar2,...}} -p 80,443`

- Yavaş bir SYN taraması, 10 rastgele yem ([D]ecoy), 53 numaralı kaynak portu, parçalama ([f]ragmentation) ve rastgele veri kullanarak, DNS çözümlemesi ve ana bilgisayar keşfi yapmadan IDS/IPS'ten kaçın:

`sudo nmap -sS -T1 -D RND:10 --source-port 53 -f --data-length {{16}} -Pn -n {{ip_veya_ana_bilgisayar}}`
