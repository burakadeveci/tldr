# gpg

> GNU Privacy Guard, bir OpenPGP şifreleme ve imzalama aracı.
> Ayrıca bakınız: `sq`.
> Daha fazla bilgi için: <https://gnupg.org/documentation/manuals/gnupg/Invoking-GPG.html>.

- Etkileşimli olarak bir GPG açık ve özel anahtarı oluştur:

`gpg {{[--full-gen-key|--full-generate-key]}}`

- Açık anahtar halkasındaki tüm anahtarları listele:

`gpg {{[-k|--list-keys]}}`

- `doc.txt` dosyasını şifrelemeden imzala (çıktıyı `doc.txt.asc` dosyasına yazar):

`gpg --clearsign {{doc.txt}}`

- `doc.txt` dosyasını `alice@example.com` ve `bob@example.com` için şifrele ve imzala (çıktı `doc.txt.gpg` dosyasına yazılır):

`gpg {{[-es|--encrypt --sign]}} {{[-r|--recipient]}} {{alice@example.com}} {{[-r|--recipient]}} {{bob@example.com}} {{doc.txt}}`

- `doc.txt` dosyasını yalnızca bir parola ile şifrele (çıktı `doc.txt.gpg` dosyasına yazılır):

`gpg {{[-c|--symmetric]}} {{doc.txt}}`

- `doc.txt.gpg` dosyasının şifresini çöz (çıktı `stdout`'a yazılır):

`gpg {{[-d|--decrypt]}} {{doc.txt.gpg}}`

- Anahtar halkasında henüz yoksa WKD'den (Web Key Directory) bir açık anahtarı içe aktar:

`gpg --locate-keys {{alice@example.com}}`

- `alice@example.com` için açık/özel anahtarı dışa aktar (çıktı `stdout`'a yazılır):

`gpg {{--export|--export-secret-keys}} {{[-a|--armor]}} {{alice@example.com}}`
