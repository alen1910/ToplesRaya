# Rona Raya — Website Kue Kering Hari Raya

Website e-commerce statis untuk bisnis kue kering rumahan seperti nastar, kastengel, putri salju, dan hampers. Dibuat dengan HTML, CSS, dan JavaScript vanilla tanpa framework atau proses build.

## Struktur proyek

```text
kue-kering-raya/
├── index.html
├── admin.html
├── css/
│   └── style.css
├── js/
│   ├── app.js
│   └── admin.js
├── vercel.json
├── netlify.toml
├── .nojekyll
└── README.md
```

## Menjalankan secara lokal

1. Ekstrak ZIP.
2. Buka `index.html` langsung di browser, atau jalankan static server dari folder proyek, misalnya `python -m http.server 8000`.
3. Buka `http://localhost:8000`.
4. Halaman admin ada di `admin.html`.

Koneksi internet diperlukan untuk memuat font Google. Website tetap dapat digunakan tanpa font tersebut karena tersedia font fallback.

## Admin demo

- URL: `admin.html`
- Username: `admin`
- Password: `ronaraya123`

Admin dapat menambah, melihat, mengubah, dan menghapus produk serta artikel microblog. Data disimpan di `localStorage` browser sehingga hanya tersedia pada browser/perangkat yang sama. Hapus data situs/browser dapat menghapus data demo.

**Penting:** login ini hanya simulasi frontend. Kredensial dan data tidak dilindungi server; jangan gunakan untuk informasi sensitif atau sebagai autentikasi produksi. Untuk penggunaan nyata, sambungkan backend, database, dan autentikasi yang aman.

## Personalisasi sebelum digunakan

- Ganti nomor WhatsApp contoh `6280000000000` pada tautan WhatsApp di `index.html`.
- Sesuaikan nama bisnis, cerita, daftar produk, harga, dan kontak.
- Testimoni saat ini adalah contoh demonstrasi, bukan ulasan pelanggan terverifikasi.
- Produk awal dan artikel contoh dapat diubah dari dashboard admin.
- Visual produk dibuat menggunakan CSS sehingga tidak bergantung pada gambar eksternal.

## Deploy ke Vercel

1. Unggah seluruh isi folder ke repository GitHub.
2. Masuk ke Vercel dan pilih **Add New → Project**.
3. Import repository tersebut.
4. Framework preset: **Other**. Build command kosong/tidak digunakan; output static dari root.
5. Klik **Deploy**. `vercel.json` menyetel `cleanUrls`.

## Deploy ke Netlify

1. Unggah seluruh isi folder ke repository GitHub, atau drag-and-drop folder proyek ke Netlify.
2. Jika memakai Git, pilih **Add new site → Import an existing project**.
3. Build command kosong; publish directory `.` (root).
4. Deploy. Header keamanan dasar diatur melalui `netlify.toml`.

## Deploy ke GitHub Pages

1. Buat repository GitHub baru dan unggah seluruh isi folder proyek ke root repository.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
5. Tunggu proses deployment dan buka URL Pages yang diberikan GitHub.

File `.nojekyll` disertakan. Semua aset menggunakan path relatif agar berfungsi pada URL project site seperti `username.github.io/nama-repo/`.

## Catatan teknis

- Tidak membutuhkan npm, bundler, atau database.
- Animasi masuk saat scroll menggunakan IntersectionObserver dan menghormati `prefers-reduced-motion`.
- Navigasi mobile dapat dibuka melalui tombol menu.
- Data admin dibaca website publik dari `localStorage` pada origin yang sama.
- Tidak ada dependensi Three.js pada versi ini; ilustrasi hero dan gerakan dibuat dengan CSS ringan agar kompatibel saat dibuka langsung sebagai file lokal maupun di static hosting.
