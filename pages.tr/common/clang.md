# clang

> C, C++ ve Objective-C kaynak dosyalarını derle. GCC'nin yerine doğrudan kullanılabilir.
> LLVM'in bir parçasıdır.
> Daha fazla bilgi için: <https://clang.llvm.org/docs/ClangCommandLineReference.html>.

- Birden fazla kaynak dosyayı çalıştırılabilir bir dosyaya derle:

`clang {{yol/kaynak1.c yol/kaynak2.c ...}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Tüm hataların ve uyarıların çıktıda gösterilmesini etkinleştir:

`clang {{yol/kaynak.c}} -Wall {{[-o|--output]}} {{çalıştırılabilir_dosya}}`

- Yaygın uyarıları göster, çıktıya hata ayıklama sembollerini ekle ve hata ayıklamayı etkilemeyecek şekilde optimize et:

`clang {{yol/kaynak.c}} -Wall {{[-g|--debug]}} -Og {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Farklı bir yoldaki kütüphaneleri dahil et:

`clang {{yol/kaynak.c}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}} -I{{yol/başlık}} -L{{yol/kütüphane}} -l{{kütüphane_adı}}`

- Kaynak kodunu LLVM ara gösterimine (IR, Intermediate Representation) derle:

`clang {{[-S|--assemble]}} -emit-llvm {{yol/kaynak.c}} {{[-o|--output]}} {{yol/çıktı.ll}}`

- Kaynak kodunu bağlamadan bir nesne dosyasına derle:

`clang {{[-c|--compile]}} {{yol/kaynak.c}}`

- Derlenen programı performans için optimize et:

`clang {{yol/kaynak.c}} -O{{1|2|3|fast}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Sürümü görüntüle:

`clang --version`
