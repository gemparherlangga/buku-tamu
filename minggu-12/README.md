Buku Tamu Kampus
Identitas

Nama dan NIM: Gempar Herlangga Irawan, A12.2025.07360 Tema: Buku Tamu (kasus: Buku Tamu Rani)

Tujuan dan batas

Menerima tiga input (nama, email, pesan) melalui form HTML, memprosesnya dengan PHP lewat metode POST, memvalidasi di server, lalu menampilkan respons sukses atau daftar perbaikan. Aplikasi belum menyimpan data secara permanen (tanpa database) dan tidak mengirim email. Respons sukses hanya menampilkan data kembali.

Cara menjalankan

Kebutuhan: XAMPP, Apache, PHP 8.x, ekstensi mbstring aktif. Folder: htdocs/buku-tamu URL: http://localhost/buku-tamu/index.php (Jika Apache memakai port lain, sesuaikan, misalnya http://localhost:8080/buku-tamu/index.php.) Jangan membuka lewat file:/// karena PHP tidak dijalankan. GitHub Pages juga tidak menjalankan PHP, jadi demo memakai localhost.

Berkas
index.php — form (action="proses.php", method="post")
style.css — tampilan responsif
proses.php — penerima POST: cek metode, baca, cek bentuk, trim, validasi, respons
latihan.php — latihan variabel dan percabangan (minggu 10)
cek-lingkungan.php — alat bantu pemeriksaan versi PHP dan mbstring (opsional)
data-uji.php — alat bantu pembuat data batas 80/81, 500/501, 120/121 (opsional)
Aturan input
Kolom	Aturan (setelah trim)	Pesan kesalahan
Nama	Wajib; maksimal 80 karakter	Nama wajib diisi, maksimal 80 karakter.
Email	Format valid; maksimal 120 karakter	Email belum valid atau terlalu panjang.
Pesan	Wajib; maksimal 500 karakter	Pesan wajib diisi, maksimal 500 karakter.

Kode status: 200 sukses, 405 metode bukan POST, 400 isian bukan teks, 422 data gagal validasi. Semua keluaran di-encode dengan htmlspecialchars.

Hasil uji aktual

Diperiksa pada server (PHP 8.3.6, php -S, permintaan dengan curl, mbstring tersedia). Validasi di sisi browser (required, maxlength, type="email") dilewati karena curl mengirim langsung ke server, sehingga yang terbukti adalah validasi server.

ID uji	Masukan atau tindakan	Harapan	Hasil aktual	Status
W12-01	Rani; rani@example.com; Halo kampus	Sukses, 200	"Data berhasil diterima", tiga nilai sesuai, 200	L
W12-02	Nama 3 spasi; lainnya valid	Nama ditolak, 422	Pesan kesalahan nama, 422	L
W12-03	Email rani@; lainnya valid	Email ditolak, 422	Pesan kesalahan email, 422	L
W12-04	Pesan 3 spasi; lainnya valid	Pesan ditolak, 422	Pesan kesalahan pesan, 422	L
W12-05a	Nama 80 huruf A	Lolos panjang	Sukses, 200	L
W12-05b	Nama 81 huruf A	Ditolak	Kesalahan nama, 422	L
W12-06a	Pesan 500 huruf A	Lolos panjang	Sukses, 200	L
W12-06b	Pesan 501 huruf A	Ditolak	Kesalahan pesan, 422	L
W12-07a	Email valid 120 karakter	Lolos panjang	Sukses, 200	L
W12-07b	Email valid 121 karakter	Ditolak	Kesalahan email, 422	L
W12-08	Pesan <b>Halo</b>	Tag tampil literal	Di-encode menjadi &lt;b&gt;Halo&lt;/b&gt;, tidak tebal	L
W12-09	GET langsung ke proses.php	Ditolak, 405	HTTP 405	L
W12-10	Nama spasi; email rani@; pesan Halo	Dua kesalahan	Dua pesan kesalahan, 422	L
W12-11	name="nama[]" (data array)	Ditolak, 400	HTTP 400, "Semua isian harus berupa teks."	L

Catatan: email 120 dan 121 karakter dibentuk dari 60 huruf a + @ + 55 (atau 56) huruf b + .com.

Uji yang perlu Anda amati sendiri di browser

Hasil di atas dari lingkungan pengujian saya. Ulangi di XAMPP Anda dengan langkah modul 12.4 (novalidate dan maxlength dilepas sementara), lalu isi kolom ini:

ID uji	Tindakan	Hasil aktual di komputer Anda	Status
W12-01	Kiriman normal lewat form	........	L / G
W12-02	Nama spasi, lihat status di Network	........	L / G
W12-03	Email rani@, lihat status di Network	........	L / G
W12-05	Nama 80 dan 81 huruf	........	L / G
W12-06	Pesan 500 dan 501 huruf	........	L / G
W12-07	Email 120 dan 121 karakter	........	L / G
W12-08	Pesan <b>Halo</b>	........	L / G
Pemulihan	novalidate dihapus; maxlength 80/120/500 dan required kembali; satu kiriman normal diulang	........	L / G

Bukti: satu tangkapan layar hasil normal, satu kegagalan server (status 422 di Network), dan catatan kasus batas. Simpan di folder bukti/.

Perbaikan

Gejala: ........ Penyebab: ........ Pemeriksaan: ........ Perubahan: ........ Uji ulang: ........

Hubungan name, POST, validasi, dan encoding

name pada form menentukan kunci $_POST; id hanya untuk label. PHP membaca nilai, menolak bila bukan teks (400), lalu trim. Validasi memakai mb_strlen dan filter_var; bila $errors berisi anggota, status 422 dan daftar perbaikan tampil, jika kosong respons sukses tampil. htmlspecialchars memastikan input mirip HTML tampil sebagai teks.

Luaran akhir

Tautan repository: (isi tautan) Tautan video (maksimal 3 menit): (isi tautan)