# nice

> Bir programı özel bir zamanlama önceliğiyle (niceness) çalıştır.
> Niceness değerleri -20 (en yüksek öncelik) ile 19 (en düşük öncelik) arasındadır.
> Not: Bazı modern zamanlayıcılar niceness değerini yok sayar veya otomatik gruplar (autogroup) içindeki etkisini sınırlar.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/nice-invocation.html>.

- Geçerli niceness değerini yazdır:

`nice`

- Geçerli niceness değerini 10 artır:

`nice nice`

- Bir programı düşürülmüş öncelikle başlat:

`nice -{{niceness_değeri}} {{komut}}`

- Bir programı yükseltilmiş öncelikle başlat:

`sudo nice --{{niceness_değeri}} {{komut}}`

- Önceliği açık bir seçenekle tanımla:

`nice {{[-n|--adjustment]}} {{-20..19}} {{komut}}`
