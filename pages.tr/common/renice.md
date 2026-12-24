# renice

> Çalışan süreçlerin zamanlama önceliğini (niceness) değiştir.
> Niceness değerleri -20 (süreç için en elverişli) ile 19 (süreç için en az elverişli) arasındadır.
> Ayrıca bakınız: `nice`.
> Daha fazla bilgi için: <https://manned.org/renice.1p>.

- Çalışan bir sürecin ([p]rocess) önceliğini artır/azalt:

`renice -n {{3}} -p {{süreç_kimliği}}`

- Bir kullanıcıya ([u]ser) ait tüm süreçlerin önceliğini artır/azalt:

`renice -n {{-4}} -u {{kullanıcı_kimliği|kullanıcı_adı}}`

- Bir süreç grubuna ([g]roup) ait tüm süreçlerin önceliğini artır/azalt:

`renice -n {{5}} -g {{süreç_grubu}}`
