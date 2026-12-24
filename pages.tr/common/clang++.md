# clang++

> C++ kaynak dosyalarını derle.
> LLVM'in bir parçasıdır.
> Daha fazla bilgi için: <https://clang.llvm.org/docs/UsersManual.html#command-line-options>.

- Bir dizi kaynak kod dosyasını çalıştırılabilir bir ikili dosyaya derle:

`clang++ {{yol/kaynak1.cpp yol/kaynak2.cpp ...}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Tüm hataların ve uyarıların çıktıda gösterilmesini etkinleştir:

`clang++ {{yol/kaynak.cpp}} -Wall {{[-o|--output]}} {{çalıştırılabilir_dosya}}`

- Yaygın uyarıları göster, çıktıya hata ayıklama sembollerini ekle ve hata ayıklamayı etkilemeyecek şekilde optimize et:

`clang++ {{yol/kaynak.cpp}} -Wall {{[-g|--debug]}} -Og {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Derleme için bir dil standardı seç:

`clang++ {{yol/kaynak.cpp}} -std={{c++20}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Kaynak dosyadan farklı bir yolda bulunan kütüphaneleri dahil et:

`clang++ {{yol/kaynak.cpp}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}} -I{{yol/başlıklar}} -L{{yol/kütüphane}} -l{{kütüphane_adı}}`

- Kaynak kodunu LLVM ara gösterimine (IR, Intermediate Representation) derle:

`clang++ {{[-S|--assemble]}} -emit-llvm {{yol/kaynak.cpp}} {{[-o|--output]}} {{yol/çıktı.ll}}`

- Derlenen programı performans için optimize et:

`clang++ {{yol/kaynak.cpp}} -O{{1|2|3|fast}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Sürümü görüntüle:

`clang++ --version`
