# findfs

> Etikete veya UUID'ye göre bir dosya sistemi bul.
> Daha fazla bilgi için: <https://manned.org/findfs>.

- Blok aygıtlarını dosya sistemi etiketine göre ara:

`findfs LABEL={{etiket}}`

- Dosya sistemi UUID'sine göre ara:

`findfs UUID={{uuid}}`

- Bölüm etiketine göre ara (GPT veya MAC bölüm tablosu):

`findfs PARTLABEL={{bölüm_etiketi}}`

- Bölüm UUID'sine göre ara (yalnızca GPT bölüm tablosu):

`findfs PARTUUID={{bölüm_uuid}}`
