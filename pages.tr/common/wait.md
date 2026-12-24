# wait

> Devam etmeden önce bir sürecin tamamlanmasını bekle.
> Ayrıca bakınız: `ps`, `waitpid`.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-wait>.

- Süreç kimliği verilen bir sürecin bitmesini bekle ve çıkış durumunu döndür:

`wait {{süreç_kimliği}}`

- Çağıran kabuğun bildiği tüm süreçlerin bitmesini bekle:

`wait`

- Süreçlerden birinin bitmesini bekle:

`wait -n`

- Süreçlerden birinin bitmesini bekle ve PID'sini bir değişkende sakla:

`wait -n -p {{değişken}}`

- Bir işin bitmesini bekle (iş numarasını bulmak için `jobs` çalıştır):

`wait %{{iş_numarası}}`

- Yardımı görüntüle:

`wait --help`
