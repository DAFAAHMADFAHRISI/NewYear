# New Year Countdown

Aplikasi countdown real-time menuju Tahun Baru dengan animasi kembang api dan efek visual menggunakan Svelte dan Vite. **Otomatis menyesuaikan untuk tahun-tahun berikutnya!**

## Struktur Folder

```
2025-2026/
├── node_modules/          # Dependencies (dibuat setelah npm install)
├── src/
│   ├── components/        # Komponen Svelte
│   │   ├── Countdown.svelte      # Logika countdown timer
│   │   ├── Fireworks.svelte      # Animasi kembang api
│   │   └── NewYearText.svelte    # Teks animasi "Happy New Year"
│   ├── App.svelte        # Komponen utama penggabung
│   ├── main.js           # Entry point aplikasi
│   └── app.css           # Global styles
├── index.html            # HTML utama
├── package.json          # Dependencies dan scripts
├── vite.config.js        # Konfigurasi Vite
├── svelte.config.js      # Konfigurasi Svelte
└── README.md            # Dokumentasi
```

## Instalasi

### 1. Pastikan Node.js Terinstall

```bash
node --version
```

Jika belum terinstall, download dari [nodejs.org](https://nodejs.org/)

### 2. Buat Project (jika belum ada)

Jika folder masih kosong, jalankan:

```bash
npm init -y
```

### 3. Install Dependencies

```bash
npm install
```

Atau install manual:

```bash
npm install vite @sveltejs/vite-plugin-svelte svelte --save-dev
```

### 4. Jalankan Development Server

```bash
npm run dev
```

Aplikasi akan berjalan di `http://localhost:5173`

### 5. Build untuk Production

```bash
npm run build
```

File hasil build akan ada di folder `dist/`

### 6. Preview Build Production

```bash
npm run preview
```

## Fitur

- ✅ **Countdown real-time** menuju Tahun Baru berikutnya (otomatis)
- ✅ **Update setiap 1 detik**
- ✅ **Animasi kembang api** yang dioptimasi (60 FPS)
- ✅ **Teks "Happy New Year"** dengan tahun dinamis
- ✅ **Glow effect** pada teks
- ✅ **Responsive design** (desktop & mobile)
- ✅ **Dark background** dengan radial gradient
- ✅ **CSS animations** tanpa library eksternal
- ✅ **Optimasi performa** - ringan dan cepat
- ✅ **Tahun dinamis** - tidak perlu update manual setiap tahun
- ✅ **Tombol Preview** untuk melihat animasi kembang api

## Komponen

### Countdown.svelte
Menghitung dan menampilkan sisa waktu dalam format: Hari : Jam : Menit : Detik

### Fireworks.svelte
Menampilkan animasi partikel kembang api yang muncul secara acak di layar

### NewYearText.svelte
Menampilkan teks "Happy New Year" dengan tahun dinamis, animasi gradient dan glow effect

### App.svelte
Komponen utama yang menggabungkan semua komponen dan mengatur logika tampilan

## Teknologi

- **Svelte 4** - Framework JavaScript
- **Vite 5** - Build tool dan dev server
- **CSS3** - Animasi dan styling

## Optimasi Performa

Aplikasi telah dioptimasi untuk performa yang lebih baik:
- Menggunakan `requestAnimationFrame` untuk animasi 60 FPS
- Membatasi jumlah partikel maksimal (80 partikel)
- Menghapus efek trail yang berat
- Optimasi CSS dengan `will-change`

Lihat detail lengkap di [OPTIMASI.md](./OPTIMASI.md)

## Fitur Dinamis

Aplikasi **otomatis menghitung tahun berikutnya** berdasarkan tanggal saat ini. Tidak perlu update kode setiap tahun!

- Jika saat ini 2025 → countdown ke 1 Januari 2026
- Jika sudah 2026 → countdown ke 1 Januari 2027
- Dan seterusnya...

