# sshfs

> SSH tabanlı dosya sistemi istemcisi.
> Daha fazla bilgi için: <https://github.com/libfuse/sshfs/blob/master/sshfs.rst>.

- Uzak dizini bağla:

`sshfs {{kullanıcı_adı}}@{{uzak_ana_bilgisayar}}:{{yol/uzak_dizin}} {{yol/bağlama_noktası}}`

- Uzak dizinin bağlantısını kaldır:

`umount {{yol/bağlama_noktası}}`

- Belirli bir port kullanan sunucudan uzak dizini bağla:

`sshfs {{kullanıcı_adı}}@{{uzak_ana_bilgisayar}}:{{yol/uzak_dizin}} -p {{2222}} {{yol/bağlama_noktası}}`

- Sıkıştırma kullan:

`sshfs {{kullanıcı_adı}}@{{uzak_ana_bilgisayar}}:{{yol/uzak_dizin}} -C {{yol/bağlama_noktası}}`

- Sembolik bağlantıları takip et:

`sshfs -o follow_symlinks {{kullanıcı_adı}}@{{uzak_ana_bilgisayar}}:{{yol/uzak_dizin}} {{yol/bağlama_noktası}}`
