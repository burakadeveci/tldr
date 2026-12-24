# tr

> Karakterleri dönüştür: tek karakterlere ve karakter kümelerine dayalı değiştirmeler yap.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/tr-invocation.html>.

- Bir dosyada bir karakterin geçtiği her yeri değiştir ve sonucu yazdır:

`tr <{{yol/dosya}} {{aranan_karakter}} {{yeni_karakter}}`

- Başka bir komutun çıktısında bir karakterin geçtiği her yeri değiştir:

`echo {{metin}} | tr {{aranan_karakter}} {{yeni_karakter}}`

- İlk kümedeki her karakteri ikinci kümede karşılık gelen karakterle eşle:

`tr <{{yol/dosya}} '{{abcd}}' '{{jkmn}}'`

- Belirtilen kümedeki karakterlerin tümünü girdiden sil:

`tr <{{yol/dosya}} {{[-d|--delete]}} '{{girdi_karakterleri}}'`

- Art arda gelen aynı karakterleri tek bir karaktere indir:

`tr <{{yol/dosya}} {{[-s|--squeeze-repeats]}} '{{girdi_karakterleri}}'`

- Bir dosyanın içeriğini büyük harfe çevir:

`tr <{{yol/dosya}} "[:lower:]" "[:upper:]"`

- Bir dosyadaki yazdırılamayan karakterleri temizle:

`tr <{{yol/dosya}} {{[-cd|--complement --delete]}} "[:print:]"`
