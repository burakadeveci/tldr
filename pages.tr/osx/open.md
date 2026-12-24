# open

> Dosyaları, dizinleri ve uygulamaları aç.
> Daha fazla bilgi için: <https://keith.github.io/xcode-man-pages/open.1.html>.

- Bir dosyayı ilişkili uygulamayla aç:

`open {{dosya.uzantı}}`

- Grafik arayüzlü bir macOS uygulamasını ([a]pplication) çalıştır:

`open -a "{{Uygulama}}"`

- Grafik arayüzlü bir macOS uygulamasını paket tanımlayıcısına ([b]undle identifier) göre çalıştır (bunu kolayca öğrenmek için `osascript` sayfasına bak):

`open -b {{com.domain.application}}`

- Geçerli dizini Finder'da aç:

`open .`

- Bir dosyayı Finder'da göster ([R]eveal):

`open -R {{yol/dosya}}`

- Geçerli dizindeki belirli bir uzantıya sahip tüm dosyaları ilişkili uygulamayla aç:

`open {{*.uzantı}}`

- Paket tanımlayıcısıyla ([b]undle identifier) belirtilen bir uygulamanın yeni ([n]ew) bir örneğini aç:

`open -n -b {{com.domain.application}}`
