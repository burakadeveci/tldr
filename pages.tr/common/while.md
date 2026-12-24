# while

> Dönüş değeri sıfır kaldığı sürece yinelenen basit kabuk döngüsü.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-while>.

- `stdin`'i oku ve her satır için bir işlem yap:

`while read line; do {{echo "$line"}}; done`

- Bir komutu sonsuza kadar saniyede bir kez çalıştır:

`while :; do {{komut}}; sleep 1; done`

- Bir komutu başarısız olana kadar çalıştır:

`while {{komut}}; do :; done`
