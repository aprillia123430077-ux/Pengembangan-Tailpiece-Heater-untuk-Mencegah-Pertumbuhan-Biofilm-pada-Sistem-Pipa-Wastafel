
# Hardware

## Deskripsi

Perangkat keras Tailpiece Heater dirancang untuk menghasilkan panas pada media logam serta memantau perubahan suhu selama proses pengujian.

Sistem menggunakan Arduino Nano sebagai unit pemrosesan, sensor DS18B20 sebagai pembaca suhu, LCD sebagai penampil informasi, dan dimmer SCR sebagai pengatur tegangan AC keluaran secara manual menuju heater band.

## Komponen Utama

| No. | Komponen | Fungsi |
|---|---|---|
| 1 | Arduino Nano | Memproses data pembacaan suhu |
| 2 | DS18B20 | Mengukur suhu media logam |
| 3 | LCD | Menampilkan informasi suhu |
| 4 | Dimmer SCR | Mengatur tegangan AC keluaran secara manual |
| 5 | Heater Band | Menghasilkan panas pada media logam |
| 6 | LED | Memberikan indikator visual |
| 7 | Buzzer | Memberikan indikator suara |
| 8 | Adaptor 12 V | Menyediakan sumber daya rangkaian kontrol |

## Prinsip Kerja

Heater band menghasilkan panas pada media logam ketika memperoleh suplai energi listrik melalui dimmer SCR. Tegangan AC keluaran diatur secara manual melalui knop potensiometer pada modul dimmer SCR.

Sensor DS18B20 membaca perubahan suhu media logam dan mengirimkan data kepada Arduino Nano. Data hasil pembacaan kemudian diproses dan ditampilkan melalui LCD.

Pada tahap implementasi ini, sistem belum menerapkan pengendalian suhu otomatis berdasarkan umpan balik sensor.

## Dokumentasi Hardware

Dokumentasi perangkat keras meliputi diagram blok sistem, diagram pengkabelan, diagram alir, desain produk, serta daftar komponen yang digunakan pada prototipe.
