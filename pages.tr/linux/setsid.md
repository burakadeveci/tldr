# setsid

> Çağıran süreç bir süreç grubu lideri değilse bir programı yeni bir oturumda çalıştır.
> Oluşturulan oturum varsayılan olarak geçerli terminal tarafından denetlenmez.
> Daha fazla bilgi için: <https://manned.org/setsid>.

- Bir programı yeni bir oturumda çalıştır:

`setsid {{program}}`

- Bir programı, ortaya çıkan çıktıyı ve hataları atarak yeni bir oturumda çalıştır:

`setsid {{program}} >/dev/null 2>&1`

- Bir programı yeni bir süreç oluşturarak çalıştır:

`setsid {{[-f|--fork]}} {{program}}`

- Program çıktığında, programın çıkış kodunu setsid'in çıkış kodu olarak döndür:

`setsid {{[-w|--wait]}} {{program}}`

- Bir programı, geçerli terminali denetleyen terminal olarak ayarlayarak yeni bir oturumda çalıştır:

`setsid {{[-c|--ctty]}} {{program}}`
