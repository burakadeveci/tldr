# nm

> Nesne dosyalarındaki sembol adlarını listele.
> Daha fazla bilgi için: <https://manned.org/nm>.

- Bir dosyadaki genel (extern) fonksiyonları listele (başlarında T bulunur):

`nm {{[-g|--extern-only]}} {{yol/dosya.o}}`

- Bir dosyadaki yalnızca tanımsız sembolleri listele:

`nm {{[-u|--undefined-only]}} {{yol/dosya.o}}`

- Hata ayıklama sembolleri dahil tüm sembolleri listele:

`nm {{[-a|--debug-syms]}} {{yol/dosya.o}}`

- C++ sembollerinin adlarını çöz (okunabilir hale getir):

`nm {{[-C|--demangle]}} {{yol/dosya.o}}`
