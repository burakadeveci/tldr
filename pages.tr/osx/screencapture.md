# screencapture

> Ekran görüntüsü ve ekran kaydı almak için yardımcı program.
> Daha fazla bilgi için: <https://keith.github.io/xcode-man-pages/screencapture.1.html>.

- Ekran görüntüsü al ve bir dosyaya kaydet:

`screencapture {{yol/dosya.png}}`

- Fare imlecini de içeren bir ekran görüntüsü al:

`screencapture -C {{yol/dosya.png}}`

- Ekran görüntüsü al ve kaydetmek yerine Önizleme (Preview) uygulamasında aç:

`screencapture -P`

- Seçilen dikdörtgen bir alanın ekran görüntüsünü al:

`screencapture -i {{yol/dosya.png}}`

- Bir gecikmeden sonra ekran görüntüsü al:

`screencapture -T {{saniye}} {{yol/dosya.png}}`

- Ekran kaydı yap ve bir dosyaya kaydet:

`screencapture -v {{yol/dosya.mp4}}`
