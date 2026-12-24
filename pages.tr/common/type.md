# type

> Kabuğun çalıştıracağı komutun türünü görüntüle.
> Not: Örneklerin tümü POSIX uyumlu değildir.
> Ayrıca bakınız: `whereis`, `which`.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-type>.

- Bir komutun türünü görüntüle:

`type {{komut}}`

- Belirtilen çalıştırılabilir dosyayı içeren tüm konumları görüntüle (yalnızca Bash/fish/Zsh kabuklarında çalışır):

`type -a {{komut}}`

- Çalıştırılacak disk dosyasının adını görüntüle (yalnızca Bash/fish/Zsh kabuklarında çalışır):

`type -p {{komut}}`

- Belirli bir komutun türünü alias/keyword/function/builtin/file değerlerinden biri olarak görüntüle (yalnızca Bash/fish kabuklarında çalışır):

`type -t {{komut}}`
