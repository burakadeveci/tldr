# fc

> İki dosya veya dosya kümesi arasındaki farkları karşılaştır.
> Dosya kümelerini karşılaştırmak için joker karakterler (*) kullan.
> Daha fazla bilgi için: <https://learn.microsoft.com/windows-server/administration/windows-commands/fc>.

- Belirtilen 2 dosyayı karşılaştır:

`fc {{yol\dosya1}} {{yol\dosya2}}`

- Büyük/küçük harfe duyarsız bir karşılaştırma yap:

`fc /c {{yol\dosya1}} {{yol\dosya2}}`

- Dosyaları Unicode metin olarak karşılaştır:

`fc /u {{yol\dosya1}} {{yol\dosya2}}`

- Dosyaları ASCII metin olarak karşılaştır:

`fc /l {{yol\dosya1}} {{yol\dosya2}}`

- Dosyaları ikili olarak karşılaştır:

`fc /b {{yol\dosya1}} {{yol\dosya2}}`

- Sekmelerin boşluklara genişletilmesini devre dışı bırak:

`fc /t {{yol\dosya1}} {{yol\dosya2}}`

- Karşılaştırmalar için boşlukları (sekmeler ve boşluk karakterleri) sıkıştır:

`fc /w {{yol\dosya1}} {{yol\dosya2}}`
