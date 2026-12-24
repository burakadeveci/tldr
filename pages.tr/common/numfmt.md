# numfmt

> Sayıları okunabilir dizelere ve okunabilir dizelerden sayılara dönüştür.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/numfmt-invocation.html>.

- 1.5K (SI birimleri) değerini 1500'e dönüştür:

`numfmt --from si 1.5K`

- 1500'ü 1.5K (SI birimleri) değerine dönüştür:

`numfmt --to si 1500`

- 1.5K (IEC birimleri) değerini 1536'ya dönüştür:

`numfmt --from iec 1.5K`

- Son eke göre uygun dönüştürmeyi kullan:

`numfmt --from auto {{1.5Ki}}`

- Başlığı dönüştürmeden 5. alanı (1'den başlayarak) IEC birimlerine dönüştür:

`ls -l | numfmt --header=1 --field 5 --to iec`

- IEC birimlerine dönüştür, 5 karaktere tamamla, sola hizala:

`du {{[-s|--summarize]}} * | numfmt --to iec --format "%-5f"`
