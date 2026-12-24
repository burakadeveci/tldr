# getcap

> Belirtilen her dosyanın adını ve yeteneklerini (capabilities) görüntüle.
> Daha fazla bilgi için: <https://manned.org/getcap>.

- Verilen dosyaların yeteneklerini al:

`getcap {{yol/dosya1 yol/dosya2 ...}}`

- Verilen dizinlerin altındaki tüm dosyaların yeteneklerini özyinelemeli olarak al:

`getcap -r {{yol/dizin1 yol/dizin2 ...}}`

- Hiçbir yetenek ayarlanmamış olsa bile aranan tüm girdileri görüntüle:

`getcap -v {{yol/dosya1 yol/dosya2 ...}}`
