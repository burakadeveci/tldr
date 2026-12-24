# expr

> İfadeleri değerlendir ve dizeleri işle.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/expr-invocation.html>.

- Belirli bir dizenin uzunluğunu al:

`expr length "{{dize}}"`

- Bir dizenin belirli uzunluktaki alt dizesini al:

`expr substr "{{dize}}" {{başlangıç}} {{uzunluk}}`

- Belirli bir alt dizeyi baştan sabitlenmiş (anchored) bir desenle eşleştir:

`expr match "{{dize}}" '{{desen}}'`

- Bir dizede, belirli bir kümedeki karakterlerden ilkinin konumunu al:

`expr index "{{dize}}" "{{karakterler}}"`

- Belirli bir matematiksel ifadeyi hesapla:

`expr {{ifade1}} {{+|-|*|/|%}} {{ifade2}}`

- Değeri sıfırdan farklıysa ve boş değilse ilk ifadeyi, aksi halde ikincisini al:

`expr {{ifade1}} \| {{ifade2}}`

- Her iki ifade de sıfırdan farklıysa ve boş değilse ilk ifadeyi, aksi halde sıfırı al:

`expr {{ifade1}} \& {{ifade2}}`
