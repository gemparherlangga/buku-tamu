Buku Tamu Kampus — Minggu 10: Menjalankan PHP dan Penerima
Identitas

Nama dan NIM: Gempar Herlangga Irawan, A12.2025.07360 Tema: Buku Tamu (kasus: Buku Tamu Rani)

Tujuan dan batas

Membuktikan bahwa PHP dijalankan oleh server Apache, berlatih variabel, echo, dan if, lalu menyediakan proses.php sebagai alamat tujuan form. proses.php pada minggu ini belum membaca isian pengguna ($_POST baru dipakai minggu 11).

Cara menjalankan

Kebutuhan: XAMPP, Apache, PHP 8.x. Pemeriksaan mbstring dilakukan lewat cek-lingkungan.php. Folder: htdocs/buku-tamu URL form: http://localhost/buku-tamu/index.php URL latihan: http://localhost/buku-tamu/latihan.php

Berkas
index.php, style.css — dari minggu 9, tidak diubah
latihan.php — latihan variabel dan percabangan
proses.php — halaman tujuan sementara ("Halaman penerima sudah terbuka")
cek-lingkungan.php — alat bantu lokal untuk memeriksa versi PHP dan mbstring
Hasil uji aktual

Diperiksa pada server (PHP 8.3, php -S; nilai pada W10 diubah lewat penggantian teks pada salinan sementara latihan.php):

ID uji	Perubahan	Prediksi	Hasil aktual	Status
W10-01	jumlah 1, status aktif	Jumlah pesan: 1; Form siap	Jumlah pesan: 1; Form siap	L
W10-02	jumlah 3	Jumlah pesan: 3; Form siap	Jumlah pesan: 3; Form siap	L
W10-03	jumlah 3, status tutup	Jumlah pesan: 3; Form ditutup	Jumlah pesan: 3; Form ditutup	L
W10-04	Kirim form ke proses.php (POST)	Halaman penerima terbuka, isian belum tampil	HTTP 200; teks "Halaman penerima sudah terbuka"; nama Rani tidak tampil	L
W10-05	Buka cek-lingkungan.php	Versi PHP dan mbstring tersedia	Versi PHP: 8.3.6; mbstring: tersedia	L

Catatan: hasil di atas dari lingkungan pengujian saya. Ulangi di XAMPP lab Anda dan ganti kolom hasil dengan yang Anda amati sendiri.

Bukti yang perlu Anda sertakan: tangkapan layar URL localhost dan hasil latihan; catatan prediksi sebelum menjalankan; hasil cek-lingkungan.php di komputer Anda.

Jejak W10-03

Nilai $status ialah "tutup". Perbandingan === "aktif" bernilai false, sehingga cabang else dijalankan. Angka 3 berasal dari variabel $jumlah yang dikeluarkan ke paragraf lain, jadi dua hasil itu mempunyai penyebab berbeda.

Perbaikan

Aktivitas diagnosis (titik koma dihapus sementara): Gejala: ........ Penyebab: ........ Pemulihan dan uji ulang: ........

Alasan teknis (jawaban checkpoint)

PHP dijalankan oleh server (Apache), bukan browser. Browser hanya menerima HTML hasilnya, sehingga View Page Source tidak memperlihatkan kode PHP. proses.php sementara belum menampilkan isian karena belum ada kode yang membaca $_POST, walaupun alamat tujuan sudah benar.