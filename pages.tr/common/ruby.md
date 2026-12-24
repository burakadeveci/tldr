# ruby

> Ruby programlama dili yorumlayıcısı.
> Ayrıca bakınız: `gem`, `bundler`, `rake`, `irb`, `ri`.
> Daha fazla bilgi için: <https://manned.org/ruby>.

- Bir Ruby betiğini çalıştır:

`ruby {{yol/betik.rb}}`

- Komut satırında tek bir Ruby komutu çalıştır:

`ruby -e "{{komut}}"`

- Belirtilen Ruby betiğini söz dizimi hataları açısından denetle:

`ruby -c {{yol/betik.rb}}`

- Yerleşik HTTP sunucusunu geçerli dizinde 8080 numaralı portta başlat:

`ruby -run -e httpd`

- Bir Ruby çalıştırılabilir dosyasını, bağımlı olduğu kütüphaneyi kurmadan yerel olarak çalıştır:

`ruby -I {{yol/kütüphane_klasörü}} -r {{kütüphane_require_adı}} {{yol/bin_klasörü/bin_adı}}`

- Sürümü görüntüle:

`ruby {{[-v|--version]}}`
