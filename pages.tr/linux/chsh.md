# chsh

> Kullanıcının oturum açma kabuğunu değiştir.
> `util-linux` paketinin bir parçasıdır.
> Daha fazla bilgi için: <https://manned.org/chsh>.

- Geçerli kullanıcı için belirli bir oturum açma kabuğunu etkileşimli olarak ayarla:

`chsh`

- Kullanılabilir kabukları listele:

`chsh {{[-l|--list-shells]}}`

- Geçerli kullanıcı için belirli bir oturum açma kabuğu ayarla:

`chsh {{[-s|--shell]}} {{yol/kabuk}}`

- Belirli bir kullanıcı için bir oturum açma kabuğu ayarla:

`sudo chsh {{[-s|--shell]}} {{yol/kabuk}} {{kullanıcı_adı}}`
