# nohup

> Terminal sonlandırıldığında bir sürecin çalışmaya devam etmesini sağla.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/nohup-invocation.html>.

- Terminal kapandıktan sonra da çalışmaya devam edebilen bir süreç çalıştır:

`nohup {{komut}} {{argüman1 argüman2 ...}}`

- `nohup` komutunu arka plan modunda başlat:

`nohup {{komut}} {{argüman1 argüman2 ...}} &`

- Terminal kapandıktan sonra da çalışmaya devam edebilen bir kabuk betiği çalıştır:

`nohup {{yol/betik.sh}} &`

- Bir süreç çalıştır ve çıktıyı belirtilen dosyaya yaz:

`nohup {{komut}} {{argüman1 argüman2 ...}} >{{yol/çıktı_dosyası}} &`
