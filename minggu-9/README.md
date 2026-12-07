Buku Tamu Kampus — Minggu 9: Membangun Form
## Identitas
Nama dan NIM: Gempar Herlangga Irawan,A12.2025.07360
Tema: Buku Tamu (kasus: Buku Tamu Rani)

## Tujuan dan batas
Membuat form HTML berlabel dengan tiga kolom (nama, email, pesan) yang dikirim ke proses.php dengan metode POST. Pada minggu ini penerima belum dibuat dan belum ada kode PHP yang memproses data.

## Cara menjalankan
Kebutuhan: XAMPP dengan Apache (MySQL tidak diperlukan). Folder: htdocs/buku-tamu URL: http://localhost/buku-tamu/index.php Jangan membuka lewat file:///.

## Berkas
- index.php — form dengan action="proses.php" dan method="post"
- style.css — tampilan responsif dan penanda fokus keyboard

## Kolom form
Label	id	name	Jenis	Batas
Nama	nama	nama	text, required	maks. 80
Email	email	email	email, required	maks. 120
Pesan	pesan	pesan	textarea, required	maks. 500

Pasangan for pada label cocok dengan id input. Kunci kiriman ditentukan oleh name, bukan oleh id.

Hasil uji aktual

Diperiksa pada server (PHP 8.3, php -S, curl):

ID uji	Pemeriksaan	Hasil aktual	Status
W9-00	index.php dan style.css dapat dimuat	HTTP 200 keduanya	L
W9-00b	Atribut form	action="proses.php", method="post", tiga pasang for/id/name cocok	L
W9-00c	Kirim form ke proses.php (belum dibuat)	HTTP 404, sesuai catatan modul	L

Uji berikut harus diamati sendiri di browser (isi kolom Hasil aktual dan Status):

ID uji	Tindakan	Harapan	Hasil aktual	Status
W9-01	Nama kosong; email dan pesan valid; Kirim	Browser menahan dan memberi petunjuk nama	........	L / G
W9-02	Email diisi rani; Kirim	Browser menahan karena format email	........	L / G
W9-03	Klik label Nama, Email, Pesan	Fokus berpindah ke kendali yang sesuai	........	L / G
W9-04	Tab sampai tombol Kirim	Urutan fokus wajar dan terlihat	........	L / G
W9-05	Viewport sekitar 360 piksel	Kendali muat tanpa gulir horizontal	........	L / G

Bukti: satu tangkapan layar form (letakkan di folder bukti/).

Perbaikan

Gejala: ........ Penyebab: ........ Perubahan: ........ Uji ulang: ........

Alasan teknis (jawaban checkpoint)

Kotak input yang terlihat belum tentu terkirim. Kunci kiriman mengikuti atribut name, sedangkan id hanya menghubungkan label dan elemen pada DOM.