# move

> Dosyaları ve dizinleri taşı veya yeniden adlandır.
> PowerShell'de bu komut `Move-Item` için bir takma addır. Bu dokümantasyon, `move` komutunun Komut İstemi (`cmd`) sürümünü temel alır.
> Daha fazla bilgi için: <https://learn.microsoft.com/windows-server/administration/windows-commands/move>.

- Eşdeğer PowerShell komutunun dokümantasyonunu görüntüle:

`tldr move-item`

- Hedef mevcut bir dizin değilse bir dosyayı veya dizini yeniden adlandır:

`move {{yol\kaynak}} {{yol\hedef}}`

- Bir dosyayı veya dizini mevcut bir dizinin içine taşı:

`move {{yol\kaynak}} {{yol\mevcut_dizin}}`

- Bir dosyayı veya dizini sürücüler arasında taşı:

`move {{C:\yol\kaynak}} {{D:\yol\hedef}}`

- Mevcut dosyaların üzerine yazmadan önce onay isteme:

`move /Y {{yol\kaynak}} {{yol\mevcut_dizin}}`

- Dosya izinlerinden bağımsız olarak, mevcut dosyaların üzerine yazmadan önce onay iste:

`move /-Y {{yol\kaynak}} {{yol\mevcut_dizin}}`
