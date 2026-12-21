# Pengembangan Tailpiece Heater untuk Mencegah Pertumbuhan Biofilm pada Sistem Pipa Wastafel

## 1. Deskripsi Proyek
Proyek ini bertujuan mengembangkan sistem *tailpiece heater* yang dirancang untuk memberikan pemanasan pada bagian pipa pembuangan wastafel sebagai upaya menghambat pertumbuhan biofilm. Pengembangan meliputi perancangan sistem, pemilihan komponen, penyusunan prosedur kerja, dan perencanaan pengujian kinerja.

## 2. Tujuan
1. Merancang sistem *tailpiece heater* yang sesuai untuk pemasangan pada sistem pipa wastafel.
2. Mengevaluasi karakteristik pemanasan berdasarkan suhu, waktu pemanasan, dan konsumsi daya.
3. Menyusun metode evaluasi untuk mengetahui pengaruh perlakuan pemanasan terhadap pertumbuhan biofilm.

## 3. Spesifikasi Sistem
Sistem Tailpiece Heater dirancang menggunakan beberapa komponen utama berikut:
| No. | Komponen | Fungsi |
|:---:|---|---|
| 1 | Arduino Nano | Unit pemrosesan utama sistem |
| 2 | Sensor DS18B20 | Membaca suhu pada media pemanasan |
| 3 | LCD | Menampilkan hasil pembacaan suhu |
| 4 | SCR Dimmer | Mengatur daya pemanas secara manual |
| 5 | Heater Band | Menghasilkan panas pada media |
| 6 | LED | Memberikan indikator visual sistem |
| 7 | Buzzer | Memberikan indikator suara |
| 8 | Adaptor 12 V | Menyediakan sumber daya rangkaian kontrol |

## 4. Prinsip Kerja Sistem
Sistem bekerja dengan menggunakan heater band sebagai sumber panas yang dayanya diatur secara manual melalui SCR dimmer. Sensor DS18B20 membaca suhu pada media pemanasan dan mengirimkan data ke Arduino Nano untuk diproses. Hasil pembacaan suhu kemudian ditampilkan pada LCD. LED dan buzzer digunakan sebagai indikator sistem.

Pada prototipe ini, pengaturan daya pemanas masih dilakukan secara manual. Sensor DS18B20 berfungsi untuk memantau suhu dan belum digunakan sebagai pengendali otomatis untuk mengaktifkan atau menonaktifkan pemanas.

## 5. Metode Pengujian
Pengujian dilakukan melalui dua tahap, yaitu:
- Pengujian fungsional, untuk memastikan Arduino Nano, sensor DS18B20, LCD, SCR dimmer, heater band, LED, dan buzzer dapat berfungsi sesuai rancangan.
- Pengujian pembacaan suhu, dengan membandingkan hasil pembacaan sensor DS18B20 dan termometer HTC-2 yang ditempatkan berdekatan pada permukaan media logam. Pengamatan dilakukan selama satu siklus pendinginan pada kisaran suhu 50 °C, 40 °C, dan 30 °C, dengan lima kali pembacaan berurutan pada setiap kisaran suhu.

## 6. Hasil Pengujian
Hasil pengujian pembacaan suhu menunjukkan adanya perbedaan antara sensor DS18B20 dan termometer HTC-2. Selisih absolut rata-rata pada setiap kisaran suhu ditampilkan pada tabel berikut.
| Kisaran Suhu | Rata-rata HTC-2 | Rata-rata DS18B20 | Selisih Absolut |
|:---:|:---:|:---:|:---:|
| 50 °C | 51,62 °C | 50,08 °C | 1,54 °C |
| 40 °C | 40,68 °C | 40,20 °C | 0,48 °C |
| 30 °C | 30,68 °C | 30,58 °C | 0,10 °C |

Berdasarkan hasil tersebut, selisih pembacaan kedua alat cenderung mengecil ketika suhu media mendekati suhu ruang. Hasil ini merupakan evaluasi awal pembacaan suhu dan belum dapat digunakan untuk menyimpulkan akurasi absolut sensor DS18B20 karena HTC-2 belum diverifikasi sebagai alat referensi terkalibrasi.

## 7. Dokumentasi Proyek
Dokumentasi proyek meliputi:
- Dokumentasi perancangan dan perakitan prototipe.
- Diagram blok dan rangkaian sistem.
- Dokumentasi komponen yang digunakan.
- Dokumentasi pengujian fungsional.
- Dokumentasi pengujian pembacaan suhu.
- Data dan hasil pengujian.

## 8. Struktur Repository
Struktur repository disusun untuk memudahkan penyimpanan dan pengelolaan berkas proyek.

## 9. Keterbatasan Proyek
Beberapa keterbatasan yang ditemukan selama pengembangan prototipe meliputi:
1. Pengaturan daya pemanas masih dilakukan secara manual menggunakan SCR dimmer.
2. Pengujian pemanasan belum dilakukan secara langsung pada pipa tailpiece wastafel.
3. Pengujian pembacaan suhu baru dilakukan dalam satu siklus pendinginan.
4. HTC-2 digunakan sebagai alat pembanding dan belum diverifikasi sebagai referensi terkalibrasi.
5. Pengaruh pemanasan terhadap pertumbuhan biofilm belum diuji secara biologis.

## 10. Pengembangan Selanjutnya
Pengembangan sistem selanjutnya dapat diarahkan pada:
1. Penambahan kendali otomatis ON/OFF berbasis Arduino dan sensor DS18B20 dengan mekanisme histeresis.
2. Pengujian sistem secara langsung pada pipa tailpiece wastafel.
3. Pengujian suhu melalui beberapa siklus pemanasan dan pendinginan.
4. Penggunaan termometer referensi terkalibrasi untuk evaluasi pembacaan suhu.
5. Pengukuran konsumsi energi selama proses pemanasan.
6. Pengujian biologis untuk mengevaluasi pengaruh pemanasan terhadap pertumbuhan biofilm.

## 11. Luaran Proyek
Luaran proyek meliputi prototipe Tailpiece Heater, dokumentasi perancangan dan perakitan, program mikrokontroler, data hasil pengujian, serta evaluasi kinerja awal dan rekomendasi pengembangan sistem selanjutnya.

## 12. Tim Pengembang
Proyek perancangan Tailpiece Heater dengan judul "Pengembangan Tailpiece Heater untuk Mencegah Pertumbuhan Biofilm pada Sistem Pipa Wastafel" dikembangkan oleh mahasiswa Program Studi Teknik Biomedis sebagai bagian dari kegiatan Perancangan Sistem Biomedis II.

### Anggota Tim:
- Aprillia Cindy
- Nahdatul Azizah Putri
- Muhammad Rafi Adh Dhuha
