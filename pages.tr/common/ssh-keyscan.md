# ssh-keyscan

> Uzak ana bilgisayarların açık SSH anahtarlarını al.
> Daha fazla bilgi için: <https://man.openbsd.org/ssh-keyscan>.

- Uzak bir ana bilgisayarın tüm açık SSH anahtarlarını al:

`ssh-keyscan {{ana_bilgisayar_adı}}`

- Belirli bir portu dinleyen uzak bir ana bilgisayarın tüm açık SSH anahtarlarını al:

`ssh-keyscan -p {{port}} {{ana_bilgisayar_adı}}`

- Uzak bir ana bilgisayarın belirli türlerdeki açık SSH anahtarlarını al:

`ssh-keyscan -t {{rsa,ecdsa,ed25519}} {{ana_bilgisayar_adı}}`

- SSH known_hosts dosyasını verilen bir ana bilgisayarın parmak iziyle elle güncelle:

`ssh-keyscan -H {{ana_bilgisayar_adı}} >>~/.ssh/known_hosts`
