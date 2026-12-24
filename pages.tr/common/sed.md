# sed

> Metni betiklenebilir bir biçimde düzenle.
> Ayrıca bakınız: `awk`, `ed`.
> Daha fazla bilgi için: <https://manned.org/sed.1posix>.

- Tüm girdi satırlarındaki bütün `apple` (temel `regex`) eşleşmelerini `mango` (temel `regex`) ile değiştir ve sonucu `stdout`'a yazdır:

`{{komut}} | sed 's/apple/mango/g'`

- Belirtilen betik dosyasını ([f]ile) çalıştır ve sonucu `stdout`'a yazdır:

`{{komut}} | sed -f {{yol/betik.sed}}`

- Yalnızca ilk satırı `stdout`'a yazdır:

`{{komut}} | sed -n '1p'`
