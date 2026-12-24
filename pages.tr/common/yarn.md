# yarn

> JavaScript ve Node.js için alternatif paket yöneticisi.
> Daha fazla bilgi için: <https://yarnpkg.com/cli>.

- Bir modülü genel (global) olarak kur:

`yarn global add {{modül_adı}}`

- `package.json` dosyasında belirtilen tüm bağımlılıkları kur (`install` isteğe bağlıdır):

`yarn install`

- Bir modülü kur ve `package.json` dosyasına bağımlılık olarak kaydet (geliştirme bağımlılığı olarak kaydetmek için `--dev` ekle):

`yarn add {{modül_adı}}@{{sürüm}}`

- Bir modülü kaldır ve `package.json` dosyasından sil:

`yarn remove {{modül_adı}}`

- Etkileşimli olarak bir `package.json` dosyası oluştur:

`yarn init`

- Bir modülün bağımlılık olup olmadığını belirle ve ona bağımlı olan diğer modülleri listele:

`yarn why {{modül_adı}}`
