# pgrep

> Süreçleri ada göre bul.
> Daha fazla bilgi için: <https://keith.github.io/xcode-man-pages/pgrep.1.html>.

- Komut dizesi eşleşen çalışan tüm süreçlerin PID'lerini döndür:

`pgrep {{süreç_adı}}`

- PID'ye ek olarak süreç adını da yazdır ([l]ong, uzun çıktı):

`pgrep -l {{süreç_adı}}`

- Süreçleri yalnızca süreç adıyla değil, tam ([f]ull) argüman listesiyle eşleştir:

`pgrep -f "{{süreç_adı}} {{parametre}}"`

- Her eşleşme için PID'yi tam ([f]ull) argüman listesiyle ([l]ist) birlikte yazdır:

`pgrep -fl "{{süreç_adı}}"`

- Belirtilen kullanıcının ([u]ser) çalıştırdığı süreçleri ara (etkin UID):

`pgrep -u {{kullanıcı_adı}} {{süreç_adı}}`

- Yalnızca en yeni ([n]ewest, en son başlatılan) eşleşen süreci seç:

`pgrep -n {{süreç_adı}}`
