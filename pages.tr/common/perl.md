# perl

> Perl 5 dili yorumlayıcısı.
> Ayrıca bakınız: `perldoc`.
> Daha fazla bilgi için: <https://perldoc.perl.org/perl>.

- `stdin`'den gelen satırlardan `regex1` ile ve büyük/küçük harfe duyarsız ([i]nsensitive) olarak `regex2` ile eşleşenleri ([m]atching) yazdır:

`perl -n -e 'print if m/regex1/ and m/regex2/i'`

- Bir `regex` kullanarak ve `regex` içindeki boşlukları yok sayarak ([x]) ilk eşleşme grubunu yazdır (say, [-E]):

`perl -n -E 'say $1 if m/{{öncesi}} ( {{grup_regex}} ) {{sonrası}}/x'`

- `regex` ile eşleşen tüm yerleri ([g]) yedek alarak yerinde ([i]n-place) bir yeni metinle değiştir ([s]ubstitute):

`perl -i'.bak' -p -e 's/regex/{{yeni_metin}}/g' {{yol/dosyalar}}`
