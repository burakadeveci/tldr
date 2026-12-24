# hostnamectl

> Bilgisayarın ana bilgisayar adını al veya ayarla.
> Daha fazla bilgi için: <https://www.freedesktop.org/software/systemd/man/latest/hostnamectl.html>.

- Bilgisayarın ana bilgisayar adını al:

`hostnamectl`

- Bilgisayarın ana bilgisayar adını ayarla:

`sudo hostnamectl set-hostname "{{ana_bilgisayar_adı}}"`

- Bilgisayar için okunaklı (pretty) bir ana bilgisayar adı ayarla:

`sudo hostnamectl set-hostname --static "{{hostname.example.com}}" && sudo hostnamectl set-hostname --pretty "{{ana_bilgisayar_adı}}"`

- Ana bilgisayar adını varsayılan değerine sıfırla:

`sudo hostnamectl set-hostname --pretty ""`
