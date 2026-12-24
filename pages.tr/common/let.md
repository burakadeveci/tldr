# let

> Kabukta aritmetik ifadeleri değerlendir.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-let>.

- Basit bir aritmetik ifadeyi değerlendir:

`let "{{sonuc = a + b}}"`

- Bir ifadede son artırma (post-increment) ve atama kullan:

`let "{{x++}}"`

- Bir ifadede koşul operatörü kullan:

`let "{{sonuc = (x > 10) ? x : 0}}"`

- Yardımı görüntüle:

`let --help`
