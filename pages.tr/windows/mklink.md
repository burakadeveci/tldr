# mklink

> Sembolik bağlantılar oluştur.
> Daha fazla bilgi için: <https://learn.microsoft.com/windows-server/administration/windows-commands/mklink>.

- Bir dosyaya sembolik bağlantı oluştur:

`mklink {{yol\bağlantı_dosyası}} {{yol\kaynak_dosya}}`

- Bir dizine sembolik bağlantı oluştur:

`mklink /d {{yol\bağlantı_dosyası}} {{yol\kaynak_dizin}}`

- Bir dosyaya sabit bağlantı oluştur:

`mklink /h {{yol\bağlantı_dosyası}} {{yol\kaynak_dosya}}`

- Bir dizin bağlantı noktası (directory junction) oluştur:

`mklink /j {{yol\bağlantı_dosyası}} {{yol\kaynak_dizin}}`
