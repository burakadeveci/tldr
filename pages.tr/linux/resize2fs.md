# resize2fs

> Bir ext2, ext3 veya ext4 dosya sistemini yeniden boyutlandır.
> Altındaki bölümü yeniden boyutlandırmaz. Önce dosya sisteminin bağlantısının kesilmesi gerekebilir; ayrıntılar için man sayfasını oku.
> Daha fazla bilgi için: <https://manned.org/resize2fs>.

- Bir dosya sistemini otomatik olarak mümkün olan en büyük boyutuna getir:

`resize2fs {{/dev/sdXN}}`

- Dosya sistemini bir ilerleme çubuğu göstererek 40G boyutuna getir:

`resize2fs -p {{/dev/sdXN}} {{40G}}`

- Dosya sistemini mümkün olan en küçük boyutuna küçült:

`resize2fs -M {{/dev/sdXN}}`
