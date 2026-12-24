# set

> Kabuk seçeneklerini aç/kapat veya konumsal parametrelerin değerlerini ayarla.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#The-Set-Builtin>.

- Kabuk değişkenlerinin adlarını ve değerlerini görüntüle:

`set`

- Yeni tanımlanan değişkenleri alt süreçlere aktar:

`set -a`

- İşler bittiğinde `stderr`'e biçimlendirilmiş mesajlar yaz:

`set -b`

- Komut satırında metni `vi` benzeri tuş atamalarıyla (örn. `yy`) yaz ve düzenle:

`set -o vi`

- Varsayılan (`emacs`) moda dön:

`set -o emacs`

- Tüm modları listele:

`set -o`

- (Bazı) komutlar başarısız olduğunda kabuktan çık:

`set -e`

- Tüm kabuk parametrelerini sıfırla ve yenilerini ata:

`set -- {{argüman1 argüman2 ...}}`
