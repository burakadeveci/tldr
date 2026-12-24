# stty

> Bir terminal aygıtı arayüzünün seçeneklerini ayarla veya al.
> Ayrıca bakınız: `tput`.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/stty-invocation.html>.

- Geçerli terminal boyutunu görüntüle:

`stty size`

- Geçerli terminalin tüm ayarlarını görüntüle:

`stty {{[-a|--all]}}`

- Satır veya sütun sayısını ayarla:

`stty {{rows|cols}} {{sayı}}`

- Bir aygıtın gerçek aktarım hızını al:

`stty {{[-F|--file]}} {{yol/aygıt_dosyası}} speed`

- Tüm kipleri geçerli terminal için makul değerlere sıfırla:

`stty sane`

- Ham (raw) ve normal kip arasında geçiş yap:

`stty {{raw|cooked}}`

- Karakter yankısını kapat veya aç:

`stty {{-echo|echo}}`

- Yardımı görüntüle:

`stty --help`
