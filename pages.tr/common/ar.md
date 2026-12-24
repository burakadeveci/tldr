# ar

> Unix arşivleri oluştur, değiştir ve bu arşivlerden dosya çıkar. Genellikle statik kütüphaneler (`.a`) ve Debian paketleri (`.deb`) için kullanılır.
> Ayrıca bakınız: `tar`.
> Daha fazla bilgi için: <https://manned.org/ar>.

- Bir arşivdeki tüm üyeleri çıkar (e[x]tract):

`ar x {{yol/dosya.a}}`

- Belirli bir arşivin içeriğini listele (lis[t]):

`ar t {{yol/dosya.ar}}`

- Belirli dosyaları bir arşivde değiştir veya arşive ekle ([r]eplace):

`ar r {{yol/dosya.deb}} {{yol/debian-binary yol/control.tar.gz yol/data.tar.xz ...}}`

- Bir nesne dosyası indeksi ekle (in[s]ert; `ranlib` kullanmakla eşdeğerdir):

`ar s {{yol/dosya.a}}`

- Belirli dosyalarla ve beraberinde bir nesne dosyası indeksiyle bir arşiv oluştur:

`ar rs {{yol/dosya.a}} {{yol/dosya1.o yol/dosya2.o ...}}`
