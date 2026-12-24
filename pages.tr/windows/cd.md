# cd

> Geçerli çalışma dizinini görüntüle veya başka bir dizine geç.
> PowerShell'de bu komut `Set-Location` için bir takma addır. Bu dokümantasyon, `cd` komutunun Komut İstemi (`cmd`) sürümünü temel alır.
> Daha fazla bilgi için: <https://learn.microsoft.com/windows-server/administration/windows-commands/cd>.

- Eşdeğer PowerShell komutunun dokümantasyonunu görüntüle:

`tldr set-location`

- Geçerli dizinin yolunu görüntüle:

`cd`

- Aynı sürücüdeki belirli bir dizine git:

`cd {{yol\dizin}}`

- Farklı bir sürücüdeki ([d]rive) belirli bir dizine git:

`cd /d {{C}}:{{yol\dizin}}`

- Geçerli dizinin üst dizinine çık:

`cd ..`

- Geçerli kullanıcının ev dizinine git:

`cd %userprofile%`

- Geçerli sürücünün kök dizinine git:

`cd \`
