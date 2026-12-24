# socat

> Çok amaçlı aktarıcı (SOcket CAT).
> Daha fazla bilgi için: <http://www.dest-unreach.org/socat/>.

- Bir portu dinle, gelen bir bağlantıyı bekle ve veriyi STDIO'ya aktar:

`sudo socat - TCP-LISTEN:8080,fork`

- SSL kullanarak bir portu dinle ve `stdout`'a yazdır:

`sudo socat OPENSSL-LISTEN:4433,reuseaddr,cert=./cert.pem,cafile=./ca.cert.pem,key=./key.pem,verify=0 STDOUT`

- Bir ana bilgisayara ve porta bağlantı oluştur, STDIO'daki veriyi bağlanılan ana bilgisayara aktar:

`sudo socat - TCP4:www.example.com:80`

- Yerel bir porta gelen veriyi başka bir ana bilgisayara ve porta yönlendir:

`sudo socat TCP-LISTEN:80,fork TCP4:www.example.com:80`

- Çoklu yayın (multicast) yönlendirme şemasıyla veri gönder:

`{{echo "Merhaba Multicast"}} | socat - UDP4-DATAGRAM:{{224.0.0.1}}:{{5000}}`

- Bir çoklu yayından (multicast) veri al:

`socat - UDP4-RECVFROM:{{5000}}`
