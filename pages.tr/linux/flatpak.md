# flatpak

> Flatpak uygulamalarını ve çalışma zamanlarını (runtime) derle, kur ve çalıştır.
> Daha fazla bilgi için: <https://docs.flatpak.org/en/latest/flatpak-command-reference.html#flatpak>.

- Kurulu bir uygulamayı çalıştır:

`flatpak run {{com.example.app}}`

- Uzak bir kaynaktan uygulama kur:

`flatpak install {{uzak_kaynak_adı}} {{com.example.app}}`

- Çalışma zamanlarını yok sayarak kurulu uygulamaları listele:

`flatpak list --app`

- Kurulu tüm uygulamaları ve çalışma zamanlarını güncelle:

`flatpak update`

- Uzak bir kaynak ekle:

`flatpak remote-add --if-not-exists {{uzak_kaynak_adı}} {{uzak_kaynak_url}}`

- Kurulu bir uygulamayı kaldır:

`flatpak remove {{com.example.app}}`

- Kullanılmayan tüm uygulamaları kaldır:

`flatpak remove --unused`

- Kurulu bir uygulama hakkında bilgi göster:

`flatpak info {{com.example.app}}`
