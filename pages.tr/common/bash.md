# bash

> Bourne-Again SHell, `sh` ile uyumlu bir komut satırı yorumlayıcısı.
> Ayrıca bakınız: `zsh`, `!`.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#Invoking-Bash>.

- Etkileşimli bir kabuk oturumu başlat:

`bash`

- Başlangıç yapılandırmalarını yüklemeden etkileşimli bir kabuk oturumu başlat:

`bash --norc`

- Belirtilen komutları ([c]ommand) çalıştır:

`bash -c "{{echo 'bash çalıştırıldı'}}"`

- Belirtilen betiği çalıştır:

`bash {{yol/betik.sh}}`

- Belirtilen betiği, her komutu çalıştırmadan önce yazdırarak çalıştır (e[x]ecute):

`bash -x {{yol/betik.sh}}`

- Belirtilen betiği çalıştır ve ilk hatada ([e]rror) dur:

`bash -e {{yol/betik.sh}}`

- Belirtilen komutları `stdin`'den çalıştır:

`{{echo "echo 'bash çalıştırıldı'"}} | bash`

- Kısıtlı ([r]estricted) bir kabuk oturumu başlat:

`bash {{[-r|--restricted]}}`
