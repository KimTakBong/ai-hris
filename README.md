# AI HRIS

Satu dashboard untuk agency & management, dengan sistem KPI dan laporan karyawan berbasis AI.

AI HRIS dibuat untuk bisnis agency & management yang timnya kecil dan kebanyakan remote: agency cari client dan leads brand, management urus talent dan campaign brand. Sistem ini menyatukan data bisnis, data kehadiran/aktivitas, dan data performa karyawan di satu tempat — bukan di dashboard dan aplikasi yang terpisah-pisah.

> Status: prototype. File `index.html` masih memakai data dummy untuk menunjukkan layout. Lihat bagian "Data dummy" di bawah.

## Yang bisa dilakukan sistem ini

- **Satu dashboard untuk semua data** — income, pipeline leads, talent & campaign, performa tim, dan insight AI, dalam satu tampilan. Owner melihat semua, karyawan hanya melihat dirinya sendiri.
- **Generate sales** — kumpulkan leads brand, lacak pipeline dari baru → di-pitch → dibalas → negosiasi → closing/gagal, dan pitching pertama dibantu AI.
- **KPI per role, full dinamis** — jumlah KPI tidak dikunci (bisa 3, bisa 10), bobot dinamis dan total otomatis 100%. KPI pencari leads beda dengan editor, dan beda lagi dengan HRD.
- **Laporan harian per role** — AI yang merancang form laporan harian dari jobdesk + KPI tiap role, setelah di-approve owner. Format form stabil dari hari ke hari; karyawan mengisi form yang sama setiap hari.
- **Evaluasi AI mingguan & bulanan** — AI merangkum laporan harian jadi profil performa per karyawan, menilai tiap KPI dalam %, dan menampilkan tren: meningkat, stagnan, atau menurun.
- **Bibo Tracking masuk ke dashboard performance** — data jam aktif dan aktivitas kerja dipakai sebagai pembanding laporan harian, bukan sebagai vonis. Kalau laporan dan data Bibo tidak cocok, AI nge-flag buat diklarifikasi.

## Isi repo

| File | Isi |
| --- | --- |
| `README.md` | Dokumen ini. |
| `index.html` | Prototype dashboard interaktif (satu file statis, tanpa backend). |
| `spec.md` | Spesifikasi lengkap: model bisnis, sistem KPI, flow laporan, dan design system. |

## Cara lihat prototype

Buka `index.html` di browser. Tidak perlu install apa-apa dan tidak perlu backend — grafiknya SVG + JS sendiri, tanpa dependensi eksternal.

Yang ada di prototype:

1. **Overview uang** — income vs target, closing dari leads, pembagian management vs agency (grafik donut + bar target vs realisasi).
2. **Sales / Leads** — funnel pipeline dengan % konversi, grafik garis leads mingguan vs target, leads per karyawan.
3. **Talent & Campaign** — daftar talent, niche, followers, rate card, campaign, dan income per talent.
4. **Tim & Performance** — skor KPI per karyawan, tren, laporan harian masuk, jam Bibo vs jam laporan. Klik satu baris untuk membuka detail karyawan.
5. **AI Insight** — rangkuman mingguan dan bulanan, plus saran perbaikan.

Ada tab filter di atas (Semua / Uang / Sales / Talent / Tim / AI Insight) untuk menyaring bagian yang mau dilihat.

## Data dummy

Semua angka di `index.html` adalah **data dummy**, dengan banner kuning di atas halaman. Contoh yang dipakai di prototype:

- Income Rp 85 jt dari target Rp 120 jt (71%), 12 closing dari 210 leads.
- Karyawan pencari leads: target 500 leads & 5 closing sebulan, realisasi 50 + 150 + 100 + 50 = 350 leads (70%, kuantitas gagal) tapi 10 closing (200%, kualitas 2x lipat).
- Daftar talent masih kosong dan sengaja tidak dikarang — diisi saat setup.

Jangan pakai angka-angka itu sebagai data bisnis beneran.

## Data yang harus di-supply saat setup

Biar dashboard keisi dengan data asli, yang dibutuhkan dari owner:

1. Daftar talent: nama, platform, niche, followers, rate card.
2. Jobdesk + KPI per karyawan/role.
3. Kategori brand target pertama (misal beauty, F&B, fashion, gaming).
4. Akses Bibo Tracking (self-hosted atau cloud) untuk auto-sync — alamat & port kalau self-hosted, akses export/API kalau cloud.
5. Deal/closing yang sudah jalan: brand, nominal, tanggal, talent/client-nya.

Urutan kerjanya mengikuti dashboard: owner kasih data talent + KPI per role → AI buatkan form laporan harian → karyawan isi harian → data Bibo masuk otomatis → dashboard terisi.

## Cara kerja sistem (ringkas)

1. Owner cerita jobdesk tiap karyawan + KPI-nya.
2. AI buatkan form laporan harian yang cocok per role.
3. Form di-approve (bisa diedit dan didiskusikan dulu).
4. Tiap karyawan terima formnya masing-masing dan bisa lihat progresnya sendiri.
5. Karyawan isi form harian.
6. Tiap minggu: laporan mingguan ke karyawan + owner.
7. Tiap bulan: laporan bulanan ke karyawan + owner.

Detail lengkapnya ada di `spec.md`.

## Rencana build

- [x] Spesifikasi dan prototype dashboard (data dummy)
- [ ] Backend + database untuk KPI dinamis, form per role, dan laporan
- [ ] Integrasi Bibo Tracking (auto-sync)
- [ ] Laporan mingguan/bulanan AI otomatis
- [ ] Modul leads & pitching pertama (AI-assisted)

Stack yang direncanakan: Laravel + MySQL/PostgreSQL untuk backend, dashboard dirender generik dari definisi KPI (bukan di-code per KPI).

## Kontribusi

Repo ini masih tahap awal. Kalau mau ikut mengembangkan: mulai dari `spec.md`, cek `index.html` untuk layout yang sudah disepakati, dan jangan commit data asli (nama talent, kontak brand, atau angka bisnis beneran) ke repo ini sebelum ada pemisahan data contoh dan data produksi.
