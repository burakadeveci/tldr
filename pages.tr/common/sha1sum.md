# sha1sum

> SHA1 kriptografik sağlama toplamlarını hesapla.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/sha1sum-invocation.html>.

- Bir veya daha fazla dosyanın SHA1 sağlama toplamını hesapla:

`sha1sum {{yol/dosya1 yol/dosya2 ...}}`

- SHA1 sağlama toplamlarının listesini hesapla ve bir dosyaya kaydet:

`sha1sum {{yol/dosya1 yol/dosya2 ...}} >{{yol/dosya.sha1}}`

- `stdin`'den bir SHA1 sağlama toplamı hesapla:

`{{komut}} | sha1sum`

- SHA1 sağlama toplamlarını ve dosya adlarını içeren bir dosyayı oku ve tüm dosyaların sağlama toplamlarının eşleştiğini doğrula:

`sha1sum {{[-c|--check]}} {{yol/dosya.sha1}}`

- Yalnızca eksik dosyalar için veya doğrulama başarısız olduğunda ileti göster:

`sha1sum {{[-c|--check]}} --quiet {{yol/dosya.sha1}}`

- Eksik dosyaları yok sayarak yalnızca doğrulama başarısız olduğunda ileti göster:

`sha1sum --ignore-missing {{[-c|--check]}} --quiet {{yol/dosya.sha1}}`

- Bir dosyanın bilinen SHA1 sağlama toplamını denetle:

`echo {{dosyanın_bilinen_sha1_sağlama_toplamı}} {{yol/dosya}} | sha1sum {{[-c|--check]}}`
