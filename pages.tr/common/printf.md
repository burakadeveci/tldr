# printf

> Metni biçimlendir ve yazdır.
> Ayrıca bakınız: `echo`.
> Daha fazla bilgi için: <https://www.gnu.org/software/coreutils/manual/html_node/printf-invocation.html>.

- Bir metin iletisi yazdır:

`printf "{{%s\n}}" "{{Merhaba dünya}}"`

- Biçimlendirilmiş iletiyi farklı dizelerle birden çok kez yazdır:

`printf "%s\n" {{dize1 dize2 ...}}`

- Bir tam sayıyı kalın mavi olarak yazdır:

`printf "{{\e[1;34m%.3d\e[0m\n}}" {{42}}`

- Bir ondalıklı sayıyı Unicode Euro işaretiyle yazdır:

`printf "{{\u20AC %.2f\n}}" {{123.4}}`

- Ortam değişkenleriyle oluşturulmuş bir metin iletisi yazdır:

`printf "{{var1: %s\tvar2: %s\n}}" "{{$VAR1}}" "{{$VAR2}}"`

- Biçimlendirilmiş bir iletiyi bir değişkende sakla (Zsh'de çalışmaz):

`printf -v {{değişkenim}} {{"Bu %s = %d\n" "bir yıl" 2016}}`

- Onaltılık, sekizlik ve bilimsel gösterimli birer sayı yazdır:

`printf "{{onaltılık=%x sekizlik=%o bilimsel=%e\n}}" 0x{{FF}} 0{{377}} {{100000}}`
