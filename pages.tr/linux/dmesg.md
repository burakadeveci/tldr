# dmesg

> Çekirdek mesajlarını `stdout`'a yaz.
> Ayrıca bakınız: `journalctl`.
> Daha fazla bilgi için: <https://manned.org/dmesg>.

- Çekirdek mesajlarını göster:

`sudo dmesg`

- Çekirdek mesajlarını okunabilir biçimde göster (`dmesg --color --reltime` çıktısını bir sayfalayıcıya aktarmaya eşdeğerdir):

`sudo dmesg {{[-H|--human]}}`

- Çekirdek hata mesajlarını göster:

`sudo dmesg {{[-l|--level]}} err`

- Çekirdek mesajlarını göster ve yenilerini beklemeye ([w]ait) devam et (`tail --follow` komutuna benzer):

`sudo dmesg {{[-w|--follow]}}`

- Son bir saat içinde üretilen çekirdek mesajlarını göster:

`sudo dmesg --since "1 hour ago"`

- Çekirdek mesajlarını, yerel saate göre fark olarak verilen zaman damgalarıyla göster:

`sudo dmesg {{[-e|--reltime]}}`

- Çekirdek mesajlarını her mesaj için bir zaman damgasıyla göster:

`sudo dmesg {{[-T|--ctime]}}`

- Çıktıyı renklendir:

`sudo dmesg {{[-L|--color]}}`
