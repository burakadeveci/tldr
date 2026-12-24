# lsipc

> Sistemde o anda kullanılan System V IPC olanakları hakkında bilgi göster.
> Ayrıca bakınız: `ipcs`.
> Daha fazla bilgi için: <https://manned.org/lsipc>.

- Etkin tüm IPC olanakları hakkında bilgi göster:

`lsipc`

- Etkin paylaşılan bellek bölütleri (shared [m]emory), ileti kuyrukları (message [q]ueues) veya semafor kümeleri ([s]emaphore) hakkında bilgi göster:

`lsipc {{--shmems|--queues|--semaphores}}`

- Belirli bir kimliğe sahip kaynağın tüm ayrıntılarını göster:

`lsipc {{--shmems|--queues|--semaphores}} {{[-i|--id]}} {{kaynak_kimliği}}`

- Verilen çıktı sütunlarını yazdır (desteklenen tüm sütunları `--help` ile gör):

`lsipc {{[-o|--output]}} {{KEY,ID,PERMS,SEND,STATUS,NSEMS,RESOURCE,...}}`

- Ham ([r]aw), [J]SON, liste ([l]ist) veya dışa aktarma ([e]xport, anahtar="değer") biçimini kullan:

`lsipc {{--raw|--json|--list|--export}}`

- Çıktıyı kırpma:

`lsipc --notruncate`
