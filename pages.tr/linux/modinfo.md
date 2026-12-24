# modinfo

> Bir Linux çekirdek modülü hakkındaki bilgileri çıkar.
> Ayrıca bakınız: `kmod`.
> Daha fazla bilgi için: <https://manned.org/modinfo>.

- Bir çekirdek modülünün tüm özniteliklerini listele:

`modinfo {{çekirdek_modülü}}`

- Yalnızca belirtilen özniteliği listele:

`modinfo {{[-F|--field]}} {{author|description|license|parm|filename|version|...}} {{çekirdek_modülü}}`
