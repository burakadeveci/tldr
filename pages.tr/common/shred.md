# shred

> Verileri güvenli biçimde silmek için dosyaların üzerine yaz.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/shred-invocation.html>.

- Bir dosyanın üzerine yaz:

`shred {{yol/dosya}}`

- Bir dosyanın üzerine yaz ve ilerlemeyi ekranda göster:

`shred {{[-v|--verbose]}} {{yol/dosya}}`

- Bir dosyanın üzerine yaz ve rastgele veri yerine sıfırlar bırak:

`shred {{[-z|--zero]}} {{yol/dosya}}`

- Bir dosyanın üzerine belirli sayıda kez yaz:

`shred {{[-n|--iterations]}} {{25}} {{yol/dosya}}`

- Bir dosyanın üzerine yaz ve dosyayı sil:

`shred {{[-u|--remove]}} {{yol/dosya}}`

- Bir dosyanın üzerine 100 kez yaz, son olarak bir kez de sıfırlarla yaz, üzerine yazdıktan sonra dosyayı sil ve ayrıntılı ilerlemeyi ekranda göster:

`shred {{[-vzu|--verbose --zero --remove]}} {{[-n|--iterations]}} 100 {{yol/dosya}}`

- Bir dosyanın üzerine belirli bir rastgele veri kaynağını kullanarak yaz:

`shred --random-source {{/dev/urandom}} {{yol/dosya}}`
