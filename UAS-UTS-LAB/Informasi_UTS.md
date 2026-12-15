# Panduan UTS | Machine Learning Explorer

**Satu kelompok, satu metode, satu studi kasus, satu video edukatif.**

Buatlah video yang membantu penonton memahami cara kerja sebuah metode *machine learning* melalui persoalan nyata di bidang teknik elektro atau otomasi. Di akhir video, penonton diharapkan dapat menjelaskan data yang dibutuhkan, cara model menghasilkan keputusan, dan batas penggunaan hasilnya.

## 1. Ketentuan utama

| Komponen | Ketentuan |
|---|---|
| Anggota | Maksimal 3 mahasiswa per kelompok. Setiap anggota menjelaskan bagian materi. |
| Topik | Kerjakan satu pasangan metode dan studi kasus dari bagian 2 sesuai pembagian di kelas. |
| Durasi | **Maksimal 15 menit**, termasuk pembukaan dan penutup. Video yang lebih singkat diperbolehkan. |
| Dataset | Buat dataset sintetik dengan bantuan AI. Sesuaikan nilai dan pola data dengan kondisi riil. |
| Implementasi | Jalankan satu model sederhana dan tunjukkan hasilnya. Python di Google Colab atau Jupyter Notebook dapat digunakan. |
| Publikasi | **Setiap kelas membuat satu kanal YouTube sendiri.** Seluruh kelompok dalam kelas tersebut mengunggah video ke kanal yang sama. |
| Deskripsi video | Cantumkan dua tautan yang dapat diakses penonton, satu untuk kode yang digunakan dan satu untuk dataset. |

Koordinasikan pembagian topik sebelum mulai bekerja. Tunjuk satu pengelola kanal kelas untuk mengatur unggahan dan memeriksa tautan setiap kelompok. Hindari berbagi kata sandi akun.

## 2. Pilihan metode dan studi kasus

| No. | Metode | Studi kasus yang harus diselesaikan |
|---|---|---|
| 1 | Logistic Regression | Memprediksi risiko kegagalan motor listrik dalam 24 jam berikutnya |
| 2 | Decision Tree | Mengklasifikasikan kualitas udara dari data multisensor |
| 3 | Support Vector Machine (SVM) | Mengklasifikasikan kondisi bantalan (*bearing*) motor dari getaran |
| 4 | K-Means Clustering | Mengelompokkan pelanggan berdasarkan pola konsumsi energi listrik |
| 5 | Isolation Forest | Mendeteksi anomali operasi pompa air |
| 6 | Convolutional Neural Network (CNN) | Mengidentifikasi cacat permukaan produk dari citra |
| 7 | Long Short-Term Memory (LSTM) | Memprediksi daya keluaran panel surya satu jam ke depan |

Setiap kelompok cukup mengerjakan **satu** bagian di bawah ini. Gunakan contoh variabel dan visualisasi yang sesuai dengan rancangan kelompok.

### 1. Logistic Regression | Risiko kegagalan motor listrik

- **Data dan target.** Gunakan suhu bodi motor (°C), arus (A), dan kecepatan getaran RMS (mm/s) saat pengamatan. Label 1 berarti motor mengalami kegagalan dalam 24 jam berikutnya dan 0 berarti tidak.
- **Materi.** Jelaskan fungsi sigmoid, probabilitas, dan ambang keputusan. Gunakan hanya informasi yang tersedia saat prediksi dibuat.
- **Demonstrasi.** Tampilkan probabilitas untuk satu sampel uji. Bandingkan keputusan pada dua ambang berbeda dan jelaskan dampaknya terhadap jumlah kegagalan yang terlewat pada data uji.

### 2. Decision Tree | Klasifikasi kualitas udara

- **Data dan target.** Gunakan konsentrasi PM2.5 dan PM10 (µg/m³) serta CO (mg/m³). Tentukan periode rata-rata pengukuran dan aturan simulasi untuk tiga kelas, yaitu baik, sedang, dan buruk. Jelaskan dasar penentuan kelas.
- **Materi.** Jelaskan simpul awal, percabangan berdasarkan nilai fitur, dan simpul akhir. Gunakan pohon dangkal agar mudah dibaca.
- **Demonstrasi.** Tampilkan pohon keputusan dan telusuri jalur satu sampel dari simpul awal hingga kelas prediksi. Bandingkan dengan label uji. Nyatakan bahwa kategori simulasi hanya digunakan untuk latihan.

### 3. Support Vector Machine | Kondisi bantalan motor

- **Data dan target.** Gunakan dua fitur dari setiap potongan sinyal getaran, misalnya percepatan RMS (m/s²) dan *kurtosis*. Bedakan kondisi bantalan normal dan rusak. Fitur boleh disimulasikan langsung.
- **Materi.** Jelaskan alasan penyetaraan skala fitur, garis pemisah, *margin*, dan *support vector*.
- **Demonstrasi.** Gunakan SVM linear untuk menggambar batas keputusan pada grafik dua fitur. Tunjukkan satu sampel dekat batas dan jelaskan mengapa sampel tersebut sulit dibedakan.

### 4. K-Means Clustering | Pola konsumsi listrik pelanggan

