# ssh-agent

> Bir SSH aracısı (SSH Agent) süreci başlat.
> Not: Bir SSH aracısı, SSH anahtarlarını silinene veya süreç sonlandırılana kadar bellekte şifresi çözülmüş halde tutar.
> Ayrıca bakınız: `ssh-add`.
> Daha fazla bilgi için: <https://man.openbsd.org/ssh-agent>.

- Geçerli kabuk için bir SSH aracısı başlat:

`eval $(ssh-agent)`

- Şu anda çalışan aracıyı sonlandır:

`ssh-agent -k`
