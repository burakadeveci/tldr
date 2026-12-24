# cpio

> Dosyaları arşivlerin içine ve dışına kopyala.
> Şu arşiv biçimlerini destekler: cpio'nun kendi ikili biçimi, eski ASCII, yeni ASCII, crc, HPUX ikili, HPUX eski ASCII, eski tar ve POSIX.1 tar.
> Daha fazla bilgi için: <https://www.gnu.org/software/cpio/manual/cpio.html#Invoking-cpio>.

- `stdin`'den bir dosya adı al ve cpio'nun ikili biçiminde bir arşive ekle (copy-[o]ut):

`echo "{{yol/dosya}}" | cpio {{[-o|--create]}} >{{arşiv.cpio}}`

- Bir dizindeki tüm dosya ve dizinleri kopyala ve ayrıntılı modda bir arşive ekle (copy-[o]ut):

`find {{yol/dizin}} | cpio {{[-ov|--create --verbose]}} >{{arşiv.cpio}}`

- Bir arşivdeki tüm dosyaları, gerektiğinde dizinleri oluşturarak ayrıntılı modda çıkar (copy-[i]n):

`cpio <{{arşiv.cpio}} {{[-idv|--extract --make-directories --verbose]}}`
