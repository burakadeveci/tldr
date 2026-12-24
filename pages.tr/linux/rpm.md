# rpm

> RPM Paket Yöneticisi.
> Diğer paket yöneticilerindeki eşdeğer komutlar için bkz: <https://wiki.archlinux.org/title/Pacman/Rosetta>.
> Daha fazla bilgi için: <https://rpm-software-management.github.io/rpm/man/rpm.8>.

- httpd paketinin sürümünü göster:

`rpm {{[-q|--query]}} httpd`

- Eşleşen tüm paketlerin sürümlerini listele:

`rpm {{[-qa|--query --all]}} '{{mariadb*}}'`

- Kurulu sürümlere bakmaksızın bir paketi zorla kur:

`rpm {{[-U|--upgrade]}} {{yol/paket.rpm}} --force`

- Bir dosyanın sahibi olan paketi belirle ve paketin sürümünü göster:

`rpm {{[-qf|--query --file]}} {{/etc/postfix/main.cf}}`

- Bir paketin sahip olduğu dosyaları listele:

`rpm {{[-ql|--query --list]}} {{kernel}}`

- Bir RPM dosyasındaki betikçikleri (scriptlet) göster:

`rpm {{[-qp|--query --package]}} --scripts {{paket.rpm}}`

- Eşleşen paketlerin değiştirilmiş, eksik ve/veya yanlış kurulmuş dosyalarını göster:

`rpm {{[-Va|--verify --all]}} '{{php-*}}'`

- Belirli bir paketin değişiklik günlüğünü görüntüle:

`rpm {{[-q|--query]}} --changelog {{paket}}`
