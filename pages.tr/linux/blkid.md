# blkid

> Tanınan tüm bölümleri ve Universally Unique Identifier (UUID) değerlerini listele.
> Daha fazla bilgi için: <https://manned.org/blkid>.

- Tüm bölümleri listele:

`sudo blkid`

- Tüm bölümleri, geçerli bağlama noktaları dahil, kullanıcı dostu bir tabloda listele:

`sudo blkid {{[-o|--output]}} list`

- Yalnızca belirli bir etiketi (tag) yazdır:

`sudo blkid {{[-s|--match-tag]}} {{UUID|TYPE|LABEL|...}}`

- Belirli bir dosya sistemi türüne sahip aygıtları listele:

`sudo blkid {{[-t|--match-token]}} TYPE={{ext4}}`

- Bir bölümdeki dosya sisteminin UUID'sini al:

`sudo blkid {{[-s|--match-tag]}} UUID {{[-o|--output]}} value {{/dev/sdXY}}`
