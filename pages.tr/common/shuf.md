# shuf

> Rastgele permütasyonlar üret.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/shuf-invocation.html>.

- Bir dosyadaki satırların sırasını rastgele karıştır ve sonucu yazdır:

`shuf {{yol/dosya}}`

- Sonucun yalnızca ilk 5 girdisini yazdır:

`shuf {{[-n|--head-count]}} 5 {{yol/dosya}}`

- Çıktıyı başka bir dosyaya yaz:

`shuf {{yol/girdi_dosyası}} {{[-o|--output]}} {{yol/çıktı_dosyası}}`

- 1-10 aralığında (sınırlar dahil, sayılar tekrarlanabilir) 3 rastgele sayı üret:

`shuf {{[-n|--head-count]}} 3 {{[-i|--input-range]}} 1-10 {{[-r|--repeat]}}`
