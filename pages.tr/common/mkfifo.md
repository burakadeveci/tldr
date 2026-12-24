# mkfifo

> İlk giren ilk çıkar (FIFO, First In First Out) olarak da bilinen adlandırılmış boru hatları oluştur.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/mkfifo-invocation.html>.

- Verilen yolda bir adlandırılmış boru hattı oluştur:

`mkfifo {{yol/boru_hattı}}`

- Bir adlandırılmış boru hattı üzerinden veri gönder ve komutu arka plana al:

`echo "{{Merhaba Dünya}}" >{{yol/boru_hattı}} &`

- Bir adlandırılmış boru hattı üzerinden veri al:

`cat {{yol/boru_hattı}}`

- Terminal oturumunu gerçek zamanlı olarak paylaş:

`mkfifo {{yol/boru_hattı}}; script {{[-f|--flush]}} {{yol/boru_hattı}}`
