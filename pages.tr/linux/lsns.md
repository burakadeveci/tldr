# lsns

> Tüm ad alanları (namespace) veya belirtilen ad alanı hakkında bilgi listele.
> Daha fazla bilgi için: <https://manned.org/lsns>.

- Tüm ad alanlarını listele:

`lsns`

- Ad alanlarını JSON biçiminde listele:

`lsns {{[-J|--json]}}`

- Belirtilen süreçle ilişkili ad alanlarını listele:

`lsns {{[-p|--task]}} {{süreç_kimliği}}`

- Yalnızca belirtilen türdeki ad alanlarını listele:

`lsns {{[-t|--type]}} {{mnt|net|ipc|user|pid|uts|cgroup|time}}`

- Ad alanlarını yalnızca ad alanı kimliğini, türünü, PID'sini ve komutunu göstererek listele:

`lsns {{[-o|--output]}} {{NS,TYPE,PID,COMMAND}}`
