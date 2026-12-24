# disown

> Alt süreçlerin bağlı oldukları kabuk kapandıktan sonra da yaşamasına izin ver.
> Ayrıca bakınız: `jobs`.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-disown>.

- Geçerli işi kabuktan ayır:

`disown`

- Belirli bir işi kabuktan ayır (iş numarasını bulmak için `jobs` çalıştır):

`disown %{{iş_numarası}}`

- Tüm işleri kabuktan ayır (yalnızca Bash):

`disown -a`

- İşi tut (kabuktan ayırma), ancak kabuk kapanırken `SIGHUP` almayacak şekilde işaretle (yalnızca Bash):

`disown -h %{{iş_numarası}}`
