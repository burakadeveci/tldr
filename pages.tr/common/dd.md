# dd

> Bir dosyayı dönüştür ve kopyala.
> Daha fazla bilgi için: <https://manned.org/dd.1p>.

- Bir isohybrid dosyasından (`archlinux-xxx.iso` gibi) önyüklenebilir bir USB sürücü oluştur ve ilerlemeyi göster:

`dd if={{yol/dosya.iso}} of={{/dev/usb_sürücü}} status=progress`

- Bir sürücüyü 4 MiB blok boyutuyla başka bir sürücüye klonla ve komut sonlanmadan önce yazma işlemlerini diske boşalt:

`dd bs=4194304 conv=fsync if={{/dev/kaynak_sürücü}} of={{/dev/hedef_sürücü}}`

- Çekirdeğin rastgele sayı sürücüsünü kullanarak belirli sayıda rastgele bayt içeren bir dosya üret:

`dd bs={{100}} count={{1}} if=/dev/urandom of={{yol/rastgele_dosya}}`

- Bir diskin sıralı yazma başarımını ölç:

`dd bs={{1024}} count={{1000000}} if=/dev/zero of={{yol/dosya_1GB}}`

- Bir sistem yedeği oluştur, bir IMG dosyasına kaydet (`if` ve `of` yer değiştirilerek daha sonra geri yüklenebilir) ve ilerlemeyi göster:

`dd if={{/dev/sürücü_aygıtı}} of={{yol/dosya.img}} status=progress`
