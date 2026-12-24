# robocopy

> Sağlam dosya ve klasör kopyalama (Robust File and Folder Copy).
> Varsayılan olarak dosyalar yalnızca kaynak ve hedefin zaman damgaları veya dosya boyutları farklıysa kopyalanır.
> Daha fazla bilgi için: <https://learn.microsoft.com/windows-server/administration/windows-commands/robocopy>.

- Tüm `.jpg` ve `.bmp` dosyalarını bir dizinden diğerine kopyala:

`robocopy {{yol\kaynak_dizin}} {{yol\hedef_dizin}} {{*.jpg}} {{*.bmp}}`

- Boş olanlar dahil tüm dosyaları ve alt dizinleri kopyala:

`robocopy {{yol\kaynak_dizin}} {{yol\hedef_dizin}} /E`

- Kaynakta olmayan her şeyi silerek bir dizini yansıt/eşitle ve tüm öznitelikleri ve izinleri dahil et:

`robocopy {{yol\kaynak_dizin}} {{yol\hedef_dizin}} /MIR /COPYALL`

- Hedef dosyalardan daha eski olan kaynak dosyalar hariç tüm dosyaları ve alt dizinleri kopyala:

`robocopy {{yol\kaynak_dizin}} {{yol\hedef_dizin}} /E /XO`

- 50 MB veya daha büyük tüm dosyaları kopyalamak yerine listele:

`robocopy {{yol\kaynak_dizin}} {{yol\hedef_dizin}} /MIN:{{52428800}} /L`

- Ağ bağlantısı kesilirse kaldığı yerden devam etmeye izin ver, yeniden deneme sayısını 5 ile ve bekleme süresini 15 saniye ile sınırla:

`robocopy {{yol\kaynak_dizin}} {{yol\hedef_dizin}} /Z /R:5 /W:15`

- Yardımı görüntüle:

`robocopy /?`
