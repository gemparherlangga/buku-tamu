# Buku Tamu Kampus

## Identitas
Nama dan NIM: **(Gempar Herlangga Irawan, A12.2025.07360)**
Tema: Buku Tamu (kasus: Buku Tamu Rani)

## Tujuan dan batas
Menerima tiga input (nama, email, pesan) melalui form HTML, memprosesnya dengan PHP
melalui metode POST, memvalidasi di server, lalu menampilkan respons.
**Belum** menyimpan data secara permanen (tanpa database) dan **tidak** mengirim email.

## Cara menjalankan
Kebutuhan: XAMPP, Apache, PHP 8.x, ekstensi mbstring aktif.
Folder: `htdocs/buku-tamu`
URL: http://localhost/buku-tamu/index.php
(Jika Apache memakai port lain, sesuaikan, mis. `http://localhost:8080/buku-tamu/index.php`.)
Jangan membuka lewat `file:///` karena PHP tidak dijalankan.

## Berkas
- `index.php` – form (nama, email, pesan; `action="proses.php"`, `method="post"`)
- `style.css` – tampilan responsif
- `proses.php` – penerima POST, validasi server, respons sukses/gagal
- `latihan.php` – latihan variabel dan percabangan (minggu 10)
- `cek-lingkungan.php`, `data-uji.php` – alat bantu lokal (opsional)

## Aturan input
- Nama: wajib, maksimal 80 karakter setelah trim.
- Email: format valid, maksimal 120 karakter.
- Pesan: wajib, maksimal 500 karakter setelah trim.
- Metode selain POST ditolak (405); nilai bukan teks ditolak (400); data tidak lolos (422).
- Semua keluaran di-encode dengan `htmlspecialchars`.

## Hasil uji aktual
Diuji pada server (PHP 8.3.6, `php -S`, permintaan dikirim dengan curl; mbstring tersedia).
Uji sisi browser (W9-01 s.d. W9-05, tangkapan layar, Network tab) **perlu dicatat sendiri** di lab.

| ID uji | Masukan | Harapan | Hasil aktual | Status |
|---|---|---|---|---|
| W12-01 | Rani; rani@example.com; Halo kampus | Sukses, 200 | Halaman "Data berhasil diterima", 200 | L |
| W12-02 | Nama 3 spasi; lainnya valid | Nama ditolak, 422 | Pesan kesalahan nama, 422 | L |
| W12-03 | Email `rani@`; lainnya valid | Email ditolak, 422 | Pesan kesalahan email, 422 | L |
| W12-04 | Pesan 3 spasi; lainnya valid | Pesan ditolak, 422 | Pesan kesalahan pesan, 422 | L |
| W12-05a | Nama 80 huruf A | Lolos | Sukses, 200 | L |
| W12-05b | Nama 81 huruf A | Ditolak | Kesalahan nama, 422 | L |
| W12-06a | Pesan 500 huruf A | Lolos | Sukses, 200 | L |
| W12-06b | Pesan 501 huruf A | Ditolak | Kesalahan pesan, 422 | L |
| W12-07a | Email 120 karakter valid | Lolos | Sukses, 200 | L |
| W12-07b | Email 121 karakter | Ditolak | Kesalahan email, 422 | L |
| W12-08 | Pesan `<b>Halo</b>` | Tampil literal | Tag di-encode (`&lt;b&gt;`), 200 | L |
| W12-09 | GET langsung ke proses.php | Ditolak, 405 | 405 | L |
| W12-10 | Nama spasi + email `rani@` + pesan Halo | Dua kesalahan | Dua pesan, 422 | L |
| W12-11 | `name="nama[]"` (data array) | 400 | 400, "Semua isian harus teks" | L |
| W11-02 | Nama `"  Rani  "` | Spasi tepi hilang | Sukses, nilai ter-trim | L |

## Perbaikan
(Isi: gejala, penyebab, perubahan, dan uji ulang dari pengalaman Anda sendiri.)

## Luaran akhir
Tautan repository: (isi tautan)
Tautan video (maks. 3 menit): (isi tautan)
