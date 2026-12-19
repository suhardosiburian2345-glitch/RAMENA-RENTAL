# RAMENA RENTAL — Website Sederhana

Website ini dibuat menggunakan HTML, CSS, dan JavaScript murni tanpa AI, framework, atau database.

## Struktur
- `index.html` — Beranda
- `tentang.html` — Tentang rental
- `katalog.html` — Katalog 10 motor
- `detail.html` — Detail kendaraan
- `galeri.html` — Galeri
- `fitur.html` — Lima fitur interaktif
- `kontak.html` — Formulir dan validasi
- `css/style.css` — Tampilan dengan warna utama biru
- `js/data.js` — Data 10 kendaraan
- `js/app.js` — Logika JavaScript

## Menjalankan
1. Ekstrak ZIP.
2. Buka folder `RAMENA_RENTAL_Final` di Visual Studio Code.
3. Jalankan `index.html` dengan ekstensi Live Server.
4. Koneksi internet diperlukan untuk memuat foto ilustrasi dari Unsplash.

## Fitur dan validasi
- Katalog berisi 10 kendaraan contoh.
- Nomor HP wajib diawali `08` dan berjumlah 10–13 digit.
- Kode pesanan menggunakan format dua huruf kapital dan tiga angka, misalnya `TB123`.
- Pesan dibatasi 30–200 karakter dengan penghitung langsung.
- Tanggal kunjungan tidak boleh sebelum tanggal hari ini.
- Nama minimal dua kata dan tidak mengandung angka.
- Kalkulator diskon: 5% (3–4 hari), 10% (5–6 hari), 15% (7 hari atau lebih).
- Keranjang disimpan pada `localStorage` browser.
- Kuis terdiri dari lima soal.
- Simulasi pemesanan menampilkan ringkasan.
- Estimator biaya menggunakan slider.

## Catatan
Nama motor, harga, dan gambar adalah data contoh. Sesuaikan dengan data asli RAMENA RENTAL. Formulir hanya melakukan validasi di browser dan belum mengirim data ke server.