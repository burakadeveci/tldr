# wipefs

> Bir aygıttan dosya sistemi, RAID veya bölüm tablosu imzalarını sil.
> Daha fazla bilgi için: <https://manned.org/wipefs>.

- Belirtilen aygıtın imzalarını görüntüle:

`sudo wipefs {{/dev/sdX}}`

- Belirli bir aygıttaki tüm imza türlerini, bölümlerin içine inmeden sil:

`sudo wipefs {{[-a|--all]}} {{/dev/sdX}}`

- Bir `glob` deseni kullanarak aygıttaki ve bölümlerindeki tüm imza türlerini sil:

`sudo wipefs {{[-a|--all]}} {{/dev/sdX}}*`

- Bir aygıttaki tüm imza türlerinin silinmesini, aygıtı gerçekten değiştirmeden benzet:

`sudo wipefs {{[-a|--all]}} {{[-n|--no-act]}} {{/dev/sdX}}`

- Dosya sistemi bağlı olsa bile silmeye zorla:

`sudo wipefs {{[-a|--all]}} {{[-f|--force]}} {{/dev/sdX}}`
