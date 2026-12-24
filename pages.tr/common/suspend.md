# suspend

> Geçerli kabuğun çalışmasını askıya al.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-suspend>.

- Geçerli kabuğu askıya al (`su` gibi iç içe kabuklardayken kullanışlıdır):

`{{bash}} <Enter> suspend`

- `suspend` iç içe olmayan bir kabukta kullanıldıysa askıdan devam ettir (bunu ayrı bir terminalde çalıştır):

`pkill {{[-CONT|-SIGCONT]}} {{bash}}`

- Sistemin dışında kalmana yol açacak olsa bile askıya almayı zorla:

`suspend -f`
