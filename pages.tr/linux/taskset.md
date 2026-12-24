# taskset

> Bir sürecin işlemci (CPU) yakınlığını al veya ayarla ya da tanımlı bir işlemci yakınlığıyla yeni bir süreç başlat.
> Daha fazla bilgi için: <https://manned.org/taskset>.

- Çalışan bir sürecin işlemci yakınlığını PID'sine göre al:

`taskset {{[-p|--pid]}} {{[-c|--cpu-list]}} {{süreç_kimliği}}`

- Çalışan bir sürecin işlemci yakınlığını PID'sine göre ayarla:

`taskset {{[-p|--pid]}} {{[-c|--cpu-list]}} {{işlemci_kimliği}} {{süreç_kimliği}}`

- Tek bir işlemciye yakınlığı olan yeni bir süreç başlat:

`taskset {{[-c|--cpu-list]}} {{işlemci_kimliği}} {{komut}}`

- Ardışık olmayan birden fazla işlemciye yakınlığı olan yeni bir süreç başlat:

`taskset {{[-c|--cpu-list]}} {{işlemci_kimliği_1,işlemci_kimliği_2,işlemci_kimliği_3,...}} {{komut}}`

- 1'den 4'e kadar olan işlemcilere yakınlığı olan yeni bir süreç başlat:

`taskset {{[-c|--cpu-list]}} {{işlemci_kimliği_1}}-{{işlemci_kimliği_4}} {{komut}}`
