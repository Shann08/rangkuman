# Rangkuman Lengkap Persiapan UAS: Rekayasa Perangkat Lunak (`CIF61101`)

> **Semester Ganjil 2026/2027 — Fakultas Ilmu Komputer (FILKOM), Universitas Brawijaya**  
> Disusun berdasarkan **Kisi-Kisi Resmi UAS (`CIF61101`)** dan seluruh 7 deck slide materi kuliah di folder UAS.

---

## Informasi Umum Ujian (Berdasarkan Kisi-Kisi Resmi)

- **Mata Kuliah / Kode:** Rekayasa Perangkat Lunak / `CIF61101`
- **Bentuk & Jumlah Soal:** **50 soal Pilihan Ganda** (masing-masing **2 poin**, nilai maksimal **100**)
- **Alokasi Waktu:** **90 menit** (rata-rata **1,8 menit per soal**)
- **Fokus Materi Utama:** Tahap akhir siklus hidup perangkat lunak (**Implementasi, Pengujian/V&V, Deployment, dan Evolusi/Pemeliharaan**)

| No | Topik Utama | Estimasi Sebaran Soal | Proporsi |
|---:|---|---:|---:|
| 1 | **Implementasi Perangkat Lunak** (*Software Implementation*) | Soal 01 – 10 | **20%** |
| 2 | **Verifikasi, Validasi, dan Pengujian** (*Software Testing / V&V*) | Soal 11 – 30 | **40%** |
| 3 | **Penyebaran / Penerapan Perangkat Lunak** (*Software Deployment*) | Soal 31 – 40 | **20%** |
| 4 | **Evolusi dan Pemeliharaan Perangkat Lunak** (*Software Evolution & Maintenance*) | Soal 41 – 50 | **20%** |

> **⚠️ Prioritas Belajar UAS:** Topik 2 (**Verifikasi, Validasi, dan Pengujian**) menyumbang **40% (20 dari 50 soal)**. Pastikan Anda sangat menguasai teknik **EP**, **BVA (2-titik & 3-titik)**, penyusunan **Test Case + Test Oracle**, **RTM**, serta pembedaan **Verifikasi vs Validasi**, **Error vs Defect vs Failure**, dan **4 Tingkatan Pengujian**.

---

### Daftar Isi Cepat

