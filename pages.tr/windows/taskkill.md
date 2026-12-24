# taskkill

> Bir süreci süreç kimliğine veya adına göre sonlandır.
> Daha fazla bilgi için: <https://learn.microsoft.com/windows-server/administration/windows-commands/taskkill>.

- Bir süreci kimliğine göre sonlandır:

`taskkill /pid {{süreç_kimliği}}`

- Bir süreci adına göre sonlandır:

`taskkill /im {{süreç_adı}}`

- Belirtilen bir süreci zorla sonlandır:

`taskkill /pid {{süreç_kimliği}} /f`

- Bir süreci ve alt süreçlerini sonlandır:

`taskkill /im {{süreç_adı}} /t`

- Uzak bir makinedeki bir süreci sonlandır:

`taskkill /pid {{süreç_kimliği}} /s {{uzak_makine_adı}}`

- Yardımı görüntüle:

`taskkill /?`
