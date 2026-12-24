# b2sum

> BLAKE2 kriptografik sağlama toplamlarını hesapla.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/b2sum-invocation.html>.

- Bir veya daha fazla dosyanın BLAKE2 sağlama toplamını hesapla:

`b2sum {{yol/dosya1 yol/dosya2 ...}}`

- BLAKE2 sağlama toplamlarının listesini hesapla ve bir dosyaya kaydet:

`b2sum {{yol/dosya1 yol/dosya2 ...}} >{{yol/dosya.b2}}`

- `stdin`'den bir BLAKE2 sağlama toplamı hesapla:

`{{komut}} | b2sum`

- BLAKE2 sağlama toplamlarını ve dosya adlarını içeren bir dosyayı oku ve tüm dosyaların sağlama toplamlarının eşleştiğini doğrula:

`b2sum {{[-c|--check]}} {{yol/dosya.b2}}`

- Yalnızca eksik dosyalar için veya doğrulama başarısız olduğunda ileti göster:

`b2sum {{[-c|--check]}} --quiet {{yol/dosya.b2}}`

- Eksik dosyaları yok sayarak yalnızca doğrulama başarısız olduğunda ileti göster:

`b2sum --ignore-missing {{[-c|--check]}} --quiet {{yol/dosya.b2}}`

- Bir dosyanın bilinen BLAKE2 sağlama toplamını denetle:

`echo {{dosyanın_bilinen_blake2_sağlama_toplamı}} {{yol/dosya}} | b2sum {{[-c|--check]}}`
