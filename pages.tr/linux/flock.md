# flock

> Kabuk betiklerinden dosya kilitlerini yönet.
> Bir komutun yalnızca tek bir örneğinin çalışmasını sağlamak için kullanılabilir.
> Daha fazla bilgi için: <https://manned.org/flock>.

- Kilit kullanılabilir olur olmaz bir komutu dosya kilidiyle çalıştır:

`flock {{yol/kilit.lock}} {{komut}}`

- Bir komutu dosya kilidiyle çalıştır veya kilit o anda başkası tarafından tutuluyorsa çık (çıkış kodu 1 ile):

`flock {{[-n|--nonblock]}} {{yol/kilit.lock}} {{komut}}`

- Bir komutu dosya kilidiyle çalıştır veya kilit o anda başkası tarafından tutuluyorsa belirli bir hata koduyla çık:

`flock {{[-n|--nonblock]}} {{[-E|--conflict-exit-code]}} {{123}} {{yol/kilit.lock}} {{komut}}`

- Bir komutu dosya kilidiyle çalıştır; vazgeçmeden önce kilidin kullanılabilir olmasını en fazla 10 saniye bekle:

`flock {{[-w|--timeout]}} 10 {{yol/kilit.lock}} {{komut}}`

- Bir grup dosyayı yedekle; önceki `tar` komutu başka bir yerde hâlâ çalışıyor ve aynı kilit dosyasını tutuyorsa bitmesini bekle (sık çalışan bir `cron` işinde kullanılabilir):

`flock {{yol/yedek.lock}} {{tar -cvf yol/yedek.tar yol/veri/}}`
