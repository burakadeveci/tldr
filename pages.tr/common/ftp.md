# ftp

> File Transfer Protocol aracılığıyla bir sunucuyla etkileşim kurmaya yarayan araçlar.
> Daha fazla bilgi için: <https://manned.org/ftp>.

- Bir FTP sunucusuna bağlan ve etkileşimli modda çalış:

`ftp {{ftp.example.com}}`

- Bir FTP sunucusuna IP adresini ve portunu belirterek bağlan:

`ftp {{ip_adresi}} {{port}}`

- [Etkileşimli] İkili aktarım moduna geç (grafikler, sıkıştırılmış dosyalar vb.):

`binary`

- [Etkileşimli] Her dosya için onay istemeden birden çok dosya aktar:

`prompt off`

- [Etkileşimli] Birden çok dosya indir (`glob` ifadesi):

`mget {{*.png}}`

- [Etkileşimli] Birden çok dosya yükle (`glob` ifadesi):

`mput {{*.zip}}`

- [Etkileşimli] Uzak sunucudaki birden çok dosyayı sil:

`mdelete {{*.txt}}`

- [Etkileşimli] Uzak sunucudaki bir dosyayı yeniden adlandır:

`rename {{özgün_dosya_adı}} {{yeni_dosya_adı}}`
