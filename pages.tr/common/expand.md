# expand

> Sekmeleri boşluklara dönüştür.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/expand-invocation.html>.

- Her dosyadaki sekmeleri boşluklara dönüştür ve `stdout`'a yaz:

`expand {{yol/dosya}}`

- `stdin`'den okuyarak sekmeleri boşluklara dönüştür:

`expand`

- Boşluk olmayan karakterlerden sonraki sekmeleri dönüştürme:

`expand {{[-i|--initial]}} {{yol/dosya}}`

- Sekmeleri 8 yerine belirli sayıda karakter aralıklı yap:

`expand {{[-t|--tabs]}} {{sayı}} {{yol/dosya}}`

- Açıkça belirtilen sekme konumlarının virgülle ayrılmış bir listesini kullan:

`expand {{[-t|--tabs]}} {{1,4,6}}`
