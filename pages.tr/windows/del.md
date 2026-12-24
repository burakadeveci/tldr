# del

> Bir veya daha fazla dosyayı sil.
> PowerShell'de bu komut `Remove-Item` için bir takma addır. Bu dokümantasyon, `del` komutunun Komut İstemi (`cmd`) sürümünü temel alır.
> Daha fazla bilgi için: <https://learn.microsoft.com/windows-server/administration/windows-commands/del>.

- Eşdeğer PowerShell komutunun dokümantasyonunu görüntüle:

`tldr remove-item`

- Bir veya daha fazla dosyayı ya da deseni sil:

`del {{dosya_deseni1 dosya_deseni2 ...}}`

- Her dosyayı silmeden önce onay iste:

`del {{dosya_deseni}} /p`

- Salt okunur dosyaların silinmesini zorla:

`del {{dosya_deseni}} /f`

- Dosyaları tüm alt dizinlerden özyinelemeli olarak sil:

`del {{dosya_deseni}} /s`

- Genel bir joker karaktere göre dosya silerken onay isteme:

`del {{dosya_deseni}} /q`

- Dosyaları belirtilen özniteliklere göre sil:

`del {{dosya_deseni}} /a {{öznitelik}}`

- Yardımı görüntüle ve kullanılabilir öznitelikleri listele:

`del /?`
