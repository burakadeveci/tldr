# dircolors

> `$LS_COLORS` ortam değişkenini ayarlayan ve `ls`, `dir` gibi komutları biçimlendiren komutların çıktısını ver.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/dircolors-invocation.html>.

- Varsayılan renkleri kullanarak `$LS_COLORS` değişkenini ayarlayan komutların çıktısını ver:

`dircolors`

- Her dosya türünü `ls` içinde görüneceği renkle görüntüle:

`dircolors --print-ls-colors`

- Bir dosyadaki renkleri kullanarak `$LS_COLORS` değişkenini ayarlayan komutların çıktısını ver:

`dircolors {{yol/dosya}}`

- Bourne kabuğu için komutların çıktısını ver:

`dircolors {{[-b|--bourne-shell]}}`

- C kabuğu için komutların çıktısını ver:

`dircolors {{[-c|--c-shell]}}`

- Dosya türleri ve uzantıları için varsayılan renkleri görüntüle:

`dircolors {{[-p|--print-database]}}`
