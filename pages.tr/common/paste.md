# paste

> Dosyaların satırlarını birleştir.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/paste-invocation.html>.

- Ayırıcı olarak `TAB` kullanarak tüm satırları tek bir satırda birleştir:

`paste {{[-s|--serial]}} {{yol/dosya}}`

- Belirtilen ayırıcıyı kullanarak tüm satırları tek bir satırda birleştir:

`paste {{[-s|--serial]}} {{[-d|--delimiters]}} {{ayırıcı}} {{yol/dosya}}`

- Ayırıcı olarak `TAB` kullanarak iki dosyayı, her biri kendi sütununda olacak şekilde yan yana birleştir:

`paste {{yol/dosya1}} {{yol/dosya2}}`

- Belirtilen ayırıcıyı kullanarak iki dosyayı, her biri kendi sütununda olacak şekilde yan yana birleştir:

`paste {{[-d|--delimiters]}} {{ayırıcı}} {{yol/dosya1}} {{yol/dosya2}}`

- İki dosyayı, satırları sırayla birer birer ekleyerek birleştir:

`paste {{[-d|--delimiters]}} '\n' {{yol/dosya1}} {{yol/dosya2}}`
