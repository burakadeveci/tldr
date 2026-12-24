# ulimit

> Kullanıcı süreçleri için kaynak sınırlarını al ve ayarla.
> Bu bir kabuk yerleşiğidir, dolayısıyla kabuktan bağımsız değildir.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-ulimit>.

- Tüm kullanıcı sınırlarının özelliklerini al:

`ulimit -a`

- Aynı anda açık olabilecek dosya sayısının katı (hard) sınırını al:

`ulimit -H -n`

- Aynı anda açık olabilecek dosya sayısının esnek (soft) sınırını al:

`ulimit -S -n`

- Kullanıcı başına en yüksek süreç sınırını ayarla:

`ulimit -u {{30}}`

- Belirtilen kaynağın sınırlarını kaldır:

`ulimit -{{c|f|s|...}} unlimited`

- Yardımı görüntüle (yalnızca Bash):

`help ulimit`
