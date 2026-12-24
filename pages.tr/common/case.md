# case

> Çok seçenekli koşullu ifadeler oluşturmak için Bash yerleşik yapısı.
> Daha fazla bilgi için: <https://www.gnu.org/software/bash/manual/bash.html#index-case>.

- Hangi komutun çalıştırılacağına karar vermek için bir değişkeni sabit dizelerle eşleştir:

`case {{$SAYIM_KURALI}} in {{kelimeler}}) {{wc --words README}} ;; {{satırlar}}) {{wc --lines README}} ;; esac`

- Desenleri | ile birleştir, yedek desen olarak * kullan:

`case {{$SAYIM_KURALI}} in {{[kK]|kelimeler}}) {{wc --words README}} ;; {{[sS]|satırlar}}) {{wc --lines README}} ;; *) {{echo "ne?"}} ;; esac`

- Birden fazla desenle eşleşmeye izin ver:

`case {{$HAYVAN}} in {{kedi}}) {{echo "Bu bir kedi"}} ;;& {{kedi|köpek}}) {{echo "Bu bir kedi ya da köpek"}} ;;& *) {{echo "Yedek"}} ;; esac`

- Deseni denetlemeden sonraki desenin komutlarıyla devam et:

`case {{$HAYVAN}} in {{kedi}}) {{echo "Bu bir kedi"}} ;& {{köpek}}) {{echo "Bu ya bir köpek ya da kediden devam edildi"}} ;& *) {{echo "Yedek"}} ;; esac`

- Yardımı görüntüle:

`help case`
