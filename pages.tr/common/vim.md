# vim

> Vim (Vi IMproved), farklı türde metin işlemleri için çeşitli modlar sunan bir komut satırı metin düzenleyicisidir.
> Normal modda `<i>` tuşuna basmak ekleme moduna geçirir. `<Esc>` tuşuna basmak, Vim komutlarının kullanılabildiği normal moda geri döndürür.
> Ayrıca bakınız: `vimdiff`, `vimtutor`, `nvim`, `gvim`.
> Daha fazla bilgi için: <https://www.vim.org/>.

- Bir dosyayı aç:

`vim {{yol/dosya}}`

- Bir dosyayı belirtilen satır numarasında aç:

`vim +{{satır_numarası}} {{yol/dosya}}`

- Vim'in yardım kılavuzunu görüntüle:

`<:>help<Enter>`

- Geçerli arabelleği kaydet ve çık:

`{{<Esc><Z><Z>|<Esc><:>x<Enter>|<Esc><:>wq<Enter>}}`

- Normal moda geç ve son işlemi geri al:

`<Esc><u>`

- Dosyada bir desen ara (sonraki/önceki eşleşmeye gitmek için `<n>`/`<N>` tuşuna bas):

`</>{{arama_deseni}}<Enter>`

- Dosyanın tamamında `regex` ile değiştirme yap:

`<:>%s/{{regex}}/{{yeni_metin}}/g<Enter>`

- Satır numaralarını görüntüle:

`<:>set nu<Enter>`
