# history

> Komut satırı geçmişini yönet.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-history>.

- Komut geçmişi listesini satır numaralarıyla görüntüle:

`history`

- Son 20 komutu görüntüle (Zsh'de 20. komuttan başlayarak tüm komutları görüntüler):

`history 20`

- Geçmişi farklı biçimlerdeki zaman damgalarıyla görüntüle (yalnızca Zsh'de kullanılabilir):

`history -{{d|f|i|E}}`

- Komut geçmişi listesini temizle ([c]lear):

`history -c`

- Geçmiş dosyasının üzerine (over[w]rite) geçerli Bash kabuğunun geçmişini yaz (geçmişi temizlemek için çoğunlukla `history -c` ile birlikte kullanılır):

`history -w`

- Belirtilen konumdaki geçmiş girdisini sil ([d]elete):

`history -d {{konum}}`

- Bir komutu çalıştırmadan geçmişe ekle:

`history -s {{komut}}`

- Başına bir boşluk ekleyerek bir komutu geçmişe eklemeden çalıştır:

`<Space>{{komut}}`
