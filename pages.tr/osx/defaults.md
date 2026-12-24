# defaults

> Uygulamalar için macOS kullanıcı yapılandırmasını oku ve yaz.
> Daha fazla bilgi için: <https://keith.github.io/xcode-man-pages/defaults.1.html>.

- Bir uygulama seçeneği için sistem varsayılanlarını oku:

`defaults read "{{uygulama}}" "{{seçenek}}"`

- Bir uygulama seçeneği için varsayılan değerleri oku:

`defaults read -app "{{uygulama}}" "{{seçenek}}"`

- Alan (domain) adlarında, anahtarlarda ve değerlerde bir anahtar kelime ara:

`defaults find "{{anahtar_kelime}}"`

- Bir uygulama seçeneğinin varsayılan değerini yaz:

`defaults write "{{uygulama}}" "{{seçenek}}" {{-tür}} {{değer}}`

- Mission Control animasyonlarını hızlandır:

`defaults write com.apple.Dock expose-animation-duration -float 0.1`

- Bir uygulamanın tüm varsayılanlarını sil:

`defaults delete "{{uygulama}}"`
