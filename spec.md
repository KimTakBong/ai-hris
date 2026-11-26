# AI HRIS — Agency & Management

Spesifikasi sistem: satu dashboard untuk agency & management, dengan sistem KPI dan laporan karyawan berbasis AI.

Dokumen ini adalah spesifikasi produk, bukan catatan untuk satu klien. Semua contoh di bawah ini memakai angka dan role contoh — jumlah talent, jumlah karyawan, target, dan KPI diisi per bisnis saat setup.

## Model bisnis yang didukung

Sistem ini dibuat untuk bisnis yang punya dua model yang saling terhubung: agency dan management.

- **Management:** menerima brand yang mau beriklan lewat talent-nya.
- **Agency:** mencari KOL lain di luar talent management, dan tugas utamanya adalah reach out ke brand dan mencari client.

Cara kerja dua model itu berbeda:

- Management tidak reach out sendiri ke brand untuk mencari calon client.
- Tugas reach out ke brand dan mencari client ada di sisi agency.

Jadi agency adalah mesin pencari client-nya, sedangkan management adalah sisi yang menyediakan talent untuk brand yang mau beriklan.

## Kebutuhan awal

Ada tiga kebutuhan utama yang sistem ini jawab:

1. Dashboard untuk dua model bisnis, agency dan management.
2. Generate sales, yaitu mengumpulkan leads brand.
3. Alternatif Hubstaff untuk karyawan remote — salah satunya Bibo Tracking.

Ketiga kebutuhan ini kemudian berkembang: dashboard-nya bukan dashboard terpisah, dan ada satu sistem tambahan yaitu sistem KPI dan laporan karyawan.

## Peluang agentic AI

AI agentic dipakai untuk pekerjaan riset dan outreach yang selama ini manual, antara lain:

- Mencari KOL yang cocok dengan brief.
- Mencari postingan yang viral sebagai bahan pitching.
- Mencari leads brand untuk agency.
- Melakukan pitching pertama ke brand.
- Kalau brand membalas, tim internal yang melanjutkan pembicaraannya.

Sumber leads yang dipakai antara lain LinkedIn, brand yang sedang beriklan, brand yang sudah pernah bekerja sama dengan KOL lain di Instagram atau TikTok, brand yang aktif berjualan di marketplace, dan brand yang pernah memakai kompetitor talent.

Alasannya praktis: tim agency biasanya kecil dan kebanyakan remote, jadi bantuan di pencarian leads dan pitching awal berdampak besar kalau bisa jalan.

## Satu dashboard untuk semua data

Bukan dua dashboard terpisah untuk agency dan management. Yang dibangun adalah satu dashboard untuk semua data, jadi benar-benar satu pintu.

Data dari Bibo Tracking juga harus masuk ke dashboard ini, khususnya ke dashboard performance. Jadi Bibo Tracking bukan sistem yang berdiri sendiri dan dibuka terpisah, melainkan salah satu sumber data yang tampil di dalam dashboard utama bersama data agency, management, dan laporan karyawan.

## Sistem KPI dan laporan karyawan

Selain dashboard bisnis, ada satu sistem lagi: sistem evaluasi karyawan berdasarkan KPI.

Alur besarnya seperti ini:

- Setiap karyawan punya task goal masing-masing.
- Setiap karyawan harus mengirim laporan harian ke satu portal, berisi progres kerjanya hari itu.
- Setiap minggu, agent AI merangkum laporan harian tersebut dan membuat profil karyawan: performanya bagaimana.
- Owner memberikan KPI untuk setiap orang atau role.
- AI menilai progres mingguan karyawan dibandingkan KPI tersebut: sudah berapa persen, kira-kira memuaskan atau tidak.
- Laporan mingguan bisa dilihat oleh owner dan oleh karyawan yang bersangkutan. Tujuannya supaya karyawan yang performanya masih kurang di minggu ini masih punya kesempatan memperbaikinya di minggu-minggu berikutnya.
- Setiap bulan ada laporan bulanan. Dari minggu-minggu yang sudah dijalani, terlihat apakah karyawan tersebut meningkat, stagnan, atau performanya menurun.

