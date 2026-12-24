# say

> Metni konuşmaya dönüştür.
> Daha fazla bilgi için: <https://keith.github.io/xcode-man-pages/say.1.html>.

- Bir ifadeyi sesli söyle:

`say "{{I like to ride my bike.}}"`

- Bir dosyayı sesli oku:

`say --input-file {{dosya_adı.txt}}`

- Bir ifadeyi özel bir ses ve konuşma hızıyla söyle:

`say --voice {{ses}} --rate {{dakikadaki_kelime_sayısı}} "{{I'm sorry Dave, I can't let you do that.}}"`

- Kullanılabilir sesleri listele (farklı sesler farklı dillerde konuşur):

`say --voice "?"`

- Lehçe bir şey söyle:

`say --voice {{Zosia}} "{{Litwo, ojczyzno moja!}}"`

- Söylenen metnin ses dosyasını oluştur:

`say --output-file {{dosya_adı.aiff}} "{{Here's to the Crazy Ones.}}"`
