# Proyek UAS Machine Learning | Klasifikasi kondisi pangan dengan E-Nose

**Bisakah satu alat membedakan tingkat kematangan pisang, mangga, dan pepaya?** Untuk menjawabnya, gunakan pola respons empat sensor gas pada perangkat *electronic nose* (E-Nose) yang telah dibagikan, yaitu MQ-2, MQ-3, MQ-4, dan MQ-135.

Setiap kelompok mengeksplorasi satu tema. Dalam rancangan yang disarankan, pengguna memilih jenis objek terlebih dahulu, lalu model memprediksi kondisinya. Misalnya, setelah pengguna memilih **pisang**, sistem menampilkan salah satu hasil prediksi **mentah**, **setengah matang**, atau **matang**.

## Usulan pembagian enam kelompok

| Kelompok | Tema | Tiga kandidat objek | Kondisi yang diprediksi per objek |
|---|---|---|---|
| 1 | Kematangan buah | Pisang, mangga, pepaya | Mentah, setengah matang, matang |
| 2 | Lama penyimpanan bahan pangan | Tahu putih, tempe, telur ayam | Dua rentang waktu penyimpanan yang tercatat |
| 3 | Tingkat penyangraian | Biji kopi, kacang tanah, jagung | Tiga tingkat penyangraian sesuai objek |
| 4 | Riwayat penggunaan minyak | Minyak sawit, kelapa, jagung | Baru, sekali pakai, berulang kali pakai |
| 5 | Pengeringan rempah dan daun aromatik | Jahe, serai, daun pandan | Segar, sebagian kering, kering |
| 6 | Komposisi campuran pangan | Kopi bubuk, kakao bubuk, jus buah | Bahan tambahan sebesar 0%, 25%, atau 50% |

**Mulailah dengan satu objek dan dua kondisi yang paling berbeda.** Periksa apakah pola responsnya konsisten pada beberapa sampel. Jika hasilnya menjanjikan, lanjutkan ke kondisi lain dan objek berikutnya. Delapan kategori di bawah menyediakan pilihan utama dan alternatif. Setiap kelompok cukup berfokus pada temanya.

