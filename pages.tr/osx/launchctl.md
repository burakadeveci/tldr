# launchctl

> Başlatma arka plan süreçleri (launch daemon, sistem genelindeki servisler) ve başlatma aracıları (launch agent, kullanıcıya özel programlar) için Apple'ın `launchd` yöneticisini denetle.
> `launchd`, uygun konumlara yerleştirilmiş XML tabanlı `*.plist` dosyalarını yükler ve ilgili komutları tanımlı zamanlamalarına göre çalıştırır.
> Daha fazla bilgi için: <https://keith.github.io/xcode-man-pages/launchctl.1.html>.

- Kullanıcı her oturum açtığında `launchd`'ye yüklenecek, kullanıcıya özel bir aracıyı etkinleştir:

`launchctl load ~/Library/LaunchAgents/{{betiğim}}.plist`

- Çalışmak için root yetkisi gerektiren ve/veya herhangi bir kullanıcı oturum açtığında yüklenmesi gereken bir aracıyı etkinleştir (yolda `~` olmadığına dikkat et):

`sudo launchctl load /Library/LaunchAgents/{{root_betiği}}.plist`

- Sistem her açıldığında (hiçbir kullanıcı oturum açmasa bile) yüklenecek, sistem genelinde bir arka plan sürecini (daemon) etkinleştir:

`sudo launchctl load /Library/LaunchDaemons/{{sistem_arka_plan_süreci}}.plist`

- Yüklü tüm aracıları/arka plan süreçlerini, belirttikleri süreç şu anda çalışıyorsa PID'siyle ve son çalıştıklarında döndürdükleri çıkış koduyla birlikte göster:

`launchctl list`

- Şu anda yüklü bir aracıyı, örneğin değişiklik yapmak için, kaldır (Not: plist dosyası yeniden başlatma ve/veya oturum açma sonrasında `launchd`'ye otomatik olarak yüklenir):

`launchctl unload ~/Library/LaunchAgents/{{betiğim}}.plist`

- Bilinen (yüklü) bir aracıyı/arka plan sürecini, zamanı gelmemiş olsa bile elle çalıştır (Not: Bu komut dosya adını değil, aracının etiketini kullanır):

`launchctl start {{betik_dosyası}}`

- Bilinen bir aracı/arka plan süreciyle ilişkili süreci, çalışıyorsa elle sonlandır:

`launchctl stop {{betik_dosyası}}`
