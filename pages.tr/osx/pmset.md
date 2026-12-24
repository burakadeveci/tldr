# pmset

> Sistem Tercihleri > Enerji Tasarrufu bölümünde yapılabildiği gibi macOS güç yönetimi ayarlarını yapılandır.
> Ayarları değiştiren komutlar `sudo` ile başlamalıdır.
> Daha fazla bilgi için: <https://keith.github.io/xcode-man-pages/pmset.1.html>.

- Geçerli güç yönetimi ayarlarını görüntüle:

`pmset -g`

- Geçerli güç kaynağını ve pil düzeylerini görüntüle:

`pmset -g batt`

- Ekranı hemen uyku moduna al:

`pmset displaysleepnow`

- Şarj aletine bağlıyken ekranın hiç uyku moduna geçmemesini ayarla:

`sudo pmset -c displaysleep 0`

- Pil gücündeyken ekranın 15 dakika sonra uyku moduna geçmesini ayarla:

`sudo pmset -b displaysleep 15`

- Bilgisayarı hafta içi her gün saat 09:00'da otomatik olarak uyanacak şekilde zamanla:

`sudo pmset repeat wake MTWRF 09:00:00`

- Sistem varsayılanlarına geri dön:

`sudo pmset -a displaysleep 10 disksleep 10 sleep 30 womp 1`
