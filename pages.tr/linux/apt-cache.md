# apt-cache

> Debian ve Ubuntu paket sorgulama aracı.
> Daha fazla bilgi için: <https://manned.org/apt-cache>.

- Geçerli kaynaklarında bir paket ara:

`apt-cache search {{sorgu}}`

- Bir paket hakkında bilgi göster:

`apt-cache show {{paket}}`

- Bir paketin kurulu ve güncel olup olmadığını göster:

`apt-cache policy {{paket}}`

- Bir paketin bağımlılıklarını göster:

`apt-cache depends {{paket}}`

- Belirli bir pakete bağımlı olan paketleri göster:

`apt-cache rdepends {{paket}}`
