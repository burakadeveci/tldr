# cmp

> İki dosyayı bayt bayt karşılaştır.
> Daha fazla bilgi için: <https://www.gnu.org/software/diffutils/manual/diffutils.html#Invoking-cmp>.

- İki dosya arasındaki ilk farkın karakter ve satır numarasını yazdır:

`cmp {{yol/dosya1}} {{yol/dosya2}}`

- İlk farkın bilgilerini yazdır: karakter, satır numarası, baytlar ve değerler:

`cmp {{[-b|--print-bytes]}} {{yol/dosya1}} {{yol/dosya2}}`

- Her farkın bayt numaralarını ve değerlerini yazdır:

`cmp {{[-l|--verbose]}} {{yol/dosya1}} {{yol/dosya2}}`

- Dosyaları karşılaştır ama hiçbir şey yazdırma, yalnızca çıkış durumunu döndür:

`cmp {{[-s|--quiet]}} {{yol/dosya1}} {{yol/dosya2}}`
