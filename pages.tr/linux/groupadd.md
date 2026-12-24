# groupadd

> Sisteme kullanıcı grupları ekle.
> Ayrıca bakınız: `groups`, `groupdel`, `groupmod`.
> Daha fazla bilgi için: <https://manned.org/groupadd>.

- Yeni bir grup oluştur:

`sudo groupadd {{grup_adı}}`

- Yeni bir sistem grubu oluştur:

`sudo groupadd {{[-r|--system]}} {{grup_adı}}`

- Belirtilen grup kimliğiyle yeni bir grup oluştur:

`sudo groupadd {{[-g|--gid]}} {{grup_kimliği}} {{grup_adı}}`
