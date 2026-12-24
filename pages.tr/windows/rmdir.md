# rmdir

> Bir dizini ve içeriğini sil.
> PowerShell'de bu komut `Remove-Item` için bir takma addır. Bu dokümantasyon, `rmdir` komutunun Komut İstemi (`cmd`) sürümünü temel alır.
> Daha fazla bilgi için: <https://learn.microsoft.com/windows-server/administration/windows-commands/rmdir>.

- Eşdeğer PowerShell komutunun dokümantasyonunu görüntüle:

`tldr remove-item`

- Boş bir dizini sil:

`rmdir {{yol\dizin}}`

- Bir dizini ve içeriğini özyinelemeli olarak sil:

`rmdir {{yol\dizin}} /s`

- Bir dizini ve içeriğini onay istemeden özyinelemeli olarak sil:

`rmdir {{yol\dizin}} /s /q`
