# osascript

> AppleScript veya JavaScript for Automation (JXA) çalıştır.
> Daha fazla bilgi için: <https://keith.github.io/xcode-man-pages/osascript.1.html>.

- Bir AppleScript komutu çalıştır:

`osascript -e '{{say "Merhaba dünya"}}'`

- Birden fazla AppleScript komutu çalıştır:

`osascript -e '{{say "Merhaba"}}' -e '{{say "dünya"}}'`

- Derlenmiş (`*.scpt`), paketlenmiş (`*.scptd`) veya düz metin (`*.applescript`) bir AppleScript dosyasını çalıştır:

`osascript {{yol/apple.scpt}}`

- Bir uygulamanın paket tanımlayıcısını al (`open -b` için kullanışlıdır):

`osascript -e 'id of app "{{Uygulama}}"'`

- Bir JavaScript komutu çalıştır:

`osascript -l JavaScript -e "{{console.log('Merhaba dünya');}}"`

- Bir JavaScript dosyasını çalıştır:

`osascript -l JavaScript {{yol/betik.js}}`