Jadi seluruh penilaian didasarkan pada perbandingan antara KPI yang ditetapkan owner dan laporan harian yang dikirim karyawan.

### Contoh: karyawan pencari leads

Contoh ini memakai karyawan yang tugasnya mencari leads, dengan goal besarnya mencari income.

Owner menetapkan KPI untuk karyawan ini menjadi 3 poin:

- Kualitas leads.
- Kuantitas leads.
- Progress pribadi karyawan tersebut.

Target bulanannya (contoh):

| KPI | Target sebulan |
| --- | ---: |
| Kuantitas leads | 500 leads |
| Kualitas leads (closing) | 5 closing |

Target kuantitas itu bisa dipecah per minggu. Hasil contohnya:

| Minggu | Leads |
| --- | ---: |
| Minggu 1 | 50 |
| Minggu 2 | 150 |
| Minggu 3 | 100 |
| Minggu 4 | 50 |
| **Total** | **350** |

Dari total 350 leads, penilaian kuantitasnya adalah 350 dari target 500, yaitu 70%. Artinya KPI kuantitas tidak tercapai.

Namun dari 350 leads tadi ternyata bisa menjadi 10 closing project. Dibandingkan target 5 closing, hasilnya 200%, atau 2 kali lipat dari target. Artinya KPI kualitas leads karyawan ini justru sangat bagus.

Untuk KPI ketiga, personal progress, AI yang menilai performa karyawan tersebut selama sebulan: bagaimana perkembangannya, apakah memuaskan, dan berapa persen tingkat kepuasannya.

Contoh ini menunjukkan kenapa penilaiannya tidak bisa hanya melihat satu angka. Seorang karyawan bisa gagal di kuantitas, tapi sangat berhasil di kualitas.

## Prinsip design: AI agentic first dan full dinamis

Prinsip utama sistem ini adalah AI agentic first.

Bobot KPI harus bisa dinamis. Jumlah KPI juga tidak tetap. KPI seorang karyawan bisa saja hanya 3, tapi bisa juga 10. Sistem tidak boleh mengunci jumlah, nama, atau bobot KPI.

Karena itu, semakin sedikit bagian sistem yang dibuat sebagai form yang di-hardcode, semakin bagus. Tujuannya supaya sistem jauh lebih dinamis: kalau owner mengubah KPI atau bobotnya, sistem tidak perlu dibangun ulang.

Pembagian yang disepakati:

- Di antara form laporan harian dan dashboard, form yang di-code secara kaku diminimalkan supaya sistem tetap dinamis.
- Dashboard tetap harus di-code sendiri, karena dashboard memang dibutuhkan untuk melihat grafik dan visualisasi datanya.
- Dashboard itu di-code secara generik: ia membaca definisi KPI yang sedang aktif, lalu menampilkan kartu dan grafik sesuai KPI tersebut, bukan di-code satu per satu untuk setiap KPI.

Singkatnya, yang dibangun sekali adalah mesinnya. Isinya — KPI, bobot, dan form turunannya — yang berubah secara dinamis mengikuti kebutuhan bisnis.

## KPI itu per role, bukan universal

Hitungan KPI di contoh leads hanya berlaku untuk karyawan pencari leads. Hitungan itu tidak akan berlaku untuk karyawan lain yang tugasnya berbeda.

Contohnya:

- Karyawan yang tugasnya editor punya tugas yang sangat berbeda dari pencari leads, jadi KPI-nya juga harus berbeda.
- Karyawan yang tugasnya HRD juga berbeda lagi. Untuk HRD, bahkan mungkin tidak ada target kuantitas sama sekali.

Jadi tidak ada satu set KPI yang berlaku untuk semua orang. Setiap role, bahkan setiap orang, punya KPI-nya sendiri sesuai jobdesk-nya.

## Form laporan harian dibuat per role dan formatnya tetap

Untuk form laporan harian, gagasan satu kolom besar tempat karyawan menulis bebas seperti chat tidak dipakai.

