# break

> Bir `for`, `while`, `until` veya `select` döngüsünden çık.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-break>.

- Tek bir döngüden çık:

`while :; do break; done`

- İç içe döngülerden çık:

`while :; do while :; do break 2; done; done`
