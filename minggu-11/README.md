Buku Tamu Kampus — Minggu 11: Membaca POST dan Menampilkan Output
Identitas

Nama dan NIM: Gempar Herlangga Irawan, A12.2025.07360 Tema: Buku Tamu (kasus: Buku Tamu Rani)

Tujuan dan batas

proses.php membaca tiga isian dari $_POST, merapikan spasi tepi dengan trim, lalu menampilkannya dengan htmlspecialchars. Belum ada validasi isi (wajib diisi, format email, batas panjang); itu dikerjakan minggu 12. Data tidak disimpan permanen dan tidak ada email yang dikirim.

Cara menjalankan

Kebutuhan: XAMPP, Apache, PHP 8.x. Folder: htdocs/buku-tamu URL: http://localhost/buku-tamu/index.php

Berkas
index.php, style.css — dari minggu 9
proses.php — penerima POST (menggantikan versi sementara minggu 10)
latihan.php, cek-lingkungan.php — alat bantu minggu 10
Alur data
name HTML	Kunci PHP	Nilai contoh
nama	$_POST["nama"]	Rani
email	$_POST["email"]	rani@example.com
pesan	$_POST["pesan"]	Halo kampus

Langkah di proses.php: tolak metode selain POST (405) → baca dengan ?? "" → tolak jika bukan teks (400) → trim → tampilkan dengan htmlspecialchars.

Hasil uji aktual

Diperiksa pada server (PHP 8.3, php -S, curl) terhadap versi tiga kolom:

ID uji	Masukan atau tindakan	Harapan	Hasil aktual	Status
W11-01	Nama Rani; email dan pesan valid	Nama: Rani	Nama: Rani; email dan pesan tampil, HTTP 200	L
W11-02	Nama "  Rani  "	Spasi tepi hilang	Nama: Rani (sudah di-trim)	L
W11-03	Buka proses.php langsung (GET)	Ditolak, 405	HTTP 405	L
W11-04	Kunci nama_lengkap menggantikan nama	Nama kosong	Nama: (kosong), HTTP 200	L
W11-05	Pesan Halo kampus	Tiga nilai tampil	Nama, email, pesan tampil sesuai isian	L
W11-06	Pesan <b>Halo</b>	Tag tampil literal	Tampil sebagai &lt;b&gt;Halo&lt;/b&gt;, tidak menjadi tebal	L
W11-07	Pesan dua baris	Baris baru tetap terlihat	Dua baris tersimpan (tampil dua baris berkat .pesan dengan pre-wrap)	L
W11-08	GET ulang ke proses.php	Tetap ditolak	HTTP 405	L
Tambahan	name="nama[]" (data array)	Ditolak, 400	HTTP 400	L

Catatan: W11-04 hanya percobaan sementara. name="nama" pada index.php harus dipulihkan setelahnya. Ulangi uji di XAMPP lab Anda lewat form di browser, lalu cek kiriman di tab Network (metode POST, bagian Payload/Form Data) dan isi hasil pengamatan Anda sendiri.

Bukti yang perlu disertakan: hasil normal dan hasil literal <b>Halo</b> (tangkapan layar).

Perbaikan

Gejala: ........ Penyebab: ........ Perubahan: ........ Uji ulang: ........

Alasan teknis (jawaban checkpoint)

id bukan kunci kiriman; PHP membaca nilai dari atribut name. Operator ?? memberi nilai cadangan "" bila kunci tidak dikirim. trim hanya membuang spasi tepi, sedangkan htmlspecialchars mengubah karakter khusus HTML agar tampil sebagai teks, jadi trim tidak menggantikan encoding. Pada versi ini nama kosong atau email salah masih diterima bila pemeriksaan browser dilewati, karena validasi baru ada di minggu 12.