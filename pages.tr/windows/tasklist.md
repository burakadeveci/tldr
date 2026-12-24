# tasklist

> Yerel veya uzak bir makinede şu anda çalışan süreçlerin listesini görüntüle.
> Daha fazla bilgi için: <https://learn.microsoft.com/windows-server/administration/windows-commands/tasklist>.

- Şu anda çalışan süreçleri görüntüle:

`tasklist`

- Çalışan süreçleri belirtilen çıktı biçiminde görüntüle:

`tasklist /fo {{table|list|csv}}`

- Belirtilen `.exe` veya `.dll` dosya adını kullanan çalışan süreçleri görüntüle:

`tasklist /m {{modül_deseni}}`

- Uzak bir makinede çalışan süreçleri görüntüle:

`tasklist /s {{uzak_makine_adı}} /u {{kullanıcı_adı}} /p {{şifre}}`

- Her süreci kullanan servisleri görüntüle:

`tasklist /svc`
