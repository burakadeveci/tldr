# tput

> Terminal ayarlarını ve yeteneklerini görüntüle ve değiştir.
> Ayrıca bakınız: `stty`.
> Daha fazla bilgi için: <https://manned.org/tput>.

- İmleci ekrandaki bir konuma taşı:

`tput cup {{satır}} {{sütun}}`

- Ön plan (af) veya arka plan (ab) rengini ayarla:

`tput {{setaf|setab}} {{ansi_renk_kodu}}`

- Metin ve arka plan renklerini ters çevir:

`tput rev`

- Terminalin tüm metin özniteliklerini sıfırla:

`tput sgr0`

- Sütun, satır veya renk sayısını göster:

`tput {{cols|lines|colors}}`

- Satır kaydırmayı (word wrap) etkinleştir veya devre dışı bırak:

`tput {{smam|rmam}}`

- Terminal imlecini gizle veya göster:

`tput {{civis|cnorm}}`

- Terminalin metin durumunu kaydet veya geri yükle (smcup ayrıca fare tekerleği kaydırma olaylarını da yakalar):

`tput {{smcup|rmcup}}`
