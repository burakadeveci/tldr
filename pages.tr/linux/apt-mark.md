# apt-mark

> Kurulu paketlerin durumunu değiştirmek için bir araç.
> Daha fazla bilgi için: <https://manned.org/apt-mark>.

- Bir paketi otomatik olarak kurulmuş diye işaretle:

`sudo apt-mark auto {{paket}}`

- Bir paketi geçerli sürümünde tut ve güncellenmesini engelle:

`sudo apt-mark hold {{paket}}`

- Bir paketin yeniden güncellenmesine izin ver:

`sudo apt-mark unhold {{paket}}`

- Elle kurulmuş paketleri göster:

`apt-mark showmanual`

- Tutulan ve güncellenmeyen paketleri göster:

`apt-mark showhold`
