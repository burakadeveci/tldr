# sysctl

> Çekirdeğin çalışma zamanı değişkenlerini listele ve değiştir.
> Daha fazla bilgi için: <https://manned.org/sysctl.8>.

- Kullanılabilir tüm değişkenleri ve değerlerini göster:

`sysctl {{[-a|--all]}}`

- Değiştirilebilir bir çekirdek durum değişkenini ayarla:

`sysctl {{[-w|--write]}} {{bölüm.ayar}}={{değer}}`

- Şu anda açık olan dosya tanıtıcılarını al:

`sysctl fs.file-nr`

- Aynı anda açık olabilecek dosya sayısının sınırını al:

`sysctl fs.file-max`

- Herhangi bir çalışma zamanı değişkeninin değerini al:

`sysctl {{değişken_adı}}`

- Değişken adı olmadan yalnızca değeri yazdır:

`sysctl {{[-n|--values]}} {{değişken_adı}}`

- `/etc/sysctl.conf` dosyasındaki değişiklikleri uygula:

`sysctl {{[-p|--load]}}`
