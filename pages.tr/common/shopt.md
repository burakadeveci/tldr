# shopt

> Bash kabuk seçeneklerini yönet: Bash kabuğuna özgü davranışı denetleyen değişkenler (`$BASHOPTS` içinde saklanır).
> Genel POSIX kabuk değişkenleri (`$SHELLOPTS` içinde saklanır) ise `set` komutuyla yönetilir.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#The-Shopt-Builtin>.

- Ayarlanabilir tüm seçenekleri ve ayarlı olup olmadıklarını listele:

`shopt`

- Bir seçeneği ayarla:

`shopt -s {{seçenek_adı}}`

- Genişletilmiş kabuk dosya adı eşleştirmesini (globbing) etkinleştir:

`shopt -s extglob`

- Bir seçeneğin ayarını kaldır:

`shopt -u {{seçenek_adı}}`

- Tüm seçeneklerin ve durumlarının listesini çalıştırılabilir `shopt` komutları biçiminde yazdır:

`shopt -p`

- Yardımı görüntüle:

`help shopt`
