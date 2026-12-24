# chattr

> Dosyaların veya dizinlerin özniteliklerini değiştir.
> Ayrıca bakınız: `lsattr`.
> Daha fazla bilgi için: <https://manned.org/chattr>.

- Bir dosyayı veya dizini, süper kullanıcı için bile değiştirilemez ve silinemez yap ([i]mmutable):

`sudo chattr +i {{yol/dosya_veya_dizin}}`

- Bir dosyayı veya dizini değiştirilebilir yap:

`sudo chattr -i {{yol/dosya_veya_dizin}}`

- Bir dizinin tamamını ve içeriğini özyinelemeli olarak ([R]ecursive) değiştirilemez yap:

`sudo chattr -R +i {{yol/dizin}}`

- Bir dizini ve dosyalarını büyük/küçük harfe duyarsız biçimde yorumlanacak şekilde işaretle (case-[F]olding):

`chattr +F {{yol/dizin}}`

- Bir dosyayı yalnızca sonuna ekleme yapılabilecek şekilde ayarla ([a]ppend):

`sudo chattr +a {{yol/dosya}}`
