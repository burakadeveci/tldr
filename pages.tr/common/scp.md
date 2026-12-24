# scp

> Güvenli kopyalama.
> SSH üzerinden Secure Copy Protocol kullanarak ana bilgisayarlar arasında dosya kopyala.
> Daha fazla bilgi için: <https://man.openbsd.org/scp>.

- Yerel bir dosyayı uzak bir ana bilgisayara kopyala:

`scp {{yol/yerel_dosya}} {{uzak_ana_bilgisayar}}:{{yol/uzak_dosya}}`

- Uzak ana bilgisayara bağlanırken belirtilen portu kullan:

`scp -P {{port}} {{yol/yerel_dosya}} {{uzak_ana_bilgisayar}}:{{yol/uzak_dosya}}`

- Uzak bir ana bilgisayardaki dosyayı yerel bir dizine kopyala:

`scp {{uzak_ana_bilgisayar}}:{{yol/uzak_dosya}} {{yol/yerel_dizin}}`

- Uzak bir ana bilgisayardaki dizinin içeriğini yerel bir dizine özyinelemeli olarak kopyala:

`scp -r {{uzak_ana_bilgisayar}}:{{yol/uzak_dizin}} {{yol/yerel_dizin}}`

- Bir dosyayı iki uzak ana bilgisayar arasında, yerel ana bilgisayar üzerinden aktararak kopyala:

`scp -3 {{ana_bilgisayar1}}:{{yol/uzak_dosya}} {{ana_bilgisayar2}}:{{yol/uzak_dizin}}`

- Uzak ana bilgisayara bağlanırken belirtilen kullanıcı adını kullan:

`scp {{yol/yerel_dosya}} {{uzak_kullanıcı_adı}}@{{uzak_ana_bilgisayar}}:{{yol/uzak_dizin}}`

- Uzak ana bilgisayarda kimlik doğrulaması için belirtilen SSH özel anahtarını kullan:

`scp -i {{~/.ssh/özel_anahtar}} {{yol/yerel_dosya}} {{uzak_ana_bilgisayar}}:{{yol/uzak_dosya}}`

- Uzak ana bilgisayara bağlanırken belirtilen proxy'yi kullan:

`scp -J {{proxy_kullanıcı_adı}}@{{proxy_ana_bilgisayarı}} {{yol/yerel_dosya}} {{uzak_ana_bilgisayar}}:{{yol/uzak_dosya}}`
