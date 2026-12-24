# fish

> The Friendly Interactive SHell, kullanıcı dostu olacak şekilde tasarlanmış bir komut satırı yorumlayıcısı.
> Daha fazla bilgi için: <https://fishshell.com/docs/current/cmds/fish.html>.

- Etkileşimli bir kabuk oturumu başlat:

`fish`

- Başlangıç yapılandırmalarını yüklemeden etkileşimli bir kabuk oturumu başlat:

`fish {{[-N|--no-config]}}`

- Belirtilen komutları çalıştır:

`fish {{[-c|--command]}} "{{echo 'fish çalıştırıldı'}}"`

- Belirtilen betiği çalıştır:

`fish {{yol/betik.fish}}`

- Belirtilen betiği söz dizimi hataları açısından denetle:

`fish {{[-n|--no-execute]}} {{yol/betik.fish}}`

- Belirtilen komutları `stdin`'den çalıştır:

`{{echo "echo 'fish çalıştırıldı'"}} | fish`

- Kabuğun eski geçmişe erişmediği ve yeni geçmişi kaydetmediği gizli modda etkileşimli bir kabuk oturumu başlat:

`fish {{[-P|--private]}}`

- Kabuk yeniden başlatılsa da kalıcı olan bir ortam değişkeni tanımla ve dışa aktar (yerleşik komut):

`set {{[-U|--universal]}} {{[-x|--export]}} {{değişken_adı}} {{değişken_değeri}}`
