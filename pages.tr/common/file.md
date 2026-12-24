# file

> Dosya türünü belirle.
> Ayrıca bakınız: `stat`.
> Daha fazla bilgi için: <https://manned.org/file>.

- Belirtilen dosyanın türünün açıklamasını ver:

`file {{yol/dosya}}`

- Dosya yolunu yazdırma:

`file {{[-b|--brief]}} {{yol/dosya}}`

- Sıkıştırılmış bir dosyanın içine bak ve içindeki dosya tür(ler)ini belirle:

`file {{[-z|--uncompress]}} {{yol/dosya.zip}}`

- `file` komutunun özel dosyalarla veya aygıt dosyalarıyla çalışmasına izin ver:

`file {{[-s|--special-files]}} {{yol/dosya}}`

- İlk dosya türü eşleşmesinde durma; dosyanın sonuna kadar devam et:

`file {{[-k|--keep-going]}} {{yol/dosya}}`

- Bir dosyanın MIME kodlama türünü belirle:

`file {{[-i|--mime]}} {{yol/dosya}}`
