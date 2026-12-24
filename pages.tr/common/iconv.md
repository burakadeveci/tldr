# iconv

> Metni bir kodlamadan başka bir kodlamaya dönüştür.
> Daha fazla bilgi için: <https://manned.org/iconv>.

- Dosyayı belirli bir kodlamaya dönüştür ve `stdout`'a yazdır:

`iconv {{[-f|--from-code]}} {{kaynak_kodlama}} {{[-t|--to-code]}} {{hedef_kodlama}} {{girdi_dosyası}}`

- Dosyayı geçerli yerel ayarın (locale) kodlamasına dönüştür ve bir dosyaya yaz:

`iconv {{[-f|--from-code]}} {{kaynak_kodlama}} {{girdi_dosyası}} >{{çıktı_dosyası}}`

- Desteklenen kodlamaları listele:

`iconv {{[-l|--list]}}`
