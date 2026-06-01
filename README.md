# 🪙 CuOne (Cuan) — Web Landing Page

Selamat datang di repositori kode resmi untuk **CuOne Web Landing Page**! Situs web ini dirancang sebagai beranda promosi, panduan instalasi, dan area simulasi interaktif (*Sandbox*) untuk aplikasi Android pencatatan keuangan cerdas **CuOne**.

---

## 🚀 Tentang CuOne

**CuOne** adalah aplikasi asisten finansial Android modern berbasis **Kotlin + Jetpack Compose** yang mengutamakan kedaulatan data penuh. Seluruh data transaksi pengguna disimpan langsung secara privat ke Google Spreadsheet pribadi masing-masing tanpa melalui database perantara/pihak ketiga.

### Fitur Ungkapan Utama CuOne:
- ✍️ **Pencatatan Keuangan Cerdas**: Mendukung input teks bebas (natural language processing) berbasis AI untuk mengekstrak kategori dan nominal transaksi secara instan.
- 📷 **Scan Struk (AI + OCR)**: Ekstraksi otomatis dari foto struk belanjaan berbasis Google ML Kit OCR lokal + AI Parser.
- 💬 **Asisten AI Chat**: Konsultasi anggaran keuangan dan analisis perilaku finansial 24/7 menggunakan API Key OpenRouter pribadi.
- 🔒 **100% Privat & Aman**: Otentikasi langsung via Google Drive & Sheets API, menjaga privasi finansial absolut.

---

## 🌐 Fitur Landing Page

Situs landing page ini dibangun dengan standar estetika premium dan tingkat responsivitas tinggi (Mobile-First):

1. **Prioritas Mobile Modern**: Tata letak yang disempurnakan khusus untuk layar HP, menempatkan mockup device di bagian teratas hero section untuk memberikan visualisasi produk secara instan.
2. **Simulasi Sandbox Real-Time**: Simulator interaktif yang memungkinkan pengguna mengetik teks transaksi di mock-up HP, melihat visual parsing JSON dari mesin AI, dan melihat data tersebut disinkronkan ke dalam spreadsheet Google Sheets interaktif beserta diagram alokasi budget-nya secara langsung.
3. **Motion Animation**: Transisi halaman, efek gulir bertahap (*scroll stagger reveal*), dan visualisasi alur sync yang ditenagai oleh pustaka **Motion**.
4. **Unduh Langsung (Direct Download)**: Tombol unduh APK lokal yang terintegrasi secara aman untuk mendownload installer `CuOne.apk` langsung dari server statik situs web.

---

## 🛠️ Spesifikasi Teknologi

Situs web ini dirancang dengan arsitektur modern berkinerja tinggi:

- **Core Framework**: [Astro v6](https://astro.build/) (Static Site Generation untuk performa optimal dan SEO unggul).
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) (Utility-first CSS dengan performa compiler super cepat).
- **Icons**: [Lucide Astro](https://github.com/lucide-dev/lucide) (Ikon vektor berkualitas tinggi).
- **Interactions & Animations**: [Motion](https://motion.dev/) (Library animasi vanilla JS berbasis Web Animations API berukuran mikro).
- **Package Manager**: [Bun](https://bun.sh/) (Runtime & package manager berkecepatan tinggi).

---

## 📂 Struktur Proyek

```text
/
├── public/
│   ├── favicon.png
│   ├── images/              # Aset gambar fitur & tangkapan layar aplikasi
│   └── download/
│       └── CuOne.apk        # Installer APK Android lokal untuk unduhan langsung
├── src/
│   ├── components/          # Komponen UI (Navbar, Hero, Fitur, Sandbox, dll.)
│   ├── layouts/             # Layout dasar HTML & Meta SEO
│   ├── styles/
│   │   └── global.css       # Konfigurasi custom theme & utility glassmorphism
│   └── pages/
│       └── index.astro      # Halaman utama landing page
├── package.json
└── tsconfig.json
```

---

## 💻 Panduan Menjalankan Proyek Secara Lokal

Pastikan Anda telah menginstal [Bun](https://bun.sh/) di komputer Anda.

### 1. Instal Dependensi
```bash
bun install
```

### 2. Jalankan Server Pengembangan (Local Dev Server)
Jalankan dev server dengan hot reload otomatis di port `4321`:
```bash
bun run dev
```
Buka browser Anda di `http://localhost:4321` untuk melihat situs secara lokal.

### 3. Kompilasi untuk Produksi (Build Production)
Gunakan perintah ini untuk membuat bundle statik siap deploy di folder `./dist/`:
```bash
bun run build
```

### 4. Uji Coba Bundle Produksi (Preview Build)
Untuk melakukan pengujian bundle statik hasil build secara lokal sebelum deploy:
```bash
bun run preview
```

---

## 📄 Lisensi

Proyek situs landing page ini bersumber terbuka (Open Source) di bawah naungan lisensi **MIT License**. Anda dipersilakan menyalin, memodifikasi, dan menyebarluaskan repositori ini demi kebutuhan pembelajaran atau deployment independen.