- **Data dan tujuan.** Setiap baris mewakili satu pelanggan. Gunakan rata-rata konsumsi energi pada pagi, siang, dan malam hari (kWh per periode). Definisikan pembagian jam secara konsisten. Kelompokkan pelanggan tanpa menggunakan label.
- **Materi.** Jelaskan nilai K, jarak ke pusat kelompok (*centroid*), dan pembaruan posisi pusat kelompok.
- **Demonstrasi.** Coba K = 3. Tampilkan jumlah pelanggan dan rata-rata konsumsi tiap periode untuk setiap kelompok. Beri nama kelompok berdasarkan pola yang ditemukan, misalnya “dominan malam”, jika didukung data.

### 5. Isolation Forest | Anomali operasi pompa air

- **Data dan tujuan.** Gunakan tekanan keluaran (bar), debit (L/menit), dan arus motor (A). Simulasikan operasi normal serta sebagian kecil kejadian tidak biasa, misalnya debit yang turun pada kondisi operasi sebanding.
- **Materi.** Jelaskan pemisahan data secara acak dan alasan beberapa pengamatan dapat terisolasi dalam lebih sedikit langkah.
- **Demonstrasi.** Tandai anomali pada grafik tekanan terhadap debit. Bandingkan hasil deteksi dengan kejadian yang sengaja disisipkan. Simpan penanda kejadian hanya untuk evaluasi. Jelaskan mengapa sebuah anomali belum cukup untuk memastikan penyebab kerusakan.

### 6. Convolutional Neural Network | Inspeksi permukaan produk

- **Data dan target.** Buat citra sintetik permukaan logam dalam dua kelas, yaitu normal dan tergores. Contoh sederhana berupa citra *grayscale* 64 × 64 piksel dengan variasi tekstur, pencahayaan, arah, dan panjang goresan. Gunakan kode pembangkit citra yang disusun dengan bantuan AI.
- **Materi.** Gunakan satu contoh citra untuk menjelaskan bagaimana filter konvolusi menangkap pola, bagaimana *pooling* merangkum informasi, dan bagaimana model menentukan kelas.
- **Demonstrasi.** Latih CNN kecil dan tampilkan beberapa citra uji beserta label dan prediksinya. Gunakan variasi latar dan pencahayaan yang sebanding pada kedua kelas. Pisahkan citra turunan dari gambar dasar yang sama agar seluruh turunannya hanya masuk ke satu bagian data.

### 7. Long Short-Term Memory | Prediksi daya panel surya

- **Data dan target.** Buat deret waktu per jam selama beberapa minggu yang memuat waktu, iradiansi matahari (W/m²), suhu modul (°C), dan daya (W). Gunakan riwayat enam jam terakhir untuk memprediksi daya satu jam berikutnya.
- **Materi.** Jelaskan urutan data, jendela waktu, serta cara LSTM menyimpan, memperbarui, dan meneruskan informasi. Ilustrasi sederhana sudah cukup.
- **Demonstrasi.** Latih model menggunakan periode awal dan uji pada periode berikutnya tanpa mengacak urutan waktu. Tampilkan grafik daya acuan dan prediksi pada periode uji. Jelaskan arti rata-rata galat absolut (*MAE*) dalam watt.

## 3. Membuat dataset sintetik dengan bantuan AI

Gunakan AI untuk membantu menyusun kode pembangkit data. Kelompok bertanggung jawab memeriksa apakah hasilnya masuk akal. **Jangan menyajikan data sintetik sebagai hasil pengukuran lapangan.**

1. **Tentukan objek simulasi.** Pilih jenis perangkat, kapasitas, kondisi operasi, dan satuan. Sebagai contoh, tentukan kapasitas sistem panel surya sebelum membangkitkan data daya.
2. **Cari acuan nyata.** Gunakan lembar spesifikasi perangkat, publikasi, atau contoh data pengukuran yang relevan. Catat sumber dan asumsi yang digunakan. Periksa kembali angka yang disarankan AI.
3. **Bangkitkan data yang saling berkaitan.** Sertakan variasi alami dan gangguan pengukuran yang wajar. Misalnya, daya panel surya mendekati nol pada malam hari dan dapat turun saat berawan. Untuk citra, perhatikan kemiripan tekstur dan ukuran goresan dengan contoh nyata.
4. **Periksa hasilnya.** Bandingkan nilai minimum, rata-rata, dan maksimum dengan acuan. Tampilkan satu grafik atau beberapa contoh citra. Perbaiki pembangkit data jika menemukan pola yang tidak realistis.
5. **Simpan dataset yang benar-benar digunakan.** Gunakan CSV untuk data tabular atau deret waktu dan ZIP berisi folder citra per kelas untuk CNN. Sertakan kode pembangkit data dan nilai *random seed* agar proses dapat diulang.

### Contoh instruksi untuk AI