> **Batas penggunaan alat**  
> E-Nose dalam proyek ini digunakan untuk mempelajari pola aroma. Hasil prediksi tidak dapat menjamin keamanan pangan. Jangan sengaja membusukkan, mencicipi, atau menghirup langsung aroma sampel uji. Untuk bahan mudah rusak, gunakan sampel yang masih dalam batas penyimpanan sesuai petunjuk produk dan ikuti prosedur laboratorium. [Panduan penyimpanan pangan dari FDA](https://www.fda.gov/consumers/consumer-updates/are-you-storing-food-safely) menjelaskan mengapa pangan yang tampak dan berbau normal pun dapat mengandung patogen.

## Katalog objek dan pilihan kelas

### 1. Buah

**Pertanyaan uji.** Apakah pola aroma dapat membedakan tingkat kematangan pada buah dari varietas yang sama?

| Pilihan objek | Kelas 1 | Kelas 2 | Kelas 3 |
|---|---|---|---|
| Pisang, mangga, pepaya | Mentah | Setengah matang | Matang |
| Nanas, alpukat, jambu biji | Mentah | Setengah matang | Matang |
| Nangka, sawo, durian | Belum matang | Mendekati matang | Matang |
| Tomat | Hijau | Jingga | Merah |

Tentukan ciri setiap kelas sebelum mengukur aroma. Gunakan foto warna kulit dan catatan kekerasan buah sesuai varietas. Jika hanya menggunakan warna sebagai acuan, laporkan hasil sebagai klasifikasi warna kulit berdasarkan aroma.

### 2. Bahan pangan sehari-hari

**Pertanyaan uji.** Dapatkah E-Nose membedakan dua kelompok sampel dengan lama penyimpanan yang berbeda?

| Pilihan objek | Acuan waktu yang dapat dicatat |
|---|---|
| Telur ayam, telur bebek | Tanggal bertelur jika diketahui atau tanggal pengemasan |
| Tahu putih, tahu kuning, tempe | Tanggal produksi atau pengemasan |
| Nasi putih, santan, kelapa parut | Waktu selesai pengolahan |
| Roti, mi basah | Waktu produksi atau pembukaan kemasan |

Gunakan dua rentang waktu yang tidak tumpang tindih untuk tiap objek. Catat titik awal, suhu penyimpanan, dan jenis kemasan. Jika hanya tanggal pembelian yang diketahui, gunakan label **lama sejak pembelian**.

Untuk telur, uji kelayakan pengukuran dengan cangkang tetap utuh. Bila responsnya sulit dibedakan dari udara kosong, pilih objek alternatif. Gunakan label **segar** atau **busuk** hanya jika tersedia data acuan mutu yang telah diverifikasi secara independen.

### 3. Daging dan hasil laut

| Kelompok objek | Pilihan sampel | Target klasifikasi |
|---|---|---|
| Daging | Ayam, sapi, kambing | Dua kategori lama penyimpanan |
| Ikan | Tongkol, nila, lele, tuna | Dua kategori lama penyimpanan |
| Hasil laut lainnya | Udang, cumi-cumi, kerang | Dua kategori lama penyimpanan |

Tema alternatif ini memerlukan fasilitas penanganan bahan mentah yang sesuai. Jika fasilitas tersebut tidak tersedia, pilih tema lain. Untuk mempelajari kesegaran, kelompok juga dapat menganalisis dataset penelitian yang sudah memiliki label mutu terverifikasi.

### 4. Minuman

| Pilihan objek | Target | Pilihan kelas |
|---|---|---|
| Susu sapi, susu kedelai, air kelapa | Lama penyimpanan | Dua rentang waktu yang tercatat |
| Jus jeruk, mangga, atau jambu | Proporsi jus dalam campuran dengan air | 50%, 75%, 100% |
| Kopi, teh, cokelat, sirup beraroma | Konsentrasi bahan | Rendah, sedang, tinggi |

Untuk klasifikasi konsentrasi, tulis resep setiap kelas dalam gram atau mililiter bahan per 100 mL minuman akhir. Samakan suhu saat mengukur agar perbedaan suhu tidak menjadi petunjuk kelas.

### 5. Hasil penyangraian dan pemanggangan

| Pilihan objek | Kelas 1 | Kelas 2 | Kelas 3 |
|---|---|---|---|
| Biji kopi | Sangrai ringan | Sangrai sedang | Sangrai gelap |
| Kacang tanah, jagung, mete, wijen | Tanpa sangrai | Sangrai ringan | Sangrai penuh |
| Kelapa parut, biji kakao | Tanpa sangrai | Sangrai ringan | Sangrai penuh |
| Roti tawar | Tanpa pemanggangan tambahan | Panggang ringan | Panggang kecokelatan |

Gunakan bahan dari sumber yang sama. Dokumentasikan warna dan kondisi proses atau gunakan label tingkat sangrai dari produsen. Ukur sampel setelah mencapai suhu ruang agar alat tidak sekadar membedakan sampel panas dan dingin.

### 6. Minyak goreng

| Pilihan objek | Kelas 1 | Kelas 2 | Kelas 3 |
|---|---|---|---|
| Minyak sawit, kelapa, jagung, kedelai, kanola | Belum digunakan | Satu kali penggunaan | Beberapa kali penggunaan dengan jumlah tercatat |

Tetapkan jumlah penggunaan yang sama untuk seluruh sampel kelas ketiga. Catat jenis bahan yang digoreng karena aromanya dapat tertinggal dalam minyak. Batasi kesimpulan pada riwayat pemakaian yang diuji.

### 7. Rempah dan daun aromatik

| Pilihan objek | Kelas 1 | Kelas 2 | Kelas 3 |
|---|---|---|---|
| Jahe, kunyit, lengkuas | Segar | Sebagian kering | Kering |
| Serai, pandan, daun jeruk, mint, kemangi | Segar | Layu | Kering |
| Bawang merah, bawang putih | Utuh | Dihancurkan | Dikeringkan |

Untuk studi pengeringan, catat massa awal dan massa saat pengukuran. Gunakan persentase penurunan massa sebagai acuan untuk menyusun kelas. Pada contoh bawang, sasaran klasifikasinya adalah bentuk pengolahan.

### 8. Campuran bahan pangan

**Pertanyaan uji.** Apakah pola respons sensor dapat membedakan proporsi bahan tambahan yang diketahui?

| Bahan utama | Bahan tambahan | Dasar perhitungan |
|---|---|---|
| Kopi bubuk | Jagung sangrai bubuk | Massa |
| Kopi arabika | Kopi robusta | Massa |
| Bubuk kakao | Tepung | Massa |
| Susu atau jus buah | Air | Volume |
| Madu | Larutan gula | Massa |

Contoh untuk campuran kopi dan jagung dengan massa total 20 g per sampel.

| Kelas | Kopi | Jagung sangrai | Proporsi jagung |
|---|---:|---:|---:|
| A | 20 g | 0 g | 0% |
| B | 15 g | 5 g | 25% |
| C | 10 g | 10 g | 50% |

Tulis nama bahan tambahan pada label agar arti persentase jelas. Model yang diuji pada campuran kopi dan jagung hanya memberikan bukti untuk komposisi serta bahan yang digunakan dalam percobaan tersebut.

## Pemeriksaan sebelum pengumpulan data

- [ ] Setiap objek memiliki kelas yang dapat ditentukan tanpa melihat keluaran sensor.
- [ ] Setiap kelas diwakili beberapa sampel fisik berbeda dengan identitas unik.
- [ ] Massa atau volume sampel, ukuran wadah, suhu sampel, dan durasi pengukuran dibuat konsisten.
- [ ] Respons keempat sensor pada wadah kosong dicatat sebagai acuan dan diperiksa kembali sebelum pengukuran berikutnya.
- [ ] Urutan pengukuran antarkelas divariasikan agar perubahan respons sensor sepanjang sesi tidak selalu mengikuti urutan label.
- [ ] Semua pembacaan dari sampel fisik yang sama berada dalam satu bagian data, pilih data latih atau data uji.

**Contoh pembagian data.** Jika satu pisang diukur lima kali, kelima rekaman tersebut tetap berasal dari satu buah. Tempatkan semuanya pada bagian data yang sama. Uji model dengan buah lain untuk mengetahui apakah model dapat mengenali kondisi sampel yang belum pernah diukur.
