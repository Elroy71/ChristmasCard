# PRD: Kartu Natal Interaktif

Elia · 25 Desember 2026 · Draf v3

## Ringkasan

Kartu Natal digital yang terasa seperti kartu fisik dan hidup seperti undangan digital. Dirancang untuk layar HP, dibagikan lewat WhatsApp, tanpa install dan tanpa login. Target tayang di hari Natal dan dipakai sepanjang masa Natal.

## Masalah dan tujuan

Ucapan Natal di WA umumnya berupa teks atau gambar terusan yang terasa generik. Tujuannya:

- Setiap penerima merasa disapa secara pribadi, dengan namanya sendiri.
- Ada momen interaktif 1–2 menit yang membuat penerima ingin membalas.
- Pengirim bisa menyiapkan 30 kartu dalam waktu kurang dari 10 menit.

Di luar cakupan v1: login, database, pengiriman WA otomatis, unggah foto, dan pelacakan siapa yang sudah membuka.

## Pengguna dan alur

- **Pengirim:** buka halaman pembuat, isi nama pengirim, tempel daftar nama penerima, pilih tema, lalu ketuk tombol Kirim WA per nama.
- **Penerima:** ketuk link, buka sampul kartu, baca ucapan, buka kado, pilih satu Kartu Harapan, lalu balas via WA.

## Fitur

| Prioritas | Fitur | Keterangan |
| --- | --- | --- |
| P0 | Sampul 3D | Kartu bernama penerima, ikut miring saat disentuh, lalu terbuka seperti kartu lipat |
| P0 | Isi kartu | Ucapan sesuai tema: keluarga, teman, jemaat |
| P0 | Langit bintang | Lima bintang, tiap ketukan memunculkan satu doa |
| P0 | Kado dan Kartu Harapan | Kado terbuka, lima kartu tertutup keluar, penerima memilih satu |
| P0 | Balas via WA | Teks balasan memuat judul dan ayat kartu yang dipilih |
| P0 | Generator massal | Satu nama per baris menjadi satu link per orang |
| P1 | Pesan khusus | Kalimat pribadi per penerima |
| P1 | Musik dan foto | Musik mati secara default, audio bebas lisensi |

## Kartu Harapan

Ada 24 kartu. Tiap kartu memuat judul, simbol, rujukan ayat, dan kalimat berkat berupa parafrasa.

- **Harapan dan arah:** Harapan, Awal Baru, Tuntunan, Hikmat, Waktu Tuhan, Terang.
- **Berkat dan pemeliharaan:** Berkat, Pemeliharaan, Gembala, Usaha, Keluarga, Syukur.
- **Damai dan pemulihan:** Damai, Kelegaan, Pemulihan, Penghiburan, Kesetiaan, Perlindungan.
- **Kekuatan dan kasih:** Kekuatan, Keberanian, Penyertaan, Sukacita, Kasih, Pengharapan.

Kartu ini adalah penguatan, bukan ramalan. Aplikasi tidak memakai istilah tarot agar nyaman bagi semua penerima.

## Desain

- **Arah:** tenang dan mewah, seperti kartu cetak berfoil emas. Tanpa warna pelangi, clip art, atau animasi yang berebut perhatian.
- **Warna:** hijau cemara `#0F261F`, gading `#F6EFE0`, emas lembut `#C9A96A`, merah beri `#7D2E33`.
- **Huruf:** Cormorant Garamond untuk judul dan ucapan, Nunito Sans untuk tombol.
- **Mobile default:** satu layar satu aksi, lebar kartu maksimal 390 px, tombol minimal 48 px. Di laptop kartu tetap di tengah.
- **Gerak:** sampul 3D, kartu yang melesat dari kado, balik kartu dengan sinar emas, dan salju tipis. Animasi dimatikan bila HP meminta gerak minimal.

## Teknis

- Situs statis HTML, CSS, dan JavaScript, tanpa backend.
- Data kartu disimpan di bagian hash link, misalnya `/#to=Budi&from=Elia&tema=teman`. Nomor HP tidak dimasukkan ke link.
- Tombol kirim memakai `https://wa.me/?text=...`, lalu pengirim memilih kontak di WA.
- Pratinjau link di WA sama untuk semua penerima, karena pratinjau per nama memerlukan server.

## Deploy

1. Unduh `index.html` dan letakkan dalam satu folder.
2. Buat akun gratis Netlify, lalu seret folder ke Netlify Drop (alternatif: Vercel atau GitHub Pages).
3. Ganti nama subdomain agar mudah dibaca.
4. Buka alamat situs untuk membuat link, lalu uji satu kartu di HP sebelum dikirim massal.

## Kriteria selesai

- Kartu terbuka lancar di Chrome Android dan Safari iPhone.
- Nama dengan spasi, titik, atau gelar (misalnya Pdt.) tampil benar.
- Seluruh alur penerima selesai dalam 2 menit.
- Link balasan WA terisi dengan benar.

## Risiko

- **Waktu sempit:** hari ini sudah Natal, jadi P1 ditunda.
- **WA tidak bisa kirim massal lewat link:** setiap penerima tetap satu ketukan.
- **Link dicurigai:** sertakan sapaan pribadi di teks WA.
- **Halaman pembuat terbuka untuk umum:** tidak ada data tersimpan, jadi risikonya rendah.

## Keputusan

- Kuis diganti dengan Kartu Harapan.
- Musik tidak masuk v1, dan ada tiga tema.
