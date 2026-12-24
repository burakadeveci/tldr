# coredumpctl

> Kaydedilmiş bellek dökümlerini (core dump) ve üst verilerini al ve işle.
> Daha fazla bilgi için: <https://www.freedesktop.org/software/systemd/man/latest/coredumpctl.html>.

- Yakalanan tüm bellek dökümlerini listele:

`coredumpctl`

- Bir programın yakalanan bellek dökümlerini listele:

`coredumpctl list {{program_adı}}`

- Bellek dökümlerini belirli bir sinyale göre filtrele:

`coredumpctl list COREDUMP_SIGNAL={{1..64}}`

- PID'si verilen bir programla eşleşen bellek dökümleri hakkında bilgi göster:

`coredumpctl info {{süreç_kimliği}}`

- Son bellek dökümünü kullanarak hata ayıklayıcıyı çalıştır:

`coredumpctl debug`

- Bir programın son bellek dökümünü kullanarak hata ayıklayıcıyı çalıştır:

`coredumpctl debug {{program_adı}}`

- Bir programın son bellek dökümünü bir dosyaya çıkar:

`coredumpctl dump {{program_adı}} {{[-o|--output]}} {{yol/dosya}}`

- `gdb` kullanırken debuginfod ve sayfalama istemlerini atla, ardından geri izlemeyi (backtrace) yazdır:

`coredumpctl debug {{[-A|--debugger-arguments]}} "-iex 'set debuginfod enabled on' -iex 'set pagination off' -ex bt"`
