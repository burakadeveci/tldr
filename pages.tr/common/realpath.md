# realpath

> Bir dosya veya dizin için çözümlenmiş mutlak yolu görüntüle.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/realpath-invocation.html>.

- Bir dosya veya dizinin mutlak yolunu görüntüle:

`realpath {{yol/dosya_veya_dizin}}`

- Tüm yol bileşenlerinin var olmasını zorunlu kıl:

`realpath {{[-e|--canonicalize-existing]}} {{yol/dosya_veya_dizin}}`

- `..` bileşenlerini sembolik bağlantılardan önce çözümle:

`realpath {{[-L|--logical]}} {{yol/dosya_veya_dizin}}`

- Sembolik bağlantıların çözülmesini devre dışı bırak:

`realpath {{[-s|--no-symlinks]}} {{yol/dosya_veya_dizin}}`

- Hata mesajlarını gizle:

`realpath {{[-q|--quiet]}} {{yol/dosya_veya_dizin}}`
