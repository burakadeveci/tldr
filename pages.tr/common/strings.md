# strings

> Bir nesne dosyasındaki veya ikili dosyadaki yazdırılabilir dizeleri bul.
> Daha fazla bilgi için: <https://manned.org/strings>.

- Bir ikili dosyadaki tüm dizeleri yazdır:

`strings {{yol/dosya}}`

- Sonuçları en az n karakter uzunluğundaki dizelerle sınırla:

`strings {{[-n|--bytes]}} {{n}} {{yol/dosya}}`

- Her sonucun başına dosya içindeki konumunu (offset) ekle:

`strings {{[-t|--radix]}} d {{yol/dosya}}`

- Her sonucun başına dosya içindeki konumunu (offset) onaltılık olarak ekle:

`strings {{[-t|--radix]}} x {{yol/dosya}}`
