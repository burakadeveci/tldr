# lspci

> Tüm PCI aygıtlarını listele.
> Daha fazla bilgi için: <https://manned.org/lspci>.

- Aygıtların kısa bir listesini göster:

`lspci`

- Ayrıntılı ([v]erbose) bilgi görüntüle (Not: ayrıntı düzeyini artırmak için `-v` bayrağı tekrarlanabilir):

`lspci -v`

- Her aygıtı yöneten çekirdek ([k]ernel) sürücülerini ve modüllerini görüntüle:

`lspci -k`

- Belirli bir aygıtı seç ([s]elect):

`lspci -s {{00:18.3}}`

- Bilgileri makine tarafından ([m]achine) okunabilir bir biçimde dök:

`lspci -vm`

- PCI üretici ve aygıt kodlarını hem sayı ([n]umber) hem de ad ([n]ame) olarak göster:

`lspci -nn`
