# clear

> Terminal ekranını temizle.
> Daha fazla bilgi için: <https://manned.org/clear>.

- Ekranı temizle:

`clear`

- Ekranı temizle ama terminalin geri kaydırma arabelleğini koru (Bash'te `<Ctrl l>` tuşlarına basmakla eşdeğerdir):

`clear -x`

- Temizlenecek terminalin türünü belirt (varsayılan olarak `$TERM` ortam değişkeninin değeri kullanılır):

`clear -T {{terminal_türü}}`

- `clear` tarafından kullanılan `ncurses` sürümünü görüntüle:

`clear -V`
