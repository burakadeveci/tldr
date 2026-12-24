# java

> Java uygulama başlatıcısı.
> Daha fazla bilgi için: <https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html>.

- Bir main yöntemi içeren Java `.class` dosyasını yalnızca sınıf adını kullanarak çalıştır:

`java {{sınıf_adı}}`

- Bir Java programını çalıştır ve ek olarak üçüncü taraf veya kullanıcı tanımlı sınıfları kullan:

`java -classpath {{yol/sınıflar1}}:{{yol/sınıflar2}}:. {{sınıf_adı}}`

- Bir `.jar` programını çalıştır:

`java -jar {{dosya_adı}}.jar`

- Bir `.jar` programını, 5005 numaralı portta bağlantı bekleyen hata ayıklama ile çalıştır:

`java -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=*:5005 -jar {{dosya_adı}}.jar`

- Yardımı görüntüle:

`java -help`

- JDK, JRE ve HotSpot sürümlerini görüntüle:

`java -version`
