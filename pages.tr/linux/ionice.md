# ionice

> Bir programın G/Ç (I/O) zamanlama sınıfını ve önceliğini al veya ayarla.
> Zamanlama sınıfları: 1 (gerçek zamanlı), 2 (en iyi çaba), 3 (boşta).
> Öncelik düzeyleri: 0 (en yüksek) - 7 (en düşük).
> Daha fazla bilgi için: <https://manned.org/ionice>.

- Bir komutu verilen zamanlama sınıfı ve öncelikle çalıştır:

`ionice {{[-c|--class]}} {{1..3}} {{[-n|--classdata]}} {{0..7}} {{komut}}`

- Çalışan bir sürecin G/Ç zamanlama sınıfını belirli bir [p]id, [P]gid veya [u]id ile ayarla:

`ionice {{[-c|--class]}} {{1..3}} -{{p|P|u}} {{kimlik}}`

- Çalışan bir sürecin önceliğini ayarla ve bunun başarısız olmasını yok say (yetersiz yetkiler veya eski bir çekirdek sürümü yüzünden olabilir):

`ionice {{[-t|--ignore]}} {{[-n|--classdata]}} {{0..7}} {{[-p|--pid]}} {{süreç_kimliği}}`

- Çalışan bir sürecin G/Ç zamanlama sınıfını ve önceliğini yazdır:

`ionice {{[-p|--pid]}} {{süreç_kimliği}}`
