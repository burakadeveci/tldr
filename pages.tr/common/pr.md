# pr

> Dosyaları yazdırma için sayfalara veya sütunlara böl.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/pr-invocation.html>.

- Birden fazla dosyayı varsayılan üst bilgi ve alt bilgiyle yazdır:

`pr {{yol/dosya1 yol/dosya2 ...}}`

- Ortalanmış özel bir üst bilgiyle yazdır:

`pr {{[-h|--header]}} "{{üst_bilgi}}" {{yol/dosya1 yol/dosya2 ...}}`

- Numaralandırılmış satırlarla ve özel bir tarih biçimiyle yazdır:

`pr {{[-n|--number-lines]}} {{[-D|--date-format]}} "{{biçim}}" {{yol/dosya1 yol/dosya2 ...}}`

- Tüm dosyaları, her biri bir sütunda olacak şekilde, üst bilgi veya alt bilgi olmadan birlikte yazdır:

`pr {{[-m|--merge]}} {{[-T|--omit-pagination]}} {{yol/dosya1 yol/dosya2 ...}}`

- Belirli bir sayfa uzunluğuyla (üst bilgi ve alt bilgi dahil) 2. sayfadan 5. sayfaya kadar yazdır:

`pr +2:5 {{[-l|--length]}} {{sayfa_uzunluğu}} {{yol/dosya1 yol/dosya2 ...}}`

- Her satır için bir girintiyle ve taşan kısmı kesen özel bir sayfa genişliğiyle yazdır:

`pr {{[-o|--indent]}} {{girinti}} {{[-W|--page-width]}} {{genişlik}} {{yol/dosya1 yol/dosya2 ...}}`
