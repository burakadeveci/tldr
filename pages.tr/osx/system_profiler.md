# system_profiler

> Sistemin donanım ve yazılım yapılandırmasını raporla.
> Daha fazla bilgi için: <https://keith.github.io/xcode-man-pages/system_profiler.8.html>.

- Belirli bir ayrıntı düzeyinde rapor görüntüle (mini [kişisel bilgi içermez], basic veya full):

`system_profiler -detailLevel {{düzey}}`

- `System Profiler.app` ile açılabilen tam bir sistem profili raporu görüntüle:

`system_profiler -xml >MyReport.spx`

- Donanıma genel bakışı (Model, CPU, Bellek, Seri numarası vb.) ve yazılım verilerini (Sistem, Çekirdek, Ad, Çalışma süresi vb.) görüntüle:

`system_profiler SPHardwareDataType SPSoftwareDataType`

- Sistemin seri numarasını yazdır:

`system_profiler SPHardwareDataType|grep "Serial Number (system)" | awk '{ print $4 }'`

- Bağlı şarj aleti ve kablo için üzerinde anlaşılan en yüksek watt değerini görüntüle:

`system_profiler SPPowerDataType | awk '/Wattage/ {print $3}'`
