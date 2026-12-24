# findmnt

> Dosya sistemini bul.
> Daha fazla bilgi için: <https://manned.org/findmnt>.

- Bağlanmış tüm dosya sistemlerini listele:

`findmnt`

- Bir aygıtı ara:

`findmnt {{/dev/sdb1}}`

- Bir bağlama noktasını ara:

`findmnt {{/}}`

- Belirli türdeki dosya sistemlerini bul:

`findmnt {{[-t|--types]}} {{ext4,virtiofs,btrfs,...}}`

- Belirli bir etikete sahip dosya sistemlerini bul:

`findmnt LABEL={{BigStorage}}`

- Bağlama tablosunun içeriğini ayrıntılı olarak denetle ve `/etc/fstab` dosyasını doğrula:

`findmnt {{[-x|--verify]}} --verbose`
