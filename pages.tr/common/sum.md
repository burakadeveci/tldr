# sum

> Bir dosyanın sağlama toplamlarını ve blok sayısını hesapla.
> Daha modern olan `cksum` komutunun öncülüdür.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/sum-invocation.html>.

- BSD uyumlu algoritma ve 1024 baytlık bloklarla bir sağlama toplamı hesapla:

`sum {{yol/dosya}}`

- System V uyumlu algoritma ve 512 baytlık bloklarla bir sağlama toplamı hesapla:

`sum {{[-s|--sysv]}} {{yol/dosya}}`
