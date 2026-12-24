# depmod

> Linux çekirdek modülleri için `modules.dep` ve eşlem (map) dosyalarını üret.
> Ayrıca bakınız: `modprobe`.
> Daha fazla bilgi için: <https://manned.org/depmod>.

- Geçerli çekirdek için bağımlılık ve eşlem dosyalarını üret:

`sudo depmod`

- Bağımlılık ve eşlem dosyalarını belirtilen bir dizinde üret:

`sudo depmod {{[-o|--outdir]}} {{yol/dizin}}`

- Belirli bir çekirdek sürümü için bağımlılık ve eşlem dosyalarını üret:

`sudo depmod {{çekirdek_sürümü}}`

- Tüm modüller yerine belirli bir modülü incele:

`sudo depmod {{çekirdek_sürümü}} /{{yol/modül.ko}}`

- Alternatif bir kök dosya sistemi dizini kullan:

`sudo depmod {{[-b|--basedir]}} {{yol/kök_dizin}}`

- Bağımlılık bilgilerini dosyalara yazmak yerine `stdout`'a yaz:

`depmod {{[-n|--dry-run]}}`
