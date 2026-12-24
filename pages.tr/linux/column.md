# column

> `stdin`'i veya bir dosyayı birden fazla sütun halinde biçimlendir.
> Satırlardan önce sütunlar doldurulur; varsayılan ayırıcı boşluktur.
> Daha fazla bilgi için: <https://manned.org/column>.

- Bir komutun çıktısını 30 karakter genişliğinde bir ekran için biçimlendir:

`printf "header1 header2\nbar foo\n" | column {{[-c|--output-width]}} 30`

- Sütunları otomatik olarak ayır ve tablo biçiminde otomatik hizala:

`printf "header1 header2\nbar foo\n" | column {{[-t|--table]}}`

- `--table` seçeneği için sütun ayırıcı karakterini belirt (örn. CSV için ",") (varsayılan boşluktur):

`printf "header1,header2\nbar,foo\n" | column {{[-t|--table]}} {{[-s|--separator]}} {{,}}`

- Sütunları doldurmadan önce satırları doldur:

`printf "header1\nbar\nfoobar\n" | column {{[-c|--output-width]}} {{30}} {{[-x|--fillrows]}}`
