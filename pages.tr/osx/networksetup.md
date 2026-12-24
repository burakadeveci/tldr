# networksetup

> Ağ Sistem Tercihleri için yapılandırma aracı.
> Daha fazla bilgi için: <https://support.apple.com/guide/remote-desktop/about-networksetup-apdd0c5a2d5/mac>.

- Kullanılabilir ağ servis sağlayıcılarını listele (Ethernet, Wi-Fi, Bluetooth vb.):

`networksetup -listallnetworkservices`

- Belirli bir ağ aygıtının ağ ayarlarını göster:

`networksetup -getinfo "{{Wi-Fi}}"`

- Şu anda bağlı olunan Wi-Fi ağının adını al (Wi-Fi aygıtı genellikle en0 veya en1'dir):

`networksetup -getairportnetwork {{en0}}`

- Belirli bir Wi-Fi ağına bağlan:

`networksetup -setairportnetwork {{en0}} {{ssid}} {{şifre}}`
