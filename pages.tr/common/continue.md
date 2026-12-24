# continue

> Bir `for`, `while`, `until` veya `select` döngüsünün sonraki yinelemesine geç.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-continue>.

- Sonraki yinelemeye geç:

`while :; do continue; {{echo "Buraya asla ulaşılmaz"}}; done`

- İç içe bir döngünün içinden sonraki yinelemeye geç:

`for i in {{{1..3}}}; do {{echo $i}}; while :; do continue 2; done; done`
