# lsof

> Açık dosyaları ve ilgili süreçleri listele.
> Not: Başkalarının açtığı dosyaları listelemek için root yetkileri gerekir.
> Daha fazla bilgi için: <https://manned.org/lsof>.

- Verilen bir dosyayı açık tutan süreçleri bul:

`lsof {{yol/dosya}}`

- Yerel bir internet portunu açan süreci bul:

`lsof -i :{{port}}`

- Yalnızca süreç kimliğini (PID) yazdır:

`lsof -t {{yol/dosya}}`

- Verilen kullanıcının açtığı dosyaları listele:

`lsof -u {{kullanıcı_adı}}`

- Verilen komutun veya sürecin açtığı dosyaları listele:

`lsof -c {{süreç_veya_komut_adı}}`

- PID'si verilen belirli bir sürecin açtığı dosyaları listele:

`lsof -p {{süreç_kimliği}}`

- Bir dizindeki açık dosyaları listele:

`lsof +D {{yol/dizin}}`

- Yerel bir IPv6 TCP portunu dinleyen süreci bul ve ağ veya port numaralarını dönüştürme:

`lsof -i6TCP:{{port}} -sTCP:LISTEN -n -P`
