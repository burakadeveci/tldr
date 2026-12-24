# pkill

> Süreçlere ada göre sinyal gönder.
> Çoğunlukla süreçleri durdurmak için kullanılır.
> Daha fazla bilgi için: <https://manned.org/pkill>.

- Eşleşen tüm süreçleri sonlandır:

`pkill "{{süreç_adı}}"`

- Yalnızca süreç adıyla değil, tam komutuyla eşleşen tüm süreçleri sonlandır:

`pkill {{[-f|--full]}} "{{komut_adı}}"`

- Eşleşen süreçleri zorla sonlandır (engellenemez):

`pkill {{[-9|-SIGKILL]}} "{{süreç_adı}}"`

- Eşleşen süreçlere `SIGUSR1` sinyali gönder:

`pkill {{[-USR1|-SIGUSR1]}} "{{süreç_adı}}"`

- Tarayıcıyı kapatmak için ana `firefox` sürecini sonlandır:

`pkill {{[-o|--oldest]}} "{{firefox}}"`
