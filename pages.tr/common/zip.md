# zip

> Dosyaları bir Zip arşivinde paketle ve sıkıştır (arşivle).
> Ayrıca bakınız: `unzip`.
> Daha fazla bilgi için: <https://manned.org/zip>.

- Belirtilen arşive dosyaları/dizinleri ekle:

`zip {{[-r|--recurse-paths]}} {{yol/sıkıştırılmış.zip}} {{yol/dosya_veya_dizin1 yol/dosya_veya_dizin2 ...}}`

- Belirtilen arşivden dosyaları/dizinleri sil:

`zip {{[-d|--delete]}} {{yol/sıkıştırılmış.zip}} {{yol/dosya_veya_dizin1 yol/dosya_veya_dizin2 ...}}`

- Dosyaları/dizinleri, belirtilenleri hariç tutarak arşivle:

`zip {{[-r|--recurse-paths]}} {{yol/sıkıştırılmış.zip}} {{yol/dosya_veya_dizin1 yol/dosya_veya_dizin2 ...}} {{[-x|--exclude]}} {{yol/hariç_tutulan_dosyalar_veya_dizinler}}`

- Dosyaları/dizinleri belirtilen sıkıştırma düzeyiyle arşivle (`0` - en düşük, `9` - en yüksek):

`zip {{[-r|--recurse-paths]}} -{{0..9}} {{yol/sıkıştırılmış.zip}} {{yol/dosya_veya_dizin1 yol/dosya_veya_dizin2 ...}}`

- Belirli bir parolayla şifrelenmiş bir arşiv oluştur:

`zip {{[-re|--recurse-paths --encrypt]}} {{yol/sıkıştırılmış.zip}} {{yol/dosya_veya_dizin1 yol/dosya_veya_dizin2 ...}}`

- Dosyaları/dizinleri çok parçalı bir Zip arşivi olarak arşivle (örneğin 3 GB'lık parçalar hâlinde):

`zip {{[-rs|--recurse-paths --split-size]}} {{3g}} {{yol/sıkıştırılmış.zip}} {{yol/dosya_veya_dizin1 yol/dosya_veya_dizin2 ...}}`

- Belirtilen arşivin içeriğini yazdır:

`zip {{[-sf|--show-files]}} {{yol/sıkıştırılmış.zip}}`
