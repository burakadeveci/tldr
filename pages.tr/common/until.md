# until

> Dönüş değeri olarak sıfır alana kadar yinelenen basit kabuk döngüsü.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-until>.

- Bir komutu başarılı olana kadar çalıştır:

`until {{komut}}; do :; done`

- Bağlantı düzgün biçimde kesilene kadar bir SSH ana bilgisayarına bağlanmayı dene:

`until ssh {{kullanıcı_adı}}@{{ana_bilgisayar}}; do sleep {{2}}; done`

- Bir systemd servisinin etkin olmasını bekle:

`until systemctl is-active {{[-q|--quiet]}} {{nginx}}; do {{echo "Bekleniyor..."}}; sleep 1; done; {{echo "Başlatıldı!"}}`
