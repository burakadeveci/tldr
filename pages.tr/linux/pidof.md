# pidof

> Bir sürecin kimliğini adını kullanarak al.
> Ayrıca bakınız: `pgrep`.
> Daha fazla bilgi için: <https://manned.org/pidof>.

- Verilen ada sahip tüm süreç kimliklerini listele:

`pidof {{bash}}`

- Verilen ada sahip tek bir süreç kimliğini listele:

`pidof -s {{bash}}`

- Verilen ada sahip betikler dahil süreç kimliklerini listele:

`pidof -x {{betik.py}}`

- Verilen ada sahip tüm süreçleri sonlandır:

`kill $(pidof {{ad}})`