> Bantu saya membuat skrip Python untuk menghasilkan dataset sintetik bagi [studi kasus]. Objek yang disimulasikan adalah [spesifikasi perangkat]. Gunakan [variabel, satuan, rentang, dan acuan yang sudah saya periksa]. Pertahankan hubungan antarvariabel sesuai kondisi operasi dan tambahkan variasi yang wajar. Jelaskan asumsi simulasi serta cara membentuk target jika diperlukan. Gunakan random seed tetap, simpan dataset, lalu tampilkan ringkasan dan visualisasi untuk memeriksa kewajaran data. Tandai asumsi yang masih perlu saya verifikasi.

## 4. Alur presentasi

Pembagian waktu berikut merupakan contoh. Sesuaikan dengan topik dan pertahankan durasi total **maksimal 15 menit**.

| Bagian | Isi yang disampaikan | Saran durasi |
|---|---|---:|
| Pembukaan | Nama pembicara, masalah, dan metode yang digunakan | 30 detik |
| Studi kasus | Tujuan dan keluaran yang ingin dihasilkan | 1 menit |
| Cara kerja metode | Prinsip utama dengan diagram atau ilustrasi sederhana | 3 menit |
| Dataset | Contoh data, cara pembangkitan dengan AI, dan bukti kewajaran data | 2 menit |
| Implementasi | Langkah penting dalam kode dan proses pelatihan | 3 menit |
| Hasil dan pembahasan | Demonstrasi sesuai topik, interpretasi, dan keterbatasan | 3 menit |
| Penutup | Jawaban atas masalah yang diajukan pada awal video | 30 detik |
| **Total contoh** | | **13 menit** |

Untuk model prediksi, pisahkan data latih dan data uji sebelum menghitung parameter prapemrosesan. Gunakan data latih untuk menentukan parameter seperti rata-rata dan simpangan baku pada standardisasi. Tunjukkan hasil pada data uji. Untuk K-Means, fokuskan pembahasan pada perbedaan karakteristik antarkelompok.

Tampilkan bagian kode yang paling membantu penonton memahami prosesnya. Tidak perlu membaca setiap baris kode atau menurunkan rumus yang panjang. Jelaskan keterbatasan hasil karena model baru diuji pada data sintetik.

## 5. Penyajian dan publikasi di YouTube

### Gaya presentasi

- Perkenalkan setiap pembicara **cukup dengan nama**. Tidak perlu menyebutkan atau menampilkan NIM.
- Langsung bahas masalah dan metode. Hindari penyebutan UTS, nomor kelompok, atau tugas mata kuliah dalam narasi, slide, judul, gambar sampul, dan deskripsi video.
- Gunakan suara yang jelas serta ukuran teks, grafik, dan kode yang mudah dibaca. Rekaman layar dengan narasi sudah memadai.

**Contoh judul video**

> Deteksi Anomali Pompa Air dengan Isolation Forest

**Contoh pembukaan**

> Halo, kami Dita dan Arga. Apakah penurunan debit air selalu berarti pompa bermasalah? Dalam video ini, kami menggunakan Isolation Forest untuk mengenali pola operasi yang tidak biasa dari data tekanan, debit, dan arus motor.

### Kode dan dataset

Simpan kode yang dijalankan dalam bentuk notebook atau skrip, beserta petunjuk singkat untuk menjalankannya. Gunakan GitHub, Google Colab, atau penyimpanan lain yang dapat diakses penonton. Berikan tautan langsung ke kode dan dataset yang digunakan dalam video. Jika kode pembangkit data terpisah, sertakan dalam folder kode atau tambahkan tautannya.

### Templat deskripsi YouTube

Salin templat berikut, ganti seluruh teks dalam tanda kurung siku, lalu unggah video ke kanal YouTube kelas.

```text
[Judul video]

Bagaimana [pertanyaan utama studi kasus]?
Dalam video ini, kami menggunakan [nama metode] untuk [tujuan].
Kami menjelaskan [konsep utama] dan mendemonstrasikan [hasil utama].

Data dalam video ini merupakan data sintetik yang dibuat dengan bantuan AI
berdasarkan [spesifikasi atau acuan]. Hasil pengujian terbatas pada simulasi ini.

Kode program
[URL kode atau notebook yang digunakan]

Dataset
[URL berkas CSV atau ZIP yang digunakan]

Referensi metode dan acuan data
[Judul sumber dan URL]

Disampaikan oleh
[Nama para pembicara]
```

## 6. Daftar periksa sebelum publikasi

- [ ] Setiap anggota menjelaskan materi dan memperkenalkan diri dengan nama saja.
- [ ] Video membahas satu metode dan menyelesaikan studi kasus yang ditetapkan.
- [ ] Durasi keseluruhan tidak melebihi 15 menit.
- [ ] Tidak ada NIM atau keterangan tugas perkuliahan dalam video maupun informasi unggahan.
- [ ] Asal data sintetik, bantuan AI, acuan, dan hasil pemeriksaan kewajaran data telah dijelaskan.
- [ ] Kode dapat dijalankan dengan dataset yang dibagikan dan menghasilkan demonstrasi sesuai video.
- [ ] Deskripsi memuat tautan kode dan dataset. Keduanya sudah diuji melalui jendela privat tanpa masuk ke akun pemilik.
- [ ] Video sudah diunggah ke kanal YouTube bersama milik kelas dan dapat ditonton melalui tautannya.
