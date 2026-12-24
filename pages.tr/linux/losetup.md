# losetup

> Döngü (loop) aygıtlarını kur ve yönet.
> Daha fazla bilgi için: <https://manned.org/losetup>.

- Döngü aygıtlarını ayrıntılı bilgileriyle listele:

`losetup {{[-a|--all]}}`

- Bir dosyayı belirtilen döngü aygıtına bağla:

`sudo losetup {{/dev/loop}} /{{yol/dosya}}`

- Bir dosyayı yeni bir boş döngü aygıtına bağla ve aygıtı bölümler için tara:

`sudo losetup --show {{[-P|--partscan]}} {{[-f|--find]}} /{{yol/dosya}}`

- Bir dosyayı salt okunur bir döngü aygıtına bağla:

`sudo losetup {{[-r|--read-only]}} {{/dev/loop}} /{{yol/dosya}}`

- Tüm döngü aygıtlarını ayır:

`sudo losetup {{[-D|--detach-all]}}`

- Belirtilen döngü aygıtını ayır:

`sudo losetup {{[-d|--detach]}} {{/dev/loop}}`
