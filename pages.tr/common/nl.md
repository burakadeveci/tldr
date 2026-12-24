# nl

> Bir dosyadaki veya `stdin`'deki satırları numaralandır.
> Daha fazla bilgi için: <https://manned.org/nl.1p>.

- Bir dosyadaki boş olmayan satırları numaralandır:

`nl {{yol/dosya}}`

- `stdin`'den oku:

`{{komut}} | nl -`

- Boş satırlar dahil tüm ([a]ll) gövde ([b]ody) satırlarını numaralandır veya gövde satırlarını hiç numaralandırma ([n]ot):

`nl -b {{a|n}} {{yol/dosya}}`

- Yalnızca temel bir `regex` (BRE) deseniyle ([p]attern) eşleşen gövde ([b]ody) satırlarını numaralandır:

`nl -b p'FooBar[0-9]' {{yol/dosya}}`

- Satır numaralandırma için belirli bir artış miktarı ([i]ncrement) kullan:

`nl -i {{artış}} {{yol/dosya}}`

- Satır numarası biçimini sağa ([r]ight) veya sola ([l]eft) hizalı, baştaki sıfırları koruyarak ([z]eros) veya korumadan ([n]ot) belirt:

`nl -n {{rz|ln|rn}}`

- Satır numarasının genişliğini ([w]idth) belirt (varsayılan 6):

`nl -w {{sütun_genişliği}} {{yol/dosya}}`

- Satır numaralarını satırlardan ayırmak ([s]eparate) için belirli bir dize kullan (varsayılan `TAB`):

`nl -s {{ayırıcı}} {{yol/dosya}}`
