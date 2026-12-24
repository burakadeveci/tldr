# umask

> Kullanıcının yeni oluşturduğu dosyalar için maskelenen (yani kısıtlanan) okuma/yazma/çalıştırma izinlerini yönet.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-umask>.

- Geçerli maskeyi sekizlik gösterimle görüntüle:

`umask`

- Geçerli maskeyi sembolik (okunabilir) modda görüntüle:

`umask -S`

- Maskeyi, tüm kullanıcılara okuma izni verecek şekilde sembolik olarak değiştir (maskenin geri kalan bitleri değişmez):

`umask {{a+r}}`

- Maskeyi (sekizlik kullanarak), dosya sahibi için hiçbir izni kısıtlamayacak ve diğer herkes için tüm izinleri kısıtlayacak şekilde ayarla:

`umask {{077}}`
