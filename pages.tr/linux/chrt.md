# chrt

> Bir sürecin gerçek zamanlı özniteliklerini yönet.
> Daha fazla bilgi için: <https://manned.org/chrt>.

- Bir sürecin özniteliklerini görüntüle:

`chrt {{[-p|--pid]}} {{süreç_kimliği}}`

- Bir sürecin tüm iş parçacıklarının özniteliklerini görüntüle:

`chrt {{[-a|--all-tasks]}} {{[-p|--pid]}} {{süreç_kimliği}}`

- `chrt` ile kullanılabilecek en küçük/en büyük öncelik değerlerini görüntüle:

`chrt {{[-m|--max]}}`

- Bir sürecin zamanlama önceliğini ayarla:

`chrt {{[-p|--pid]}} {{öncelik}} {{süreç_kimliği}}`

- Bir sürecin zamanlama ilkesini ayarla:

`chrt --{{deadline|idle|batch|rr|fifo|other}} {{[-p|--pid]}} {{öncelik}} {{süreç_kimliği}}`
