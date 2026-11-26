# Kevin — Agency & Management

Dokumen ini merangkum semua materi project Kevin dari awal, sesuai yang sudah diceritakan dan didiskusikan. Tujuannya supaya bisa dibaca ulang dari awal sebelum lanjut ke tahap berikutnya.

Project ini diposisikan sebagai project side hustle: Alfan membantu agency & management Kevin, dengan harapan dampaknya besar untuk bisnis Kevin — terutama dari sisi leads, pitching, dan sistem internalnya.

## Siapa Kevin dan bisnisnya

Kevin punya dua model bisnis yang saling terhubung: agency dan management.

- Kevin sudah punya channel YouTube selama 6 tahun.
- Agency-nya sudah berjalan sekitar 3 tahun.
- Management-nya punya 6 talent.
- Agency-nya juga mencari KOL lain di luar talent management.
- Tim agency-nya baru 4 orang, dan kebanyakan bekerja remote.

Cara kerja dua model bisnis itu berbeda:

- Dari sisi management, Kevin menerima brand yang mau beriklan lewat talent-nya.
- Management tidak mungkin reach out sendiri ke brand untuk mencari calon client.
- Tugas reach out ke brand dan mencari client ada di sisi agency.

Jadi agency adalah mesin pencari client-nya, sedangkan management adalah sisi yang menyediakan talent untuk brand yang mau beriklan.

## Kebutuhan awal Kevin

Ada tiga kebutuhan yang dibahas di pertemuan awal:

1. Dashboard untuk dua model bisnis, agency dan management.
2. Generate sales, yaitu mengumpulkan leads brand.
3. Alternatif Hubstaff untuk karyawan remote. Alfan sudah mencoba Bibo Tracking untuk kebutuhan ini.

Ketiga kebutuhan ini kemudian berkembang: dashboard-nya ternyata bukan dashboard terpisah, dan ada satu sistem tambahan yaitu sistem KPI dan laporan karyawan. Dua hal itu dijelaskan di bagian berikutnya.

## Peluang agentic AI untuk Kevin

Kevin sebelumnya tidak tahu soal AI agentic. Saat pertemuan, Alfan menunjukkan contoh kemampuannya, antara lain:

- Mencari KOL.
- Mencari postingan yang viral.

Kevin tertarik dengan kemampuan agentic itu. Dia sempat bertanya apakah AI bisa mencarikan leads brand untuk agency-nya.

Gagasan awal sumber leads-nya adalah LinkedIn. Sumber lain yang sempat didiskusikan antara lain brand yang sedang beriklan, brand yang sudah pernah bekerja sama dengan KOL lain di Instagram atau TikTok, brand yang aktif berjualan di marketplace, dan brand yang pernah memakai kompetitor talent Kevin.

Peran yang diharapkan dari Alfan dan AI-nya:

- Mencari leads brand untuk Kevin.
- Melakukan pitching pertama ke brand.
- Kalau brand membalas, tim Kevin yang melanjutkan pembicaraannya.

Alasannya praktis: tim Kevin baru 4 orang, jadi bantuan di pencarian leads dan pitching awal akan berdampak besar kalau bisa jalan.

## Satu dashboard untuk semua data

Ini koreksi penting dari gagasan awal.

Dashboard yang diinginkan Alfan dan Kevin bukan dua dashboard terpisah untuk agency dan management. Yang diinginkan adalah satu dashboard untuk semua data, jadi benar-benar satu pintu.

Data dari Bibo Tracking juga harus masuk ke dashboard ini, khususnya ke dashboard performance. Jadi Bibo Tracking bukan sistem yang berdiri sendiri dan dibuka terpisah, melainkan salah satu sumber data yang tampil di dalam dashboard utama bersama data agency, management, dan laporan karyawan.

## Sistem KPI dan laporan karyawan

Selain dashboard bisnis, ada satu sistem lagi yang dibahas: sistem evaluasi karyawan berdasarkan KPI.

Alur besarnya seperti ini:

- Setiap karyawan punya task goal masing-masing.
- Setiap karyawan harus mengirim laporan harian ke satu portal, berisi progres kerjanya hari itu.
- Setiap minggu, agent AI merangkum laporan harian tersebut dan membuat profil karyawan: performanya bagaimana.
- Kevin memberikan KPI untuk setiap orang atau role.
- AI menilai progres mingguan karyawan dibandingkan KPI tersebut: sudah berapa persen, kira-kira memuaskan atau tidak.
- Laporan mingguan bisa dilihat oleh Kevin dan oleh karyawan yang bersangkutan. Tujuannya supaya karyawan yang performanya masih kurang di minggu ini masih punya kesempatan memperbaikinya di minggu-minggu berikutnya.
- Setiap bulan ada laporan bulanan. Dari minggu-minggu yang sudah dijalani, terlihat apakah karyawan tersebut meningkat, stagnan, atau performanya menurun.

Jadi seluruh penilaian didasarkan pada perbandingan antara KPI yang ditetapkan Kevin dan laporan harian yang dikirim karyawan.

### Contoh: karyawan pencari leads

Contoh ini memakai karyawan yang tugasnya mencari leads, dengan goal besarnya mencari income.

Kevin menetapkan KPI untuk karyawan ini menjadi 3 poin:

- Kualitas leads.
- Kuantitas leads.
- Progress pribadi karyawan tersebut.

Target bulanannya:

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

