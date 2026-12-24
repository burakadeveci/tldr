# lslocks

> Yerel sistem kilitlerini listele.
> Daha fazla bilgi için: <https://manned.org/lslocks>.

- Tüm yerel sistem kilitlerini listele:

`lslocks`

- Kilitleri tanımlanan sütun başlıklarıyla listele:

`lslocks {{[-o|--output]}} {{PID,COMMAND,PATH,...}}`

- Kilitleri ham çıktı (sütunsuz) üreterek ve sütun başlıkları olmadan listele:

`lslocks {{[-r|--raw]}} {{[-n|--noheadings]}}`

- Kilitleri verilen PID'ye göre listele:

`lslocks {{[-p|--pid]}} {{süreç_kimliği}}`

- Kilitleri `stdout`'a JSON çıktısıyla listele:

`lslocks {{[-J|--json]}}`