- [0. Flash Cheat Sheet (Hafalan Cepat H-1) & Top 10 Jebakan UAS](#flash-cheat-sheet-hafalan-cepat-5-menit-sebelum-ujian)
- [1. Peta Materi & Kisi-Kisi (Cheat Sheet Overview)](#1-peta-materi--kisi-kisi-cheat-sheet-overview)
- [2. Rangkuman Mendalam per Topik](#2-rangkuman-mendalam-per-topik-urut-sesuai-kisi-kisi)
  - [Topik 1: Implementasi Perangkat Lunak (20%)](#topik-1-implementasi-perangkat-lunak-software-implementation--soal-0110--20)
  - [Topik 2: Verifikasi, Validasi, dan Pengujian (40%)](#topik-2-verifikasi-validasi-dan-pengujian-perangkat-lunak-software-testing--vv--soal-1130--40)
  - [Topik 3: Penyebaran / Deployment (20%)](#topik-3-penyebaran--penerapan-perangkat-lunak-software-deployment--soal-3140--20)
  - [Topik 4: Evolusi dan Pemeliharaan (20%)](#topik-4-evolusi-dan-pemeliharaan-perangkat-lunak-software-evolution--maintenance--soal-4150--20)
  - [2.5 Catatan Tambahan: Materi Fondasi & Pengayaan](#25-catatan-tambahan-materi-fondasi--pengayaan-4-file-slide-pendukung-di-folder-uas)
- [3. Glosarium Istilah Penting](#3-glosarium-istilah-penting)
- [4. Latihan Soal Prediksi UAS & Pembahasan](#4-latihan-soal-prediksi-uas--pembahasan)
  - [Bagian 4A: 25 Soal Pilihan Ganda (15 Utama + 10 Bonus HOTS)](#bagian-4a-25-soal-pilihan-ganda-15-utama--10-bonus-hots-gaya-uas-cif61101)
  - [Bagian 4B: 5 Soal Esai / Studi Kasus](#bagian-4b-5-soal-esai--studi-kasus)
  - [Bagian 4C: Kunci Jawaban & Pembahasan](#bagian-4c-kunci-jawaban--pembahasan-pisah-untuk-latihan-mandiri)

---

### Flash Cheat Sheet (Hafalan Cepat 5 Menit Sebelum Ujian)

- **Topik 1 (Implementasi — 20%):**
  - Rantai *Traceability*: `Kebutuhan (KF/KNF/KD) → Komponen → Kontrak Antarmuka → Nama Fungsi`.
  - **Testing** = menemukan bug; **Debugging** = melacak & memperbaiki penyebab bug.
  - **Reuse (4 Tingkat):** Abstraksi → Objek/Fungsi → Komponen → Sistem (**bukan *copy-paste* kode!**).
  - **Git VCS:** `Repository` (kode & riwayat) + `Commit` (siapa, kapan, baris, alasan) + `Branch/Merge` (jika baris sama diubah 2 orang = **Merge Conflict**, diselesaikan manusia).
  - **6 Kriteria Tech Stack:** Jenis Aplikasi, KNF, Kemampuan Tim, Pustaka/Komunitas, Lingkungan Target, Biaya/Jangka Panjang (**bukan tren!**).
  - **Coding Standard:** Nama bermakna, Konstanta (ganti *magic numbers*), Indentasi rapi, Komentar jelaskan ***Why***, *High Cohesion* (1 fungsi 1 tugas), *Low Coupling*.
- **Topik 2 (Pengujian / V&V — 40%):**
  - **Rantai Kesalahan:** `Error` (manusia) → `Defect/Bug/Fault` (kode) → `Failure` (eksekusi).
  - **Dijkstra (1970):** Testing membuktikan **keberadaan** bug, tidak pernah ketiadaannya.
  - **Biaya Bug:** Kebutuhan `1x` → Desain `3x` → Coding `5-10x` → Testing `15-30x` → Produksi `100x+`.
  - **Boehm:** **Verifikasi** (*building the product right* / cek SRS) vs **Validasi** (*building the right product* / cek kebutuhan nyata user).
  - **4 Level Model-V:** `Unit` → **`Integration`** *(paling awal temukan cacat antarmuka antarkomponen!)* → `System` (QA vs SRS = Verifikasi) → `Acceptance / UAT` (User nyata = Validasi).
  - **EP (Aturan Pressman):** Rentang `[min, max]` = **3 kelas** (1 valid, 2 invalid); Enum/Boolean = **2 kelas** (1 valid, 1 invalid); Nilai tepat = **3 kelas** (1 valid, 2 invalid).
  - **BVA `[min, max]`:** **2-titik** = `{min-1, min, max, max+1}` (4 nilai); **3-titik** = `{min-1, min, min+1, max-1, max, max+1}` (6 nilai).
  - **Test Oracle** = hasil spesifik ditentukan **sebelum** tes jalan; **RTM** = peta Kebutuhan ↔ Test Case.
- **Topik 3 (Deployment — 20%):**
  - **Urutan Siklus:** `Build → Install & Configure → Release → Handover → Monitoring`.
  - **Lingkungan:** `Dev` (data dummy) → `Staging` (identik 1:1 produksi / *Environment Parity*, data tersanitasi) → `Production` (data riil, 24/7).
  - **5 Prinsip Pressman:** Kelola ekspektasi, Dokumentasi lengkap, Support plan, Pelatihan user, Prioritaskan perbaikan bug + regression testing.
  - **Strategi Rilis:** `Big Bang` (ada downtime) | **`Parallel`** (sistem kritikal: lama & baru jalan **simultan**) | `Rolling` (bertahap per gelombang) | `Blue-Green` (2 kluster, cutover/rollback instan via router) | `Canary` (5–10% trafik, batasi *blast radius*) | `Feature Flags` (saklar tanpa re-deploy).
  - **SemVer:** `MAJOR.MINOR.PATCH` (Breaking.Feature.Bugfix).
  - **Monitoring** = deteksi anomali/kinerja *real-time* (Metrics); **Logging** = rekaman detail kronologis untuk telusuri akar penyebab (*Logs*).
- **Topik 4 (Evolusi & Pemeliharaan — 20%):**
  - **Iceberg Analogy:** `20–30%` bangun awal vs **`70–80%` TCO pascarilis** (*Program Comprehension* = `50–60%` waktu).
  - **Hukum Lehman:** (1) *Continuing Change* & (2) *Increasing Complexity*.
  - **4 Kategori ISO/IEC 14764:** **Perfective** (`~50%`, fitur baru/kinerja/aturan bisnis user), **Adaptive** (`~25%`, lingkungan OS/hardware/runtime/regulasi luar), **Corrective** (`~20%`, perbaiki cacat/bug operasional), **Preventive** (`~5%`, refactoring/optimasi proaktif).
  - **Change Control (6 Tahap):** `Request → Impact Analysis → CAB Approval → Implement & Test → Pre-deployment Audit (Regression Test) → Deployment & Closure`.
  - **Regression Testing:** Pastikan perubahan/fitur baru **tidak merusak fitur lama** yang sudah berjalan normal.

---

### Top 10 Jebakan Klasik UAS (Miskonsepsi yang Sering Menjebak)

| No | Jebakan / Miskonsepsi di Soal | Fakta Benar Menurut Kisi-Kisi & Slide |
|---:|---|---|
| **1** | Menganggap *Software Reuse* sama dengan *copy-paste* fungsi ke file lain. | **Salah!** *Reuse* berarti memanggil pustaka/komponen lewat **antarmuka resminya**; *copy-paste* justru merusak pemeliharaan. |
| **2** | Menyamakan **Repository Git** dengan gaya arsitektur *Repository*. | **Berbeda!** Repository Git menyimpan **kode sumber & riwayat versi**; arsitektur Repository menyimpan **data transaksi pengguna**. |
| **3** | Menganggap *Testing* dan *Debugging* adalah kegiatan yang sama. | **Berbeda!** *Testing* = menemukan adanya error/failure; *Debugging* = melacak dan memperbaiki baris kode penyebabnya. |
| **4** | Memilih *Unit Testing* sebagai tahap paling awal menemukan cacat antarmuka antarkomponen. | **Salah!** *Unit Testing* menguji 1 fungsi terisolasi; yang paling awal menemukan ketidakcocokan antarmuka antarkomponen adalah **Integration Testing**. |
| **5** | Mengira sistem yang lulus 100% Verifikasi otomatis lulus Validasi. | **Salah!** Sistem bisa lulus Verifikasi (sesuai SRS tertulis) namun gagal Validasi (tidak sesuai kebutuhan nyata di lapangan, misal kasus NIK 10 digit vs paspor). |
| **6** | Mengira pengujian lengkap membuktikan perangkat lunak 100% bebas *bug*. | **Salah!** Menurut **Dijkstra (1970)**, pengujian hanya membuktikan adanya *bug*, tidak pernah membuktikan ketiadaannya. |
| **7** | Tertukar jumlah titik **BVA 2-titik vs 3-titik** pada rentang `[min, max]`. | **2-titik** = 4 titik (`min-1, min, max, max+1`); **3-titik** = 6 titik (`min-1, min, min+1, max-1, max, max+1`). |
| **8** | Tertukar fungsi **Monitoring** dan **Logging** pascarilis. | **Monitoring** = deteksi anomali/kinerja *real-time* (dashboard metrik/alert); **Logging** = rekaman peristiwa detail berstempel waktu untuk *root cause analysis*. |
| **9** | Tertukar **Parallel Deployment** vs **Blue-Green** vs **Canary**. | **Parallel** = sistem lama & baru jalan **simultan** (sistem kritikal); **Blue-Green** = 2 lingkungan identik dengan pengalihan router seketika; **Canary** = rilis ke 5–10% trafik dulu. |
| **10** | Salah mengklasifikasikan perubahan aturan bisnis user atau indeks DB proaktif di ISO/IEC 14764. | Pada Slide 24: revisi SK Dekan ubah aturan bisnis durasi (`2→4` jam) = **Perfective**; tambah *composite index* DB proaktif = **Preventive**; upgrade runtime/OS/regulasi luar = **Adaptive**; perbaikan *midnight bug* = **Corrective**. |

---

## 1. Peta Materi & Kisi-Kisi (Cheat Sheet Overview)

| No | Poin Kisi-Kisi | Sumber File PDF | Fokus Utama yang Harus Dihafal/Dipahami |
|---|---|---|---|
| **1A** | **Implementasi — Aktivitas Siklus Hidup** | `RPL-09a Implementasi PL.pdf` | Posisi tahap ke-3 SDLC; menerjemahkan dokumen perancangan menjadi kode sumber yang dapat dijalankan dan diuji; beda **Testing** (menemukan bug) vs **Debugging** (melacak & memperbaiki kode penyebab error). |
| **1B** | **Implementasi — Keterlacakan (*Traceability*)** | `RPL-09a Implementasi PL.pdf` | Rantai `Kebutuhan (KF/KNF/KD) → Komponen → Kontrak Antarmuka → Nama Fungsi`; *Low Coupling* & *Information Hiding* (memanggil komponen lain lewat antarmuka resminya, bukan akses DB langsung). |
| **1C** | **Implementasi — Manajemen Konfigurasi & VCS** | `RPL-09a Implementasi PL.pdf` | Manajemen konfigurasi (kode, *library*, lingkungan); fungsi VCS (Git): **Repository** kode vs **Commit** (siapa, kapan, baris, pesan), **Branch**, **Merge**, dan cara menyelesaikan **Merge Conflict**; isu **Host–Target Development** & 4 tingkat **Software Reuse**. |
| **1D** | **Implementasi — Prinsip Rekayasa & Keputusan Teknologi** | `RPL-09a Implementasi PL.pdf` | Memilih bahasa & *technology stack* berdasarkan **6 kriteria objektif** (Jenis Aplikasi, KNF, Kemampuan Tim, Dukungan Pustaka/Komunitas, Lingkungan Target, Biaya/Dukungan Jangka Panjang), **bukan** sekadar ikut tren viral. |
| **1E** | **Implementasi — Kualitas Kode (*Code Quality & Readability*)** | `RPL-09a Implementasi PL.pdf` | 4 aturan *coding standard*: **Nama bermakna**, **Konstanta bernama** pengganti *magic numbers*, **Tata letak/indentasi konsisten**, **Komentar menjelaskan *Why*** (alasan domain); prinsip *High Cohesion* (1 fungsi 1 tugas), *Code Review*, dan *Refactoring*. |
| **2A** | **Pengujian — Konsep Dasar & Rantai Kesalahan** | `10.PengujianPL.pdf` | Tujuan menurut **Sommerville** (penuhi kebutuhan & temukan *failures*); prinsip **Dijkstra** (tunjukkan adanya bug, bukan ketiadaannya); **Cost of Defects** (1x → 100x+); beda **Error** (manusia) → **Bug/Defect/Fault** (kode) → **Failure** (saat eksekusi). |
| **2B** | **Pengujian — Tingkatan Pengujian (*Levels of Testing*)** | `10.PengujianPL.pdf` | Model-V: **Unit** (1 fungsi/kelas) → **Integration** (interaksi antar-komponen; **paling awal temukan cacat antarmuka antarkomponen**) → **System** (end-to-end oleh QA vs SRS) → **Acceptance / UAT** (validasi oleh *user* nyata); plus **Statis (QA)** vs **Dinamis (QC)** dan **Black-Box** vs **White-Box**. |
| **2C** | **Pengujian — Verifikasi vs Validasi (Prinsip Boehm)** | `10.PengujianPL.pdf` | **Verifikasi** (*"Are we building the product right?"* / cek kesesuaian spesifikasi) vs **Validasi** (*"Are we building the right product?"* / cek kebutuhan nyata pengguna). Ingat: sistem bisa **lolos Verifikasi tetapi gagal Validasi**. |
| **2D** | **Pengujian — Black-Box (EP, BVA, & Test Case)** | `10.PengujianPL.pdf` + Kisi-Kisi | **EP** (kelas sah & tidak sah menurut aturan Pressman + 1 nilai wakil); **BVA 2-titik** (`min-1, min, max, max+1`) & **BVA 3-titik** (`n-1, n, n+1`); tabel Test Case + **Test Oracle** spesifik sebelum eksekusi; matriks **RTM**. |
| **3A** | **Deployment — Tahapan Siklus Deployment** | `RPL-_Deployment_dan_Evolusi_Perangkat_Lunak_Terpadu.pdf` | Urutan fase konseptual: **Build → Install & Configure → Release → Handover → Monitoring**; serta 5 langkah teknis (Packaging, Env Config, DB Migration, Service Activation, Traffic Cutover & Smoke Test) & **Pre-flight Checklist**. |
| **3B** | **Deployment — Manajemen Lingkungan (*Environments*)** | `RPL-_Deployment_dan_Evolusi_Perangkat_Lunak_Terpadu.pdf` | Fungsi & karakteristik data/akses **Development**, **Testing/Staging** (identik 1:1 dengan produksi, data tersanitasi), dan **Production**; hukum **Environment Parity** (12-Factor App). |
| **3C** | **Deployment — Prinsip Deployment (Pressman)** | `RPL-_Deployment_dan_Evolusi_Perangkat_Lunak_Terpadu.pdf` | 5 prinsip Pressman: kelola ekspektasi pengguna (*manage user expectations*), dokumentasi lengkap, mekanisme dukungan teknis (*support plan*), pelatihan pengguna (*training*), dan prioritas perbaikan bug dengan *regression testing*. |
| **3D** | **Deployment — Strategi Rilis (*Deployment Strategies*)** | `RPL-_Deployment_dan_Evolusi_Perangkat_Lunak_Terpadu.pdf` + Kisi-Kisi | Analisis skenario memilih **Big Bang**, **Parallel Deployment** (sistem kritikal berjalan simultan lama & baru), **Rolling**, **Blue-Green** (zero-downtime & rollback instan via router), **Canary Release** (5–10%, batasi *blast radius*), dan **Feature Flags**; plus **SemVer** & **CI/CD**. |
| **3E** | **Deployment — Operasional Pascarilis** | `RPL-_Deployment_dan_Evolusi_Perangkat_Lunak_Terpadu.pdf` | Beda **Monitoring / Metrics** (deteksi anomali/penurunan kinerja secara *real-time*) vs **Logging / Logs** (rekaman kronologis peristiwa berstempel waktu untuk menelusuri akar penyebab masalah) + **Traces** (observability M.E.L.T.). |
| **4A** | **Evolusi — Dinamika Evolusi Sistem** | `RPL-_Deployment_dan_Evolusi_Perangkat_Lunak_Terpadu.pdf` | **Hukum Lehman** (*Continuing Change* & *Increasing Complexity*); **Analogi Gunung Es** (20–30% awal vs **70–80% TCO pascarilis**, *Program Comprehension* 50–60%); **Technical Debt**; **Staged Model** (Rajlich-Bennett); **Impact Analysis**; **Legacy Portfolio Matrix**. |
| **4B** | **Evolusi — Kategori Pemeliharaan (ISO/IEC 14764)** | `RPL-_Deployment_dan_Evolusi_Perangkat_Lunak_Terpadu.pdf` | 4 kategori + proporsi & jebakan: **Corrective** (~20%, perbaiki cacat operasional), **Adaptive** (~25%, sesuaikan lingkungan OS/hardware/runtime/regulasi), **Perfective** (~50%, fitur baru/kinerja/aturan bisnis user), **Preventive** (~5%, refactoring/optimasi proaktif cegah masalah masa depan). |
| **4C** | **Evolusi — Manajemen Perubahan & Uji Regresi** | `RPL-_Deployment_dan_Evolusi_Perangkat_Lunak_Terpadu.pdf` | Alur 6 langkah **Software Change Management** (Request → Impact Analysis → CAB Approval → Implementation & Test → Pre-deployment Audit → Deployment & Closure), anatomi tiket CR, dan tujuan utama **Regression Testing** (fitur baru/perbaikan tidak merusak fitur lama). |
| **T1** | **Catatan Tambahan — Arsitektur Modern** | `RPL_arsitektur-presentasi.pdf` | Fondasi Implementasi & Deployment: Component (Lollipop/Socket) & CBSE, Distributed System & Middleware (5 manfaat vs 6 tantangan), **Monolithic vs Microservices**, **Sync vs Async (Message Queue)**, **Cloud (IaaS, PaaS, SaaS)**. |
| **T2** | **Catatan Tambahan — Perencanaan & Penjadwalan** | `RPL-Perencanaan_dan_Penjadwalan_Proyek_Final.pdf` | Fondasi SDLC: *Umbrella Activities*, **4P**, **Triple Constraint** (Scope-Time-Cost + Mutu), **WBS** (100% rule, *mutually exclusive*, 8–80 jam, kata benda), **Gantt Chart**, dan **Critical Path & Slack/Float**. |
| **T3** | **Catatan Tambahan — Risiko, Estimasi, & Mutu** | `RPL-Risiko_Estimasi_dan_Mutu_Proyek_Final.pdf` | Fondasi V&V & Evolusi: Risiko vs Masalah (Trigger), Risiko Proyek/Produk/Bisnis, **Matriks 3×3 ($P \times I$)**, Avoidance/Mitigation/Contingency, **PERT $t_e = (O+4M+P)/6$**, dan **SQA** sebagai *Quality Gate*. |
| **T4** | **Catatan Tambahan — DevOps & AI-Assisted Dev** | `Slide_15a_DevOps_dan_Pengembangan_Berbantuan_AI_-_CIF61101_-_Rekayasa_Perangkat_Lunak.pdf` | Fondasi Implementasi, Deployment, & V&V modern: *Wall of Confusion*, **DevOps Infinity Loop**, **CALMS**, *Blameless Postmortem*, relasi `Agile ⊂ CI/CD ⊂ DevOps`, pola kerja AI (`Rumuskan→Periksa→Uji→Putuskan`), dan 4 risiko AI. |

---

## 2. Rangkuman Mendalam per Topik (Urut Sesuai Kisi-Kisi)

---

### Topik 1: Implementasi Perangkat Lunak (*Software Implementation*) — [Soal 01–10 | 20%]

*Sumber Utama: `RPL-09a Implementasi PL.pdf` & Kisi-Kisi UAS*

#### 1.1 Konsep Inti, Posisi dalam SDLC, & Keterlacakan (*Traceability*)
- **Definisi Implementasi:** Kegiatan mewujudkan dokumen rancangan sistem (komponen dan antarmukanya) menjadi **kode sumber/program komputer yang dapat dieksekusi dan diuji** (Sommerville, 2016, hal. 171).
- **Posisi dalam SDLC:** Tahap ke-3 dari 6 fase utama:
  `1. Planning` → `2. Design` → **`3. Development (Implementation)`** → `4. Testing` → `5. Deployment` → `6. Maintenance`.
- **Analogi Membangun Rumah:**
  1. *Rancangan:* Gambar denah & jalur pipa = Arsitektur, komponen, tanggung jawab, dan kontrak antarmuka.
  2. *Perwujudan:* Tukang memasang fondasi & instalasi = **Implementasi** menulis kode dan mengintegrasikan pustaka.
  3. *Hasil Akhir:* Rumah siap dihuni = Program berjalan siap diuji lalu diserahkan ke pengguna.
- **Keterlacakan (*Traceability*):** Rantai rekayasa harus tetap utuh dari hulu ke hilir:
  $$\text{Kebutuhan (KF/KNF/KD)} \longrightarrow \text{Rancangan Komponen} \longrightarrow \text{Kontrak Antarmuka} \longrightarrow \text{Nama Fungsi dalam Kode}$$
  Setiap komponen pada tabel rancangan diwujudkan menjadi satu modul/bagian kode, dan **nama antarmuka yang disepakati pada rancangan wajib menjadi nama fungsi** di dalam kode.

```mermaid
flowchart LR
    K["Kebutuhan (KF-02, KD-01, KF-04)"] --> C["Komponen Rancangan (Penjadwalan Ruang & Pemberitahuan)"]
    C --> I["Kontrak Antarmuka (periksaJadwal, Penyimpanan.cari, kirim)"]
    I --> F["Kode Program Nyata (Fungsi & Pemanggilan Antarmuka Resmi)"]
```

- **Contoh Transformasi Rancangan ke *Pseudocode* (Slide 11–12 & 19):**
  - Kebutuhan `KF-02` (tolak jadwal beririsan) dan `KD-01` (tidak boleh beririsan jam praktikum) diwujudkan di komponen **Penjadwalan Ruang** dengan antarmuka `periksaJadwal(pengajuan)`, yang memanggil `Penyimpanan.cari(ruang, tanggal)` dan `Pemberitahuan.kirim(pemohon, pesan)` (untuk `KF-04`):
```text
// Komponen: Penjadwalan Ruang (Menjawab KF-02 dan KD-01)
fungsi periksaJadwal(pengajuan):
    // Memanggil komponen Penyimpanan lewat antarmuka resminya (Low Coupling)
    jadwalTerdaftar = penyimpanan.cari(pengajuan.ruang, pengajuan.tanggal)

    untuk setiap acara dalam jadwalTerdaftar:
        jika waktuBeririsan(acara, pengajuan):
            kembalikan "BENTROK"

    // Memeriksa aturan domain KD-01 (jadwal praktikum tetap)
    jika beririsanJamPraktikum(pengajuan):
        kembalikan "BENTROK"

    kembalikan "AMAN"
```

> **⚠️ Poin Rawan Keluar di UAS (Traceability & Coupling):**
> Jika komponen **Penjadwalan Ruang** perlu membaca data dari database, ia **dilarang** menulis query SQL mentah (`sql_query("SELECT ...")`) secara langsung di dalam modulnya. Ia **wajib** memanggil antarmuka resmi komponen Penyimpanan, misalnya `Penyimpanan.cari(ruang, tanggal)`. Memanggil langsung SQL dari modul lain melanggar prinsip **Information Hiding** dan **Low Coupling**.

#### 1.2 Empat Persoalan yang Selalu Muncul dalam Implementasi
*Coding* hanyalah sebagian dari tahap implementasi. Empat persoalan inti pada proyek nyata adalah:

1. **Menulis Kode & *Debugging*:**
   - **Testing** bertujuan **menemukan adanya *error/bug*** pada program.
   - **Debugging** bertujuan **melacak akar penyebab dan memperbaiki kode** yang menimbulkan *error* tersebut.
2. **Memakai Ulang (*Software Reuse*):**
   - Memanfaatkan pustaka (*library*), komponen, atau layanan yang sudah teruji agar tidak membangun dari nol.
   - **Keuntungan:** Pekerjaan jauh lebih cepat selesai dan bagian yang dipakai ulang sudah teruji oleh banyak pengguna.
   - **Trade-off (Biaya/Risiko):** Butuh waktu mempelajari dokumentasi, perlu penyesuaian (*adaptasi*), serta menciptakan **ketergantungan (*dependency*)** pada pembuat pustaka pihak ketiga.
   - **Miskonsepsi Fatal:** *Reuse* berarti **memanggil pustaka/komponen lewat antarmuka resminya**, **BUKAN *copy-paste* blok kode yang sama berulang-ulang** ke banyak file!

| Tingkatan *Reuse* (Makin ke bawah, makin besar cakupannya) | Penjelasan | Contoh pada Sistem Peminjaman Ruang |
|---|---|---|
| **1. Tingkat Abstraksi** | Memakai ulang ide atau pola rancangan yang sudah terbukti. | Menerapkan *Layered Architecture* atau *Design Pattern*. |
| **2. Tingkat Objek / Fungsi** | Memakai pustaka (*library*) fungsi siap pakai. | Memakai pustaka `PHPMailer` / `smtplib` untuk email atau pembuat PDF. |
| **3. Tingkat Komponen** | Memakai komponen UI/logika utuh siap pakai. | Memasang komponen kalender interaktif di form peminjaman. |
| **4. Tingkat Sistem** | Menghubungkan program dengan aplikasi/sistem utuh yang sudah berjalan. | Integrasi ke sistem **Single Sign-On (SSO) UB** atau server email kampus. |

3. **Manajemen Konfigurasi (*Configuration & Version Management*) & VCS:**
   - **Manajemen Konfigurasi (*Configuration Management*):** Disiplin mengelola berkas sumber (*source files*), pustaka (*library*) beserta versinya, serta pengaturan lingkungan secara konsisten agar kode dapat dibangun dan dijalankan ulang tanpa bentrok antar-tim.
   - **Version Control System (VCS — misal Git):** Sistem untuk merekam riwayat perubahan kode secara kolaboratif agar tidak terjadi penimpaan file secara manual (kebiasaan buruk: `jadwal_final_revisi2_FIX_BENAR.py`).
   - **Konsep Kunci VCS:**
     - **Repository (Repositori Kode):** Tempat penyimpanan terpusat untuk kode sumber beserta seluruh riwayat perubahannya sejak awal proyek. *(Catatan jebakan: berbeda dengan gaya arsitektur Repository yang menyimpan data transaksi pengguna!)*
     - **Commit:** Satu titik rekaman perubahan permanen yang mencatat **siapa** yang mengubah, **kapan** diubah, **baris mana** yang berubah, dan **pesan alasan** perubahannya.
     - **Branch (Cabang):** Salinan ruang kerja terpisah agar tiap anggota dapat membangun fitur/perbaikan tanpa merusak kode utama (`main`) yang sudah berjalan baik.
     - **Merge (Penggabungan):** Menyatukan kembali hasil kerja dari cabang fitur ke cabang utama setelah selesai diuji.
     - **Merge Conflict (Konflik Penggabungan):** Terjadi jika dua anggota tim mengubah **baris yang sama di file yang sama** pada branch berbeda (misal Rina mengatur `BATAS_MAKS_JAM = 3`, Dimas mengatur `BATAS_MAKS_JAM = 6`). Git akan **menahan proses merge** dan menandai baris konflik tersebut; **manusia wajib berdiskusi** memilih baris yang benar sebelum merge diselesaikan.

```mermaid
flowchart LR
    M0["Commit Awal (main)"] --> R1["Branch Rina: fitur-notifikasi (BATAS_MAKS_JAM = 3)"]
    M0 --> M1["Branch Utama (main)"]
    M0 --> D1["Branch Dimas: perbaikan-durasi (BATAS_MAKS_JAM = 6)"]
    R1 --> MC["CONFLICT saat Merge (Baris Sama Diubah!)"]
    M1 --> MC
    D1 --> MC
    MC --> RES["Rina & Dimas Diskusi -> Pilih Kode Benar -> Selesaikan Merge"]
```

4. **Pengembangan *Host–Target* (*Host–Target Development*):**

| Aspek | Platform *Host* (Pengembangan) | Platform *Target* (Eksekusi / Produksi) |
|---|---|---|
| **Pengertian** | Komputer tempat kode ditulis, dikompilasi, dan diuji lokal oleh programmer. | Perangkat tempat sistem sesungguhnya beroperasi melayani pengguna akhir. |
| **Contoh** | Laptop Windows/macOS dengan IDE & DB lokal. | Server Linux Fakultas, ponsel Android pengguna, atau mikrokontroler IoT. |

- **3 Penyebab Program Jalan di *Host* tetapi *Error* di *Target*:**
  1. **Perbedaan OS & Aturan Penamaan:** Windows bersifat *case-insensitive* (`Jadwal.php` == `jadwal.php`), sedangkan server Linux bersifat *case-sensitive* sehingga gagal menemukan file.
  2. **Perbedaan Versi Bahasa & Pustaka:** Laptop pengembang memakai Python 3.12, sedangkan server kampus masih menjalankan Python 3.8.
  3. **Pengaturan Alamat Jaringan & Basis Data:** Kode masih menembak alamat lokal (`localhost`) dan kredensial lokal, belum disesuaikan ke server target.

#### 1.3 Prinsip Rekayasa & Keputusan Pemilihan Teknologi
Tidak ada satu bahasa pemrograman yang paling unggul untuk semua situasi. Pemilihan bahasa dan *technology stack* harus **traceable** ke kebutuhan proyek berdasarkan **6 kriteria objektif** (bukan ikut-ikutan tren/viral):
1. **Jenis Aplikasi:** Web, *mobile*, desktop, atau *embedded* memiliki ekosistem bahasa masing-masing.
2. **Kebutuhan Non-Fungsional (KNF):** Tuntutan *performance* (kecepatan eksekusi), keamanan, keandalan, serta keutuhan relasi data (misal memilih RDBMS).
3. **Kemampuan Tim:** Bahasa yang sudah dikuasai anggota tim mempercepat pengerjaan dan menekan *bug* secara drastis—terutama saat tenggat proyek sempit.
4. **Dukungan Pustaka & Komunitas:** Ketersediaan pustaka siap pakai (*reuse*), kejelasan dokumentasi, dan komunitas pemecah masalah.
5. **Lingkungan *Target*:** Sistem operasi dan spesifikasi server tujuan harus mampu menjalankan bahasa/teknologi tersebut.
6. **Biaya & Dukungan Jangka Panjang:** Biaya lisensi (atau memilih *open source* jika anggaran terbatas), biaya sewa server, serta jaminan teknologi tidak segera ditinggalkan.

**Contoh Pemetaan Keputusan Teknologi (Kasus Sistem Peminjaman Ruang — Slide 10):**

| Keadaan Proyek / Kebutuhan | Kriteria Penentu | Keputusan Teknologi yang Diambil |
|---|---|---|
| Mahasiswa & laboran mengakses dari ponsel maupun laptop tanpa instalasi aplikasi baru. | **Jenis Aplikasi** | Membangun **Aplikasi Web Responsif** yang cukup dibuka via browser. |
| Tim beranggotakan 3 mahasiswa yang baru menguasai 1 bahasa web dari kuliah. | **Kemampuan Tim** | Memakai **bahasa yang sudah dikuasai tim**, bukan belajar bahasa baru yang sedang populer. |
| Data riwayat peminjaman berelasi dengan pengguna & jadwal praktikum bertahun-tahun. | **Kebutuhan Non-Fungsional** | Memakai **Basis Data Relasional (RDBMS)** untuk menjamin keutuhan data. |
| KNF Kemudahan Perubahan: mesin penyimpanan dapat diganti tanpa ubah logika aturan. | **Rancangan Arsitektur** | Seluruh akses data wajib melewati antarmuka komponen Penyimpanan (*Information Hiding & Low Coupling*). |
| Anggaran operasional laboratorium sangat terbatas. | **Biaya & Lingkungan Target** | Menggunakan teknologi **open source** yang dipasang pada server milik kampus. |

#### 1.4 Kualitas Kode (*Code Quality, Readability, & Coding Principles*)
Kode program jauh lebih sering **dibaca** (saat *debugging*, *code review*, dan pemeliharaan) daripada ditulis. **Standar Penulisan Kode (*Coding Standard*)** membuat kode dari 5 programmer terlihat rapi seolah ditulis oleh 1 orang.

- **4 Aturan Inti *Coding Standard*:**
  1. **Nama Bermakna (*Meaningful Identifiers*):** Nama fungsi dan variabel langsung menjelaskan maknanya (`apakahDurasiSah(jamMulai, jamSelesai)` alih-alih `d(a, b)`).
  2. **Hindari *Magic Numbers*:** Angka penting yang muncul tiba-tiba dalam logika harus diganti menjadi **konstanta bernama** (`BATAS_MIN_JAM = 1`, `BATAS_MAKS_JAM = 4`).
  3. **Tata Letak & Indentasi Konsisten:** Spasi dan penjorokan memperjelas alur blok logika.
  4. **Komentar Menjelaskan Alasan (*Why*):** Jelaskan aturan domain/bisnis di balik kode (misal alasan batas 4 jam untuk rotasi sesi praktikum), **bukan** sekadar mengulang sintaks (`// mengambil data dari mysql`).

- **Prinsip Menulis Kode yang Baik (Pressman & Maxim, 2020 — Bab 6):**

| 1. Sebelum Menulis Kode | 2. Saat Menulis Kode | 3. Sesudah Menulis Kode |
|---|---|---|
| **Pahami masalah & rancangan:** Pahami KF/KNF serta kontrak antarmuka komponen sebelum mengetik. | **Nama bermakna & standar tim:** Ikuti konvensi penamaan tim. | **Tinjauan sejawat (*Code Review*):** Minta rekan membaca & memeriksa kode baru Anda. |
| **Pilih struktur data yang tepat:** Sesuaikan struktur memori dengan jenis operasi. | **Satu fungsi, satu tugas (*High Cohesion*):** Terapkan kohesi tinggi hingga tingkat fungsi. | **Uji bagian yang baru ditulis:** Jalankan pengujian awal dengan berbagai skenario input. |
| **Rencanakan cara mengujinya:** Pikirkan sejak awal bagaimana membuktikan fungsi bekerja benar. | **Komentar menjelaskan alasan (*Why*):** Jelaskan aturan domain, bukan menerjemahkan baris kode. | **Rapikan kode (*Refactoring*):** Bersihkan struktur kode yang berantakan **tanpa mengubah perilaku keluarannya**. |

- **Contoh *Refactoring* & Perbaikan Kode (Sebelum vs Sesudah):**
```text
// SEBELUM (Buruk): nama c, p, d tidak bermakna; return 0/1 ambigu;
// melanggar Low Coupling/Encapsulation karena memanggil sql_query() langsung!
fungsi c(p):
    // mengambil data dari mysql
    d = sql_query("SELECT * FROM tbl_pinjam WHERE ruang = " + p.r)
    jika panjang(d) > 0:
        kembalikan 0
    kembalikan 1

// SESUDAH (Benar): nama bermakna, konstanta/enum jelas, Low Coupling lewat antarmuka
fungsi apakahRuangTersedia(pengajuan):
    daftarPinjam = penyimpanan.cari(pengajuan.ruang, pengajuan.tanggal)
    jika jumlahData(daftarPinjam) > 0:
        kembalikan TIDAK_TERSEDIA
    kembalikan TERSEDIA
```

#### 1.5 Contoh Kasus Nyata (Implementasi PL)
**Kasus:** Tim 3 mahasiswa mendapat tugas membangun *Sistem Peminjaman Ruang Lab* dengan tenggat 3 minggu. Tim hanya menguasai PHP/Python dasar, namun seorang anggota mendesak memakai *framework* baru yang sedang viral di media sosial. Pada saat yang sama, dua anggota mengubah baris ke-12 fungsi `periksaJadwal()` di hari yang sama.
- **Keputusan Teknologi:** **Tolak** *framework* viral tersebut berdasarkan kriteria **Kemampuan Tim** dan **Tenggat Proyek**—belajar dari nol di waktu sempit akan memperlambat jadwal dan memicu banyak bug. Gunakan bahasa yang sudah dikuasai tim serta teknologi *open source* yang kompatibel dengan server kampus (Lingkungan *Target*).
- **Kolaborasi VCS:** Tanpa Git (hanya kirim file lewat grup chat), file yang dikirim belakangan akan **menimpa dan menghapus** perubahan teman. Dengan **Git**, masing-masing bekerja di *branch* terpisah dan saat *merge*, Git mendeteksi **Merge Conflict** di baris ke-12 agar keduanya berdiskusi menyepakati kode gabungan yang benar.

---

### Topik 2: Verifikasi, Validasi, dan Pengujian Perangkat Lunak (*Software Testing / V&V*) — [Soal 11–30 | 40%]

*Sumber Utama: `10.PengujianPL.pdf` & Kisi-Kisi UAS*

#### 2.1 Konsep Dasar Pengujian, Rantai Kesalahan, & Urgensi Biaya Bug
- **Tujuan Pengujian Menurut Sommerville:**
  1. **Validasi/Pembuktian:** Menunjukkan bahwa perangkat lunak telah memenuhi seluruh kebutuhan penggunanya.
  2. **Deteksi Cacat:** Menemukan perilaku yang tidak diharapkan, salah, atau cacat program (*failures*) sebelum digunakan pengguna akhir.
- **Prinsip Edsger W. Dijkstra (1970):**
  > *"Program testing can be used to show the presence of bugs, but never to show their absence!"*  
  Artinya, pengujian dapat membuktikan adanya *bug*, tetapi **tidak akan pernah** bisa membuktikan perangkat lunak 100% bebas dari cacat. Tujuan pengujian adalah meningkatkan keyakinan (*confidence*) secara sistematis.
- **Mengapa Pengujian Harus Dilakukan Sedini Mungkin (*Cost of Defects*):**
  Semakin lambat *bug* ditemukan, biaya perbaikannya berlipat ganda secara eksponensial:
  - Ditemukan di **Spesifikasi Kebutuhan:** **1x** (sangat murah — cukup revisi teks dokumen).
  - Ditemukan di **Desain / Arsitektur:** **3x**.
  - Ditemukan saat **Coding / Development:** **5x – 10x** (perbaiki fungsi lokal).
  - Ditemukan saat **Pengujian (Testing):** **15x – 30x** (perlu *re-test* modul terkait).
  - Ditemukan di **Rilis / Production:** **30x – 100x+** (sangat mahal — kerusakan data, *downtime*, hilangnya kepercayaan pengguna).

- **Rantai Kesalahan: *Error* vs *Bug/Defect/Fault* vs *Failure*:**

| Tahapan Rantai | Istilah | Definisi Teknis | Contoh Kasus (Peminjaman Ruang) |
|---|---|---|---|
| **1. Penyebab** | **Error** | Kekeliruan berpikir atau salah tafsir yang dilakukan oleh **manusia** (perancang/programmer). | Programmer salah mengira batas pinjam 4 jam tidak termasuk (`durasi >= 4`). |
| **2. Wujud** | **Bug / Defect / Fault** | **Cacat nyata** yang tertinggal pada teks dokumen atau baris **kode sumber** akibat *error*. | Baris kode tertulis: `if (durasi >= 4)` padahal seharusnya `if (durasi > 4)`. |
| **3. Dampak** | **Failure** | **Kegagalan eksekusi** / perilaku salah sistem saat program benar-benar dijalankan (*runtime*). | Mahasiswa mengajukan peminjaman tepat **4 jam** tetapi ditolak oleh sistem. |

> **⚠️ Ingat Alurnya:** `Error (Manusia)` $\rightarrow$ `Defect/Bug/Fault (Kode)` $\rightarrow$ `Failure (Saat Program Berjalan)`. Tester merancang masukan untuk memicu *Failure* agar *Defect* di kode bisa ditemukan dan diperbaiki.

```mermaid
flowchart LR
    E["1. Error (Salah Tafsir Manusia)"] --> D["2. Defect / Bug / Fault (Cacat di Kode: durasi >= 4)"]
    D --> F["3. Failure (Kegagalan Eksekusi: Pinjam 4 Jam Ditolak)"]
    T["Tester Merancang Test Case"] -.->|"Memicu"| F
    F -.->|"Melacak & Perbaiki (Debugging)"| D
```

#### 2.2 Verifikasi vs Validasi (Prinsip Boehm) & Pengujian Statis vs Dinamis

| Dimensi Pembanding | Verifikasi (*Verification*) | Validasi (*Validation*) |
|---|---|---|
| **Pertanyaan Kunci (Boehm)** | **"Apakah kita membangun produk dengan BENAR?"** (*Are we building the product right?*) | **"Apakah kita membangun produk yang BENAR?"** (*Are we building the right product?*) |
| **Fokus Utama** | Mencocokkan kode/produk dengan **dokumen spesifikasi dan rancangan**. | Memastikan produk memenuhi **kebutuhan dan ekspektasi nyata pengguna** di lapangan. |
| **Pelaku & Cara** | Tim teknis / tester melalui review dokumen, inspeksi kode, hingga System Testing. | Melibatkan **pengguna akhir (*User*)** melalui skenario operasional nyata (UAT). |
| **Contoh Kasus** | Memastikan fungsi `cekBentrok()` menolak jadwal beririsan persis seperti tertulis di `KF-02`. | Memastikan format cetak jadwal harian benar-benar memudahkan kerja satpam di pos jaga. |

> **⚠️ Jebakan Klasik UAS — Lolos Verifikasi, Gagal Validasi:**
> Misal dokumen spesifikasi menulis form wajib diisi **10 digit NIK**. Programmer membangun validasi tepat 10 digit angka (**Lolos Verifikasi**). Namun saat dicoba di lapangan, ternyata kampus menerima mahasiswa asing yang hanya memiliki paspor (**Gagal Validasi** karena spesifikasinya sendiri tidak menangkap kebutuhan nyata!).

- **Pemeriksaan Statis (QA) vs Pemeriksaan Dinamis (QC):**

| Karakteristik | Pengujian / Pemeriksaan Statis | Pengujian / Pemeriksaan Dinamis |
|---|---|---|
| **Eksekusi Program** | **TIDAK menjalankan** kode program sama sekali. | **MENJALANKAN** program dengan sekumpulan data uji. |
| **Objek & Kegiatan** | Dokumen kebutuhan, diagram desain, kode sumber (*Code Review*, *Walkthrough*, *Inspection*). | Aplikasi terkompilasi (isi form, klik tombol, cek respons & DB). |
| **Kaitan Mutu** | **Quality Assurance (QA):** Mencegah cacat masuk ke kode sejak awal. | **Quality Control (QC):** Menyaring cacat pada produk jadi sebelum ke pengguna. |

#### 2.3 Empat Tingkatan Pengujian (*Levels of Testing* — Model-V)
Pada **Model-V**, setiap tingkat pengujian di sisi kanan berpasangan dengan artefak perancangan/kebutuhan di sisi kiri:

| Tingkat Pengujian | Siapa Pengujinya? | Cakupan & Fokus Pengujian | Dokumen Acuan Uji | Contoh (Sistem Peminjaman Ruang) |
|---|---|---|---|---|
| **1. Unit Testing** | Programmer / Developer | Menguji **satu fungsi, kelas, atau metode** secara terisolasi. | Rancangan Komponen / Detail Desain | Menguji fungsi `durasiSah(1..4)` tanpa menyalakan DB/server. |
| **2. Integration Testing** | Tim Pengembang (Developer) | Menguji **interaksi, kontrak antarmuka, dan pertukaran data antar-modul/komponen**. | Rancangan Arsitektur Sistem | Menguji komponen `Penjadwalan` memanggil `Penyimpanan` untuk query jadwal SQL. |
| **3. System Testing** | Tim QA / Tester Independen | Menguji **seluruh aplikasi lengkap *end-to-end*** sesuai spesifikasi (*Verifikasi*). | Spesifikasi Kebutuhan Sistem (SRS) | Menguji alur penuh: isi form web → cek bentrok → simpan transaksi → kirim email. |
| **4. Acceptance Testing (UAT)** | Pengguna Akhir (*User / Client*) | Menguji **kesesuaian dengan proses bisnis nyata** dan kesiapan operasional (*Validasi*). | Kebutuhan Nyata Pengguna | Petugas ruang memakai sistem selama 1 pekan penuh dengan jadwal riil. |

> **⚠️ Rawan Keluar (Tercantum Eksplisit di Kisi-Kisi):**
> - Tingkat pengujian **paling awal** untuk menemukan cacat **ketidakcocokan antarmuka antarkomponen** (misal parameter yang dikirim berbeda tipe atau format respons API tidak sesuai kontrak) adalah **Integration Testing**!
> - **Beda System Testing vs Acceptance Testing:** Cakupannya sama-sama aplikasi penuh *end-to-end*, tetapi **System Testing** dilakukan tester beracuan dokumen SRS (**Verifikasi**), sedangkan **Acceptance Testing (UAT)** dilakukan pengguna nyata beracuan kelancaran kerja di lapangan (**Validasi**).

```mermaid
flowchart TD
    L1["1. Kebutuhan Pengguna (Nyata)"] -.->|"Acuan Validasi"| R1["4. Acceptance Testing / UAT (User)"]
    L2["2. Spesifikasi Kebutuhan / SRS"] -.->|"Acuan Verifikasi"| R2["3. System Testing (Tim QA)"]
    L3["3. Rancangan Arsitektur"] -.->|"Acuan Antarmuka"| R3["2. Integration Testing (Developer)"]
    L4["4. Desain Komponen Detail"] -.->|"Acuan Fungsi"| R4["1. Unit Testing (Programmer)"]
    L1 --> L2 --> L3 --> L4 --> C["Coding / Implementasi"] --> R4 --> R3 --> R2 --> R1
```

**Latihan Penggolongan Skenario Pengujian (Kunci Slide 20):**

| No | Skenario Kegiatan Pengujian | Tingkat / Jenis Uji | Verifikasi vs Validasi | Alasan Analisis |
|---|---|---|---|---|
| 1 | Programmer menguji fungsi `durasiSah()` dengan berbagai masukan angka. | **Unit Testing** | **Verifikasi** | Menguji 1 fungsi tunggal terisolasi. |
| 2 | Tim menguji apakah komponen Penjadwalan berhasil membaca data dari Database. | **Integration Testing** | **Verifikasi** | Menguji interaksi antarmuka antara 2 komponen. |
| 3 | Penguji menjalankan seluruh alur peminjaman sesuai dokumen spesifikasi. | **System Testing** | **Verifikasi** | Menguji sistem utuh *end-to-end* beracuan SRS. |
| 4 | Petugas ruang memakai sistem 1 minggu penuh dan menilai manfaatnya. | **Acceptance Testing (UAT)** | **Validasi** | Menguji kesesuaian kebutuhan riil pengguna. |
| 5 | Dua programmer membaca kode `cekBentrok()` bersama tanpa menjalankan program. | **Review Statis** | **Verifikasi** | Kode tidak dieksekusi sama sekali (*Static Inspection*). |

#### 2.4 *Black-Box Testing* vs *White-Box Testing*

| Dimensi Pembanding | *Black-Box Testing* (Kotak Hitam) | *White-Box Testing* (Kotak Putih) |
|---|---|---|
| **Sudut Pandang** | Melihat aplikasi dari **LUAR** (seperti kotak hitam) tanpa melihat isi kode sumber. | Melihat struktur **INTERNAL** dan baris kode sumber program. |
| **Dasar Data Uji** | Spesifikasi Kebutuhan Pengguna (*Requirements*). | Struktur algoritma, percabangan `if-else`, dan perulangan (`loop`). |
| **Fokus Pertanyaan** | Apakah masukan $X$ menghasilkan keluaran $Y$ sesuai spesifikasi? | Apakah semua baris dan cabang logika sudah pernah dieksekusi (tidak ada *dead code*)? |
| **Teknik Utama** | **Equivalence Partitioning (EP)** & **Boundary Value Analysis (BVA)**. | **Statement Coverage**, **Branch Coverage**, **Path Testing**. |

**Mengapa Harus Memilih Data Uji Secara Sistematis?**
- **Exhaustive Testing (Menguji Semua Kemungkinan):** Mustahil dilakukan karena domain masukan bisa tak terhingga (angka negatif, nol, pecahan, teks, simbol) → waktu & biaya habis.
- **Random Testing (Asal Pilih):** Berisiko tinggi melewatkan titik kritis kesalahan di perbatasan rentang nilai.
- **Solusi Efisien:** Kombinasikan **EP** dan **BVA** untuk cakupan maksimal dengan jumlah *test case* minimal.

#### 2.5 Teknik *Black-Box*: *Equivalence Partitioning* (EP)
- **Prinsip Dasar EP:** Membagi domain masukan ke dalam **kelas-kelas ekuivalen** (kelas **Sah/*Valid*** dan kelas **Tidak Sah/*Invalid***). Semua nilai dalam satu kelas diasumsikan diproses secara identik oleh program, sehingga **cukup memilih 1 nilai wakil** dari setiap kelas.
- **Pedoman Menentukan Jumlah Kelas (Aturan Roger Pressman):**

| Bentuk Syarat Masukan | Jumlah Kelas Sah (*Valid*) | Jumlah Kelas Tidak Sah (*Invalid*) | Total Kelas Minimum | Contoh Spesifikasi |
|---|---|---|---|---|
| **Rentang Nilai (Min – Maks)** | **1 kelas** (di dalam rentang) | **2 kelas** (di bawah min & di atas maks) | **3 kelas** | Peserta `1 s.d. 40` orang → `<1` (Invalid), `1..40` (Valid), `>40` (Invalid). |
| **Anggota Himpunan (*Enum*)** | **1 kelas** (atau 1 per nilai valid jika perlakuan beda) | **1 kelas** (nilai di luar pilihan) | **2 kelas** | Jenis kegiatan: `Kuliah, Rapat, Seminar, Praktikum` (Valid) vs `'Konser Musik'` (Invalid). |
| **Nilai Tertentu / Tepat** | **1 kelas** (nilai pas) | **2 kelas** (kurang & lebih) | **3 kelas** | Panjang NIM tepat `15` digit → `<15` (Invalid), `=15` (Valid), `>15` (Invalid). |
| **Kondisi Boolean (Ya/Tidak)** | **1 kelas** (True) | **1 kelas** (False) | **2 kelas** | Status mahasiswa aktif (`Ya` = Valid, `Tidak` = Invalid). |

- **Contoh Penerapan EP (KF-04, KF-05, KF-07, KF-08):**
  - **KF-04 (Peserta 1–40):** `EC1` Valid (`1–40`, wakil: `20`); `EC2` Invalid (`<1`, wakil: `-3`); `EC3` Invalid (`>40`, wakil: `55`).
  - **KF-05 (Jenis Kegiatan):** `EC4` Valid (`Kuliah/Rapat/Seminar/Praktikum`, wakil: `'Rapat'`); `EC5` Invalid (di luar daftar, wakil: `'Konser Musik'`).
  - **KF-07 (Durasi 1–4 jam):** `<1` (Invalid, wakil `0`), `1–4` (Valid, wakil `2`), `>4` (Invalid, wakil `5`).
  - **KF-08 (Hari Kerja):** `Senin–Jumat` (Valid, wakil `'Rabu'`), `Sabtu–Minggu` (Invalid, wakil `'Minggu'`).

#### 2.6 Teknik *Black-Box*: *Boundary Value Analysis* (BVA) — Pendekatan 2-Titik & 3-Titik
Programmer paling sering membuat kesalahan logika pada garis batas rentang, misalnya tertukar antara `>` dengan `>=`, `<` dengan `<=`, atau kesalahan indeks array (**Off-by-One Error**). BVA menguji tepat di sekitar garis batas tersebut.

- **Perbandingan BVA 2-Titik vs BVA 3-Titik (Wajib Dipahami untuk UAS):**

| Aspek | Pendekatan **2-Titik (*2-Value BVA*)** | Pendekatan **3-Titik (*3-Value BVA*)** *(Fokus Slide 15–16)* |
|---|---|---|
| **Titik yang Diuji per Batas (`n`)** | **2 titik:** nilai batas (`n`) dan 1 titik tepat di luar/sebelahnya (yang melintasi batas valid–invalid). | **3 titik:** tepat di bawah batas (`n - 1`), tepat di garis batas (`n`), dan tepat di atas batas (`n + 1`). |
| **Untuk Rentang Inklusif `[min, max]`** | **`min - 1`, `min`, `max`, `max + 1`** (Total **4 titik**). | **`min - 1`, `min`, `min + 1`, `max - 1`, `max`, `max + 1`** (Total **6 titik**). |
| **Contoh: Peserta `1 s.d. 40` (KF-04)** | `0` (Tolak), `1` (Terima), `40` (Terima), `41` (Tolak). | Batas Bawah (`n=1`): `0` (Tolak), `1` (Terima), `2` (Terima).<br>Batas Atas (`n=40`): `39` (Terima), `40` (Terima), `41` (Tolak). |
| **Contoh: Durasi `1 s.d. 4 jam` (KF-07)** | `0` (Tolak), `1` (Terima), `4` (Terima), `5` (Tolak). | Batas Bawah (`n=1`): `0, 1, 2`. Batas Atas (`n=4`): `3, 4, 5`. |
| **Contoh: Tanggal `H-14 s.d. H-1` (KF-06)** | `H-15` (Tolak), `H-14` (Terima), `H-1` (Terima), `H-0` (Tolak). | Batas Bawah: `H-15, H-14, H-13`. Batas Atas: `H-2, H-1, H-0`. |
| **Kapan Dipilih?** | Menghemat jumlah *test case* saat sumber daya ketat; cukup menangkap bug `>=` vs `>`. | Standar lebih ketat untuk menangkap anomali ganda di sisi dalam batas (`min+1`, `max-1`). |

> **⚠️ Sinergi EP + BVA:** EP mengambil nilai nyaman di tengah kelas (misal `20`), sedangkan BVA menghantam titik perbatasan paling rawan bug (misal `0, 1, 2` dan `39, 40, 41`). Jika kode salah menulis `if (durasi >= 4) tolak`, nilai wakil EP `2` **gagal mendeteksi bug** (karena `2` lulus), tetapi **BVA titik `4`** langsung menangkap kegagalan tersebut!

- **Contoh Lengkap BVA Tanggal (`KF-06`: Pengajuan `H-14` s.d. `H-1` Sebelum Tanggal Pakai — Slide 16):**

| Posisi Batas | Nilai Hari Uji | Status Waktu | Hasil yang Diharapkan (*Test Oracle*) | Alasan Keputusan |
|---|---|---|---|---|
| Batas Bawah (`n-1`) | **`H-15`** | Terlalu awal | Ditolak; pesan: `'Maksimal 14 hari sebelumnya'` | Di luar jendela reservasi |
| Batas Bawah (`n`) | **`H-14`** | Tepat batas awal | Diterima; formulir berhasil disimpan | Hari pertama reservasi dibuka |
| Batas Bawah (`n+1`) | **`H-13`** | Di dalam rentang | Diterima; formulir berhasil disimpan | Reservasi sah |
| Batas Atas (`n-1`) | **`H-2`** | Di dalam rentang | Diterima; formulir berhasil disimpan | Reservasi sah |
| Batas Atas (`n`) | **`H-1`** | Tepat batas akhir | Diterima; formulir berhasil disimpan | Batas waktu terakhir pemesanan |
| Batas Atas (`n+1`) | **`H-0`** (Hari H) | Terlalu mendadak | Ditolak; pesan: `'Pengajuan minimal H-1'` | Peminjaman mendadak dilarang |

- **Aturan Nilai Langkah (*Step*) BVA untuk Berbagai Tipe Data:**
  - **Bilangan bulat (jumlah orang, jam, panjang karakter):** langkah `±1` (contoh panjang password 8–16 karakter $\rightarrow$ uji `7, 8, 9` dan `15, 16, 17`).
  - **Desimal presisi 1 angka (ukuran file maks `2,0 MB`):** langkah `±0,1` $\rightarrow$ uji `1,9 MB`, `2,0 MB`, `2,1 MB`.
  - **Desimal presisi 2 angka (IPK `3,00–4,00`):** langkah `±0,01` $\rightarrow$ uji `2,99`, `3,00`, `3,01` dan `3,99`, `4,00`, `4,01`.
  - **Rentang sangat sempit (misal `[1, 2]`):** titik `min+1` (`2`) dan `max` (`2`) berimpit, sehingga cukup ditulis satu kali tanpa duplikasi (`0, 1, 2, 3`).

#### 2.7 Penyusunan *Test Case*, *Test Oracle*, & *Requirements Traceability Matrix* (RTM)
- **Test Oracle:** Acuan resmi yang ditentukan **sebelum program dijalankan** untuk memutuskan apakah hasil uji dinyatakan **LULUS (*Pass*)** atau **GAGAL (*Fail*)**.
- **Aturan Penulisan *Expected Output* (Test Oracle):**
  - **JANGAN samar/ambigu:** Jangan tulis `'Error'`, `'Ditolak'`, atau `'Sistem berjalan normal'`.
  - **HARUS spesifik & terukur:** Tulis pesan galat persis atau perubahan status basis data, misalnya: `Ditolak; pesan: 'Jumlah peserta melebihi kapasitas (40)'` atau `Tersimpan; status: 'Menunggu Persetujuan'`.

**Contoh Tabel Test Case Terstruktur (KF-04, KF-05, KF-06):**

| ID Test Case | Acuan Kebutuhan | Kondisi / Masukan Data Uji | Keluaran yang Diharapkan (*Test Oracle*) | Teknik Uji |
|---|---|---|---|---|
| `TC-01` | `KF-04` | Jumlah peserta = `20` orang | Tersimpan; Status pengajuan: `'Menunggu Persetujuan'` | EP Sah (Wakil) |
| `TC-02` | `KF-04` | Jumlah peserta = `0` orang | Ditolak; Pesan: `'Jumlah peserta minimal 1 orang'` | BVA Batas Bawah (`n-1`) |
| `TC-03` | `KF-04` | Jumlah peserta = `1` orang | Tersimpan; Status pengajuan: `'Menunggu Persetujuan'` | BVA Batas Bawah (`n`) |
| `TC-04` | `KF-04` | Jumlah peserta = `40` orang | Tersimpan; Status pengajuan: `'Menunggu Persetujuan'` | BVA Batas Atas (`n`) |
| `TC-05` | `KF-04` | Jumlah peserta = `41` orang | Ditolak; Pesan: `'Jumlah peserta melebihi kapasitas (40)'` | BVA Batas Atas (`n+1`) |
| `TC-06` | `KF-05` | Jenis kegiatan = `'Konser Musik'` | Ditolak; Pesan: `'Jenis kegiatan di luar pilihan yang sah'` | EP Tidak Sah |
| `TC-07` | `KF-06` | Tanggal pengajuan = `H-15` | Ditolak; Pesan: `'Pengajuan maksimal 14 hari sebelumnya'` | BVA Tanggal (`H-15`) |

- **Requirements Traceability Matrix (RTM):** Matriks yang memetakan setiap ID Kebutuhan (`KF-xx`) ke ID *Test Case* (`TC-xx`) untuk menjamin tidak ada kebutuhan vital yang terlewat dari pengujian.

| ID Kebutuhan | Deskripsi Singkat | Dicakup oleh Test Case | Status Cakupan |
|---|---|---|---|
| `KF-01` | Pengajuan peminjaman via formulir online | `TC-01` | 1 TC (Teruji Sah) |
| `KF-02` | Menolak jadwal bentrok di ruang sama | *(Kosong)* | ⚠️ **BELUM DIUJI!** |
| `KF-03` | Mengirim notifikasi email status ke pemohon | *(Kosong)* | ⚠️ **BELUM DIUJI!** |
| `KF-04` | Validasi kapasitas peserta 1 s.d. 40 orang | `TC-01` s.d. `TC-05` | 5 TC (Teruji Sangat Baik) |

- **4 Kesalahan Klasik Perancang *Test Case* Pemula:**
  1. Hanya menguji kasus sah (*Happy Path*) dan lupa membuat uji kelas tidak sah (*Invalid*).
  2. Menuliskan keluaran yang diharapkan secara samar.
  3. Melewatkan nilai perbatasan (BVA).
  4. *Test case* tidak tertelusur ke daftar kebutuhan (tidak memakai RTM).

- **Checklist Kualitas Perancangan *Test Case* Profesional (Slide 19):**
  - `[ ]` Setiap butir kebutuhan (`KF`) memiliki minimal 1 *test case* di **RTM**.
  - `[ ]` Seluruh kelas ekuivalen (**sah** maupun **tidak sah**) telah memiliki nilai wakil uji.
  - `[ ]` Seluruh batas bawah dan batas atas telah diuji menggunakan pendekatan **BVA**.
  - `[ ]` Kolom keluaran yang diharapkan (**Test Oracle**) spesifik dan dapat diverifikasi tanpa menebak.

#### 2.8 Contoh Kasus Nyata (Pengujian PL)
Sebuah portal beasiswa kampus mensyaratkan **IPK minimal 3,00 hingga 4,00** (2 angka desimal) dan batas pengajuan **H-7 hingga H-1**. Programmer salah menulis kondisi `if (ipk > 3.00 && ipk <= 4.00)` (kurang `=` di batas bawah). Dengan **EP** saja (menguji wakil `3,50`), sistem tampak berjalan normal. Namun saat **BVA** diterapkan pada batas bawah (`2,99` | **`3,00`** | `3,01`), mahasiswa ber-IPK tepat `3,00` ternyata ditolak (**Failure**). Tester segera menemukan **Defect** operator `>` di baris kode akibat **Error** salah tafsir programmer.

---

### Topik 3: Penyebaran / Penerapan Perangkat Lunak (*Software Deployment*) — [Soal 31–40 | 20%]

*Sumber Utama: `RPL-_Deployment_dan_Evolusi_Perangkat_Lunak_Terpadu.pdf` & Kisi-Kisi UAS*

#### 3.1 Definisi & Tahapan Siklus *Deployment*
- **Definisi Formal (IEEE Standard):** Proses transisi terencana untuk menginstalasi, mengonfigurasi, memigrasi data, dan mengaktifkan perangkat lunak dari lingkungan pengembangan ke lingkungan operasional hingga siap digunakan secara andal.
- **Analogi Industri:** Membangun pesawat di pabrik (pengujian) vs menerbangkannya membawa 300 penumpang riil di tengah cuaca turbulensi (*deployment* & operasi).
- **Tahapan Siklus *Deployment* (Urutan Konseptual Sesuai Kisi-Kisi):**
  $$\text{1. Build} \longrightarrow \text{2. Install \& Configure} \longrightarrow \text{3. Release} \longrightarrow \text{4. Handover} \longrightarrow \text{5. Monitoring}$$

```mermaid
flowchart LR
    B["1. Build (Packaging & Bundling)"] --> IC["2. Install & Configure (Env, DB Migration, Service Activation)"]
    IC --> R["3. Release (Traffic Cutover & Smoke Test)"]
    R --> H["4. Handover (Dokumentasi, Training, Support Plan)"]
    H --> M["5. Monitoring (Metrics, Logs, Alerting 24/7)"]
```

| Fase Konseptual (Kisi-Kisi) | Padanan Langkah Teknis (Slide 4) | Aktivitas Inti di Lapangan |
|---|---|---|
| **1. Build** | *Packaging & Bundling* | Kompilasi *source code*, bungkus dependensi/Docker image, kunci versi rilis. |
| **2. Install & Configure** | *Environment Configuration*, *DB Migration*, & *Service Activation* | Pasang `.env`/Secret Vault/SSL, jalankan migrasi skema (DDL/DML), aktifkan container & *health-check*. |
| **3. Release** | *Traffic Cutover & Smoke Test* | Arahkan trafik pengguna ke versi baru dan verifikasi cepat fungsi paling kritis. |
| **4. Handover** | Prinsip Penyerahan (Slide 7) | Serahkan sistem ke tim operasi/pengguna beserta dokumentasi, pelatihan, dan jalur dukungan. |
| **5. Monitoring** | *Observability* Pascarilis | Pantau kesehatan, latensi, dan *error rate* secara *real-time*. |

- **Pre-flight Checklist (6 Poin Kesiapan Go-Live):**
  1. `[PASS]` **Automated Test Suites:** 100% unit, integration, dan end-to-end regression tests lulus di CI.
  2. `[PASS]` **Database Migration Verified:** Skrip migrasi telah diuji maju (*apply*) dan mundur (*rollback*) di staging berdata penuh.
  3. `[PASS]` **Environment Secrets Configured:** Kunci API, DB string, dan SSL terpasang aman di Secret Vault.
  4. `[PASS]` **Backup & Rollback Plan Documented:** Snapshot DB pra-rilis sudah diambil; SOP *rollback* siap dijalankan jika terjadi anomali.
  5. `[PASS]` **Monitoring & Alerting Active:** Dashboard APM, *error tracking* (misal Sentry), dan *alert channel* aktif.
  6. `[PASS]` **Stakeholder Announcement:** Jadwal rilis dan *maintenance window* telah dikomunikasikan ke pengguna.

#### 3.2 Manajemen Lingkungan (*Environments*) & *Environment Parity*

| Lingkungan | Tujuan Utama | Karakteristik Data | Infrastruktur & Akses |
|---|---|---|---|
| **Development (*Dev*)** | Eksperimen fitur baru, *debugging*, dan *unit testing* cepat oleh programmer. | Data *dummy* / *mock data* (bukan data pribadi riil). | Laptop lokal / *shared dev server*, konfigurasi longgar, *debugging* aktif. |
| **Testing / Staging (*UAT*)** | Replikasi identik produksi untuk validasi integrasi, UAT, dan simulasi beban. | Data replika tersanitasi (*anonymized data*) mencerminkan volume produksi. | Spesifikasi OS, *runtime*, DB, dan *load balancer* **1:1 identik** dengan produksi. |
| **Production (*Live*)** | Melayani transaksi pengguna riil dan operasional bisnis sehari-hari. | Data riil, transaksi ACID, data rahasia dilindungi enkripsi ketat. | *High-availability*, redundansi, monitoring telemetri 24/7, hak akses terkunci. |

> **⚠️ Hukum *Environment Parity* (12-Factor App):**
> Jaga lingkungan *Development*, *Staging*, dan *Production* **semirip mungkin**. Perbedaan versi *library* minor atau perbedaan *engine* database di *Staging* menjamin munculnya *crash* tak terduga saat *go-live* di *Production*.

#### 3.3 Prinsip *Deployment* Menurut Roger Pressman
Sebelum dan saat sistem diserahkan kepada pengguna, Pressman & Maxim (2020) menekankan 5 prinsip:
1. **Kelola Ekspektasi Pengguna (*Manage User Expectations*):** Jangan pernah menjanjikan kemampuan fitur yang belum teruji sempurna dalam paket rilis saat ini.
2. **Paketkan Bersama Dokumentasi Lengkap:** Sertakan panduan instalasi, *release notes*, konfigurasi teknis, dan panduan operasional/pengguna yang memadai.
3. **Rencanakan Prosedur Dukungan (*Support Plan*):** Siapkan mekanisme *helpdesk*, saluran pelaporan bug, dan tim *on-call* sebelum sistem diserahkan.
4. **Siapkan Rencana Pelatihan Pengguna (*Training*):** Fasilitasi *user training* dan video panduan untuk menekan resistensi perubahan.
5. **Prioritaskan Perbaikan Bug Pasca-Rilis:** Masalah kritis pasca-rilis wajib segera diperbaiki dengan disiplin *regression testing* sebelum menambah fitur baru.

> **⚠️ Aturan Praktis Industri:** *"Never deploy on Friday afternoon!"* — Menolak rilis langsung ke produksi di Jumat sore (seperti pada latihan Slide 23–24) karena tidak ada tim pengembang *on-call* penuh di akhir pekan jika terjadi *catastrophic failure*. Solusi bijak: *deploy* ke **Staging** untuk demo pimpinan, lalu rilis produksi pada **Senin pagi** (misal dengan Canary 10%).

#### 3.4 Spektrum Strategi Rilis (*Deployment Strategies*)
Tidak ada satu strategi yang sempurna; pemilihannya adalah *trade-off* antara **biaya infrastruktur**, **toleransi *downtime***, dan **kecepatan *rollback***.

| Strategi Rilis | Cara Kerja | Kelebihan | Kekurangan / Risiko | Skenario Penggunaan Tepat |
|---|---|---|---|---|
| **Big Bang (*Recreate*)** | Matikan total v1.0, pasang v2.0, lalu nyalakan kembali. | Infrastruktur paling hemat & konfigurasi sederhana. | **Ada *downtime* pasti**; risiko *rollback* tinggi & lambat. | Sistem non-kritikal skala kecil dengan jendela *maintenance* malam hari. |
| **Parallel Deployment** *(Eksplisit di Kisi-Kisi)* | Menjalankan sistem lama dan sistem baru **secara simultan (bersamaan)** pada periode transisi hingga sistem baru terbukti stabil. | **Jaring pengaman maksimal**; tidak ada *downtime* dan pengguna bisa memverifikasi hasil sistem baru terhadap sistem lama. | **Biaya ganda** (2 infrastruktur berjalan paralel) dan perlu sinkronisasi data antar-dua sistem. | **Sistem kritikal** (misal perbankan, rumah sakit, SIAKAD/KRS inti) di mana kegagalan tidak dapat ditoleransi. |
| **Rolling Deployment** | Memperbarui instans/server secara bertahap (misal 25% per gelombang). | **Zero *downtime***; tidak butuh server ganda penuh; kapasitas terjaga. | Versi lama dan baru berjalan sesaat bersamaan (butuh kompatibilitas API/DB); *rollback* bertahap. | Layanan web/API bertipe *stateless* dengan kluster beberapa server. |
| **Blue-Green Deployment** | Menyiapkan dua lingkungan identik (**Blue** = Live, **Green** = Idle/Baru). Uji Green, lalu alihkan *router* seketika. | **Zero *downtime*** saat cutover; ***rollback* instan** cukup membalik *router switch* ke Blue. | Membutuhkan kapasitas infrastruktur **2x lipat** sementara. | Aplikasi kampus/bisnis yang menuntut *cutover* instan tanpa gangguan pengguna. |
| **Canary Release** | Merilis v2.0 hanya ke sebagian kecil trafik pengguna awal (**5–10%**), memantau telemetri, lalu ekspansi hingga 100%. | Membatasi ***blast radius*** (jika ada bug, hanya 5–10% pengguna terdampak). | Pengaturan *smart router / load balancer* lebih kompleks. | Fitur baru berisiko tinggi yang perlu diuji dengan beban pengguna riil bertahap. |
| **Feature Flags** | Kode v2.0 sudah di produksi namun fiturnya dimatikan/dinyalakan via saklar konfigurasi (*remote config*). | Aktivasi/penonaktifan fitur **instan tanpa *re-deploy***; cocok untuk A/B testing. | Menambah kompleksitas kode jika *flag* lama tidak dibersihkan (*technical debt*). | Peluncuran fitur bertahap per kelompok pengguna (misal 3 lab komputer saja). |

- **Manajemen Rilis (SemVer 2.0.0 — `MAJOR.MINOR.PATCH`):**
  - **PATCH** (`1.0.0 → 1.0.1`): Perbaikan bug internal yang *backward-compatible*.
  - **MINOR** (`1.0.1 → 1.1.0`): Penambahan fitur baru yang tetap *backward-compatible*.
  - **MAJOR** (`1.1.0 → 2.0.0`): Perubahan fundamental yang merusak kompatibilitas lama (*breaking changes*).
  - **Bundel Rilis:** `git tag -a v1.2.0 -m "..."` (tag immutable), `CHANGELOG.md` (*Added, Changed, Deprecated, Removed, Fixed, Security*), dan **Artifact Checksum (SHA-256)**.
- **Alur Otomasi CI/CD Pipeline (6 Tahap):** `1. Commit & Push` → `2. CI (Build, Linter, Unit Test)` → `3. Security & Quality Gate (SAST, Coverage >80%)` → `4. Container Packaging (Docker Image)` → `5. Staging Deployment` → `6. Continuous Deployment (Produksi via Rolling/Canary)`.

#### 3.5 Operasional Pascarilis: *Monitoring* vs *Logging* (Observability M.E.L.T.)
*"Tanpa data telemetri, tim pemelihara bagaikan pilot yang menerbangkan pesawat dalam kabut pekat tanpa panel instrumen."*

| Dimensi | **Monitoring** (*Metrics*) | **Logging** (*Logs*) |
|---|---|---|
| **Fungsi Utama** | **Mendeteksi adanya anomali atau penurunan kinerja secara *real-time*** dan memicu *alert*. | **Merekam rincian peristiwa secara kronologis** untuk **menelusuri akar penyebab masalah** (*root cause analysis*). |
| **Bentuk Data** | Agregasi numerik berkala: CPU usage, RAM, *Request/sec*, *latency*, HTTP `5xx` error rate. | Rekaman baris kejadian berstempel waktu (*timestamp*), *severity level* (`INFO`, `WARN`, `ERROR`), dan *correlation ID*. |
| **Pertanyaan yang Dijawab** | *"Apakah sistem sedang lambat atau bermasalah **sekarang**?"* | *"Mengapa error ini terjadi pada pukul 08:00:12 dan di baris/komponen mana?"* |

*(Catatan: Pilar ke-3 adalah **Traces**, yaitu penelusuran perjalanan satu request pengguna melintasi berbagai microservice untuk mendeteksi bottleneck latensi jaringan.)*

#### 3.6 Contoh Kasus Nyata (Deployment & Operasional)
**Skenario Roadmap Deployment Hibrida 6 Minggu (Sistem Peminjaman Ruang FILKOM — Slide 9):**

| Minggu | Strategi yang Diterapkan | Penerapan Nyata di Kampus | Tujuan Pengendalian Risiko |
|---|---|---|---|
| **1–2** | *Shadow Mode & DB Seeding* | Sinkronisasi data master ruang; transaksi lama tetap aktif di sistem *legacy*. | Memverifikasi integritas migrasi data tanpa mengganggu pengguna. |
| **3** | **Canary Release (10%)** | Hanya Ruang Seminar Gedung F dibuka lewat aplikasi web baru. | Menguji beban pengguna riil dengan ***blast radius*** terbatas 1 gedung. |
| **4** | **Feature Flags** | Fitur presensi IoT sensor pintu diaktifkan hanya di 3 lab komputer via *remote config*. | Menguji fitur baru tanpa perlu *re-deploy* aplikasi. |
| **5** | **Blue-Green Switchover** | Seluruh 45 ruang kuliah Gedung G dialihkan via DNS router pada Sabtu 02:00 WIB. | *Zero downtime cutover* + *rollback* instan jika terjadi kendala. |
| **6** | *Stabilisasi & Dekomisioning* | Sistem lama diubah menjadi arsip *read-only*; 100% trafik dilayani sistem baru. | Transisi selesai penuh dengan aman. |

**Diagnosa Insiden Pascarilis:** Saat hari pertama perkuliahan, **Monitoring** membunyikan *alert* lonjakan HTTP 500. Tim membuka **Logs** dan menemukan:  
`[ERROR] [ReservationService] HTTP 500 - LockWaitTimeoutException: Database row lock on table "room_allocations" exceeded 5000ms.`  
Dari log tersebut diketahui akar masalahnya adalah ***race condition*** saat 200 mahasiswa memesan ruang yang sama serentak, lalu diperbaiki dengan *optimistic locking* / Redis *distributed lock*.

---

### Topik 4: Evolusi dan Pemeliharaan Perangkat Lunak (*Software Evolution & Maintenance*) — [Soal 41–50 | 20%]

*Sumber Utama: `RPL-_Deployment_dan_Evolusi_Perangkat_Lunak_Terpadu.pdf` & Kisi-Kisi UAS*

#### 4.1 Dinamika Evolusi Sistem
1. **Analogi Gunung Es Biaya (*The Software Cost Iceberg* — Sommerville, 2016):**
   - **Puncak di atas air (20% – 30% Total Cost of Ownership / TCO):** Biaya pengembangan awal (Kebutuhan, Desain, Coding, Testing, Go-Live; biasanya 3–6 bulan).
   - **Bagian tersembunyi di bawah air (70% – 80% TCO):** Biaya **pemeliharaan dan evolusi pascarilis** sepanjang 5–15+ tahun masa aktif sistem (Korektif, Adaptif, Perfektif, Refactoring, rotasi tim, dukungan pengguna).
   - **Program Comprehension:** Membaca dan memahami kode lama memakan **50–60%** dari total waktu kerja insinyur pemelihara!
2. **Staged Model of Software Lifecycle (Rajlich & Bennett, 2000):**
   `1. Initial Development` (bangun v1.0) $\rightarrow$ `2. Evolution` (tambah fitur aktif & pelihara arsitektur) $\rightarrow$ `3. Servicing` (fitur baru distop karena biaya/risiko tinggi, hanya *bug-fixing* & *patch* keamanan) $\rightarrow$ `4. Phase-out & Close-down` (persiapan migrasi & penghentian sistem).
3. **Hukum Evolusi Lehman (*Lehman's Laws*):**
   - **Hukum 1 — *Continuing Change*:** Sistem yang digunakan di dunia nyata **harus terus beradaptasi/diubah**; jika tidak, sistem menjadi makin tidak berguna dan ditinggalkan pengguna.
   - **Hukum 2 — *Increasing Complexity*:** Seiring sistem terus dimodifikasi, **struktur kodenya cenderung semakin rumit dan rapuh**, kecuali dilakukan upaya eksplisit untuk menyederhanakan/merestrukturisasinya (*refactoring*).
4. **Technical Debt (Ward Cunningham):**
   - Mengambil jalan pintas (*quick & dirty patch*) demi rilis cepat ibarat **berhutang**. "Bunga hutang" adalah melambatnya *velocity* tim dan melonjaknya bug di bulan ke-2 atau ke-3 hingga berisiko **kebangkrutan arsitektural** (ubah 1 baris merusak 5 modul).
   - Solusinya adalah mencicil hutang secara berkala lewat ***refactoring***.
5. **Analisis Dampak (*Impact Analysis*):**
   - Sebelum memodifikasi kode, tim wajib memahami arsitektur dan memetakan komponen, tabel basis data, serta API endpoint yang saling terkait agar perubahan di satu modul tidak merusak modul lainnya.

#### 4.2 Empat Kategori Pemeliharaan Perangkat Lunak (ISO/IEC 14764)

| Kategori | Porsi Beban Industri | Sifat | Definisi & Fokus Utama | Contoh Sesuai Kisi-Kisi & Slide |
|---|---:|---|---|---|
| **1. Corrective** | **~20%** | Reaktif | Memperbaiki **cacat (*bug*), galat logika, atau kegagalan** yang ditemukan pengguna saat sistem beroperasi. | • Memperbaiki *midnight bug* salah hitung durasi.<br>• Memperbaiki *race condition* booking ruang.<br>• *Emergency hotfix* celah SQL Injection. |
| **2. Adaptive** | **~25%** | Reaktif / Proaktif | Menyesuaikan sistem dengan **perubahan lingkungan teknis atau eksternal** (OS, perangkat keras, *runtime*, cloud, API pihak ketiga, atau regulasi eksternal). | • Upgrade *library* PDF agar kompatibel dengan Node.js v20 LTS.<br>• Migrasi SSO dari SAML ke OpenID Connect (OIDC).<br>• Penyesuaian format pajak/regulasi pemerintah. |
| **3. Perfective** | **~50%** *(Terbesar!)* | Proaktif | **Menambahkan fitur baru** atau meningkatkan kinerja/kualitas/aturan bisnis fungsional sistem atas **permintaan pengguna**. | • Menambah modul laporan utilisasi ruang & ekspor PDF.<br>• Menambah fitur QR presensi.<br>• Mengubah batas durasi booking dari 2 jam ke 4 jam sesuai revisi SK Dekan. |
| **4. Preventive** | **~5%** | Proaktif | **Merapikan, merefaktor, atau mengoptimasi struktur internal** kode/DB sebelum menjadi insiden di masa depan. | • *Refactoring* fungsi `cekBentrok()` agar modular.<br>• Mengubah notifikasi sinkron menjadi antrean RabbitMQ.<br>• Menambah *composite index* DB secara proaktif agar query 10x lebih cepat. |

> **⚠️ Jebakan Klasifikasi UAS (Perhatikan Baik-Baik!):**
> 1. Dalam soal klasik ISO/IEC 14764 pada **Slide 24**:
>    - Mengubah aturan bisnis aplikasi sesuai kebijakan baru pengguna/organisasi (misal *revisi SK Dekan mengubah durasi pinjam 2 → 4 jam*) diklasifikasikan sebagai **Perfective** (bukan Adaptive!). Namun jika perubahan datang dari **regulasi eksternal/hukum** (misal aturan pajak/standar keamanan baru di lingkungan luar), Kisi-Kisi menyebutnya **Adaptive**. Cermati konteks soal: perubahan *lingkungan eksternal/platform/regulasi* $\rightarrow$ **Adaptive**; permintaan *peningkatan fitur/aturan bisnis pengguna* $\rightarrow$ **Perfective**.
>    - Menambahkan *composite index* database atau merapikan kode **secara proaktif sebelum terjadi *crash*** diklasifikasikan sebagai **Preventive**.

#### 4.3 *Refactoring* vs *Reengineering* & *Legacy Systems Portfolio Matrix*

| Dimensi | *Refactoring* | *Reengineering* |
|---|---|---|
| **Fokus** | Menyempurnakan struktur internal kode **tanpa mengubah perilaku/output eksternal**. | Membangun ulang menyeluruh sistem warisan yang usang. |
| **Skala & Risiko** | Mikro (fungsi/kelas), risiko rendah, rutin harian (*Boy Scout Rule*). | Makro (arsitektur/platform/DB), risiko & biaya tinggi (proyek besar). |
| **Contoh** | *Extract Method*, *Rename Variable*. | Migrasi monolitik PHP 5 usang ke *microservices* Node.js & Go. |

- **Legacy Systems Portfolio Matrix (Sommerville, 2016):** Memutuskan nasib sistem lama berdasarkan **Nilai Bisnis** vs **Mutu Teknis**:

| Nilai Bisnis \ Mutu Teknis | Mutu Teknis **Rendah** (Kode rapuh, doc hilang) | Mutu Teknis **Tinggi** (Modular, terawat baik) |
|---|---|---|
| **Nilai Bisnis Tinggi** (Menopang operasi inti) | **REENGINEER / REPLACE**<br>*Contoh:* Excel Makro 10 tahun yang hanya dipahami 1 staf senior → bangun ulang arsitekturnya. | **EVOLVE / MAINTAIN NORMAL**<br>*Contoh:* Sistem Web baru berbasis Cloud → aset emas, terus rawat dan kembangkan fitur baru. |
| **Nilai Bisnis Rendah** (Jarang dipakai/manfaat kecil) | **SCRAP (Pensiunkan Segera)**<br>Biaya rawat > manfaat → matikan server, backup arsip, hentikan sistem. | **MAINTAIN / FREEZE / COTS**<br>Pertahankan seadanya (*status quo*) tanpa investasi fitur baru, atau ganti produk komersial (COTS). |

#### 4.4 Manajemen Perubahan (*Software Change Management*) & Uji Regresi
Di produksi nyata, pengembang **dilarang keras** mengubah kode langsung tanpa prosedur resmi.

```mermaid
flowchart LR
    S1["1. Request Change (CR)"] --> S2["2. Impact Analysis"]
    S2 --> S3["3. Review & Approval (CAB)"]
    S3 --> S4["4. Implementation & Test (Branch)"]
    S4 --> S5["5. Pre-deployment Audit (Regression Test)"]
    S5 --> S6["6. Deployment & Closure"]
```

- **Alur 6 Tahap *Software Change Control*:**
  1. **Request Change:** Pemohon/QA mengajukan *Change Request* (CR) formal beserta justifikasi bisnis.
  2. **Impact Analysis:** Analis/arsitek mengevaluasi komponen, tabel DB, API, estimasi *man-days*, dan jadwal yang terdampak.
  3. **Review & Approval (CAB):** *Change Advisory Board* memutuskan setuju (*Approved*), tolak, atau tunda.
  4. **Implementation & Test:** Pengembang bekerja di *feature branch* terisolasi dan menulis *automated test*.
  5. **Pre-deployment Audit:** SQA memverifikasi hasil **Uji Regresi** di staging dan *pre-flight checklist*.
  6. **Deployment & Closure:** Rilis ke produksi sesuai jadwal, tutup tiket resmi beserta *release notes*.
- **Anatomi Tiket Perubahan — Contoh `CR-2026-007` (Slide 20):**

| Komponen Tiket CR | Isi pada Contoh `CR-2026-007` |
|---|---|
| **1. Identitas Tiket** | `CR-2026-007` \| Modul: *Reservation & Room Allocation* \| Pemohon: Kemahasiswaan FILKOM \| Prioritas: High (`P2`) |
| **2. Klasifikasi (ISO/IEC 14764)** | **Perfective Maintenance** (Penambahan fitur QR Code presensi di pintu ruang) |
| **3. Deskripsi & Justifikasi** | Peminjam sering tidak hadir (*no-show*) sehingga menghalangi mahasiswa lain; wajib scan QR dalam 15 menit awal. |
| **4. Analisis Dampak Teknis** | Modul `ReservationController`, tabel baru `"attendance_tokens"`, integrasi Webhook Scanner Pintu. |
| **5. Estimasi Upaya & Jadwal** | `3 Man-Days` (Pengembangan: 1,5 hari, QA: 1 hari, Staging: 0,5 hari). |
| **6. Keputusan Dewan CAB** | **APPROVED** by Change Advisory Board (15 Okt 2026). |

- **Tujuan Utama Uji Regresi (*Regression Testing*):**
  > Memastikan bahwa **penambahan fitur baru atau perbaikan bug** pada satu bagian kode **tidak merusak fungsionalitas lama** yang sebelumnya sudah berjalan normal.

#### 4.5 Contoh Kasus Nyata (Evolusi & Pemeliharaan — Timeline 1 Tahun)

| Bulan | Aktivitas Pemeliharaan | Kategori ISO/IEC 14764 |
|---|---|---|
| **Bulan 1** | Penanganan bug *edge-case* bentrok jadwal & perbaikan *crash* akibat *concurrent login* pasca go-live. | **Corrective** (~45% beban awal) |
| **Bulan 3** | *Emergency hotfix* penambalan celah keamanan *SQL Injection* pada filter pencarian gedung. | **Corrective** (Security Patch) |
| **Bulan 6** | Rilis modul baru Pelaporan Utilisasi Ruangan Bulanan untuk Dekanat (`CR-007` dsb.). | **Perfective** (~50% beban) |
| **Bulan 9** | Penyesuaian API SSO Kampus yang bermigrasi dari protokol SAML ke OpenID Connect (OIDC). | **Adaptive** (~60% beban saat migrasi) |
| **Bulan 12** | *Refactoring* modul notifikasi email menjadi *asynchronous queue* RabbitMQ jelang semester baru. | **Preventive** (~40% beban optimasi) |

Sebelum setiap rilis di atas naik ke produksi, seluruh skenario lama dijalankan kembali melalui **Regression Testing** di Staging agar fungsi *booking* dan validasi bentrok tetap berjalan normal.

---

### 2.5 Catatan Tambahan: Materi Fondasi & Pengayaan (4 File Slide Pendukung di Folder UAS)

*Keempat file PDF berikut tidak tercantum satu per satu secara eksplisit pada daftar topik Kisi-Kisi UAS, namun berisi konsep fondasi, perhitungan proyek, arsitektur, dan praktik modern yang menopang Implementasi, Pengujian, Deployment, dan Evolusi.*

---

#### 2.5.A. Arsitektur Modern: *Component, Distributed System, Microservices, & Cloud*
*(Sumber: `RPL_arsitektur-presentasi.pdf`)*

1. **Component & *Reuse* (CBSE — *Component-Based Software Engineering*):**
   - **Evolusi:** **Modul** (kode berkohesi tinggi dalam satu proyek) $\rightarrow$ **Component Arsitektur** (kotak & kontrak antarmuka di rancangan) $\rightarrow$ **Component Mandiri** (paket terkompilasi, terdokumentasi, dapat dipasang & diganti lintas sistem, misal `@filkom/notifikasi`).
   - **Notasi UML Component:**
     - **Lollipop** (lingkaran utuh): **Provided Interface** — layanan/fungsi yang disediakan komponen (misal `kirimPemberitahuan()`).
     - **Socket** (setengah lingkaran): **Required Interface** — antarmuka yang dibutuhkan dari komponen lain (misal `layananEmail`).
   - **Dua Sisi *Reuse* (Sommerville, 2016):** ***For reuse*** (mengembangkan komponen generik yang teruji ketat & terdokumentasi untuk dipakai ulang) vs ***With reuse*** (mencari, menyesuaikan, menyusun, dan menguji komponen yang sudah ada).
   - **Manfaat vs Risiko *Reuse*:** Cepat & sudah teruji **vs** kompromi kebutuhan pengguna & ketergantungan pada pemilik komponen.

2. ***Distributed System* & *Middleware*:**
   - **Definisi:** Kumpulan komputer mandiri yang bekerja bersama melalui jaringan dan tampak bagi pengguna sebagai satu sistem tunggal (misal *client-server multi-tier*: Browser $\leftrightarrow$ App Server $\leftrightarrow$ DB Server + Campus Auth + Email Server).
   - **Middleware:** Perangkat lunak perantara di antara OS/jaringan dan aplikasi terdistribusi untuk mengirim/menerima pesan, menerjemahkan format data, dan mengantrekan pesan (analogi: jasa kurir).
   - **5 Keuntungan:** *Resource sharing*, *Openness*, *Concurrency*, *Scalability*, *Fault tolerance*.
   - **6 Tantangan:** ***Partial failure*** (sebagian node mati, misal server email mati saat pengajuan tersimpan), ***Data consistency*** (dua node menyetujui ruang sama), *latency* jaringan, keamanan (banyak titik masuk), sulit diuji/dipantau, dan perubahan komponen pihak ketiga.

3. ***Monolithic* vs *Microservices* & Komunikasi Antar-Service:**
   - **Service & API:** Service adalah komponen mandiri yang dipanggil lewat jaringan; **API** (misal REST JSON: `GET`, `POST`) adalah kontrak pemanggilannya (*information hiding*).
   - **4 Prinsip Batas *Microservices*:** (1) Satu kemampuan bisnis tunggal (*high cohesion*), (2) Database milik sendiri (*database per service*), (3) Komunikasi hanya melalui API, (4) *Independent deployment*.

| Aspek | *Monolithic Architecture* | *Microservices Architecture* |
|---|---|---|
| **Susunan** | Satu *deployment unit* & satu *shared database*. | Banyak service mandiri; masing-masing punya DB sendiri. |
| **Rilis (*Deployment*)** | Perubahan kecil memaksa rilis ulang seluruh aplikasi. | *Independent deployment* per service. |
| **Scaling** | Harus menduplikasi seluruh aplikasi. | Cukup *scale* service yang paling sibuk (misal *Booking* atau *Driver Matching*). |
| **Kegagalan** | Satu error fatal dapat menjatuhkan seluruh aplikasi. | Kegagalan terisolasi pada satu service saja. |
| **Kerumitan & Kesesuaian** | Kerumitan rendah; cocok untuk **sistem kecil–menengah & tim kecil**. | Kerumitan tinggi (jaringan & data terpisah); cocok untuk **sistem besar & banyak tim**. |

- **Pola Komunikasi Antar-Service (Mengatasi *Partial Failure*):**
  - **Synchronous** (analogi telepon — pengirim menunggu respons seketika): wajib untuk **conflict check jadwal** atau *driver matching* karena butuh keputusan langsung.
  - **Asynchronous** via ***Message Queue*** (analogi pesan titipan — pengirim lanjut bekerja, penerima memproses belakangan): tepat untuk **email bukti pengajuan/struk perjalanan**. Jika *Notification Service* mati, pesan aman di antrean sehingga transaksi utama tidak ikut gagal!

4. ***Cloud Computing* & Model Layanan (*On-Premises, IaaS, PaaS, SaaS*):**
   - **3 Sifat Utama Cloud (Mell & Grance, 2011):** **On-demand** (tersedia cepat tanpa beli fisik), **Elastic** (*scale out* saat beban KRS/awal semester, *scale in* saat libur), dan **Pay-as-you-go** (bayar sesuai pemakaian).

| Model | Yang Dikelola Penyedia (CSP) | Yang Dikelola Tim Pengguna | Kapan Dipilih? |
|---|---|---|---|
| **On-Premises** | Tidak ada (milik sendiri). | Semua: Server fisik, OS, *runtime*, aplikasi, data. | Infrastruktur kampus lokal penuh. |
| **IaaS** (*Infrastructure*) | Server fisik, *storage*, jaringan, hypervisor. | OS, keamanan jaringan, *runtime*, aplikasi, data. | Butuh kendali penuh atas OS & jaringan. |
| **PaaS** (*Platform*) | Fisik, jaringan, OS, *middleware*, *runtime*. | **Aplikasi & Data** saja. | **Paling proporsional untuk tim kecil** yang fokus menulis kode (tinggal *upload* kode). |
| **SaaS** (*Software*) | Seluruh lapisan hingga aplikasi siap pakai. | Data, akun/identitas pengguna, konfigurasi. | Paling cepat dipakai, tapi harus kompromi terhadap fitur standar penyedia. |

5. **Ringkasan 2 Studi Kasus Kunci Arsitektur (Slide 27–31):**
   - **Kasus 1 — SIAKAD Hari Pertama Pengisian KRS:** *Reuse* = SSO Kampus, pengirim email, pembayaran UKT, kalender akademik. Fitur beban paling ekstrem = penguncian kelas & kuota KRS (layak dipisah menjadi *service* agar bisa *scale* mandiri). DB melambat = masalah *concurrency & data consistency*; auth server mati = *partial failure*. Cloud terbaik = **PaaS** karena sifat *elastic* (naik saat pekan KRS, turun saat libur).
   - **Kasus 2 — Aplikasi Ojek Daring Nasional:** 4 kemampuan bisnis *microservices* = *driver matching*, *maps & fare*, *payment*, dan *notification*. Paling sibuk saat jam pulang kerja = *driver matching* & *maps/fare*. *Synchronous* = *driver matching* & cek tarif; *Asynchronous* = struk perjalanan ke email. Jika *Digital Wallet Service* mati, pemesanan **tunai** tetap berjalan (*isolasi kegagalan*).

---

#### 2.5.B. Perencanaan dan Penjadwalan Proyek Perangkat Lunak
*(Sumber: `RPL-Perencanaan_dan_Penjadwalan_Proyek_Final.pdf`)*

1. **Kegiatan Payung (*Umbrella Activities*) & 3 Ciri PL (Sommerville):**
   - Manajemen Proyek bukan tahap terpisah, melainkan **kegiatan payung** yang menaungi seluruh tahap SDLC (bersama Manajemen Konfigurasi, SQA, dan Manajemen Risiko).
   - **3 Ciri Proyek PL:** Produknya ***intangible*** (kemajuan tak terlihat fisik), setiap proyek **unik**, dan proses rekayasanya **beragam**.
   - **4P Manajemen Proyek (Pressman & Maxim):** **People** (paling penting), **Product** (ruang lingkup), **Process** (Agile/Waterfall), **Project** (rencana kerja, jadwal, anggaran, risiko).

2. **Batasan Proyek (*Triple Constraint*):**
   - Tiga sisi saling terkait: **Ruang Lingkup (*Scope*)**, **Waktu (*Time*)**, dan **Biaya (*Cost*)**, dengan **MUTU (*Quality*) berada di pusat segitiga**.
   - Hubungan sisi: Scope↔Time = *Jadwal*; Scope↔Cost = *Anggaran*; Time↔Cost = *Kapasitas*.
   - **Aturan CR (*Change Request*):** Jika ada permintaan fitur baru saat proyek berjalan tanpa boleh memundurkan rilis, pilih salah satu: tambah biaya/orang, kurangi fitur lain, atau undur jadwal. **Menurunkan mutu (mengurangi pengujian) DILARANG!**

3. **Work Breakdown Structure (WBS):**
   - Dekomposisi hierarkis proyek hingga ke tingkat **paket kerja (*work package*)**.
   - **4 Ciri WBS yang Baik:** (1) **Lengkap / Aturan 100%** (pekerjaan di luar WBS tak dianggarkan), (2) **Tidak Tumpang Tindih (*Mutually Exclusive*)**, (3) **Cukup Kecil / Terukur** (patokan **8–80 jam kerja**), (4) **Berupa Hasil (*Deliverable-oriented*)** — dirumuskan dengan **kata benda** (misal *"Daftar kebutuhan"*), bukan kata kerja.

4. **Gantt Chart, Diagram Jaringan (AON), & *Critical Path Method* (CPM):**
   - **Gantt Chart:** Bagan batang menunjukkan waktu mulai–selesai tiap aktivitas (dalam hari kerja).
   - **Critical Path (Jalur Kritis):** Rangkaian aktivitas **terpanjang** dari awal hingga akhir proyek, yang menentukan **durasi minimum proyek**. Keterlambatan 1 hari di jalur kritis memundurkan rilis 1 hari.
   - **Rumus Kelonggaran (*Slack / Float*) untuk graf jalur sederhana:**
     $$\text{Kelonggaran (Slack)} = \text{Durasi Proyek (Critical Path)} - \text{Panjang Jalur Terpanjang yang Melewati Aktivitas}$$
     *(Untuk graf bercabang rumit dengan banyak penerus, gunakan $\text{LS} - \text{ES}$ melalui **forward/backward pass**.)*

   - **Contoh Perhitungan 1 — Sistem Peminjaman Ruang (Aktivitas A–I):**
     - `A(5)→B(4)→E(5)→H(4)→I(2)` = **20 hari (Critical Path — Slack = 0)**
     - `A(5)→B(4)→D(4)→H(4)→I(2)` = 19 hari $\Rightarrow$ Slack **D** = $20 - 19 = \mathbf{1\text{ hari}}$
     - `A(5)→C(3)→F(4)→H(4)→I(2)` = 18 hari $\Rightarrow$ Slack **C & F** = $20 - 18 = \mathbf{2\text{ hari}}$
     - `A(5)→B(4)→G(2)→H(4)→I(2)` = 17 hari $\Rightarrow$ Slack **G** = $20 - 17 = \mathbf{3\text{ hari}}$

   - **Contoh Perhitungan 2 — Aplikasi Presensi Himpunan (Aktivitas P–V):**
     - `P(3)→Q(2)→R(4)→T(3)→V(1)` = **13 hari (Critical Path — Slack = 0)**
     - `P(3)→Q(2)→S(2)→T(3)→V(1)` = 11 hari $\Rightarrow$ Slack **S** = $13 - 11 = \mathbf{2\text{ hari}}$
     - `P(3)→Q(2)→U(1)→V(1)` = 7 hari $\Rightarrow$ Slack **U** = $13 - 7 = \mathbf{6\text{ hari}}$

---

#### 2.5.C. Risiko, Estimasi, dan Mutu Proyek Perangkat Lunak
*(Sumber: `RPL-Risiko_Estimasi_dan_Mutu_Proyek_Final.pdf`)*

1. **Risiko vs Masalah (*Issue*) & Klasifikasi Sommerville:**
   - **Risiko:** Kejadian masa depan yang **belum pasti terjadi**; masih bisa dicegah/dialihkan secara **proaktif** sebelum mencapai titik ***trigger***.
   - **Masalah (*Issue*):** Risiko yang **sudah terjadi** melewati *trigger*; hanya tersisa pengurangan dampak secara **reaktif**.
   - **3 Kategori Risiko (Sommerville, 2016):**
     - **Risiko Proyek (*Project Risk*):** Mengganggu **jadwal atau sumber daya tim** (misal anggota kunci sakit, kebutuhan berubah, server belum siap).
     - **Risiko Produk (*Product Risk*):** Mengganggu **mutu atau kinerja aplikasi** (misal aplikasi lambat saat diakses ratusan mahasiswa bersamaan).
     - **Risiko Bisnis (*Business Risk*):** Mengganggu **organisasi pemesan/pembuat** (misal fakultas membeli aplikasi jadi dari vendor lain).

2. **Siklus Manajemen Risiko (4 Langkah Berulang) & Matriks Risiko 3×3:**
   - **Siklus:** `1. Identifikasi` (Checklist, *Brainstorming*, *Lessons Learned* — tulis sebagai kejadian, 1 baris 1 risiko) $\rightarrow$ `2. Analisis` $\rightarrow$ `3. Perencanaan` $\rightarrow$ `4. Pemantauan` (terus berulang memperbarui **Risk Register** setiap rapat mingguan).
   - **Rumus Penilaian Risiko (Skala 1–3):**
     $$\text{Skor Risiko} = \text{Peluang (Probability)} \times \text{Dampak (Impact)}$$
     - **Zona Skor:** **1–2** (*Dipantau*), **3–5** (*Perlu Rencana*), **6–9** (*Prioritas Utama*).
     - *Contoh:* `R2` (Kebutuhan berubah: $P=3, I=3 \Rightarrow \text{Skor } 9$, Prioritas Utama); `R1` (Programmer sakit: $P=2, I=3 \Rightarrow \text{Skor } 6$, Prioritas Utama); `R5` (Sistem lambat: $P=2, I=2 \Rightarrow \text{Skor } 4$, Perlu Rencana).
   - **3 Strategi Penanganan:** **Avoidance** (ubah rencana agar mustahil terjadi — *sebelum trigger*), **Mitigation** (turunkan peluang/dampak — *sebelum trigger*, misal *code review* wajib & *load testing*), **Contingency** (siapkan *Plan B* setelah *trigger* muncul, misal pakai server staging sementara). **Trigger** harus terukur (angka/tanggal/durasi, misal *"absen 2 rapat berturut-turut"* atau *"respons server uji > 2 detik"*).

   - **Tabel Matriks Risiko 3×3 (Sistem Peminjaman Ruang — Slide 8):**

| Peluang ($P$) \ Dampak ($I$) | Kecil (`1`) | Sedang (`2`) | Besar (`3`) |
|---|---|---|---|
| **Tinggi (`3`)** | *(Skor 3 — Kuning)* | *(Skor 6 — Merah)* | **`R2` Kebutuhan berubah (Skor 9 — Prioritas Utama)** |
| **Sedang (`2`)** | **`R3` Petugas sulit ditemui (Skor 2 — Dipantau)** | **`R5` Sistem lambat 200 user (Skor 4 — Perlu Rencana)** | **`R1` Anggota kunci sakit (Skor 6 — Prioritas Utama)** |
| **Rendah (`1`)** | *(Skor 1 — Biru)* | *(Skor 2 — Biru)* | **`R4` Server belum siap · `R6` Fakultas beli aplikasi jadi (Skor 3 — Perlu Rencana)** |

   - **Contoh Strategi & *Trigger* Terukur (Slide 10):**
     - `R1` (*Mitigation*): *Code review* rutin agar min. 2 orang paham modul Penjadwalan $\rightarrow$ *Trigger:* **anggota absen 2x rapat berturut-turut**.
     - `R2` (*Mitigation*): Wajib prosedur *change request* & cek dampak RTM $\rightarrow$ *Trigger:* **>2 permintaan perubahan per minggu**.
     - `R4` (*Contingency*): Siapkan server *staging* sementara $\rightarrow$ *Trigger:* **server kampus belum dipesan 2 minggu sebelum rilis**.
     - `R5` (*Mitigation*): *Load testing* simulasi 200 pengguna $\rightarrow$ *Trigger:* **waktu respons server uji > 2 detik**.

3. **Teknik Estimasi & Rumus Tiga Titik (PERT):**
   - **4 Teknik Estimasi:** (1) *Expert Judgment* (cepat, subjektif), (2) Analogi (bandingkan proyek lalu), (3) Dekomposisi (pecah sesuai WBS lalu jumlahkan), (4) Model Algoritmik (rumus historis, misal **COCOMO**).
   - **Rumus PERT (*Expected Time* $t_e$):**
     $$t_e = \frac{O + 4M + P}{6}$$
     *(di mana $O$ = Optimistic, $M$ = Most Likely berbobot 4, $P$ = Pessimistic).*
   - **Contoh Perhitungan (Aktivitas E — Modul Penjadwalan):**  
     Diketahui $O = 3$, $M = 5$, $P = 10$ hari:
     $$t_e = \frac{3 + 4(5) + 10}{6} = \frac{33}{6} = \mathbf{5{,}5\text{ hari}}$$
     Karena aktivitas E berada di *critical path*, total proyek bergeser dari 20 hari menjadi **20,5 hari** (jadwal awal terbukti sedikit terlalu optimis).

4. **Software Quality Assurance (SQA) sebagai *Quality Gate*:**
   - Mutu tidak bisa disuntikkan hanya lewat *testing* di akhir; mutu dibangun di setiap fase melalui **Pencegahan** (validasi kebutuhan bersama user, *review* arsitektur, *coding standard + code review*) dan **Pembuktian** (test case EP/BVA, *load testing*, monitoring & log produksi).

---

#### 2.5.D. DevOps dan Pengembangan Berbantuan AI Generatif
*(Sumber: `Slide_15a_DevOps_dan_Pengembangan_Berbantuan_AI_-_CIF61101_-_Rekayasa_Perangkat_Lunak.pdf`)*

1. ***Wall of Confusion* vs Budaya DevOps:**
   - **Masalah Klasik (*Wall of Confusion*):** Tim Pengembang (*Dev*) ingin cepat merilis fitur baru, sedangkan Tim Operasi (*Ops*) ingin sistem stabil dan minim perubahan $\rightarrow$ sering saling menyalahkan (*"di laptop saya jalan!"*).
   - **DevOps:** Budaya dan praktik kerja menyatukan *Dev* dan *Ops* dalam siklus tanpa putus (**Infinity Loop 8 tahap**): `Plan → Code → Build → Test` (*Dev*) $\rightarrow$ `Release` $\rightarrow$ `Deploy → Operate → Monitor` (*Ops*) $\rightarrow$ kembali ke `Plan`.
   - **5 Prinsip DevOps (CALMS):**
     - **C — *Culture*:** Tanggung jawab bersama (*shared ownership*).
     - **A — *Automation*:** Otomasi *build*, uji, dan rilis (CI/CD).
     - **L — *Lean*:** Perubahan kecil yang sering agar risiko kecil.
     - **M — *Measurement*:** Keputusan berbasis data pemantauan.
     - **S — *Sharing*:** Berbagi pengetahuan, alat, dan pelajaran lintas tim.
   - **Blameless Postmortem:** Evaluasi insiden **tanpa menyalahkan individu**, melainkan mencari celah proses (misal menambahkan pengecekan konfigurasi otomatis di *pipeline* CI/CD).
   - **Kaitan Agile, CI/CD, & DevOps:** Lingkaran konsentris `Agile` (iterasi pendek) $\subset$ `CI/CD` (otomasi kode hingga rilis) $\subset$ `DevOps` (budaya menyatukan *Dev* & *Ops*).

2. **AI Generatif dalam SDLC & Etika Penggunaannya:**
   - **Peran AI di 6 Tahap SDLC:** Kebutuhan (merapikan draf & tandai ambigu), Perancangan (usul alternatif), Implementasi (lengkapi/jelaskan kode), Pengujian (usul *test case* termasuk nilai batas), Deployment (bantu `Dockerfile`/konfigurasi), Pemeliharaan (jelaskan kode lama & usul *refactoring*).
   - **Pola Kerja Bertanggung Jawab (4 Langkah):**
     $$\text{1. Rumuskan (Prompt jelas)} \longrightarrow \text{2. Periksa (Pahami hasilnya)} \longrightarrow \text{3. Uji (Test case buatan sendiri)} \longrightarrow \text{4. Putuskan \& Catat}$$
   - **Contoh Jebakan Kode AI (Slide 12):** AI menulis fungsi `durasiSah` dengan `jika durasi < 1 atau durasi >= 4: kembalikan DITOLAK`. Terlihat rapi dan berkomentar jelas, tetapi **salah pada nilai batas `4`** (`>=` seharusnya `>`). Yang menangkap kesalahan ini adalah *test case* BVA buatan *engineer* sendiri (`TC-14: 4 jam`).
   - **4 Risiko Wajib Diwaspadai:**
     1. **Akurasi & Halusinasi:** AI bisa mengarang pustaka/fakta yang tidak ada (wajib diverifikasi).
     2. **Kepemilikan & Lisensi:** Hasil bisa mirip kode berlisensi pihak lain.
     3. **Keamanan & Kerahasiaan:** Celah keamanan kode & kebocoran data rahasia/pribadi yang ditempel ke *prompt* AI.
     4. **Tanggung Jawab Profesional:** Sesuai **Kode Etik ACM/IEEE**, tanggung jawab penuh atas kode yang dirilis tetap berada di tangan ***software engineer***, bukan AI.

---

## 3. Glosarium Istilah Penting

| Istilah / Singkatan | Definisi Singkat |
|---|---|
| **Acceptance Testing (UAT)** | Tingkatan pengujian paling akhir yang dilakukan langsung oleh pengguna nyata (*user*) untuk memvalidasi kesiapan operasional dan kesesuaian sistem dengan proses bisnis sehari-hari. |
| **Adaptive Maintenance** | Pemeliharaan perangkat lunak untuk menyesuaikan sistem terhadap perubahan lingkungan eksternal, seperti pembaruan OS, *runtime*, perangkat keras, API pihak ketiga, atau regulasi luar. |
| **API (Application Programming Interface)** | Kontrak formal yang mengatur cara pemanggilan suatu *service* atau komponen oleh komponen/aplikasi lain (misalnya via endpoint REST dan JSON) tanpa membocorkan detail internalnya. |
| **Avoidance (Risk)** | Strategi manajemen risiko proaktif dengan mengubah rencana proyek sehingga penyebab risiko menjadi mustahil terjadi. |
| **Big Bang Deployment** | Strategi rilis dengan mematikan versi lama secara total, memasang versi baru, lalu menyalakannya kembali; paling hemat infrastruktur tetapi menimbulkan *downtime* pasti. |
| **Black-Box Testing** | Teknik pengujian yang melihat sistem dari sisi luar tanpa membaca kode sumber, berfokus pada kesesuaian input–output terhadap spesifikasi menggunakan teknik seperti EP dan BVA. |
| **Blameless Postmortem** | Praktik budaya DevOps untuk mengevaluasi insiden tanpa menyalahkan individu, melainkan mencari celah proses atau otomasi agar kesalahan serupa tidak terulang. |
| **Blue-Green Deployment** | Strategi rilis dengan menyiapkan dua lingkungan identik (Blue aktif, Green siaga); trafik dialihkan seketika via *router* sehingga *zero downtime* dan *rollback* berlangsung instan. |
| **Branch & Merge** | Mekanisme pada VCS (Git) untuk membuat ruang kerja terpisah (*branch*) saat mengembangkan fitur lalu menggabungkannya kembali (*merge*) ke cabang utama setelah diuji. |
| **BVA (Boundary Value Analysis)** | Teknik *black-box testing* yang menguji titik batas rentang masukan beserta nilai tepat di bawah dan di atasnya (pendekatan 2-titik atau 3-titik: `n-1`, `n`, `n+1`) karena bug operator logika sering muncul di batas. |
| **CAB (Change Advisory Board)** | Dewan pengendali perubahan yang meninjau *Change Request* dan hasil *Impact Analysis* untuk memutuskan persetujuan, penundaan, atau penolakan perubahan sistem produksi. |
| **CALMS** | Akronim lima pilar prinsip DevOps: *Culture*, *Automation*, *Lean*, *Measurement*, dan *Sharing*. |
| **Canary Release** | Strategi rilis bertahap ke sebagian kecil pengguna riil (misal 5–10% trafik) guna membatasi *blast radius* sebelum diperluas ke seluruh pengguna. |
| **CBSE (Component-Based Software Engineering)** | Pendekatan rekayasa perangkat lunak yang menyusun sistem dari komponen-komponen mandiri berantarmuka standar yang dapat dipasang dan dipakai ulang lintas proyek. |
| **CI/CD (Continuous Integration / Continuous Deployment)** | Otomasi *pipeline* dari penggabungan kode, *build*, pengujian otomatis, hingga pengemasan dan pelepasan ke lingkungan *staging* atau produksi. |
| **Coding Standard** | Kesepakatan bersama dalam tim mengenai penamaan, konstanta, tata letak, dan komentar agar kode konsisten, mudah dibaca, dan mudah dirawat. |
| **Commit** | Titik rekaman perubahan permanen pada repositori VCS yang menyimpan identitas pengubah, waktu, baris yang diubah, serta pesan alasan perubahan. |
| **Configuration Management (SCM)** | Disiplin mengelola berkas sumber, versi pustaka (*library*), dan konfigurasi lingkungan secara konsisten sepanjang siklus hidup perangkat lunak. |
| **Contingency Plan** | Rencana cadangan (*Plan B*) yang disiapkan untuk diaktifkan segera ketika *trigger* risiko benar-benar muncul. |
| **Corrective Maintenance** | Pemeliharaan reaktif untuk memperbaiki cacat (*bug*), galat logika, atau kegagalan fungsional yang ditemukan setelah sistem beroperasi. |
| **Critical Path (Jalur Kritis)** | Rangkaian aktivitas terpanjang dari awal hingga akhir pada jaringan proyek yang menentukan durasi minimum proyek dan memiliki kelonggaran (*slack*) nol. |
| **Debugging** | Proses melacak akar penyebab kesalahan pada kode sumber dan memperbaikinya setelah pengujian menemukan adanya kegagalan/*bug*. |
| **Defect / Bug / Fault** | Cacat nyata yang tertinggal pada baris kode sumber atau teks spesifikasi akibat kekeliruan (*error*) manusia. |
| **Environment Parity** | Prinsip menjaga lingkungan *Development*, *Staging*, dan *Production* semirip mungkin (OS, *runtime*, DB) untuk mencegah *crash* tak terduga saat rilis. |
| **EP (Equivalence Partitioning)** | Teknik *black-box testing* yang membagi domain masukan ke dalam kelas-kelas ekuivalen sah dan tidak sah, lalu memilih satu nilai wakil untuk tiap kelas. |
| **Error (Human Error)** | Kesalahan berpikir atau salah tafsir spesifikasi oleh perancang/programmer yang berujung terciptanya *defect* pada kode. |
| **Failure** | Kegagalan operasional atau perilaku salah yang tampak saat program dieksekusi oleh penguji atau pengguna karena tereksekusinya *defect*. |
| **Feature Flags** | Mekanisme menyembunyikan atau mengaktifkan fitur baru di produksi melalui saklar konfigurasi jarak jauh tanpa perlu melakukan *re-deploy* kode. |
| **Gantt Chart** | Diagram batang horizontal yang memetakan jadwal mulai, durasi, dan selesai setiap aktivitas proyek sepanjang garis waktu. |
| **High Cohesion & Low Coupling** | Prinsip desain di mana satu modul/fungsi fokus pada satu tanggung jawab jelas (*high cohesion*) dan meminimalkan ketergantungan internal antar-modul (*low coupling*). |
| **Host–Target Development** | Kondisi di mana perangkat lunak dikembangkan di komputer pengembang (*Host*) yang berbeda OS, versi pustaka, atau konfigurasinya dengan lingkungan produksi (*Target*). |
| **IaaS / PaaS / SaaS** | Tiga model layanan *cloud*: IaaS (kelola mulai OS), PaaS (kelola aplikasi & data saja), dan SaaS (menggunakan aplikasi siap pakai yang dikelola penuh penyedia). |
| **Iceberg Analogy (Gunung Es Biaya)** | Gambaran bahwa biaya pengembangan awal hanyalah puncak gunung es (20–30% TCO), sedangkan 70–80% biaya total berada pada fase pemeliharaan dan evolusi pascarilis. |
| **Impact Analysis** | Analisis ketergantungan komponen, tabel DB, dan API untuk menilai risiko, biaya, dan efek samping sebelum melakukan perubahan kode. |
| **Integration Testing** | Tingkatan pengujian paling awal yang menguji interaksi dan kontrak antarmuka antar-komponen untuk menemukan ketidakcocokan antarkomponen. |
| **Lehman's Laws** | Hukum evolusi perangkat lunak (khususnya *Continuing Change* & *Increasing Complexity*) yang menyatakan sistem harus terus berubah dan kompleksitasnya meningkat bila tidak direfaktor. |
| **Logging** | Proses merekam rincian peristiwa sistem secara kronologis berstempel waktu untuk membantu penelusuran akar penyebab masalah (*root cause analysis*). |
| **Magic Number** | Angka mentah tanpa penjelasan yang ditulis langsung di dalam logika kode; harus diganti konstanta bernama agar kode mudah dipahami. |
| **Merge Conflict** | Kondisi tertahannya penggabungan *branch* pada VCS karena dua pengembang mengubah baris yang sama pada berkas yang sama. |
| **Message Queue** | Perangkat lunak *middleware* untuk komunikasi *asynchronous* yang menyimpan pesan sementara agar kegagalan layanan penerima tidak menggagalkan transaksi pengirim. |
| **Microservices** | Gaya arsitektur yang memecah aplikasi menjadi layanan-layanan kecil mandiri sesuai kemampuan bisnis, memiliki database sendiri, dan berkomunikasi lewat API. |
| **Mitigation (Risk)** | Tindakan proaktif sebelum *trigger* untuk menekan peluang terjadinya risiko atau memperkecil dampaknya bila terjadi. |
| **Monitoring** | Pemantauan metrik kesehatan dan performa sistem secara *real-time* (CPU, latensi, *error rate*) untuk mendeteksi anomali sedini mungkin. |
| **Parallel Deployment** | Strategi rilis untuk sistem kritikal dengan menjalankan sistem lama dan sistem baru secara simultan hingga sistem baru terbukti stabil. |
| **Perfective Maintenance** | Pemeliharaan proaktif (porsi terbesar ~50%) untuk menambah fitur baru atau meningkatkan kinerja/kualitas fungsional sesuai permintaan pengguna. |
| **PERT Estimation ($t_e$)** | Teknik estimasi tiga titik menggunakan nilai Optimis ($O$), Paling Mungkin ($M$), dan Pesimis ($P$) dengan rumus $(O + 4M + P)/6$. |
| **Preventive Maintenance** | Pemeliharaan proaktif (~5%) berupa *refactoring* atau optimasi struktur internal kode/DB untuk mencegah masalah di masa mendatang. |
| **Refactoring** | Aktivitas merapikan struktur internal kode agar lebih bersih dan mudah dirawat tanpa mengubah perilaku keluaran eksternalnya. |
| **Regression Testing** | Pengujian ulang fungsionalitas lama setelah adanya penambahan fitur atau perbaikan bug untuk memastikan fitur yang sudah berjalan normal tidak ikut rusak. |
| **Repository (Kode)** | Tempat penyimpanan terpusat untuk kode sumber beserta seluruh riwayat *commit* proyek pada sistem kontrol versi. |
| **Risk Register** | Dokumen hidup berisi daftar risiko teridentifikasi, kategori, skor ($P \times I$), strategi respons, *trigger*, dan penanggung jawabnya. |
| **Rolling Deployment** | Strategi rilis dengan memperbarui server instans secara bertahap per gelombang sehingga layanan tetap tersedia tanpa *downtime*. |
| **RTM (Requirements Traceability Matrix)** | Tabel pemetaan antara ID kebutuhan sistem dan ID *test case* untuk memastikan seluruh kebutuhan telah diuji secara terukur. |
| **SemVer (Semantic Versioning)** | Standar penomoran versi `MAJOR.MINOR.PATCH` yang menandakan perubahan tidak kompatibel (*major*), fitur baru kompatibel (*minor*), dan perbaikan bug (*patch*). |
| **Slack / Float** | Jumlah waktu kelonggaran maksimal suatu aktivitas boleh terlambat tanpa memundurkan tanggal penyelesaian keseluruhan proyek. |
| **Software Reuse** | Pemanfaatan kembali rancangan, pustaka, komponen, atau sistem yang sudah teruji melalui antarmuka resminya (bukan *copy-paste* kode). |
| **SQA (Software Quality Assurance)** | Aktivitas payung untuk membangun mutu di setiap fase SDLC melalui standar, *review*, validasi, dan pengujian sebagai *quality gate*. |
| **System Testing** | Pengujian menyeluruh *end-to-end* pada sistem terpadu oleh tim QA independen berdasarkan dokumen Spesifikasi Kebutuhan Sistem (SRS). |
| **Technical Debt** | Konsekuensi jangka panjang berupa lambatnya pengembangan dan rapuhnya kode akibat mengambil jalan pintas implementasi saat mengejar rilis cepat. |
| **Test Oracle** | Acuan resmi yang ditentukan sebelum pengujian dijalankan untuk menilai apakah hasil eksekusi aktual dinyatakan lulus atau gagal. |
| **Traceability (Keterlacakan)** | Kemampuan menelusuri keterkaitan utuh dari butir kebutuhan (KF/KNF/KD) ke komponen rancangan, nama antarmuka fungsi, hingga *test case*. |
| **Unit Testing** | Tingkatan pengujian paling dasar yang dilakukan developer untuk menguji satu fungsi, metode, atau kelas secara terisolasi. |
| **Validation vs Verification** | Verifikasi memeriksa kesesuaian produk terhadap dokumen spesifikasi (*building the product right*); Validasi memeriksa kesesuaian produk dengan kebutuhan nyata pengguna (*building the right product*). |
| **WBS (Work Breakdown Structure)** | Dekomposisi hierarkis seluruh lingkup pekerjaan proyek menjadi paket-paket kerja (*work package*) berbentuk kata benda yang lengkap dan tidak tumpang tindih. |
| **White-Box Testing** | Teknik pengujian yang memeriksa struktur internal kode sumber (seperti *statement/branch/path coverage*) untuk memastikan semua jalur logika telah dieksekusi. |

---

## 4. Latihan Soal Prediksi UAS & Pembahasan

> **Petunjuk Penggunaan:** Kerjakan Bagian 4A dan 4B secara mandiri terlebih dahulu (target waktu: ±25–30 menit), lalu periksa hasil Anda pada **Bagian 4C (Kunci Jawaban & Pembahasan)** di bagian paling bawah dokumen ini.

---

### Bagian 4A: 25 Soal Pilihan Ganda (15 Utama + 10 Bonus HOTS Gaya UAS `CIF61101`)

#### Klaster 1 — Implementasi Perangkat Lunak (Soal 1–3)

**1.** Dalam rancangan *Sistem Peminjaman Ruang*, disepakati bahwa komponen `Penjadwalan` berinteraksi dengan komponen `Penyimpanan` melalui kontrak antarmuka `Penyimpanan.cari(ruang, tanggal)`. Namun, seorang programmer menulis `db.query("SELECT * FROM tbl_jadwal WHERE ...")` secara langsung di dalam fungsi `cekBentrok()`. Pelanggaran prinsip rekayasa apakah yang terjadi pada kode tersebut?
- A. Pelanggaran *High Cohesion* karena fungsi `cekBentrok()` memakai terlalu banyak variabel lokal.
- B. Pelanggaran *Information Hiding* dan *Low Coupling* serta memutus rantai *traceability* antarmuka rancangan.
- C. Pelanggaran *Host–Target Development* karena perintah SQL hanya berjalan pada sistem operasi Windows.
- D. Pelanggaran *Software Reuse* tingkat abstraksi karena tidak menggunakan pola *Microservices*.

**2.** Perhatikan potongan kode fungsi berikut:
```text
fungsi h(a, b):
    // menghitung selisih b dan a
    t = b - a
    jika t > 4 atau t < 1:
        kembalikan 0
    kembalikan 1
```
Perbaikan *refactoring* manakah yang **paling tepat** menerapkan *coding standard* untuk meningkatkan keterbacaan (*code readability*) kode di atas?
- A. Menghapus semua komentar dan mengganti fungsi menjadi satu baris kode rekursif agar lebih pendek.
- B. Mengganti angka `1` dan `4` menjadi konstanta bernama (`BATAS_MIN_JAM`, `BATAS_MAKS_JAM`), memberi nama pengenal bermakna, serta menulis komentar yang menjelaskan aturan bisnis (*why*).
- C. Memindahkan fungsi tersebut ke cabang Git baru tanpa mengubah nama `h`, `a`, dan `b` agar kompatibel dengan sistem lama.
- D. Menyalin (*copy-paste*) isi fungsi `h(a, b)` ke seluruh berkas lain yang membutuhkannya untuk menghindari pemanggilan fungsi.

**3.** Aplikasi web yang berjalan lancar di laptop pengembang (Windows, Python 3.12, DB lokal) mengalami galat *"FileNotFoundError: jadwal.php"* dan kegagalan koneksi basis data saat dipindahkan ke server produksi kampus (Linux, Python 3.8). Masalah ini merupakan persoalan implementasi pada aspek:
- A. *Software Reuse* tingkat komponen.
- B. *Merge Conflict* pada repositori Git.
- C. *Host–Target Development* akibat perbedaan aturan sistem operasi (*case-sensitivity*), versi *runtime*, dan konfigurasi alamat target.
- D. *Technical Debt* akibat kurangnya uji regresi otomatis.

---

#### Klaster 2 — Verifikasi, Validasi, & Pengujian Perangkat Lunak (Soal 4–9)

**4.** Seorang programmer keliru menafsirkan aturan batas peminjaman maksimal 4 jam sehingga ia menuliskan `if (durasi >= 4) return "DITOLAK"`. Akibatnya, saat mahasiswa menguji sistem dan meminjam ruang tepat 4 jam, sistem menolak pengajuannya. Urutan istilah yang tepat untuk **(1) salah tafsir programmer**, **(2) kode `>= 4`**, dan **(3) penolakan saat sistem dijalankan** secara berturut-turut adalah:
- A. *Defect – Error – Failure*
- B. *Failure – Defect – Error*
- C. *Error – Defect – Failure*
- D. *Error – Failure – Bug*

**5.** Tim pengembang baru saja menyelesaikan komponen `Pengajuan` dan komponen `Notifikasi` secara terpisah. Sebelum menguji seluruh aplikasi secara *end-to-end*, mereka ingin segera mendeteksi apakah ada ketidaksesuaian tipe parameter atau format JSON ketika `Pengajuan` memanggil antarmuka `Notifikasi`. Tingkatan pengujian **paling awal** yang tepat digunakan untuk menemukan cacat tersebut adalah:
- A. *Unit Testing*
- B. *Integration Testing*
- C. *System Testing*
- D. *Acceptance Testing (UAT)*

**6.** Pada dokumen spesifikasi kebutuhan (SRS), tertulis aturan *"Nomor induk pendaftar wajib tepat 10 digit angka"*. Tim pengembang mengimplementasikan validasi tersebut dengan sempurna dan seluruh *test case* berbasis SRS lulus 100%. Namun saat diuji coba oleh staf akademik di lapangan, sistem gagal memproses pendaftaran mahasiswa pertukaran pelajar yang hanya memiliki nomor paspor alfanumerik. Pernyataan yang paling tepat mengenai kondisi sistem tersebut menurut prinsip Boehm adalah:
- A. Sistem lulus **Validasi**, tetapi gagal **Verifikasi**.
- B. Sistem lulus **Verifikasi**, tetapi gagal **Validasi**.
- C. Sistem gagal **Verifikasi** maupun **Validasi** karena kurang *White-Box Testing*.
- D. Sistem lulus *Acceptance Testing*, tetapi gagal *Unit Testing*.

**7.** Sebuah formulir pemesanan tiket seminar mensyaratkan *"Jumlah tiket per transaksi minimal 2 dan maksimal 10 lembar (bilangan bulat)"*, serta *"Kategori peserta hanya boleh dipilih dari: Mahasiswa, Dosen, atau Umum"*. Jika digunakan teknik **Equivalence Partitioning (EP)** sesuai pedoman Pressman, berapakah total jumlah kelas ekuivalen (*valid* + *invalid*) yang terbentuk untuk kedua input tersebut?
- A. 3 kelas untuk jumlah tiket (1 valid, 2 invalid) dan 2 kelas untuk kategori peserta (1 valid, 1 invalid) — total 5 kelas.
- B. 2 kelas untuk jumlah tiket (1 valid, 1 invalid) dan 3 kelas untuk kategori peserta (3 valid, 0 invalid) — total 5 kelas.
- C. 1 kelas untuk jumlah tiket dan 1 kelas untuk kategori peserta — total 2 kelas.
- D. 4 kelas untuk jumlah tiket dan 4 kelas untuk kategori peserta — total 8 kelas.

**8.** Untuk aturan *"Durasi sewa alat laboratorium adalah 3 hari sampai dengan 14 hari"*, himpunan nilai uji yang dihasilkan apabila tester menerapkan teknik **Boundary Value Analysis (BVA)** pendekatan **3-titik** secara lengkap pada batas bawah dan batas atas adalah:
- A. `{2, 3, 14, 15}`
- B. `{2, 3, 4, 13, 14, 15}`
- C. `{1, 3, 7, 14, 20}`
- D. `{3, 4, 13, 14}`

**9.** Seorang penguji pemula telah membuat 12 *test case* untuk fitur validasi kapasitas peserta dengan hasil diharapkan ditulis *"Sistem menampilkan error"* dan tanpa mencantumkan ID Kebutuhan (`KF-xx`). Ketika rilis ke produksi, fitur inti penolakan jadwal bentrok (`KF-02`) ternyata tidak berfungsi karena belum pernah diuji. Dua perbaikan profesional yang paling mendesak dilakukan tim QA adalah:
- A. Menghapus semua kelas uji tidak sah dan menggantinya dengan *Random Testing*.
- B. Menyusun **Test Oracle** yang spesifik (menyebutkan teks pesan/status pasti) sebelum uji dijalankan serta memetakan setiap kebutuhan ke *test case* menggunakan **RTM (Requirements Traceability Matrix)**.
- C. Mengubah seluruh pengujian menjadi *Static Code Review* agar tidak perlu menjalankan aplikasi.
- D. Menambah jumlah nilai wakil EP pada rentang valid menjadi 10 angka acak agar lebih meyakinkan.

---

#### Klaster 3 — Penyebaran / Penerapan Perangkat Lunak (Soal 10–12)

**10.** Urutan fase konseptual dalam siklus *deployment* perangkat lunak yang tepat dari tahap awal hingga pascarilis adalah:
- A. *Install & Configure → Build → Release → Monitoring → Handover*
- B. *Build → Release → Install & Configure → Handover → Monitoring*
- C. *Build → Install & Configure → Release → Handover → Monitoring*
- D. *Release → Build → Install & Configure → Monitoring → Handover*

**11.** Sebuah rumah sakit akan mengganti sistem rekam medis dan farmasi lamanya dengan sistem baru. Karena sistem ini bersifat **kritikal** (kesalahan sedikit saja membahayakan keselamatan pasien dan operasional klinik), manajemen mewajibkan sistem lama dan sistem baru berjalan **secara simultan** selama 1 bulan penuh untuk membandingkan hasil transaksi sebelum sistem lama dimatikan. Strategi rilis apakah yang digunakan pada skenario ini?
- A. *Big Bang Deployment*
- B. *Parallel Deployment*
- C. *Canary Release*
- D. *Feature Flags*

**12.** Sesaat setelah rilis versi terbaru, sistem mengalami perlambatan parah. Tim operasi segera memeriksa dashboard Grafana yang menunjukkan lonjakan *HTTP 5xx error rate* dan latensi dari 120 ms menjadi 4.800 ms secara *real-time*. Untuk mengetahui baris kode dan jenis pengecualian (*exception*) yang memicu HTTP 500 tersebut, tim kemudian membuka berkas rekaman `[ERROR] LockWaitTimeoutException on table room_allocations`. Aktivitas pertama dan kedua secara berurutan merupakan fungsi dari:
- A. *Logging* lalu *Monitoring*
- B. *Monitoring* lalu *Logging*
- C. *Testing* lalu *Handover*
- D. *Environment Parity* lalu *SemVer*

---

#### Klaster 4 — Evolusi dan Pemeliharaan Perangkat Lunak (Soal 13–15)

**13.** Sebuah perusahaan menghabiskan Rp 200 juta untuk membangun sistem inventaris hingga resmi diluncurkan. Namun dalam 6 tahun berikutnya, total biaya perbaikan bug, pembaruan server, dan penambahan fitur baru mencapai Rp 750 juta, sementara struktur kode dirasa makin kusut setiap kali dimodifikasi. Fenomena ini dijelaskan secara tepat oleh kombinasi konsep:
- A. *Environment Parity* dan *Parallel Deployment*.
- B. *Analogi Gunung Es (Iceberg Analogy)* serta *Hukum Lehman* (*Continuing Change* & *Increasing Complexity*).
- C. *Equivalence Partitioning* dan *Prinsip Boehm*.
- D. *Triple Constraint* dan *Wall of Confusion*.

**14.** Setelah sistem berjalan selama 8 bulan, tim menerima dua permintaan tugas berikut: (1) Memperbarui *library* PDF generator karena versi lama tidak lagi kompatibel setelah server ditingkatkan ke Node.js v20 LTS; (2) Menambahkan fitur ekspor laporan keuangan bulanan ke format Excel atas permintaan bagian administrasi. Klasifikasi pemeliharaan menurut **ISO/IEC 14764** untuk tugas (1) dan (2) secara berurutan adalah:
- A. *Corrective* dan *Preventive*
- B. *Preventive* dan *Adaptive*
- C. *Adaptive* dan *Perfective*
- D. *Perfective* dan *Corrective*

**15.** Dalam tata kelola *Software Change Management*, setelah *Change Request* disetujui oleh *Change Advisory Board (CAB)* dan kode perbaikan selesai diimplementasikan di *feature branch*, tim QA wajib menjalankan **Uji Regresi (*Regression Testing*)** di lingkungan *staging*. Tujuan utama pelaksanaan Uji Regresi tersebut adalah:
- A. Membuktikan secara matematis bahwa kode bebas 100% dari seluruh *bug* di masa depan.
- B. Memastikan bahwa penambahan fitur baru atau perbaikan kode tersebut tidak merusak fungsionalitas lama yang sebelumnya sudah berjalan normal.
- C. Mengukur kecepatan internet pengguna akhir saat mengunduh pembaruan aplikasi.
- D. Menggantikan fungsi *Impact Analysis* dan *Code Review* agar sistem bisa dirilis di hari Jumat sore.

---

#### Klaster Bonus — 10 Soal HOTS & Jebakan Klasik UAS (Soal 16–25)

*Proporsi tetap mengikuti Kisi-Kisi: 2 Implementasi (16–17), 4 Pengujian/V&V (18–21), 2 Deployment (22–23), 2 Evolusi/Pemeliharaan (24–25).*

**16. [Implementasi]** Seorang mahasiswa menyalin (*copy-paste*) blok kode validasi tanggal dari proyek lama ke 6 berkas berbeda pada proyek barunya, lalu mengklaim telah menerapkan *Software Reuse* tingkat komponen. Menurut kaidah implementasi perangkat lunak, pernyataan yang paling tepat adalah:
- A. Benar, karena memakai kode yang sudah pernah ditulis merupakan bentuk *Reuse* tingkat objek.
- B. Salah, karena *Reuse* berarti memanggil pustaka/komponen lewat antarmuka resminya, bukan melakukan *copy-paste* blok kode yang sama ke banyak file.
- C. Benar, asalkan setiap salinan file diberi nama akhiran `_final_revisi2.py`.
- D. Salah, karena *Reuse* hanya berlaku pada *Single Sign-On* tingkat sistem.

**17. [Implementasi]** Tim pengembang kampus yang hanya menguasai PHP dan memiliki waktu pengerjaan 3 minggu diminta menolak desakan salah satu anggota untuk memakai *framework* baru yang sedang viral di media sosial. Dua kriteria pemilihan teknologi objektif yang paling mendasari keputusan penolakan tersebut adalah:
- A. *Kemampuan Tim* dan *keadaan proyek/waktu (biaya risiko belajar dari nol)*, bukan mengikuti tren.
- B. *High Cohesion* dan *Low Coupling* pada basis data.
- C. *Boundary Value Analysis* dan *Equivalence Partitioning*.
- D. *Parallel Deployment* dan *Blue-Green Switchover*.

**18. [Pengujian/V&V]** Meskipun seluruh 50 *test case* otomatis dinyatakan lulus (*Pass*) di lingkungan pengujian, seorang ketua tim QA menolak menyatakan bahwa aplikasi telah "100% bebas dari segala bug". Sikap profesional ini didasarkan pada prinsip:
- A. Prinsip Boehm (Verifikasi = Validasi).
- B. Prinsip Edsger W. Dijkstra (1970) bahwa pengujian hanya dapat menunjukkan keberadaan *bug*, bukan ketiadaannya.
- C. Hukum Lehman ke-2 (*Increasing Complexity*).
- D. Aturan Pressman tentang jumlah kelas ekuivalen Boolean.

**19. [Pengujian/V&V]** Dua orang programmer duduk bersama membaca baris demi baris fungsi `periksaJadwal()` di layar laptop untuk menemukan potensi kesalahan logika tanpa menjalankan atau mengompilasi aplikasi tersebut. Kegiatan ini termasuk kategori:
- A. Pengujian Dinamis (*Quality Control*) pada tahap *System Testing*.
- B. Pengujian Statis (*Quality Assurance / Static Code Inspection*) yang termasuk aktivitas **Verifikasi**.
- C. *Acceptance Testing (UAT)* yang termasuk aktivitas **Validasi**.
- D. *Regression Testing* di lingkungan produksi.

**20. [Pengujian/V&V]** Sebuah sistem beasiswa mensyaratkan input **IPK antara `3,00` sampai dengan `4,00`** (presisi dua angka desimal). Jika tester menerapkan teknik **Boundary Value Analysis (BVA)** pendekatan **2-titik**, himpunan nilai uji batas bawah dan batas atas yang paling tepat adalah:
- A. `{2,99; 3,00; 4,00; 4,01}`
- B. `{2,99; 3,00; 3,01; 3,99; 4,00; 4,01}`
- C. `{2,00; 3,00; 3,50; 4,00; 5,00}`
- D. `{3,00; 3,50; 4,00}`

**21. [Pengujian/V&V]** Seorang developer ingin memastikan tidak ada baris kode mati (*dead code*) dan setiap cabang `if-else` di dalam fungsi `hitungDenda()` pernah dieksekusi minimal satu kali saat *Unit Testing*. Teknik pengujian yang ia gunakan adalah:
- A. *Black-Box Testing* dengan teknik *Equivalence Partitioning*.
- B. *White-Box Testing* dengan teknik *Statement Coverage* dan *Branch Coverage*.
- C. *Acceptance Testing* bersama pengguna akhir.
- D. *Canary Release* di server *staging*.

**22. [Deployment]** Manajer proyek mendesak rilis fitur baru ke server produksi pada hari Jumat pukul 16:45 tanpa melampirkan *release notes* dan tanpa menyiapkan tim *helpdesk/on-call* akhir pekan. Selain melanggar aturan *"Never deploy on Friday afternoon"*, rencana ini secara langsung melanggar prinsip penyerahan (*deployment*) menurut **Roger Pressman**, yaitu:
- A. Menyediakan dokumentasi yang memadai dan menyiapkan mekanisme dukungan teknis (*support plan*) sebelum sistem diserahkan.
- B. Mengganti semua *magic numbers* dengan konstanta bernama.
- C. Melakukan *refactoring* setiap hari (*Boy Scout Rule*).
- D. Memecah proyek ke dalam *Work Breakdown Structure* berbentuk kata benda.

**23. [Deployment]** Sebuah API layanan peminjaman ruang mengalami penambahan endpoint baru `GET /ruang/tersedia` untuk fitur ekspor jadwal, namun seluruh endpoint lama tetap kompatibel bagi aplikasi *mobile* yang sudah terpasang. Jika versi sebelumnya adalah `v1.2.3`, penomoran versi baru yang sesuai standar **Semantic Versioning (SemVer 2.0.0)** adalah:
- A. `v1.2.4`
- B. `v1.3.0`
- C. `v2.0.0`
- D. `v1.2.3-hotfix`

**24. [Evolusi & Pemeliharaan]** Perhatikan dua aktivitas berikut pada sistem yang sudah berjalan stabil di produksi: (1) Mengubah batas maksimal peminjaman dari 2 jam menjadi 4 jam sesuai revisi SK Dekan terbaru; (2) Menambahkan *composite index* pada tabel basis data secara proaktif agar query pencarian tidak melambat saat jumlah mahasiswa naik di semester depan. Klasifikasi yang tepat menurut **ISO/IEC 14764** (sesuai pembahasan slide kuliah) secara berurutan adalah:
- A. *Adaptive* dan *Corrective*
- B. *Perfective* dan *Preventive*
- C. *Corrective* dan *Adaptive*
- D. *Preventive* dan *Perfective*

**25. [Evolusi & Pemeliharaan]** Sebuah sistem jadwal praktikum berbasis skrip lama memiliki **Nilai Bisnis Tinggi** (dipakai seluruh fakultas setiap hari) namun **Mutu Teknis Rendah** (kode sulit dibaca, sering error, dan dokumentasi hilang). Berdasarkan **Legacy Systems Portfolio Matrix (Sommerville)**, keputusan paling rasional bagi organisasi adalah:
- A. **Scrap** — mematikan sistem langsung tanpa pengganti.
- B. **Maintain / Freeze** — membiarkan tanpa perubahan apa pun selamanya.
- C. **Reengineer / Replace** — memprioritaskan pembangunan ulang arsitektur sistem agar andal dan mudah dirawat.
- D. **Canary Release** — langsung merilis ke 5% mahasiswa baru.

---

### Bagian 4B: 5 Soal Esai / Studi Kasus

**Esai 1 (Topik 1 — Implementasi, *Coupling*, & VCS):**  
Sebuah modul **PeminjamanRuang** memiliki kontrak antarmuka rancangan `Penyimpanan.ambilRiwayat(idUser)` dan aturan domain `KD-03`: *"Mahasiswa aktif hanya boleh memiliki maksimal 2 peminjaman aktif pada saat bersamaan."* Seorang anggota tim menulis kode berikut di dalam modul **PeminjamanRuang**:
```text
fungsi cek(u):
    // menjalankan query select count
    r = mysql_exec("SELECT COUNT(*) FROM pinjam WHERE user=" + u.id)
    jika r >= 2:
        kembalikan 0
    kembalikan 1
```
Selain itu, saat mengerjakan perbaikan ini, Rina dan Dimas sama-sama mengedit baris ke-4 di berkas `peminjaman.py` pada *branch* terpisah dan mencoba melakukan `merge` ke `main`.
- **a.** Identifikasi minimal **3 pelanggaran** (gabungan standar penulisan kode dan prinsip arsitektur/*traceability*) pada potongan kode di atas!
- **b.** Tuliskan ulang (*refactoring*) *pseudocode* tersebut agar memenuhi *coding standard* dan *Low Coupling*.
- **c.** Jelaskan apa yang terjadi saat Rina dan Dimas melakukan `merge` ke `main`, dan bagaimana cara menyelesaikannya di Git!

**Esai 2 (Topik 2 — Perancangan *Black-Box Testing* EP, BVA, *Test Case*, & RTM):**  
Spesifikasi kebutuhan `KF-10` (*Sistem Beasiswa*) berbunyi:  
*"Pendaftar beasiswa harus memasukkan jumlah SKS yang telah ditempuh antara **20 sampai dengan 144 SKS** (bilangan bulat), serta memilih jenis jalur beasiswa dari daftar: **Akademik, Prestasi, atau Afirmasi**."*
- **a.** Tentukan seluruh kelas ekuivalen (**EP**) sah (*valid*) dan tidak sah (*invalid*) beserta 1 nilai wakil untuk masing-masing kelas.
- **b.** Tentukan titik uji **BVA** untuk jumlah SKS baik menggunakan pendekatan **2-titik** maupun **3-titik**.
- **c.** Susun **Tabel Test Case** minimal **6 baris** (mencakup kelas valid, invalid, dan batas kritis) lengkap dengan **Test Oracle** yang spesifik dan kolom teknik uji.
- **d.** Jika setelah menyusun tabel di atas Anda memeriksa **RTM** dan menemukan kebutuhan `KF-11` (*"Menolak pendaftar yang berstatus cuti akademik"*) belum terisi di kolom *Test Case*, apa risiko yang terjadi jika pengujian dihentikan dan apa tindakan Anda?

**Esai 3 (Topik 3 — Strategi *Deployment*, Lingkungan, & Operasional Pascarilis):**  
Tim TI universitas berencana meluncurkan pembaruan besar modul **Pembayaran UKT & Pengisian KRS** tepat pada pukul 16:00 hari Jumat sore menggunakan strategi **Big Bang Deployment** langsung dari laptop pengembang ke server produksi, karena tim merasa fitur sudah berjalan baik di lingkungan lokal (*localhost*).
- **a.** Berikan **3 kritik teknis** terhadap rencana rilis tersebut (kaitkan dengan *Environment Parity*, waktu rilis/*Pressman*, dan risiko *Big Bang*).
- **b.** Strategi *deployment* alternatif apa yang paling tepat untuk sistem kritikal seperti Pembayaran UKT & KRS? Bandingkan keunggulan **Parallel Deployment** dan **Blue-Green Deployment** dalam konteks ini.
- **c.** Jika setelah rilis terjadi gangguan pada jam sibuk KRS, jelaskan perbedaan peran **Monitoring** dan **Logging** yang akan dilakukan tim operasional untuk menangani insiden tersebut.

**Esai 4 (Topik 4 — Pemeliharaan ISO/IEC 14764, *Legacy Matrix*, & *Change Management*):**  
Klasifikasikan keempat aktivitas pemeliharaan berikut ke dalam 4 kategori **ISO/IEC 14764** beserta alasan singkatnya:
1. Memperbaiki bug di mana sistem salah memotong saldo cuti saat karyawan mengambil cuti lintas pergantian tahun.
2. Menambah fitur otentikasi dua faktor (2FA) via email sesuai permintaan manajemen perusahaan.
3. Mengganti pustaka enkripsi lama karena pembaruan sistem operasi server ke Ubuntu 24.04 tidak lagi mendukung versi lama.
4. Melakukan *refactoring* kueri lambat dan menambah *composite index* di basis data secara proaktif sebelum jumlah pengguna melonjak 5 kali lipat tahun depan.  
Kemudian jawab pertanyaan lanjutan:
- **e.** Jika perusahaan masih memiliki sistem penggajian lama berbasis VB6 yang dokumentasinya hilang dan kodenya sangat rapuh (*mutu teknis rendah*), tetapi seluruh perhitungan gaji perusahaan bergantung pada sistem tersebut (*nilai bisnis tinggi*), rekomendasi apakah yang diberikan oleh **Legacy Systems Portfolio Matrix (Sommerville)**?
- **f.** Jelaskan secara singkat mengapa permintaan fitur pada nomor (2) wajib melewati **Impact Analysis**, persetujuan **CAB**, dan **Regression Testing** sebelum masuk ke produksi.

**Esai 5 (Materi Fondasi Terpadu — CPM, PERT, Risiko, & Arsitektur):**  
Sebuah proyek *Sistem Antrean Klinik Kampus* memiliki daftar aktivitas berikut:

| ID | Aktivitas | Durasi Normal (hari) | Bergantung pada |
|---|---|---|---|
| **A** | Analisis kebutuhan | 4 | — |
| **B** | Desain arsitektur & DB | 3 | A |
| **C** | Desain antarmuka UI | 2 | A |
| **D** | Kode modul antrean (backend) | 6 | B |
| **E** | Kode tampilan pasien (frontend) | 4 | C |
| **F** | Integrasi & pengujian sistem | 3 | D, E |
| **G** | Deployment & rilis | 2 | F |

- **a.** Tentukan seluruh jalur (*path*) dari **A** ke **G**, hitung durasi masing-masing, tentukan **Critical Path**, durasi minimum proyek, dan kelonggaran (**Slack/Float**) untuk aktivitas **C** dan **E**.
- **b.** Untuk aktivitas **D** (*Kode modul antrean*) yang berada di *critical path*, tim memperkirakan durasi Optimis $O = 4$ hari, Paling Mungkin $M = 6$ hari, dan Pesimis $P = 11$ hari. Hitung **Expected Time ($t_e$)** dengan rumus PERT dan dampaknya terhadap total durasi proyek!
- **c.** Risiko `"Layanan pengirim SMS/Email antrean mati mendadak saat jam sibuk"` dinilai memiliki *Probability* = Sedang (`2`) dan *Impact* = Sedang (`2`). Hitung skor risikonya pada matriks 3×3 dan jelaskan bagaimana pola komunikasi **Asynchronous (Message Queue)** dapat mencegah *partial failure* pada kasus ini!

---
---

### Bagian 4C: Kunci Jawaban & Pembahasan (Pisah untuk Latihan Mandiri)

> **⚠️ Peringatan:** Pastikan Anda sudah mencoba menjawab 15 PG dan 5 Esai di atas sebelum membaca bagian ini.

#### Kunci & Pembahasan Pilihan Ganda (Nomor 1–15)

1. **Jawaban: B**  
   *Pembahasan:* Menulis query SQL langsung di dalam komponen `Penjadwalan` melanggar prinsip **Information Hiding** dan **Low Coupling**, sekaligus memutus rantai *traceability* karena seharusnya ia memanggil kontrak antarmuka `Penyimpanan.cari(ruang, tanggal)`.

2. **Jawaban: B**  
   *Pembahasan:* Kode buruk mengandung nama satu huruf (`h, a, b, t`), *magic numbers* (`1, 4`), nilai kembalian ambigu (`0, 1`), dan komentar yang sekadar mengulang sintaks (*what*). Perbaikan yang benar memberi nama bermakna, konstanta bernama, serta komentar yang menjelaskan aturan domain (*why*).

3. **Jawaban: C**  
   *Pembahasan:* Perbedaan antara komputer pengembang (*Host*: Windows, Python 3.12, `localhost`) dan server produksi (*Target*: Linux *case-sensitive*, Python 3.8, alamat produksi) adalah persoalan klasik **Host–Target Development**.

4. **Jawaban: C**  
   *Pembahasan:* Salah tafsir programmer = **Error** (manusia); tulisan kode `>= 4` = **Defect / Bug / Fault** (wujud di kode); sistem menolak pinjaman 4 jam saat dijalankan = **Failure** (dampak eksekusi).

5. **Jawaban: B**  
   *Pembahasan:* **Integration Testing** adalah tingkat pengujian **paling awal** yang menguji interaksi dan kontrak antarmuka antar-komponen. *Unit Testing* hanya menguji satu komponen terisolasi.

6. **Jawaban: B**  
   *Pembahasan:* Karena kode 100% sesuai kalimat SRS (*building the product right*), sistem lulus **Verifikasi**. Namun karena tidak memenuhi kebutuhan nyata pengguna di lapangan terkait mahasiswa asing berpaspor (*building the right product*), sistem gagal **Validasi**.

7. **Jawaban: A**  
   *Pembahasan:* Menurut aturan Pressman, syarat **rentang nilai** (`2–10`) menghasilkan **3 kelas** (1 valid: `2..10`, 2 invalid: `<2` dan `>10`), dan syarat **himpunan/enum** (`Mahasiswa, Dosen, Umum`) menghasilkan **2 kelas** (1 valid: salah satu dari daftar, 1 invalid: di luar daftar). Total = $3 + 2 = 5$ kelas.

8. **Jawaban: B**  
   *Pembahasan:* BVA pendekatan **3-titik** menguji `n-1`, `n`, `n+1` pada masing-masing batas. Untuk rentang `[3, 14]`: batas bawah (`n=3`) $\rightarrow 2, 3, 4$; batas atas (`n=14`) $\rightarrow 13, 14, 15$. (Catatan: opsi A `{2, 3, 14, 15}` adalah pendekatan 2-titik.)

9. **Jawaban: B**  
   *Pembahasan:* Keluaran yang diharapkan tidak boleh samar ("menampilkan error"), melainkan harus memakai **Test Oracle** yang spesifik. Untuk memastikan tidak ada kebutuhan vital (`KF-02`) yang terlewat, tim wajib memakai **RTM**.

10. **Jawaban: C**  
    *Pembahasan:* Urutan fase konseptual siklus *deployment* sesuai kisi-kisi adalah: **Build $\rightarrow$ Install & Configure $\rightarrow$ Release $\rightarrow$ Handover $\rightarrow$ Monitoring**.

11. **Jawaban: B**  
    *Pembahasan:* Menjalankan sistem lama dan sistem baru **secara simultan** selama masa transisi agar hasil dapat dibandingkan dan menjamin keamanan sistem kritikal adalah definisi **Parallel Deployment**.

12. **Jawaban: B**  
    *Pembahasan:* Melihat metrik performa/anomali secara *real-time* (error rate, latency di dashboard) adalah **Monitoring**, sedangkan membaca rekaman peristiwa berstempel waktu (`[ERROR] LockWaitTimeoutException...`) untuk melacak akar penyebab masalah adalah **Logging**.

13. **Jawaban: B**  
    *Pembahasan:* Biaya pemeliharaan (Rp 750 juta) yang jauh mendominasi biaya bangun awal (Rp 200 juta) adalah **Analogi Gunung Es (*Iceberg Analogy*)**, dan kode yang terus berubah serta makin rumit jika tidak direstrukturisasi dijelaskan oleh **Hukum Lehman** (*Continuing Change* & *Increasing Complexity*).

14. **Jawaban: C**  
    *Pembahasan:* (1) Menyesuaikan *library* akibat pembaruan lingkungan runtime Node.js v20 LTS = **Adaptive**; (2) Menambahkan fitur ekspor laporan baru atas permintaan pengguna = **Perfective**.

15. **Jawaban: B**  
    *Pembahasan:* Tujuan utama **Regression Testing** adalah memastikan bahwa penambahan fitur baru atau perbaikan *bug* tidak merusak fungsionalitas lama yang sebelumnya sudah berjalan normal.

#### Kunci & Pembahasan Soal Bonus HOTS (Nomor 16–25)

16. **Jawaban: B**  
    *Pembahasan:* *Software Reuse* yang benar adalah memanggil pustaka/komponen lewat antarmuka resminya, bukan *copy-paste* blok kode ke banyak tempat yang justru memperparah duplikasi dan pemeliharaan.

17. **Jawaban: A**  
    *Pembahasan:* Keputusan memilih *tech stack* harus objektif berdasarkan 6 kriteria proyek, terutama **Kemampuan Tim** dan batasan waktu/biaya proyek—bukan sekadar ikut tren viral.

18. **Jawaban: B**  
    *Pembahasan:* **Prinsip Edsger W. Dijkstra (1970)** menegaskan bahwa pengujian hanya dapat membuktikan adanya *bug*, tetapi tidak pernah bisa membuktikan perangkat lunak 100% bebas *bug*.

19. **Jawaban: B**  
    *Pembahasan:* Membaca kode sumber tanpa mengeksekusinya adalah **Pengujian Statis** (*Static Code Inspection / Review*) yang berperan sebagai **Quality Assurance (QA)** dan termasuk aktivitas **Verifikasi**.

20. **Jawaban: A**  
    *Pembahasan:* BVA **2-titik** menguji `{min-step, min, max, max+step}` (4 nilai). Untuk desimal 2 angka (`3,00–4,00`), langkahnya `±0,01`, sehingga diperoleh `{2,99; 3,00; 4,00; 4,01}` (opsi B adalah BVA 3-titik).

21. **Jawaban: B**  
    *Pembahasan:* Memeriksa struktur internal kode, baris demi baris (*Statement Coverage*) dan cabang `if-else` (*Branch Coverage*) merupakan ciri khas **White-Box Testing**.

22. **Jawaban: A**  
    *Pembahasan:* Dua prinsip *deployment* **Roger Pressman** yang dilanggar langsung oleh skenario tersebut adalah kewajiban menyediakan **dokumentasi memadai** (*release notes*/panduan) dan menyiapkan **prosedur dukungan teknis (*support plan*)**.

23. **Jawaban: B**  
    *Pembahasan:* Dalam **SemVer 2.0.0 (`MAJOR.MINOR.PATCH`)**, penambahan fitur baru yang tetap *backward-compatible* menaikkan angka **MINOR** dan mereset PATCH menjadi 0 (`v1.2.3 → v1.3.0`).

24. **Jawaban: B**  
    *Pembahasan:* Sesuai kunci kasus Slide 24: (1) perubahan aturan bisnis fungsional sesuai kebijakan organisasi/user (revisi SK Dekan) = **Perfective**; (2) penambahan *composite index* DB secara proaktif untuk mencegah perlambatan masa depan = **Preventive**.

25. **Jawaban: C**  
    *Pembahasan:* Pada **Legacy Systems Portfolio Matrix (Sommerville)**, sistem dengan **Nilai Bisnis Tinggi** tetapi **Mutu Teknis Rendah** harus di-**Reengineer / Replace** (dibangun ulang arsitekturnya, bukan di-*scrap*).

---

#### Pembahasan Model untuk Soal Esai (Nomor 1–5)

**Pembahasan Esai 1:**
- **a. 3+ Pelanggaran:** (1) Nama fungsi `cek`, parameter `u`, dan variabel `r` berupa singkatan tidak bermakna; (2) *Magic number* `2` tidak dijadikan konstanta bernama; (3) Nilai kembalian `0` dan `1` ambigu; (4) Komentar `// menjalankan query select count` hanya mengulang sintaks (*what*), bukan alasan domain `KD-03` (*why*); (5) **Pelanggaran arsitektur fatal:** menulis `mysql_exec(...)` langsung di modul `PeminjamanRuang`, melanggar *Information Hiding*, *Low Coupling*, dan *traceability* antarmuka `Penyimpanan.ambilRiwayat(idUser)`.
- **b. Perbaikan (*Refactoring*):**
  ```text
  // Aturan KD-03: Mahasiswa aktif dibatasi maks 2 pinjaman aktif bersamaan
  BATAS_MAKS_PINJAM_AKTIF = 2

  fungsi apakahBolehMeminjam(mahasiswa):
      daftarPinjamanAktif = penyimpanan.ambilRiwayat(mahasiswa.id)
      jika jumlahData(daftarPinjamanAktif) >= BATAS_MAKS_PINJAM_AKTIF:
          kembalikan DITOLAK
      kembalikan DIIZINKAN
  ```
- **c. Merge Conflict:** Ketika Rina dan Dimas sama-sama mengedit baris ke-4 pada berkas yang sama di *branch* berbeda, Git akan mendeteksi **Merge Conflict** dan menahan proses penggabungan. Git menandai baris konflik tersebut; Rina dan Dimas wajib berdiskusi menyepakati kode final yang benar, memperbaiki berkas secara manual, lalu melakukan *commit* ulang untuk menyelesaikan *merge*.

**Pembahasan Esai 2:**
- **a. Kelas Ekuivalen (EP):**
  - Jumlah SKS (`20–144`): `EC1` Valid (`20 s.d. 144`, wakil: `80`); `EC2` Invalid (`< 20`, wakil: `10`); `EC3` Invalid (`> 144`, wakil: `150`).
  - Jalur Beasiswa: `EC4` Valid (`Akademik, Prestasi, Afirmasi`, wakil: `'Prestasi'`); `EC5` Invalid (di luar daftar, wakil: `'Olahraga'`).
- **b. Titik Uji BVA (SKS `20–144`):**
  - **2-Titik:** `{19, 20, 144, 145}` (4 titik).
  - **3-Titik:** Batas bawah (`n=20`) $\rightarrow$ `{19, 20, 21}`; Batas atas (`n=144`) $\rightarrow$ `{143, 144, 145}` (6 titik).
- **c. Tabel Test Case (Contoh 6 baris):**

| ID TC | Acuan | Masukan Data Uji | Keluaran yang Diharapkan (*Test Oracle*) | Teknik Uji |
|---|---|---|---|---|
| `TC-01` | `KF-10` | SKS = `80`, Jalur = `'Prestasi'` | Tersimpan; status pendaftar: `'Terdaftar'` | EP Valid (Wakil) |
| `TC-02` | `KF-10` | SKS = `19`, Jalur = `'Akademik'` | Ditolak; pesan: `'Jumlah SKS minimal 20'` | BVA Bawah (`n-1`) |
| `TC-03` | `KF-10` | SKS = `20`, Jalur = `'Akademik'` | Tersimpan; status pendaftar: `'Terdaftar'` | BVA Bawah (`n`) |
| `TC-04` | `KF-10` | SKS = `144`, Jalur = `'Afirmasi'` | Tersimpan; status pendaftar: `'Terdaftar'` | BVA Atas (`n`) |
| `TC-05` | `KF-10` | SKS = `145`, Jalur = `'Afirmasi'` | Ditolak; pesan: `'Jumlah SKS maksimal 144'` | BVA Atas (`n+1`) |
| `TC-06` | `KF-10` | SKS = `80`, Jalur = `'Olahraga'` | Ditolak; pesan: `'Jalur beasiswa tidak tersedia'` | EP Invalid |

- **d. Temuan RTM:** Jika pengujian dihentikan, kebutuhan `KF-11` tidak teruji sama sekali sehingga mahasiswa cuti berisiko lolos menerima beasiswa di produksi (biaya perbaikan 100x lebih mahal). Tindakan: segera tambahkan kelas EP untuk status mahasiswa (`Aktif` = Valid, `Cuti` = Invalid) dan tulis *test case* baru untuk `KF-11` hingga RTM terisi penuh.

**Pembahasan Esai 3:**
- **a. 3 Kritik Teknis:**
  1. Melanggar **Environment Parity**: Rilis langsung dari laptop (`localhost`) ke produksi melewati lingkungan **Staging** berisiko memicu *crash* akibat perbedaan OS, versi pustaka, dan konfigurasi DB.
  2. Melanggar **waktu rilis aman & prinsip Pressman**: Merilis pada **Jumat sore (16:00)** berbahaya (*"Never deploy on Friday afternoon"*) karena tidak ada tim *on-call* penuh di akhir pekan, serta belum ada verifikasi dokumentasi/*support plan* dan *pre-flight checklist*.
  3. **Risiko Big Bang:** Mematikan sistem sekaligus menciptakan *downtime* pasti dan proses *rollback* yang lambat jika terjadi bug pembayaran UKT.
- **b. Strategi Alternatif (Parallel vs Blue-Green):**
  - **Parallel Deployment** menjalankan sistem pembayaran/KRS lama dan baru **secara simultan** selama masa transisi—paling aman untuk sistem finansial/akademik super kritikal karena hasil sistem baru dapat divalidasi terhadap sistem lama tanpa risiko kehilangan data transaksi, meski berbiaya infrastruktur ganda dan butuh sinkronisasi data.
  - **Blue-Green Deployment** menyiapkan dua kluster identik (Blue aktif, Green versi baru teruji), lalu mengalihkan *router* seketika sehingga **zero downtime** dan ***rollback* instan** dalam hitungan detik jika ada anomali, cocok ketika pemotongan versi (*cutover*) yang cepat dan bersih lebih diutamakan.
  - *Saran bijak untuk skenario ini: deploy ke **Staging** pada Jumat sore untuk pengujian tim/pimpinan, lalu lakukan rilis produksi pada **Senin pagi** menggunakan **Blue-Green** atau **Parallel** sesuai tingkat kritikalitas transaksi finansial.*
- **c. Peran Monitoring vs Logging:**
  - **Monitoring** bertugas mengamati metrik sistem secara *real-time* (CPU, memori, waktu respons, lonjakan HTTP 5xx) untuk langsung membunyikan *alert* saat jam sibuk KRS mengalami perlambatan.
  - **Logging** bertugas merekam kronologi peristiwa detail berstempel waktu (misal `[ERROR]`, *correlation ID*, pesan *exception* SQL/timeout) guna menelusuri akar penyebab masalah (*root cause analysis*) sehingga pengembang tahu persis fungsi mana yang macet.

**Pembahasan Esai 4:**
- **a–d. Klasifikasi ISO/IEC 14764:**
  1. **Corrective:** Memperbaiki cacat/bug logika perhitungan cuti lintas tahun yang sudah berjalan di sistem operasional.
  2. **Perfective:** Menambahkan fitur fungsional baru (2FA) atas permintaan manajemen/pengguna.
  3. **Adaptive:** Menyesuaikan komponen agar kompatibel dengan perubahan lingkungan teknis eksternal (upgrade OS server Ubuntu 24.04).
  4. **Preventive:** Melakukan *refactoring* kueri dan menambah *composite index* secara proaktif untuk mencegah penurunan kinerja atau *crash* di masa depan.
- **e. Legacy Portfolio Matrix:** Sistem dengan **Nilai Bisnis Tinggi** dan **Mutu Teknis Rendah** berada pada kuadran **Reengineer / Replace** — sistem terlalu vital untuk dimatikan (*scrap*), tetapi terlalu rapuh untuk dibiarkan, sehingga harus diprioritaskan untuk dibangun ulang arsitekturnya secara bertahap.
- **f. Alur Change Management & Regression Testing:** Fitur 2FA mengubah alur login inti; **Impact Analysis** memetakan modul autentikasi, tabel DB, dan endpoint API yang terdampak; persetujuan **CAB** mengendalikan risiko, jadwal, dan alokasi biaya; sedangkan **Regression Testing** wajib dijalankan untuk memastikan fitur 2FA baru tidak merusak fitur login biasa, reset password, atau modul penggajian yang sebelumnya sudah berjalan normal.

**Pembahasan Esai 5:**
- **a. Analisis Jalur & Critical Path:**
  - Jalur 1: `A(4) → B(3) → D(6) → F(3) → G(2)` = **18 hari** $\rightarrow$ **Critical Path** (durasi minimum proyek = **18 hari**, Slack = 0).
  - Jalur 2: `A(4) → C(2) → E(4) → F(3) → G(2)` = **15 hari**.
  - **Slack/Float C dan E:** Karena C dan E hanya dilewati oleh Jalur 2 (15 hari), maka $\text{Slack C} = \text{Slack E} = 18 - 15 = \mathbf{3\text{ hari}}$.
- **b. Perhitungan PERT untuk Aktivitas D:**
  $$t_e = \frac{O + 4M + P}{6} = \frac{4 + 4(6) + 11}{6} = \frac{39}{6} = \mathbf{6{,}5\text{ hari}}$$
  Karena aktivitas D berada pada *critical path* (menggantikan estimasi awal 6 hari), durasi yang diharapkan untuk keseluruhan proyek bertambah $+0{,}5$ hari menjadi **18,5 hari** (jadwal awal 18 hari sedikit terlalu optimis).
- **c. Matriks Risiko & Pola Komunikasi:**
  - $\text{Skor Risiko} = \text{Probability} \times \text{Impact} = 2 \times 2 = \mathbf{4}$ (**Zona Kuning: Perlu Rencana**).
  - Dengan menerapkan pola **Asynchronous** melalui ***Message Queue*** (sebagai *middleware*), saat layanan pengirim SMS/Email mati mendadak (*partial failure*), layanan antrean utama cukup menaruh pesan notifikasi ke dalam antrean lalu tetap menyimpan nomor antrean pasien dengan sukses. Ketika layanan SMS/Email kembali pulih, ia memproses pesan dari antrean sehingga kegagalan notifikasi tidak melumpuhkan sistem pendaftaran pasien.
