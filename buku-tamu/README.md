Buku Tamu Kampus
Identitas

Nama dan NIM: Gempar Herlangga Irawan, A12.2025.07360 Mata kuliah: Pemrograman Web Dasar (A12.6304), Sistem Informasi, UDINUS Tema: Buku Tamu (kasus: Buku Tamu Rani)

Tujuan dan batas

Aplikasi menerima tiga input (nama, email, pesan) melalui form HTML, memprosesnya dengan PHP lewat metode POST, memvalidasi di server, lalu menampilkan respons sukses atau daftar perbaikan. Aplikasi belum menyimpan data secara permanen (tanpa database) dan tidak mengirim email. Respons sukses hanya menampilkan kembali data yang dikirim.

Cara menjalankan

Kebutuhan: XAMPP, Apache, PHP 8.x, ekstensi mbstring aktif. Folder: htdocs/buku-tamu URL: http://localhost/buku-tamu/index.php (Jika Apache memakai port lain, sesuaikan, misalnya http://localhost:8080/buku-tamu/index.php.) Jangan membuka lewat file:/// karena PHP tidak dijalankan. GitHub Pages juga tidak menjalankan PHP, sehingga demo memakai localhost.

Berkas
index.php — form (action="proses.php", method="post")
style.css — tampilan responsif
proses.php — penerima POST: cek metode, baca, cek bentuk, trim, validasi, respons
latihan.php — latihan variabel dan percabangan (minggu 10)
cek-lingkungan.php — alat bantu pemeriksaan versi PHP dan mbstring (opsional)
data-uji.php — alat bantu pembuat data batas (opsional)
Aturan input
Kolom	Aturan (setelah trim)	Pesan kesalahan
Nama	Wajib; maksimal 80 karakter	Nama wajib diisi, maksimal 80 karakter.
Email	Format valid; maksimal 120 karakter	Email belum valid atau terlalu panjang.
Pesan	Wajib; maksimal 500 karakter	Pesan wajib diisi, maksimal 500 karakter.

Kode status: 200 sukses, 405 metode bukan POST, 400 isian bukan teks, 422 data gagal validasi. Semua keluaran di-encode dengan htmlspecialchars.

Hasil uji aktual

Diperiksa pada server (PHP 8.3.6, php -S, curl). Ulangi di XAMPP Anda dan sesuaikan kolom hasil bila berbeda.

ID uji	Masukan atau tindakan	Harapan	Hasil aktual	Status
W12-01	Rani; rani@example.com; Halo kampus	Sukses, 200	Data berhasil diterima, 200	L
W12-02	Nama 3 spasi; lainnya valid	Nama ditolak, 422	Kesalahan nama, 422	L
W12-03	Email rani@; lainnya valid	Email ditolak, 422	Kesalahan email, 422	L
W12-04	Pesan 3 spasi; lainnya valid	Pesan ditolak, 422	Kesalahan pesan, 422	L
W12-05a	Nama 80 huruf A	Lolos	Sukses, 200	L
W12-05b	Nama 81 huruf A	Ditolak	Kesalahan nama, 422	L
W12-06a	Pesan 500 huruf A	Lolos	Sukses, 200	L
W12-06b	Pesan 501 huruf A	Ditolak	Kesalahan pesan, 422	L
W12-07a	Email valid 120 karakter	Lolos	Sukses, 200	L
W12-07b	Email valid 121 karakter	Ditolak	Kesalahan email, 422	L
W12-08	Pesan <b>Halo</b>	Tag tampil literal	Tampil sebagai &lt;b&gt;Halo&lt;/b&gt;	L
W12-09	GET langsung ke proses.php	Ditolak, 405	HTTP 405	L
W12-10	Nama spasi; email rani@; pesan Halo	Dua kesalahan	Dua pesan, 422	L
W12-11	name="nama[]" (array)	Ditolak, 400	HTTP 400	L

Email 120 dan 121 karakter dibentuk dari 60 huruf a + @ + 55 (atau 56) huruf b + .com. Bukti tangkapan layar ada di folder bukti/.

Perbaikan
Kendala 1: Push ke GitHub ditolak (error 403)
Gejala: git push -u origin main gagal dengan pesan "Permission to gemparherlangga/buku-tamu.git denied to GemparHerlanggaIrawan" dan error 403.
Dugaan penyebab: Git memakai akun GitHub yang berbeda dari pemilik repository, karena login lama tersimpan di Windows.
Pemeriksaan: membaca pesan error dan menemukan dua nama akun yang berbeda. git config user.name tidak menyelesaikan masalah karena hanya mengatur nama pada commit, bukan akun login.
Perubahan perbaikan: menghapus entri git:https://github.com di Windows Credential Manager, lalu login ulang dengan akun GitHub yang benar.
Hasil uji ulang: git push -u origin main berhasil dan berkas muncul di GitHub.
Kendala 2: Halaman "Not Found" (404) di localhost
Gejala: semua halaman proyek menampilkan "Not Found".
Dugaan penyebab: folder proyek tidak berada langsung di htdocs/buku-tamu.
Pemeriksaan: mencocokkan URL dengan lokasi index.php di dalam htdocs.
Perubahan perbaikan: memindahkan isi proyek ke C:\xampp\htdocs\buku-tamu.
Hasil uji ulang: http://localhost/buku-tamu/index.php dan proses.php terbuka normal.
Hubungan name, POST, validasi, dan encoding

name pada form menentukan kunci $_POST; id hanya menghubungkan label. PHP membaca nilai, menolak bila bukan teks (400), lalu trim. Validasi memakai mb_strlen dan filter_var; bila $errors berisi, status 422 dan daftar perbaikan tampil, jika kosong respons sukses tampil. htmlspecialchars membuat input mirip HTML tampil sebagai teks.

Luaran akhir

Tautan repository: https://github.com/gemparherlangga/buku-tamu

 Tautan video demo (maksimal 3 menit): 