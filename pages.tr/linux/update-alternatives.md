# update-alternatives

> Varsayılan komutları belirlemek için sembolik bağlantıları kolayca yönet.
> Daha fazla bilgi için: <https://manned.org/update-alternatives>.

- Bir sembolik bağlantı ekle:

`sudo update-alternatives --install {{yol/sembolik_bağlantı}} {{komut_adı}} {{yol/komut_ikili_dosyası}} {{öncelik}}`

- `java` için bir sembolik bağlantı yapılandır:

`sudo update-alternatives --config java`

- Bir sembolik bağlantıyı kaldır:

`sudo update-alternatives --remove {{java}} {{/opt/java/jdk1.8.0_102/bin/java}}`

- Belirtilen bir komut hakkında bilgi görüntüle:

`update-alternatives --display {{java}}`

- Tüm komutları ve geçerli seçimlerini görüntüle:

`update-alternatives --get-selections`
