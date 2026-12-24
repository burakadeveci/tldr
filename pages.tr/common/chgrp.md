# chgrp

> Dosyaların ve dizinlerin grup sahipliğini değiştir.
> Ayrıca bakınız: `chown`.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/chgrp-invocation.html>.

- Bir dosyanın/dizinin sahibi olan grubu değiştir:

`chgrp {{grup}} {{yol/dosya_veya_dizin}}`

- Bir dizinin ve içeriğinin sahibi olan grubu özyinelemeli olarak değiştir:

`chgrp {{[-R|--recursive]}} {{grup}} {{yol/dizin}}`

- Bir sembolik bağlantının sahibi olan grubu değiştir:

`chgrp {{[-h|--no-dereference]}} {{grup}} {{yol/sembolik_bağlantı}}`

- Bir dosyanın/dizinin sahibi olan grubu bir referans dosyasıyla aynı olacak şekilde değiştir:

`chgrp --reference {{yol/referans_dosyası}} {{yol/dosya_veya_dizin}}`
