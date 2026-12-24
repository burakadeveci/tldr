# zsh

> Z SHell, Bash ile uyumlu bir komut satırı yorumlayıcısı.
> Ayrıca bakınız: `bash`, `!`, `^`.
> Daha fazla bilgi için: <https://zsh.sourceforge.io/Doc/Release/Invocation.html#Invocation>.

- Etkileşimli bir kabuk oturumu başlat:

`zsh`

- Belirtilen komutları ([c]ommand) çalıştır:

`zsh -c "{{echo 'zsh çalıştırıldı'}}"`

- Belirtilen betiği çalıştır:

`zsh {{yol/betik.zsh}}`

- Belirtilen betiği çalıştırmadan söz dizimi hataları açısından denetle:

`zsh {{[-n|--no-exec]}} {{yol/betik.zsh}}`

- Belirtilen komutları `stdin`'den çalıştır:

`{{echo "echo 'zsh çalıştırıldı'"}} | zsh`

- Belirtilen betiği, betikteki her komutu çalıştırmadan önce yazdırarak çalıştır:

`zsh {{[-x|--xtrace]}} {{yol/betik.zsh}}`

- Her komutu çalıştırmadan önce yazdıran ayrıntılı modda etkileşimli bir kabuk oturumu başlat:

`zsh {{[-v|--verbose]}}`

- Zsh'yi kullanıcı düzeyindeki yapılandırmayı (örneğin `~/.zshrc`) yüklemeden başlat:

`zsh {{[-f|--no-rcs]}}`
