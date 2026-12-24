# htop

> Çalışan süreçler hakkında dinamik, gerçek zamanlı bilgi görüntüle.
> `top` komutunun geliştirilmiş bir sürümüdür.
> Ayrıca bakınız: `top`, `atop`, `glances`, `btop`, `btm`.
> Daha fazla bilgi için: <https://manned.org/htop>.

- `htop` komutunu başlat:

`htop`

- `htop` komutunu belirtilen kullanıcıya ait süreçleri görüntüleyerek başlat:

`htop {{[-u|--user]}} {{kullanıcı_adı}}`

- Üst-alt süreç ilişkilerini göstermek için süreçleri ağaç görünümünde hiyerarşik olarak görüntüle:

`htop {{[-t|--tree]}}`

- Süreçleri belirtilen `sıralama_ölçütü` değerine göre sırala (kullanılabilir seçenekler için `htop --sort help` kullan):

`htop {{[-s|--sort]}} {{sıralama_ölçütü}}`

- `htop` komutunu, güncellemeler arasında saniyenin onda biri cinsinden belirtilen gecikmeyle başlat (yani 50 = 5 saniye):

`htop {{[-d|--delay]}} {{50}}`

- Sistemi ve süreçleri değiştiren tüm özellikleri devre dışı bırak:

`htop --readonly`

- `htop` çalışırken etkileşimli komutları gör:

`{{<F1>|<?>}}`

- Farklı bir sekmeye geç:

`<Tab>`
