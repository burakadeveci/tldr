# localectl

> Sistemin yerel ayar (locale) ve klavye düzeni ayarlarını yönet.
> Daha fazla bilgi için: <https://www.freedesktop.org/software/systemd/man/latest/localectl.html>.

- Sistemin yerel ayarının ve klavye eşlemesinin geçerli ayarlarını göster:

`localectl`

- Kullanılabilir yerel ayarları listele:

`localectl list-locales`

- Bir sistem yerel ayar değişkeni ayarla:

`localectl set-locale {{LANG}}={{en_US.UTF-8}}`

- Kullanılabilir tuş eşlemelerini listele:

`localectl list-keymaps`

- Konsol ve grafik oturumları için sistemin klavye eşlemesini ayarla:

`localectl set-keymap {{us}}`
