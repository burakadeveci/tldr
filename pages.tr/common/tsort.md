# tsort

> Topolojik sıralama yap.
> Yaygın bir kullanımı, yönlü döngüsüz bir çizgedeki düğümlerin bağımlılık sırasını göstermektir.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/tsort-invocation.html>.

- Girdinin her satırında boşluklarla ayrılmış olarak verilen kısmi sıralamayla tutarlı bir topolojik sıralama yap:

`tsort {{yol/dosya}}`

- Dizeler üzerinde tutarlı bir topolojik sıralama yap:

`echo -e "{{UI Backend\nBackend Database\nDocs UI}}" | tsort`
