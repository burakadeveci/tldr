# whereis

> Bir komutun ikili dosyasını, kaynak dosyalarını ve kılavuz sayfası dosyalarını bul.
> Ayrıca bakınız: `which`, `whatis`, `type`.
> Daha fazla bilgi için: <https://manned.org/whereis>.

- SSH için ikili dosyayı, kaynağı ve kılavuz sayfalarını bul:

`whereis {{ssh}}`

- ls için ikili dosyayı ([b]inary) ve kılavuz sayfalarını ([m]an) bul:

`whereis -bm {{ls}}`

- gcc'nin kaynağını ([s]ource) ve Git'in kılavuz sayfalarını ([m]an) bul:

`whereis -s {{gcc}} -m {{git}}`

- gcc'nin ikili dosyalarını ([b]inary) yalnızca `/usr/bin/` içinde bul:

`whereis -b -B {{/usr/bin/}} -f {{gcc}}`

- Olağan dışı ([u]nusual) ikili dosyaları bul (sistemde birden fazla ya da hiç ikili dosyası olmayanlar):

`whereis -u *`

- Olağan dışı ([u]nusual) kılavuz ([m]anual) girdileri olan ikili dosyaları bul (birden fazla ya da hiç kılavuzu kurulu olmayanlar):

`whereis -u -m *`
