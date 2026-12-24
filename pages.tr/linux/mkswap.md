# mkswap

> Bir aygıtta veya bir dosyada Linux takas (swap) alanı kur.
> Not: `yol/dosya` normal bir dosyayı ya da bir takas bölümünü gösterebilir.
> Daha fazla bilgi için: <https://manned.org/mkswap>.

- Belirtilen takas alanını kur:

`sudo mkswap {{yol/dosya}}`

- Takas alanını oluşturmadan önce bölümü bozuk bloklar açısından denetle:

`sudo mkswap {{[-c|--check]}} {{yol/dosya}}`

- Bölüm için bir etiket belirt (`swapon` komutunun etiketi kullanabilmesi için):

`sudo mkswap {{[-L|--label]}} {{etiket}} {{/dev/sdXY}}`

- Belirtilen UUID'yi kullan:

`sudo mkswap {{[-U|--uuid]}} {{clear|random|time|uuid_değeri}}`

- Bir takas dosyası kur (btrfs için bunun yerine `tldr btrfs filesystem` sayfasına bak):

`sudo mkswap {{[-s|--size]}} {{dosya_boyutu}} {{[-F|--file]}} {{yol/takas_dosyası}}`
