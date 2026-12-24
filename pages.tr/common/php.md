# php

> PHP komut satırı arayüzü.
> Daha fazla bilgi için: <https://www.php.net/manual/en/features.commandline.options.php>.

- Bir PHP betiğini ayrıştır ve çalıştır:

`php {{yol/dosya}}`

- Bir PHP betiğinin söz dizimini denetle ([l]int):

`php {{[-l|--syntax-check]}} {{yol/dosya}}`

- PHP'yi etkileşimli (inter[a]ctive) olarak çalıştır:

`php {{[-a|--interactive]}}`

- PHP kodu çalıştır (Notlar: `<? ?>` etiketlerini kullanma; çift tırnakları ters eğik çizgiyle kaçır):

`php {{[-r|--run]}} "{{kod}}"`

- Geçerli dizinde PHP'nin yerleşik web sunucusunu başlat:

`php {{[-S|--server]}} {{ana_bilgisayar}}:{{port}}`

- Kurulu PHP uzantılarını listele:

`php {{[-m|--modules]}}`

- Geçerli PHP yapılandırması hakkında bilgi görüntüle:

`php {{[-i|--info]}}`

- Belirli bir fonksiyon hakkında bilgi görüntüle:

`php {{[--rf|--rfunction]}} {{fonksiyon_adı}}`
