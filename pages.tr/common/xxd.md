# xxd

> İkili bir dosyadan onaltılık gösterim (hexdump) oluştur veya tersini yap.
> Ayrıca bakınız: `hexyl`, `od`, `hexdump`.
> Daha fazla bilgi için: <https://manned.org/xxd>.

- İkili bir dosyadan onaltılık döküm (hexdump) üret ve çıktıyı görüntüle:

`xxd {{girdi_dosyası}}`

- İkili bir dosyadan onaltılık döküm üret ve metin dosyası olarak kaydet:

`xxd {{girdi_dosyası}} {{çıktı_dosyası}}`

- Ardışık sıfırları (varsa) bir yıldızla değiştirerek daha derli toplu bir çıktı görüntüle:

`xxd {{[-a|-autoskip]}} {{girdi_dosyası}}`

- Çıktıyı her biri bir sekizli (bayt) olan 10 sütunla görüntüle:

`xxd {{[-c|-cols]}} 10 {{girdi_dosyası}}`

- Çıktıyı yalnızca 32 bayt uzunluğa kadar görüntüle:

`xxd {{[-l|-len]}} 32 {{girdi_dosyası}}`

- Çıktıyı düz modda, sütunlar arasında boşluk olmadan görüntüle:

`xxd {{[-p|-postscript]}} {{girdi_dosyası}}`

- Düz metin bir onaltılık dökümü yeniden ikiliye çevir ve ikili dosya olarak kaydet:

`xxd {{[-r|-revert]}} {{[-p|-postscript]}} {{girdi_dosyası}} {{çıktı_dosyası}}`
