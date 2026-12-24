# gdb

> GNU hata ayıklayıcısı.
> Daha fazla bilgi için: <https://sourceware.org/gdb/current/onlinedocs/gdb#Invocation>.

- Bir çalıştırılabilir dosyada hata ayıkla:

`gdb {{yol/çalıştırılabilir_dosya}}`

- Bir süreci `gdb`'ye bağla:

`gdb {{[-p|--pid]}} {{süreç_kimliği}}`

- Bir çekirdek döküm (core) dosyasıyla hata ayıkla:

`gdb {{[-c|--core]}} {{yol/core}} {{yol/çalıştırılabilir_dosya}}`

- Başlangıçta belirtilen GDB komutlarını çalıştır:

`gdb {{[-ex|--eval-command]}} "{{komutlar}}" {{yol/çalıştırılabilir_dosya}}`

- `gdb`'yi başlat ve çalıştırılabilir dosyaya argümanlar geçir:

`gdb --args {{yol/çalıştırılabilir_dosya}} {{argüman1 argüman2 ...}}`

- `debuginfod` ve sayfalama istemlerini atla, ardından geri izlemeyi (backtrace) yazdır:

`gdb {{[-c|--core]}} {{yol/core}} {{yol/çalıştırılabilir_dosya}} -iex 'set debuginfod enabled on' -iex 'set pagination off' -ex bt`
