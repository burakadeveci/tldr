# g++

> C++ kaynak dosyalarını derle.
> GCC'nin (GNU Compiler Collection) bir parçasıdır.
> Daha fazla bilgi için: <https://gcc.gnu.org/onlinedocs/gcc/C_002b_002b-Dialect-Options.html>.

- Bir kaynak kod dosyasını çalıştırılabilir bir ikili dosyaya derle:

`g++ {{yol/kaynak1.cpp yol/kaynak2.cpp ...}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Tüm hataların ve uyarıların çıktıda gösterilmesini etkinleştir:

`g++ {{yol/kaynak.cpp}} -Wall {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Yaygın uyarıları göster, çıktıya hata ayıklama sembollerini ekle ve hata ayıklamayı etkilemeyecek şekilde optimize et:

`g++ {{yol/kaynak.cpp}} -Wall {{[-g|--debug]}} -Og {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Derleme için bir dil standardı seç (C++98/C++11/C++14/C++17):

`g++ {{yol/kaynak.cpp}} -std={{c++98|c++11|c++14|c++17}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Kaynak dosyadan farklı bir yolda bulunan kütüphaneleri dahil et:

`g++ {{yol/kaynak.cpp}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}} -I{{yol/başlık}} -L{{yol/kütüphane}} -l{{kütüphane_adı}}`

- Birden fazla kaynak kod dosyasını derle ve çalıştırılabilir bir ikili dosyaya bağla:

`g++ {{[-c|--compile]}} {{yol/kaynak1.cpp yol/kaynak2.cpp ...}} && g++ {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}} {{yol/kaynak1.o yol/kaynak2.o ...}}`

- Derlenen programı performans için optimize et:

`g++ {{yol/kaynak.cpp}} -O{{1|2|3|fast}} {{[-o|--output]}} {{yol/çalıştırılabilir_dosya}}`

- Sürümü görüntüle:

`g++ --version`
