# Academic Quick-Add Calendar

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://academic-quick-add-calendar.vercel.app)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#teknologi-yang-digunakan)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](#teknologi-yang-digunakan)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#teknologi-yang-digunakan)

**Academic Quick-Add Calendar** adalah aplikasi web statis (*zero-backend*) yang dirancang untuk membantu mahasiswa mencatat dan menjadwalkan pengingat tugas kuliah ke **Google Calendar** secara instan menggunakan format 6 poin standar.

---

## Fitur Utama

- **Form 6 Poin Standar Tugas Kuliah:** Nama Mata Kuliah, Deadline Pengumpulan (default otomatis `+7 hari`), Jenis Tugas (*dropdown* + opsi **Lainnya** kustom), Pengingat & Durasi, Pengulangan Mingguan, serta Catatan Tambahan.
- **Preset Pengingat Cepat:** Tombol sekali klik untuk jadwal rutin (**Jumat 10:00 WIB** & **Selasa 20:00 WIB**) dengan pilihan durasi event (`30 menit`, `1 jam`, `2 jam`).
- **Pengulangan Mingguan Tervalidasi (`RRULE`):** Mendukung jadwal berulang mingguan dengan validasi wajib tanggal berakhir agar jadwal tetap terkendali.
- **Integrasi Langsung Google Calendar:** Menghasilkan tautan *Quick-Add* (`calendar.google.com/calendar/render`) dengan zona waktu `Asia/Jakarta` (WIB).
- **Ekspor `.ics` & Salin Teks:** Mendukung unduhan file kalender standar RFC 5545 (`.ics`) untuk Apple Calendar/Outlook serta fitur salin ringkasan teks.
- **Pratinjau Langsung (*Live Preview*):** Memperlihatkan format judul, jadwal, dan detail deskripsi secara *real-time* saat mengetik.
- **Riwayat Tugas Lokal (`localStorage`):** Menyimpan hingga 30 riwayat tugas di browser lengkap dengan fitur **Muat ke Form** untuk pengeditan cepat.
- **Mode Gelap & Mode Terang:** Dilengkapi tombol *toggle* tema yang otomatis tersimpan di preferensi browser.

---

## Teknologi yang Digunakan

- **HTML5** (Single-file architecture, tanpa proses *build*)
- **Tailwind CSS** (CDN, responsif *mobile-first* & dukungan `darkMode: 'class'`)
- **Vanilla JavaScript (ES6+)** (URL Parameter Builder, RFC 5545 `.ics` Generator, `localStorage` State Management)

---

## Cara Menggunakan

1. Buka aplikasi melalui tautan **Live Demo** di Vercel atau buka file `index.html` langsung di browser.
2. Isi **Form 6 Poin Tugas Kuliah** di sisi kiri.
3. Periksa hasil format pada panel **Pratinjau Langsung** di sisi kanan.
4. Klik **Tambah ke Google Calendar** untuk membuka tab Google Calendar dengan seluruh detail terisi otomatis, atau klik **Unduh .ics** untuk aplikasi kalender lainnya.

---

## Struktur Proyek

```text
academic-quick-add-calendar/
├── index.html      # Aplikasi utama (HTML, Tailwind CSS, & JavaScript)
└── README.md       # Dokumentasi proyek
```

---

## Lisensi

Proyek ini dibuat untuk kebutuhan portofolio dan produktivitas akademik. Bebas digunakan dan dikembangkan lebih lanjut.