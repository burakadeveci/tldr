# lsblk

> Aygıtlar hakkındaki bilgileri listele.
> Daha fazla bilgi için: <https://manned.org/lsblk>.

- Tüm depolama aygıtlarını ağaç benzeri bir biçimde listele:

`lsblk`

- Boş aygıtları da listele:

`lsblk {{[-a|--all]}}`

- SIZE sütununu okunabilir biçim yerine bayt cinsinden yazdır:

`lsblk {{[-b|--bytes]}}`

- Dosya sistemleri hakkındaki bilgileri yazdır:

`lsblk {{[-f|--fs]}}`

- Ağaç biçimlendirmesi için ASCII karakterleri kullan:

`lsblk {{[-i|--ascii]}}`

- Blok aygıt topolojisi hakkındaki bilgileri yazdır:

`lsblk {{[-t|--topology]}}`

- Virgülle ayrılmış ana (major) aygıt numaraları listesiyle belirtilen aygıtları hariç tut:

`lsblk {{[-e|--exclude]}} {{1,7,...}}`

- Virgülle ayrılmış bir sütun listesi kullanarak çıktıya ek bilgi ekle (yalnızca belirtilen sütunları görüntülemek için `+` işaretini kaldır):

`lsblk {{[-o|--output]}} +{{NAME,ROTA,SERIAL,MODEL,TRAN,TYPE,SIZE,FSTYPE,MOUNTPOINT,...}}`
