# apropos

> Kılavuz (man) sayfalarında adları ve açıklamaları ara.
> Ayrıca bakınız: `man`.
> Daha fazla bilgi için: <https://manned.org/apropos>.

- Bir `regex` kullanarak bir anahtar kelime ara:

`apropos {{regex}}`

- Çıktıyı terminal genişliğiyle sınırlamadan ara (uzun çıktı):

`apropos {{[-l|--long]}} {{regex}}`

- Verilen tüm `regex` ifadeleriyle eşleşen sayfaları ara:

`apropos {{regex_1}} {{[-a|--and]}} {{regex_2}} {{[-a|--and]}} {{regex_3}}`
