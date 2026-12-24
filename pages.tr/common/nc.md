# nc

> Bu çok yönlü araçla girdi/çıktıyı (I/O) bir ağ akışına yönlendir.
> Daha fazla bilgi için: <https://manned.org/nc>.

- Belirtilen TCP portunda ([p]ort) bir dinleyici ([l]istener) başlat ve içine bir dosya gönder:

`nc <{{dosya_adı}} -l -p {{port}}`

- Belirtilen porttaki hedef dinleyiciye bağlan ve ondan bir dosya al:

`nc {{ana_bilgisayar}} {{port}} >{{alınan_dosya_adı}}`

- Belirtilen ana bilgisayarın açık TCP portlarını tara:

`nc -v -z -w {{saniye_cinsinden_zaman_aşımı}} {{ana_bilgisayar}} {{başlangıç_portu}}-{{bitiş_portu}}`

- Belirtilen TCP portunda ([p]ort) bir dinleyici ([l]istener) başlat ve bağlanan tarafa yerel kabuğuna erişim ver (bu tehlikelidir ve kötüye kullanılabilir):

`nc -l -p {{port}} -e {{kabuk_çalıştırılabilir_dosyası}}`

- Hedef dinleyiciye bağlan ve uzak tarafa yerel kabuğuna erişim ver (bu tehlikelidir ve kötüye kullanılabilir):

`nc {{ana_bilgisayar}} {{port}} -e {{kabuk_çalıştırılabilir_dosyası}}`

- Proxy gibi davran ve yerel bir TCP portundaki veriyi belirtilen uzak ana bilgisayara ilet:

`nc -l -p {{yerel_port}} | nc {{ana_bilgisayar}} {{uzak_port}}`

- Bir HTTP GET isteği gönder:

`echo -e "GET / HTTP/1.1\nHost: {{ana_bilgisayar}}\n\n" | nc {{ana_bilgisayar}} 80`