Karena itu, semakin sedikit bagian sistem yang dibuat sebagai form yang di-hardcode, semakin bagus. Tujuannya supaya sistem jauh lebih dinamis: kalau Kevin mengubah KPI atau bobotnya, sistem tidak perlu dibangun ulang.

Pembagian yang disepakati dalam diskusi:

- Di antara form laporan harian dan dashboard, form yang di-code secara kaku diminimalkan supaya sistem tetap dinamis.
- Dashboard tetap harus di-code sendiri, karena dashboard memang dibutuhkan untuk melihat grafik dan visualisasi datanya.
- Dashboard itu di-code secara generik: ia membaca definisi KPI yang sedang aktif, lalu menampilkan kartu dan grafik sesuai KPI tersebut, bukan di-code satu per satu untuk setiap KPI.

Singkatnya, yang dibangun sekali adalah mesinnya. Isinya — KPI, bobot, dan form turunannya — yang berubah secara dinamis mengikuti kebutuhan Kevin.

## KPI itu per role, bukan universal

Hitungan KPI di contoh leads hanya berlaku untuk karyawan pencari leads. Hitungan itu tidak akan berlaku untuk karyawan lain yang tugasnya berbeda.

Contohnya:

- Karyawan B yang tugasnya editor punya tugas yang sangat berbeda dari pencari leads, jadi KPI-nya juga harus berbeda.
- Karyawan C yang tugasnya HRD juga berbeda lagi. Untuk HRD, bahkan mungkin tidak ada target kuantitas sama sekali.

Jadi tidak ada satu set KPI yang berlaku untuk semua orang. Setiap role, bahkan setiap orang, punya KPI-nya sendiri sesuai jobdesk-nya.

## Form laporan harian dibuat per role dan formatnya tetap

Untuk form laporan harian, gagasan satu kolom besar tempat karyawan menulis bebas seperti chat tidak dipakai.

Alasannya: form laporan setiap karyawan harus disiapkan dulu di awal, supaya format laporan mereka tidak berubah-ubah setiap hari. Yang dinamis adalah proses pembuatan form-nya, bukan cara karyawan mengisinya setiap hari.

Flow yang disepakati:

1. Kevin menceritakan jobdesk setiap karyawan itu apa, dan mungkin juga memberikan KPI pribadi dari dia untuk karyawan tersebut.
2. AI yang membuatkan form laporan harian yang cocok untuk masing-masing karyawan berdasarkan jobdesk dan KPI itu.
3. Form tersebut melalui tahap approval, dan masih bisa diedit dan didiskusikan.
4. Setiap karyawan menerima form laporan harian masing-masing sesuai role-nya. Mereka juga bisa melihat progres mereka sendiri.
5. Karyawan mengisi form harian tersebut.
6. Setiap minggu, masing-masing karyawan dan Kevin menerima laporan mingguan.
7. Setiap bulan, masing-masing karyawan dan Kevin menerima laporan bulanan.

Dengan flow ini, setiap karyawan punya form yang stabil dari hari ke hari, tapi form untuk setiap role bisa berbeda karena memang dibuat khusus dari jobdesk dan KPI role tersebut.

## Data Bibo Tracking masuk ke dashboard performance

Data dari Bibo Tracking juga akan masuk ke dashboard performance, bukan hanya tampil sebagai data tracking yang terpisah.

Dalam design sistem yang didiskusikan, sumber data yang masuk ke satu dashboard ada tiga:

- Form laporan harian per role, sebagai data utama performa.
- Bibo Tracking, berisi data aktivitas kerja karyawan remote.
- Data agency dan management, seperti leads, closing, talent, dan campaign.

Ketiga sumber itu bertemu di dashboard yang sama, sehingga performa karyawan bisa dilihat bersama data aktivitas dan hasil bisnisnya.

## Mulai dari dashboard untuk tahu data apa yang harus di-supply

Keputusan terakhir dalam diskusi: pembahasan dimulai dari paling belakang, yaitu dashboard dulu. Alasannya, dari dashboard akan ketahuan data apa saja yang harus di-supply ke sistem. Form dan sumber data mengikuti kebutuhan dashboard, bukan sebaliknya.

Gambaran dashboard untuk Kevin yang didiskusikan:

- Overview: income bulan ini dibandingkan target, jumlah closing dan leads, serta perbandingan kontribusi management dan agency.
- Sales dan leads: total leads, status pipeline dari baru, di-pitch, dibalas, negosiasi, sampai closing atau gagal, serta leads per karyawan.
- Talent dan campaign: 6 talent beserta niche, followers, rate card, campaign yang sedang berjalan, dan income per talent.
- Tim dan performance: untuk setiap karyawan ada role, skor KPI bulan ini, tren naik atau turun, kehadiran laporan harian, dan data Bibo Tracking. Dari situ bisa dibuka profil per karyawan berisi KPI per item, grafik mingguan, dan laporan AI-nya.
- AI insight: rangkuman mingguan per karyawan dan rangkuman bulanan soal siapa yang meningkat, stagnan, atau menurun.

Untuk karyawan, tampilannya berbeda dari tampilan Kevin. Karyawan hanya melihat dirinya sendiri: KPI-nya, progresnya, data Bibo Tracking-nya, dan laporan mingguan serta bulanannya sendiri.

Urutan supply data yang mengikuti gambaran dashboard itu adalah: Kevin memberikan data talent dan KPI per role, AI membuatkan form laporan hariannya, karyawan mengisi laporan setiap hari, data Bibo Tracking masuk secara otomatis, dan dashboard terisi dari semua sumber tersebut.
