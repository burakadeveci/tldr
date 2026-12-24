# systemctl

> systemd sistem ve servis yöneticisini denetle.
> `disable`, `status`, `reboot` gibi bazı alt komutların kendi kullanım dokümantasyonu vardır.
> Daha fazla bilgi için: <https://www.freedesktop.org/software/systemd/man/latest/systemctl.html>.

- Çalışan tüm servisleri göster:

`systemctl status`

- Başarısız olan birimleri listele:

`systemctl --failed`

- Bir servisi başlat/durdur/yeniden başlat/yeniden yükle veya durumunu göster:

`systemctl {{start|stop|restart|reload|status}} {{birim}}`

- Bir birimin açılışta başlatılmasını etkinleştir/devre dışı bırak:

`systemctl {{enable|disable}} {{birim}}`

- systemd'yi yeniden yükle, yeni veya değişmiş birimleri tara:

`systemctl daemon-reload`

- Bir birimin etkin/etkinleştirilmiş/başarısız olup olmadığını denetle:

`systemctl {{is-active|is-enabled|is-failed}} {{birim}}`

- Tüm servis/soket/otomatik bağlama birimlerini çalışan/başarısız durumuna göre süzerek listele:

`systemctl list-units {{[-t|--type]}} {{service|socket|automount|...}} --state {{failed|running}}`

- Bir birim dosyasının içeriğini ve mutlak yolunu göster veya dosyayı düzenle:

`systemctl {{cat|edit}} {{birim}}`
