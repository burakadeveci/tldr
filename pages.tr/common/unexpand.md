# unexpand

> Boşlukları sekmelere dönüştür.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/unexpand-invocation.html>.

- Her dosyadaki boşlukları sekmelere dönüştür ve `stdout`'a yaz:

`unexpand {{yol/dosya}}`

- `stdin`'den okuyarak boşlukları sekmelere dönüştür:

`unexpand`

- Yalnızca baştaki boşlukları değil, tüm boşlukları dönüştür:

`unexpand {{[-a|--all]}} {{yol/dosya}}`

- Yalnızca satır başındaki boşluk dizilerini dönüştür (-a seçeneğini geçersiz kılar):

`unexpand --first-only {{yol/dosya}}`

- Sekmeleri 8 yerine belirli sayıda karakter aralıklı yap (-a seçeneğini etkinleştirir):

`unexpand {{[-t|--tabs]}} {{sayı}} {{yol/dosya}}`
