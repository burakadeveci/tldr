# id

> Geçerli kullanıcı ve grup kimliğini görüntüle.
> Ayrıca bakınız: `logname`.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/id-invocation.html>.

- Geçerli kullanıcının kimliğini (UID), grup kimliğini (GID) ve üyesi olduğu grupları görüntüle:

`id`

- Geçerli kullanıcı kimliğini görüntüle:

`id {{[-un|--user --name]}}`

- Geçerli kullanıcı kimliğini sayı olarak görüntüle:

`id {{[-u|--user]}}`

- Geçerli birincil grup kimliğini görüntüle:

`id {{[-gn|--group --name]}}`

- Geçerli birincil grup kimliğini sayı olarak görüntüle:

`id {{[-g|--group]}}`

- Geçerli kullanıcının üyesi olduğu tüm grupları görüntüle:

`id {{[-Gn|--groups --name]}}`

- Herhangi bir kullanıcının kimliğini (UID), grup kimliğini (GID) ve üyesi olduğu grupları görüntüle:

`id {{kullanıcı_adı}}`

- Ad aramasını atla ve UID numarasını açıkça belirt:

`id +{{uid_numarası}}`
