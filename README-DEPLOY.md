# Cara Deploy Kartu Natal Interaktif

Folder ini berisi situs statis lengkap (tanpa server, tanpa database, tanpa build step) yang siap tayang hari ini.

## Isi Folder

- `index.html` — Aplikasi lengkap (ruang pemilik untuk membuat link + kartu Natal interaktif bergaya kerajaan kuno rohani untuk penerima).
- `og-image.jpg` — Gambar pratinjau link untuk WhatsApp / media sosial (`1344 × 756 px`).

## Akses Ruang Pembuat (Khusus Pemilik)

- Penerima biasa yang membuka alamat utama (`/`) hanya melihat halaman kartu pribadi tanpa tawaran membuat undangan.
- Untuk membuka halaman pembuat link massal, buka:
  - **`https://NAMA-SITUS-ANDA.netlify.app/#pembuat`** (atau di lokal: `http://127.0.0.1:8080/#pembuat`).
- Kode akses bawaan: **`elia2026`** (dapat diubah di baris `OWNER_PASSCODE` di bagian `<script>` pada `index.html` sebelum deploy).

> Catatan: Karena situs ini murni statis tanpa backend, kode akses dan `#pembuat` menyembunyikan ruang pembuat dari penerima biasa tanpa perlu server/login.

## Deploy Cepat ke Netlify Drop (2 Menit)

1. Buka [https://app.netlify.com/drop](https://app.netlify.com/drop) dan masuk/daftar akun gratis.
2. Seret seluruh folder **`Kartu ucapan Natal`** (berisi `index.html` dan `og-image.jpg`) ke area Drop.
3. Ganti nama subdomain agar mudah dibaca (contoh: `natal-elia-2026.netlify.app`).
4. *(Opsional untuk pratinjau gambar WhatsApp)*: Ganti `content="og-image.jpg"` menjadi `content="https://NAMA-SITUS-ANDA.netlify.app/og-image.jpg"` pada tag `og:image` dan `twitter:image` di `index.html`, lalu unggah ulang.

## Checklist Sebelum Kirim Massal

- [ ] Membuka `/` tanpa hash tidak menawarkan pembuatan kartu.
- [ ] Membuka `/#pembuat` meminta kode akses (`elia2026`) dan membuka generator setelah kode benar.
- [ ] Sampul 3D terbuka ke ucapan *"Selamat Natal"* dan **menunggu diklik** sebelum masuk ke halaman pesan.
- [ ] Pilihan tema hanya **Teman** (`Athanasius`) dan **Dewasa** (`Irenaeus` — untuk orang tua, cici, dan koko di gereja).
- [ ] Layar Kartu Harapan menampilkan 12 kartu tertutup (*Cabut Kartu Harapan Anda*), bagian bintang doa sudah dihilangkan.
- [ ] Kartu terpilih menampilkan desain bingkai emas antik, nomor Romawi di atas, ilustrasi atmosferik berhalo, pita judul bawah, serta **ayat Alkitab singkat berukuran kecil**.
- [ ] Tombol **Simpan Kartu (JPG)** mengunduh kartu resolusi tinggi (`1080 × 1860 px`) siap dibagikan/diposting.
- [ ] Tombol **Lihat Arti Kartu** membuka penjelasan & rujukan ayatnya.
- [ ] Tombol **Balas via WhatsApp** memuat nama kartu dan rujukan ayat yang dipilih.