Alasannya: form laporan setiap karyawan harus disiapkan dulu di awal, supaya format laporan mereka tidak berubah-ubah setiap hari. Yang dinamis adalah proses pembuatan form-nya, bukan cara karyawan mengisinya setiap hari.

Flow yang disepakati:

1. Owner menceritakan jobdesk setiap karyawan itu apa, dan mungkin juga memberikan KPI pribadi untuk karyawan tersebut.
2. AI yang membuatkan form laporan harian yang cocok untuk masing-masing karyawan berdasarkan jobdesk dan KPI itu.
3. Form tersebut melalui tahap approval, dan masih bisa diedit dan didiskusikan.
4. Setiap karyawan menerima form laporan harian masing-masing sesuai role-nya. Mereka juga bisa melihat progres mereka sendiri.
5. Karyawan mengisi form harian tersebut.
6. Setiap minggu, masing-masing karyawan dan owner menerima laporan mingguan.
7. Setiap bulan, masing-masing karyawan dan owner menerima laporan bulanan.

Dengan flow ini, setiap karyawan punya form yang stabil dari hari ke hari, tapi form untuk setiap role bisa berbeda karena memang dibuat khusus dari jobdesk dan KPI role tersebut.

## Data Bibo Tracking masuk ke dashboard performance

Data dari Bibo Tracking juga akan masuk ke dashboard performance, bukan hanya tampil sebagai data tracking yang terpisah.

Dalam design sistem, sumber data yang masuk ke satu dashboard ada tiga:

- Form laporan harian per role, sebagai data utama performa.
- Bibo Tracking, berisi data aktivitas kerja karyawan remote.
- Data agency dan management, seperti leads, closing, talent, dan campaign.

Ketiga sumber itu bertemu di dashboard yang sama, sehingga performa karyawan bisa dilihat bersama data aktivitas dan hasil bisnisnya.

Bibo dipakai sebagai pembanding, bukan vonis: kalau laporan bilang kerja 8 jam tapi Bibo aktif 3 jam, AI nge-flag buat diklarifikasi.

## Mulai dari dashboard untuk tahu data apa yang harus di-supply

Pembahasan dimulai dari paling belakang, yaitu dashboard dulu. Alasannya, dari dashboard akan ketahuan data apa saja yang harus di-supply ke sistem. Form dan sumber data mengikuti kebutuhan dashboard, bukan sebaliknya.

Gambaran dashboard:

- Overview: income bulan ini dibandingkan target, jumlah closing dan leads, serta perbandingan kontribusi management dan agency.
- Sales dan leads: total leads, status pipeline dari baru, di-pitch, dibalas, negosiasi, sampai closing atau gagal, serta leads per karyawan.
- Talent dan campaign: daftar talent beserta niche, followers, rate card, campaign yang sedang berjalan, dan income per talent.
- Tim dan performance: untuk setiap karyawan ada role, skor KPI bulan ini, tren naik atau turun, kehadiran laporan harian, dan data Bibo Tracking. Dari situ bisa dibuka profil per karyawan berisi KPI per item, grafik mingguan, dan laporan AI-nya.
- AI insight: rangkuman mingguan per karyawan dan rangkuman bulanan soal siapa yang meningkat, stagnan, atau menurun.

Untuk karyawan, tampilannya berbeda dari tampilan owner. Karyawan hanya melihat dirinya sendiri: KPI-nya, progresnya, data Bibo Tracking-nya, dan laporan mingguan serta bulanannya sendiri.

Urutan supply data yang mengikuti gambaran dashboard itu adalah: owner memberikan data talent dan KPI per role, AI membuatkan form laporan hariannya, karyawan mengisi laporan setiap hari, data Bibo Tracking masuk secara otomatis, dan dashboard terisi dari semua sumber tersebut.

## Status

Prototype dashboard ada di `index.html` — satu file statis, semua angka data dummy, untuk menunjukkan layout sebelum build beneran. Lihat `README.md` untuk cara pakai dan data apa yang harus di-supply.
