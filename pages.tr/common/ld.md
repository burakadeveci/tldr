# ld

> Nesne dosyalarını birbirine bağla.
> Daha fazla bilgi için: <https://sourceware.org/binutils/docs/ld.html#Options>.

- Bağımlılığı olmayan belirli bir nesne dosyasını çalıştırılabilir bir dosyaya bağla:

`ld {{yol/dosya.o}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Birden fazla nesne dosyasını birbirine bağla:

`ld {{yol/dosya1.o yol/dosya2.o ...}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Bir nesne dosyasını belirli bir hedef öykünmesine (emulation) göre bağla:

`ld {{yol/dosya.o}} -m {{hedef_öykünmesi}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Bir x86_64 programını glibc'ye dinamik olarak bağla (dosya yolları sisteme göre değişir):

`ld {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}} {{[-I|--dynamic-linker]}} {{/lib/ld-linux-x86-64.so.2}} {{/lib/crt1.o}} {{/lib/crti.o}} -lc {{yol/dosya.o}} {{/lib/crtn.o}}`
