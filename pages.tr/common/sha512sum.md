# sha512sum

> SHA512 kriptografik sağlama toplamlarını hesapla.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html>.

- Bir veya daha fazla dosyanın SHA512 sağlama toplamını hesapla:

`sha512sum {{yol/dosya1 yol/dosya2 ...}}`

- SHA512 sağlama toplamlarının listesini hesapla ve bir dosyaya kaydet:

`sha512sum {{yol/dosya1 yol/dosya2 ...}} >{{yol/dosya.sha512}}`

- `stdin`'den bir SHA512 sağlama toplamı hesapla:

`{{komut}} | sha512sum`

- SHA512 sağlama toplamlarını ve dosya adlarını içeren bir dosyayı oku ve tüm dosyaların sağlama toplamlarının eşleştiğini doğrula:

`sha512sum {{[-c|--check]}} {{yol/dosya.sha512}}`

- Yalnızca eksik dosyalar için veya doğrulama başarısız olduğunda ileti göster:

`sha512sum {{[-c|--check]}} --quiet {{yol/dosya.sha512}}`

- Eksik dosyaları yok sayarak yalnızca doğrulama başarısız olduğunda ileti göster:

`sha512sum --ignore-missing {{[-c|--check]}} --quiet {{yol/dosya.sha512}}`

- Bir dosyanın bilinen SHA512 sağlama toplamını denetle:

`echo {{dosyanın_bilinen_sha512_sağlama_toplamı}} {{yol/dosya}} | sha512sum {{[-c|--check]}}`
