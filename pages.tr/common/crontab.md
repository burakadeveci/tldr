# crontab

> Geçerli kullanıcı için belirli zaman aralıklarında çalışacak cron işleri zamanla.
> Daha fazla bilgi için: <https://manned.org/crontab>.

- Geçerli kullanıcının crontab dosyasını düzenle ([e]dit):

`crontab -e`

- Belirtilen kullanıcının ([u]ser) crontab dosyasını düzenle ([e]dit):

`sudo crontab -e -u {{kullanıcı}}`

- Geçerli crontab'ı belirtilen dosyanın içeriğiyle değiştir:

`crontab {{yol/dosya}}`

- Geçerli kullanıcının var olan cron işlerini listele ([l]ist):

`crontab -l`

- Geçerli kullanıcının tüm cron işlerini kaldır ([r]emove):

`crontab -r`

- Her gün saat 10:00'da çalışan örnek cron işi (* herhangi bir değer anlamına gelir):

`0 10 * * * {{çalıştırılacak_komut}}`

- Bir komutu her 10 dakikada bir çalıştıran örnek cron işi:

`*/10 * * * * {{çalıştırılacak_komut}}`

- Belirli bir betiği her cuma saat 02:30'da çalıştıran örnek cron işi:

`30 2 * * Fri /{{yol/betik.sh}}`
