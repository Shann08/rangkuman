# Rangkuman Lengkap Persiapan UAS — Arsitektur dan Organisasi Komputer (AOK)

> **Cakupan Materi:** Disusun langsung berdasarkan seluruh 34 file materi (31 PDF unik + 3 PPTX; 1 duplikat identik) pada 13 folder BAB (`BAB 1 - Konsep Dasar` s.d. `BAB 13 - Superscalar`) di direktori `Materi UAS AOK`, serta diperkaya dengan analisis pola soal dari `Soal Soal AOK Lengkap Banget.pdf`.

---

## Daftar Isi

1. [BAB 1 - Konsep Dasar](#bab-1---konsep-dasar)
2. [BAB 2 - Prinsip Kerja Komputer](#bab-2---prinsip-kerja-komputer)
3. [BAB 3 - Sistem Bilangan & Aritmatika](#bab-3---sistem-bilangan--aritmatika)
4. [BAB 4 - Digital Logic](#bab-4---digital-logic)
5. [BAB 5 - Struktur & Fngsi Processor](#bab-5---struktur--fngsi-processor)
6. [BAB 6 - Cache Memory](#bab-6---cache-memory)
7. [BAB 7 - Memory Eksternal](#bab-7---memory-eksternal)
8. [BAB 8 - Input Output](#bab-8---input-output)
9. [BAB 9 - Sistem Operasi](#bab-9---sistem-operasi)
10. [BAB 10 - Instruction Set](#bab-10---instruction-set)
11. [BAB 11 - Addressing Mode](#bab-11---addressing-mode)
12. [BAB 12 - RISC CISC](#bab-12---risc-cisc)
13. [BAB 13 - Superscalar](#bab-13---superscalar)

> **Catatan Inventaris Materi & Penomoran Lintas-BAB:**
> - **Folder BAB 6 (`BAB 6 - Cache Memory`)** berisi materi *Cache Memory* (`BAB 6.pdf`) sekaligus *Internal Memory* (`BAB 5 - Internal Memory.pdf` & `CH05-COA10e_Internal Memory.pdf`). Keduanya dirangkum utuh pada BAB 6.
> - **Folder BAB 9 (`BAB 9 - Sistem Operasi`)** berisi `BAB 8 - Dukungan Sistem Operasi.pdf`, `BAB 8.pdf`, dan `CH03-COA10e.pptx` (yang merupakan slide Stallings Ch. 3 *Top-Level View of Computer Function and Interconnection* — materinya bersinggungan dengan BAB 2).
> - **Folder BAB 12 (`BAB 12 - RISC CISC`)** berisi `BAB 13.pdf`, `BAB 15 - RISC. CISC.pdf`, dan `CH14-COA10e_Processor.pdf` (Stallings Ch. 14 *Processor Structure and Function*).
> - **Folder BAB 13 (`BAB 13 - Superscalar`)** berisi `BAB 14.pdf`, `Bab 13 - ILP and Superscalar.pdf`, `CH12-COA10e_Instruction Sets - Char.pdf` (Stallings Ch. 12 *Instruction Sets*), serta `[BAHASA] - ISA_ Karakteristik dan Fungsi.pdf` yang merupakan **duplikat byte-identik** dari `BAB 10 - Instruction Set\Bab 10 - ISA_ Karakteristik dan Fungsi.pdf`.

---

## BAB 1 - Konsep Dasar

> **Sumber File:**
> 1. `BAB 1 MODUL.pdf` (10 halaman — Modul UB Distance Learning 2012: Pendahuluan, Organisasi & Arsitektur, Struktur & Fungsi). *Catatan: Semua halaman terbaca; terdapat beberapa salah ketik minor pada teks asli modul (mis. "fungsAp", "komponen SD", "unit kalikan khusus"), tidak ada halaman kosong.*
> 2. `Bab 1 - Konsep Dasar dan Evolusi Komputer up.pdf` (44 halaman — Slide BRONE UB: Arsitektur & Organisasi, Struktur & Fungsi, CPU/Multicore, Generasi Komputer 1–3+, IAS/Von Neumann, Hukum Moore, Mikroprosesor Intel x86, Embedded System, IoT, ARM, Cloud Computing). *Catatan: Semua halaman terbaca; halaman 21, 24, 31–32, 35, 40, dan 43 berupa diagram/tabel gambar; halaman 44 hanya berisi penutup "Terima Kasih".*

### 1. Inti Materi

- **Arsitektur vs. Organisasi Komputer:**
  - **Arsitektur (*how do I design the computer?*):** Atribut sistem yang *visible* (terlihat) oleh *programmer* dan berdampak langsung pada eksekusi logis program (contoh: set instruksi, jumlah bit tipe data, mekanisme I/O, teknik pengalamatan memori, apakah ada instruksi perkalian). Sifatnya bertahan lama dan menjaga kompatibilitas kode antar model dalam satu keluarga (mis. keluarga Intel x86 dan IBM System/370).
  - **Organisasi (*how does a computer work?*):** Unit-unit operasional dan interkoneksinya yang mewujudkan spesifikasi arsitektural, umumnya transparan bagi *programmer* (contoh: sinyal kontrol, antarmuka komputer–periferal, teknologi memori, apakah perkalian memakai *hardware* unit khusus atau penjumlahan berulang). Organisasi berbeda antar versi seiring perkembangan teknologi, memengaruhi harga dan kinerja.

- **Struktur dan Fungsi (Pendekatan *Top-Down* & Hirarkis):**
  - Komputer bersifat **hirarkis** (terdiri dari subsistem saling terkait dari atas ke bawah) dan paling efektif dijelaskan secara ***top-down***.
  - **Struktur:** Cara komponen-komponen saling berhubungan satu sama lain.
  - **Fungsi:** Operasi masing-masing komponen secara individual sebagai bagian dari struktur.
  - **4 Fungsi Dasar Komputer:**
    1. **Pengolahan Data (*Data Processing*):** Memproses data menjadi informasi bermakna (siklus: Input → Proses → Penyimpanan → Output; ALU mengerjakan aritmatika biner berbasis penjumlahan & komplemen untuk pengurangan).
    2. **Penyimpanan Data (*Data Storage*):** Penyimpanan jangka pendek (*short-term*, data yang sedang diproses *on the fly*) dan jangka panjang (*long-term*, *file* untuk diambil/diperbarui kembali).
    3. **Pemindahan Data (*Data Movement*):** Mengirim/menerima data ke/dari dunia luar; ke perangkat langsung disebut **I/O** (perangkatnya = *peripheral*), sedangkan ke perangkat jarak jauh disebut **komunikasi data**.
    4. **Kontrol (*Control*):** Mengatur ketiga fungsi di atas berdasarkan instruksi yang diberikan individu/program melalui **Control Unit (CU)**.
  - **4 Pola Operasi Komputer:**
    - **(a) *Data Movement*:** Pemindahan data dari satu periferal/saluran komunikasi ke perangkat lain (mis. keyboard ke monitor).
    - **(b) *Storage*:** Transfer data antara lingkungan eksternal dan penyimpanan (*read/write*, mis. *download file* dari internet).
    - **(c) *Processing from/to Storage*:** Operasi aritmatika/logika terhadap data yang tersimpan.
    - **(d) *Processing from Storage to I/O*:** Pengolahan dan perpindahan data antara penyimpanan dan lingkungan eksternal (mis. mencetak dokumen ke *printer*).

- **Struktur Tingkat Atas, CPU, dan *Multicore*:**
  - **4 Komponen Struktural Utama Komputer (*Single-Processor*):**
    1. **CPU (*Central Processing Unit*):** Mengontrol operasi komputer dan mengolah data.
    2. **Main Memory:** Menyimpan data (serta instruksi program dan kontrol I/O pada skema *memory-mapped I/O*).
    3. **I/O:** Memindahkan data antara komputer dan lingkungan eksternal.
    4. **Systems Interconnection:** Mekanisme komunikasi antara CPU, Main Memory, dan I/O (contoh: *system bus* yang mencakup bus alamat dan bus data, disinkronkan oleh osilator *clock* CPU).
  - **4 Komponen Struktural Utama CPU:**
    1. **Control Unit (CU):** Mengontrol operasi CPU & komputer; terdiri atas *sequencing logic*, *control unit registers & decoders*, dan *control memory*.
    2. **Arithmetic and Logic Unit (ALU):** Melakukan fungsi pengolahan data aritmatika dan logika.
    3. **Registers:** Penyimpanan internal berkecepatan tinggi di dalam CPU.
    4. **CPU Interconnection:** Mekanisme komunikasi internal antara CU, ALU, dan *Registers* (*internal bus*).
  - **Struktur *Multicore*:**
    - **Core:** Unit pemrosesan individu pada chip prosesor (fungsinya setara CPU pada *single-unit*).
    - **Processor (*Multicore*):** Sepotong silikon yang memuat satu atau lebih *core* dalam 1 chip untuk menerjemahkan dan mengeksekusi instruksi.

- **Evolusi Komputer (Generasi 1 s/d Era Modern):**
  - **Generasi 1 — *Vacuum Tubes* (Tabung Vakum):**
    - **ENIAC (1943–1946, dipakai s/d 1953):** Menggunakan 18.000 tabung vakum, berat 30 ton, diprogram manual menggunakan saklar.
    - **Komputer IAS / Arsitektur Von Neumann (desain 1946, berakhir 1952; publikasi konsep 1945 pada EDVAC oleh John Von Neumann, dikembangkan Alan Turing):** Menerapkan konsep ***stored-program***.
      - **Struktur IAS:** Memori utama (data & instruksi biner), ALU, Control Unit, I/O.
      - **Memori IAS:** 4.096 lokasi (*words*) × 40 bit. Tiap *word* menampung 1 bilangan (1 *sign bit* + 39 bit nilai) atau 2 instruksi @ 20 bit (8 bit *opcode* + 12 bit *alamat*).
      - **Register IAS:** **MBR** (*Memory Buffer Register*), **MAR** (*Memory Address Register*), **IR** (*Instruction Register*), **IBR** (*Instruction Buffer Register*), **PC** (*Program Counter*), serta **AC** (*Accumulator*) dan **MQ** (*Multiplier Quotient*).
      - **Kelompok Set Instruksi IAS:** *Data transfer*, *Unconditional branch*, *Conditional branch*, *Arithmetic*, dan *Address modify*.
  - **Generasi 2 — Transistor:**
    - Ditemukan di Bell Labs (1947), mulai komersial tahun 1950. Perangkat *solid-state* dari silikon; lebih kecil, murah, dan sedikit disipasi panas dibanding tabung vakum.
    - Ciri: ALU & CU lebih kompleks, bahasa pemrograman tingkat tinggi, perangkat lunak sistem (*load program*, transfer ke periferal, *library* komputasi umum). Contoh: **IBM 7094** (menggunakan *multiplexor* dan *data channel*).
  - **Generasi 3 — *Integrated Circuit* (IC) & Mikroelektronik:**
    - IC ditemukan tahun 1958 (menggantikan komponen diskrit yang disolder terpisah). Contoh: **IBM System/360** dan **DEC PDP-8**.
    - **Mikroelektronik:** Hanya membutuhkan dua komponen dasar yang dibangun dari transistor dan kapasitor, yaitu ***gate*** (fungsi logika Boolean) dan ***memory cell*** (menyimpan 1 bit data), dikemas dalam 1 keping semikonduktor (*chip*).
    - **Hukum Moore (Gordon Moore, *co-founder* Intel, 1965):** Jumlah transistor per chip berlipat 2× per tahun (sejak 1970 melambat menjadi **2× setiap 18 bulan**). Konsekuensinya: harga chip tetap, kerapatan naik → kecepatan naik, ukuran mengecil, konsumsi daya turun, sambungan lebih sedikit sehingga lebih andal.
  - **Generasi Lanjutan (Integrasi & Semikonduktor):**
    - Skala integrasi IC: **LSI** (>1.000 komponen/chip), **VLSI** (>10.000 komponen/chip), **ULSI** (>1.000.000.000 komponen/chip).
    - **Memori Semikonduktor:** Dimulai Fairchild tahun 1970 (ukuran 1 *core*, 256 bit, *non-destructive*, lebih cepat dari *core*); tahun 1974 harga/bit di bawah memori inti; melewati 13 generasi (kepadatan naik, biaya/bit & waktu akses turun).
    - **Mikroprosesor Awal:** **Intel 4004** (1971, 4-bit, mikroprosesor pertama semua CPU dalam 1 chip), **Intel 8008** (1972, 8-bit, aplikasi spesifik), **Intel 8080** (1974, 8-bit, *general-purpose microprocessor* pertama).

- **Evolusi Intel x86, *Embedded System*, IoT, ARM, dan *Cloud Computing*:**
  - **Intel x86 (CISC):** Mewakili desain *Complex Instruction Set Computers* (digunakan hingga PC, *mainframe*, *supercomputer*), berevolusi dari era 1970-an (8086, 16-bit, 29.000 transistor) → 1980-an (80286, 386DX/SX 32-bit, 486DX dengan *cache* 8 kB) → 1990-an (Pentium, Pentium Pro, Pentium II 64-bit bus) → Modern (Pentium III, Pentium 4, Core 2 Duo 2 core, Core i7 EE 4960X 6 core / 1,86 miliar transistor).
  - **RISC & *Embedded System*:** *Reduced Instruction Set Computers* dominan di *embedded system* (*special-purpose computer* tertanam dalam produk dengan batasan *real-time*). Organisasinya mencakup *Processor*, *Memory*, *Custom logic*, *Human interface*, *Diagnostic port*, *A/D conversion* (dari *Sensors*), dan *D/A conversion* (ke *Actuators/indicators*).
  - **Mikroprosesor vs. Mikrokontroler:** Mikroprosesor = CPU dalam 1 chip (butuh komponen eksternal, kecepatan umumnya GHz); Mikrokontroler = CPU + I/O + memori + *timer* dalam 1 chip (kecepatan umumnya MHz, tidak menyediakan interaksi manusia–komputer langsung, mis. ATmega328 AVR).
  - **Internet of Things (IoT):** Digerakkan oleh *embedded system*, merupakan ujung dari 4 generasi internet: IT (PC/server kabel) → OT (mesin medis/SCADA kabel) → *Personal Technology* (*smartphone*/tablet nirkabel) → *Sensor/Actuator Technology* (perangkat *single-purpose* nirkabel).
  - **Arsitektur ARM (RISC):** Didesain ARM Holdings (Cambridge, Inggris) untuk kecepatan tinggi, ukuran kecil, dan daya rendah. Keluarga Cortex:
    - **Cortex-A / A50 (32/64-bit):** Prosesor aplikasi (*smartphone*, TV digital), mendukung **MMU**, *clock* > 1 GHz.
    - **Cortex-R:** Aplikasi *real-time* (ABS otomotif, jaringan), mendukung **MPU**, *clock* 200–800 MHz.
    - **Cortex-M (M0, M0+, M3, M4):** IoT & WSN, mikrokontroler dengan manajemen interupsi cepat (NVIC) dan daya sangat rendah, mendukung **MPU**.
  - **Cloud Computing (NIST):** Akses jaringan *on-demand* ke sumber daya komputasi terkonfigurasi bersama (*pay as you go*, *scalable*, tanpa komitmen awal/kontrak jangka panjang). Mencakup *Cloud Networking* dan *Cloud Storage* (contoh: AWS, Azure, Google Cloud).
    - **Model Layanan (Perbandingan Pengelolaan oleh *Client* vs. CSP):**
      - *Traditional IT:* Semua 10 lapisan (dari *Networking* s/d *Applications*) dikelola *client*.
      - **IaaS:** *Client* kelola *Applications* s/d *Databases*; CSP kelola *OS* s/d *Networking*.
      - **PaaS:** *Client* kelola *Applications*; CSP kelola *Application Framework* s/d *Networking*.
      - **SaaS:** Seluruh 10 lapisan dikelola CSP (*less complex, lower upfront cost, more scalable, less customizable*).

### 2. Istilah Kunci
- **Memory-Mapped I/O:** Teknik pemetaan alamat piranti I/O ke dalam peta memori utama sehingga CPU mengaksesnya layaknya lokasi memori biasa.
- **Stored-Program Concept:** Konsep penyimpanan instruksi program bersama dengan data di dalam memori utama (basis arsitektur Von Neumann/IAS).
- **Word (IAS):** Satuan lokasi penyimpanan memori IAS sebesar 40 bit (menyimpan 1 bilangan 40-bit atau 2 instruksi @ 20-bit).
- **MAR & MBR:** *Memory Address Register* (penunjuk alamat memori yang akan diakses) dan *Memory Buffer Register* (penampung data/word yang dibaca dari atau ditulis ke memori).
- **PC, IR, IBR:** *Program Counter* (alamat pasangan instruksi berikutnya), *Instruction Register* (menampung *opcode* 8-bit yang sedang dieksekusi), *Instruction Buffer Register* (penahan sementara instruksi sisi kanan *word*).
- **AC & MQ:** *Accumulator* dan *Multiplier Quotient*, register ALU untuk menyimpan *operand* sementara dan hasil operasi.
- **CISC vs. RISC:** *Complex Instruction Set Computer* (contoh: Intel x86) vs. *Reduced Instruction Set Computer* (contoh: ARM).
- **MMU vs. MPU:** *Memory Management Unit* (pada Cortex-A) vs. *Memory Protection Unit* (pada Cortex-R dan Cortex-M).
- **IaaS / PaaS / SaaS:** *Infrastructure / Platform / Software as a Service* pada arsitektur *Cloud Computing*.

### 3. Rumus, Contoh Hitungan, atau Diagram Teks

> *(Catatan: Pada file BAB 1 tidak terdapat rumus perhitungan matematis khusus selain pertumbuhan eksponensial Hukum Moore; bagian ini menyajikan diagram struktur top-level dan format word memori IAS).*

**Diagram Teks 1: Struktur Hirarki *Top-Down* Komputer**
```text
[Lingkungan Operasi: Periferal & Saluran Komunikasi]
                        ▲ ▼
+------------------ KOMPUTER ------------------+
|  [ I/O ] <---> [ System Bus ] <---> [ Main Memory ]
|                       ▲ ▼                    |
|              +------- CPU -------+           |
|              | Registers |  ALU  |           |
|              |   Internal Bus    |           |
|              | +---------------+ |           |
|              | | Control Unit  | |           |
|              | | - Seq. Logic  | |           |
|              | | - CU Reg/Dec  | |           |
|              | | - Ctrl Memory | |           |
|              | +---------------+ |           |
|              +-------------------+           |
+----------------------------------------------+
```

**Diagram Teks 2: Format 40-bit *Word* Memori IAS**
```text
(a) Number Word (40 bit):
| 0 (1 bit) | 1 ......................... 39 (39 bit) |
| Sign bit  |               Magnitude / Nilai         |

(b) Instruction Word (40 bit = 2 x 20 bit):
| 0....7 (8b) | 8.....19 (12b) | 20..27 (8b) | 28....39 (12b) |
|   Opcode    |     Address    |   Opcode    |     Address    |
|<---- Left Instruction ------>|<---- Right Instruction ----->|
```

**Aturan Pertumbuhan Hukum Moore (Contoh Hitungan Sederhana):**
- Sejak 1970, jumlah transistor pada 1 chip berlipat **2× setiap 18 bulan (1,5 tahun)**:
  $$\text{Jumlah Transistor Akhir} = \text{Jumlah Awal} \times 2^{(\Delta t / 1,5\text{ tahun})}$$
- *Contoh (berdasarkan data slide 31):* Intel 4004 (1971) memiliki 2.300 transistor; selang 3 tahun pada Intel 8080 (1974) menjadi 6.000 transistor (dalam orde ribuan yang meningkat pesat per kelipatan 1,5 tahun).

### 4. Tabel Perbandingan

**Tabel 1: Arsitektur Komputer vs. Organisasi Komputer**

| Aspek | Arsitektur Komputer | Organisasi Komputer |
| :--- | :--- | :--- |
| **Fokus Pertanyaan** | *How do I design the computer?* | *How does a computer work?* |
| **Visibilitas** | *Visible* (terlihat) oleh *programmer* | Transparan (tersembunyi) bagi *programmer* |
| **Dampak** | Berdampak langsung pada eksekusi logis program | Mewujudkan spesifikasi arsitektural secara fisik |
| **Contoh Atribut** | Set instruksi, jumlah bit tipe data, mekanisme I/O, teknik pengalamatan | Sinyal kontrol, antarmuka periferal, teknologi memori, unit perkalian khusus vs. tambah berulang |
| **Ketahanan** | Sama & bertahan lama (menjaga kompatibilitas kode, mis. x86) | Berubah antar versi menyesuaikan teknologi, biaya, dan kinerja |

**Tabel 2: Evolusi Generasi Komputer & Keluarga ARM Cortex**

| Generasi / Keluarga | Teknologi Inti / Target | Ciri Utama & Contoh |
| :--- | :--- | :--- |
| **Generasi 1** | Tabung Vakum (*Vacuum Tubes*) | Besar, panas, boros daya; **ENIAC** (18.000 tabung, saklar manual) & **IAS** (*stored-program* Von Neumann) |
| **Generasi 2** | Transistor (*Solid-state* Silikon) | Lebih kecil, dingin, murah; bahasa tingkat tinggi & OS/library; **IBM 7094**, **DEC PDP-1** |
| **Generasi 3** | *Integrated Circuit* (IC) | *Gate* & *memory cell* dalam 1 chip silikon; **IBM System/360**, **DEC PDP-8** |
| **Generasi Lanjut** | LSI → VLSI → ULSI & Mikroprosesor | 1.000 → >10.000 → >1 miliar komponen/chip; memori semikonduktor; **Intel 4004 → Core i7** |
| **ARM Cortex-A / R / M** | RISC (*Embedded System*) | **A**: Aplikasi mobile/OS, MMU, >1 GHz; **R**: *Real-time* (ABS), MPU, 200–800 MHz; **M**: IoT/MCU, MPU, daya sangat rendah |

### 5. Tips Menghafal & Poin Krusial (Cheat Sheet)
- **Aturan Emas Arsitektur vs. Organisasi:** Jika ditanya *"Ada/tidaknya fitur di instruksi"* (misal: ada instruksi `MUL`?) → **Arsitektur**. Jika ditanya *"Bagaimana cara hardware mengerjakannya"* (misal: pakai sirkuit pengali khusus atau loop `ADD`?) → **Organisasi**.
- **Mnemonik 4 Fungsi Dasar Komputer — "3P + K":** **P**engolahan (*Processing*), **P**enyimpanan (*Storage*), **P**emindahan (*Movement*), **K**ontrol (*Control*).
- **Mnemonik 4 Komponen Utama Komputer vs. CPU:**
  - *Komputer:* **C-M-I-S** (**C**PU, **M**ain Memory, **I**/O, **S**ystem Interconnection).
  - *CPU:* **C-A-R-I** (**C**ontrol Unit, **A**LU, **R**egisters, CPU **I**nterconnection).
- **Wajib Hafal Angka IAS & Hukum Moore:** Memori IAS = **4.096 word × 40 bit** (2 instruksi @ 20 bit = **8 bit opcode + 12 bit alamat**). Hukum Moore (1965) = 2×/tahun → sejak 1970 menjadi **2× setiap 18 bulan**.
- **Pembeda Cortex A-R-M:** **A** = *Application* (MMU, >1 GHz, *smartphone*), **R** = *Real-time* (MPU, ABS mobil), **M** = *Microcontroller* (MPU, IoT, paling hemat daya).

### 6. Prediksi Soal UAS

1. **Sebuah keluarga prosesor baru merilis seri X1 dan X2. Keduanya mampu menjalankan file executable yang sama persis tanpa kompilasi ulang, tetapi X2 memiliki unit perkalian hardware terdedikasi sedangkan X1 menggunakan penjumlahan berulang. Jelaskan perbedaan ini dari sisi Arsitektur dan Organisasi!**
   - **Jawaban:** Kemampuan menjalankan program yang sama menunjukkan keduanya memiliki **arsitektur** yang sama (set instruksi kompatibel/visible bagi *programmer*). Perbedaan implementasi perkalian (*hardware* khusus vs. penjumlahan berulang) adalah perbedaan **organisasi** yang memengaruhi biaya dan kecepatan eksekusi.

2. **Jelaskan perbedaan antara operasi *Data Movement*, *Storage*, *Processing from/to Storage*, dan *Processing from Storage to I/O* beserta masing-masing contohnya!**
   - **Jawaban:**
     - *Data Movement:* Memindahkan data dari periferal ke periferal lain (contoh: karakter dari keyboard langsung ke monitor).
     - *Storage:* Memindahkan data dari lingkungan eksternal ke penyimpanan atau sebaliknya (contoh: *download file* dari internet).
     - *Processing from/to Storage:* Mengolah data yang sudah berada di penyimpanan lalu menyimpannya kembali (contoh: operasi aritmatika/logika pada data tersimpan).
     - *Processing from Storage to I/O:* Mengolah dan memindahkan data dari penyimpanan ke lingkungan luar (contoh: mencetak dokumen dari penyimpanan ke *printer*).

3. **Sebuah komputer IAS memiliki 4.096 *word* memori berukuran 40 bit. Berapa banyak instruksi maksimal yang dapat disimpan dalam memori IAS tersebut, dan bagaimana pembagian bit pada satu instruksi?**
   - **Jawaban:** Karena 1 *word* (40 bit) menampung 2 instruksi @ 20 bit, total kapasitas instruksi maksimal adalah $4.096 \times 2 = \mathbf{8.192\text{ instruksi}}$. Setiap instruksi 20 bit dibagi menjadi **8 bit *opcode*** dan **12 bit alamat** ($2^{12} = 4.096$ lokasi).

4. **Mengapa arsitektur ARM lebih banyak dipilih untuk perangkat *embedded* dan IoT dibandingkan prosesor Intel x86, serta bedakan fungsi Cortex-A, Cortex-R, dan Cortex-M!**
   - **Jawaban:** ARM berbasis desain **RISC** yang berukuran kecil, hemat daya, namun berkecepatan tinggi sehingga cocok untuk batasan daya dan fisik *embedded/IoT*, sedangkan x86 berbasis **CISC**. Cortex-A (32/64-bit, >1 GHz, MMU) untuk prosesor aplikasi OS terbuka (*smartphone*); Cortex-R (200–800 MHz, MPU) untuk aplikasi *real-time* (ABS); Cortex-M (MPU, daya & gerbang minimal, NVIC cepat) untuk mikrokontroler IoT/WSN.

5. **Dalam arsitektur *Cloud Computing*, bandingkan tanggung jawab pengelolaan antara *Client* dan *Cloud Service Provider (CSP)* pada layanan IaaS, PaaS, dan SaaS!**
   - **Jawaban:** Pada **IaaS**, CSP mengelola *Networking, Storage, Server hardware, Virtual machine, OS*, sedangkan *client* mengelola *Databases* hingga *Applications*. Pada **PaaS**, CSP mengelola hingga *Application Framework*, sehingga *client* hanya mengelola *Applications*. Pada **SaaS**, seluruh 10 lapisan dikelola oleh CSP.

---

## BAB 2 - Prinsip Kerja Komputer

> **Sumber File:**
> 1. `01_Introduction.ppt [Compatibility Mode].pdf` (18 halaman — Slide William Stallings COA 7th Ed Ch. 1: Architecture & Organization, Structure & Function, 4 Functions & Operations, Top-Level Structure of Computer/CPU/CU). *Catatan: Semua halaman terbaca; ada typo label gambar di slide 12–13 ("Login" seharusnya "Logic"); slide 14–18 berisi outline buku & tautan internet.*
> 2. `BAB 2 MODUL.pdf` (26 halaman — Modul UB Distance Learning 2012 "Evolusi Komputer dan Performa": ENIAC, Von Neumann & IAS, Komputer Komersial/IBM/Transistor/Mikroelektronik, Hukum Moore, IBM 360 & DEC PDP-8 Omnibus, Desain untuk Kinerja, Evolusi Intel x86, Embedded System & ARM, Analisa Performa/SPEC/Hukum Amdahl). *Catatan: Semua halaman terbaca; terdapat errata pada hal. 4 (poin nyasar fisika relativistik di daftar struktur Von Neumann & typo "0 bit" untuk "80 bit"), hal. 10 ("70 miliar detik" maksudnya 70 nanodetik), serta hal. 26 bagian `B. QUIZ -mutiple choice` kosong (hanya judul tanpa soal).*
> 3. `Bab 2 - Performance Issues and Top Level View of Compute.pdf` (28 halaman — Slide FILKOM UB "COM 60011 Topik #2": Komponen Komputer, Hardwired vs Software Programming, Register CPU, Siklus Dasar & Eksekusi Utuh, Interrupt & Multiple Interrupts, Struktur Interkoneksi & DMA, Bus Interconnection Scheme, Performance Issue & Moore's Law, Microprocessor Speed). *Catatan: Semua halaman terbaca, tidak ada halaman kosong.*
> 4. `Bab 2 - Performance Issues and Top Level View of Computer Function.pdf` (29 halaman — Slide BRONE UB "Performance Issues and Top Level View of Computer Function").
>    - **Perbandingan Eksplisit Dua File `Bab 2 - Performance Issues...`:** Kedua file memiliki **isi materi, urutan pembahasan, gambar diagram, dan pustaka yang 100% identik** (merujuk Stallings edisi ke-8). Perbedaannya hanya pada: (1) **template visual** (`...View of Compute.pdf` memakai template FILKOM UB, sedangkan `...Computer Function.pdf` memakai template BRONE UB Online Learning), dan (2) **halaman 2 pada `...Computer Function.pdf` menyisipkan 1 slide tambahan `Outline`** (01 Computer Components, 02 Basic Instruction Cycle, 03 I/O Function, 04 Bus Interconnection Scheme) sehingga total halamannya menjadi 29 (selisih 1 halaman dari 28 halaman).

### 1. Inti Materi

- **Komponen Top-Level & Pendekatan Pemrograman:**
  - **Komponen Utama Hardware (Von Neumann):** **CPU** (pusat proses: CU, ALU, *registers*), **Main Memory** (penyimpanan instruksi dan data sementara), dan **I/O Module** (memasukkan data/instruksi dan menampilkan hasil melalui *buffers*).
  - **Hardwired Program vs. Programming in Software:**
    - *Hardwired (Programming in hardware):* Rangkaian sekuens aritmatika & logika dikonfigurasi fisik secara khusus untuk satu tugas (*Data → Sequence of ALU → Results*).
    - *Software (General-purpose):* Menggunakan *Instruction interpreter* (CU) yang membaca kode instruksi (*instruction codes*) dan menghasilkan *control signals* untuk mengendalikan *General-purpose arithmetic and logic functions* tanpa mengubah *hardware*.
  - **Register Penghubung CPU dengan Memori & I/O:**
    - **PC (*Program Counter*):** Menyimpan alamat instruksi berikutnya yang akan diambil.
    - **IR (*Instruction Register*):** Menyimpan instruksi yang sedang dieksekusi.
    - **MAR (*Memory Address Register*):** Menentukan alamat memori untuk operasi baca/tulis berikutnya.
    - **MBR (*Memory Buffer Register*):** Menampung data yang akan ditulis ke memori atau baru dibaca dari memori.
    - **I/O AR (*I/O Address Register*):** Menentukan perangkat I/O tertentu.
    - **I/O BR (*I/O Buffer Register*):** Pertukaran data antara modul I/O dan CPU.

- **Siklus Instruksi (*Instruction Cycle*) & *Interrupt*:**
  - **Siklus Dasar Instruksi:** Terdiri dari dua tahap berulang antara `START` hingga `HALT`: **Fetch Cycle** (*Fetch Next Instruction*) → **Execute Cycle** (*Execute Instruction*).
  - **Siklus Eksekusi secara Utuh (7 Langkah State Diagram):**
    1. *Instruction address calculation:* Menentukan alamat instruksi berikutnya.
    2. *Instruction fetch:* Membaca instruksi dari memori ke prosesor.
    3. *Instruction operation decoding:* Menganalisis instruksi (jenis operasi & *operand*).
    4. *Operand address calculation:* Menentukan alamat *operand* (di memori atau I/O).
    5. *Operand fetch:* Mengambil *operand* dari memori atau membaca dari I/O (berulang jika *multiple operands*).
    6. *Data operation:* Menjalankan operasi yang diperintahkan instruksi.
    7. *Operand store:* Menulis hasil ke memori atau mengirim ke I/O (berulang jika *multiple results*), lalu kembali mengambil instruksi berikutnya.
  - **Interrupt (Interupsi):** Mekanisme agar modul lain (I/O, memori) dapat menghentikan sementara eksekusi normal prosesor sehingga CPU tidak menganggur menunggu perangkat lambat.
    - **4 Kelas/Jenis Interrupt:**
      1. **Program:** Kondisi hasil eksekusi instruksi (*arithmetic overflow*, pembagian nol, instruksi ilegal, akses memori di luar batas).
      2. **Timer:** Dihasilkan *timer* internal prosesor agar OS dapat menjalankan tugas secara berkala.
      3. **I/O:** Dihasilkan *I/O controller* untuk menandakan selesainya operasi normal, meminta layanan CPU, atau melaporkan galat.
      4. **Hardware Failure:** Kegagalan perangkat keras (putus daya/*power failure*, *memory parity error*).
  - **Interrupt Instruction Cycle:** Setelah *Execute Instruction*, jika *Interrupts Disabled* langsung kembali ke *Fetch*; jika *Interrupts Enabled*, masuk ke **Interrupt Cycle** (*Check for Interrupt; Process Interrupt*). Prosesor melompat ke **Interrupt Handler** (bagian dari OS) untuk menangani penyebab interupsi, lalu melanjutkan program utama pada titik interupsi ($i+1$). Pada **Multiple Interrupts**, eksekusi dapat berpindah dari *User Program* → *Handler X* → kembali ke *User Program* atau dialihkan ke *Handler Y*.

- **Struktur Interkoneksi & Skema Bus (*Bus Interconnection*):**
  - Komputer adalah jaringan dari 3 modul dasar (Prosesor, Memori, I/O). **5 Jenis Transfer Interkoneksi** yang harus didukung:
    1. *Memory to processor* (baca instruksi/data).
    2. *Processor to memory* (tulis unit data).
    3. *I/O to processor* (baca data dari perangkat I/O via modul I/O).
    4. *Processor to I/O* (kirim data ke perangkat I/O).
    5. *I/O to or from memory* (pertukaran data langsung antara modul I/O dan memori tanpa lewat prosesor menggunakan **Direct Memory Access / DMA**).
  - **Skema Sistem Bus:** Media transmisi bersama (*shared transmission medium*) yang menghubungkan dua atau lebih perangkat. Jika dua perangkat mengirim bersamaan, sinyal akan tumpang tindih (*kacau*). Terdiri dari 3 kelompok jalur:
    1. **Data Bus (*Data lines*):** Jalur pemindahan data antar modul (terdiri dari 32, 64, 128, atau lebih jalur terpisah). **Lebar bus data** menentukan jumlah bit yang ditransfer sekaligus → faktor kunci kinerja sistem.
    2. **Address Bus (*Address lines*):** Menentukan sumber atau tujuan data pada *Data Bus* serta menangani *port* I/O. **Lebar bus alamat** menentukan kapasitas memori maksimum sistem. Bit urutan tinggi memilih modul tertentu di bus; bit urutan rendah memilih lokasi memori atau *port* I/O di dalam modul.
    3. **Control Bus (*Control lines*):** Mengontrol akses dan penggunaan *Data Bus* & *Address Bus* bersama; membawa **sinyal waktu** (*timing*, validitas data/alamat) dan **sinyal perintah** (*command*, jenis operasi).
  - **Contoh Evolusi Interkoneksi:** Berbeda dengan sistem *central-switched* pada IBM 700/7000 & System/360 (yang menawarkan keluarga kompatibel: set instruksi & OS identik, kecepatan/I/O/memori/biaya bertingkat), **DEC PDP-8 (1964)** mempelopori struktur bus universal (**Omnibus**, 96 jalur sinyal terpisah untuk kontrol, alamat, dan data) yang memicu pasar OEM.

- **Isu Performa, Keseimbangan Sistem, dan Teknik Kecepatan Mikroprosesor:**
  - **Masalah Keseimbangan (*Balance*):** Kecepatan prosesor (logika) meningkat jauh lebih cepat daripada kecepatan transfer memori utama dan keragaman kecepatan I/O (dari *keyboard* hingga *Gigabit Ethernet*). Jika memori/I/O tertinggal, prosesor berhenti (*stall*) dan membuang siklus waktu.
  - **Solusi Penyeimbangan Memori & I/O:**
    - *Memori:* Membuat DRAM lebih "lebar" (*wider*) daripada lebih "dalam" + bus data lebih lebar; antarmuka DRAM lebih efisien (*on-chip cache/buffer*); hierarki *cache* bertingkat (L1/L2/L3); bus berkecepatan lebih tinggi & hierarki bus.
    - *I/O:* *Caching*, *buffering*, interkoneksi bus berkecepatan tinggi, dan konfigurasi *multi-processor*.
  - **3 Pendekatan Peningkatan Kinerja Prosesor & Kendala Fisik:**
    - *Pendekatan:* (1) Naikkan *clock rate* (*hardware speed*), (2) Perbesar ukuran & kecepatan *cache* (Pentium II ~10% area chip, Pentium 4 ~50% area chip untuk *cache*), (3) Ubah organisasi/arsitektur via paralelisme.
    - *Kendala Peningkatan Clock & Kepadatan Logika:*
      1. **Daya Listrik & Panas:** Kepadatan daya ($\text{Watts/cm}^2$) naik, sulit melepas panas.
      2. **RC Delay (Penundaan RC):** Kabel makin tipis (resistansi $R$ naik) dan makin rapat (kapasitansi $C$ naik) sehingga menunda aliran elektron.
      3. **Memory Latency:** Kecepatan memori tertinggal jauh dari prosesor.
  - **5 Teknik Kecepatan Mikroprosesor Kontemporer:**
    1. **Pipelining:** Memecah eksekusi menjadi tahap-tahap pipa konseptual yang berjalan bersamaan (seperti jalur perakitan).
    2. **Superscalar:** Menyediakan beberapa pipa (*pipeline*) paralel dalam satu prosesor untuk instruksi yang tidak saling bergantung.
    3. **Branch Prediction:** Melihat ke depan kode instruksi dan memprediksi cabang mana yang kemungkinan besar dieksekusi lalu mem-*buffer*-nya.
    4. **Data Flow Analysis:** Menganalisis ketergantungan antar instruksi/data untuk menyusun jadwal eksekusi optimal.
    5. **Speculative Execution:** Menggabungkan *branch prediction* dan *data flow analysis* untuk mengeksekusi instruksi lebih awal secara spekulatif (hasil ditahan di lokasi sementara) agar mesin tetap sibuk.

- **Analisa Performa, Metrik, Benchmark SPEC, dan Hukum Amdahl:**
  - **System Clock:** Dihasilkan kristal kuarsa (*quartz crystal*) → gelombang konstan diubah jadi pulsa tegangan digital. Frekuensi pulsa = **clock rate** (Hz; 1 GHz = 1 miliar pulsa/detik). Satu pulsa = *clock cycle/tick*; jarak antar pulsa = *cycle time*. Operasi harus disinkronkan karena waktu rambat sinyal antar sirkuit berbeda.
  - **4 Atribut Penentu Kinerja Sistem:** Desain set instruksi (ISA), teknologi *compiler*, implementasi prosesor, serta *cache* & hierarki memori.
  - **MIPS & MFLOPS:** *Millions of Instructions Per Second* (dipengaruhi *clock rate* dan *CPI*) dan *Millions of Floating-Point Operations Per Second* (untuk aplikasi ilmiah & *game*). Perbandingan *clock rate* saja tidak mencerminkan performa utuh karena tiap instruksi butuh banyak siklus dan ada *pipelining*.
  - **Benchmark Suite (SPEC CPU2006):** Koleksi program standar industri untuk aplikasi prosesor-intensif (17 program *floating-point* C/C++/Fortran + 12 program *integer* C/C++, >3 juta baris kode). Menggunakan **Speed Metric** (waktu selesai 1 tugas) dan **Rate Metric** (*throughput* dengan $N$ salinan paralel), lalu dirata-rata dengan **Geometric Mean**.
  - **Hukum Amdahl (Gene Amdahl):** Menunjukkan batas percepatan (*speedup*) sistem paralel akibat adanya bagian kode yang bersifat serial ($1 - f$). Semakin kecil fraksi paralel ($f$), makin kecil manfaat penambahan prosesor; keuntungan bertambahnya prosesor mengalami *diminishing returns*.

### 2. Istilah Kunci
- **Clock Rate & Cycle Time:** Frekuensi pulsa *system clock* dalam Hertz (Hz) dan durasi waktu antara satu pulsa dengan pulsa berikutnya.
- **CPI (*Cycles Per Instruction*):** Rata-rata jumlah siklus *clock* yang dibutuhkan untuk mengeksekusi satu instruksi (memengaruhi nilai MIPS).
- **DMA (*Direct Memory Access*):** Mekanisme transfer data langsung antara modul I/O dan memori utama tanpa melibatkan prosesor secara terus-menerus.
- **Interrupt & Interrupt Handler:** Sinyal penghentian sementara aliran eksekusi normal CPU oleh modul I/O/memori/timer/error, dan rutin OS yang menanganinya.
- **Omnibus:** Bus sistem pada DEC PDP-8 yang memiliki 96 jalur sinyal terpisah (kontrol, alamat, data).
- **Pipelining vs. Superscalar:** *Pipelining* mengeksekusi tahapan berbeda dari beberapa instruksi secara tumpang tindih dalam satu pipa; *Superscalar* menggunakan banyak pipa paralel sekaligus.
- **SPEC CPU2006:** Standar *benchmark suite* generasi ke-5 dari SPEC untuk mengukur performa prosesor-intensif (menggantikan SPEC CPU89, 92, 95, 2000).
- **Geometric Mean ($r_G$):** Metode rata-rata geometrik yang ditetapkan SPEC untuk merangkum rasio performa seluruh program *benchmark*.

### 3. Rumus, Contoh Hitungan, atau Diagram Teks

#### A. Rumus Analisa Performa (dari `BAB 2 MODUL.pdf` hal. 24–25)
1. **SPEC Speed Metric (mengukur kecepatan 1 tugas):**
   $$r_i = \frac{Tref_i}{Tsut_i}$$
   - $Tref_i$: waktu eksekusi program *benchmark* $i$ pada sistem referensi.
   - $Tsut_i$: waktu eksekusi program *benchmark* $i$ pada sistem yang diuji (*system under test*). Semakin kecil $Tsut_i$, semakin besar rasio $r_i$ (semakin cepat).
2. **SPEC Rate Metric (mengukur *throughput* / laju banyak tugas paralel):**
   $$r_i = \frac{N \times Tref_i}{Tsut_i}$$
   - $N$: jumlah salinan program yang dijalankan bersamaan (biasanya sama dengan jumlah prosesor).
   - $Tsut_i$: total waktu dari awal eksekusi hingga selesainya seluruh $N$ salinan.
3. **SPEC Geometric Mean (skor keseluruhan dari $n$ *benchmark*):**
   $$r_G = \left(\prod_{i=1}^{n} r_i\right)^{1/n} = \sqrt[n]{r_1 \times r_2 \times \dots \times r_n}$$
4. **Hukum Amdahl (*Amdahl's Law*):**
   $$\text{Speedup} = \frac{\text{Waktu eksekusi 1 prosesor}}{\text{Waktu eksekusi } N \text{ prosesor paralel}} = \frac{T(1 - f) + Tf}{T(1 - f) + \frac{Tf}{N}} = \frac{1}{(1 - f) + \frac{f}{N}}$$
   - $f$: fraksi kode yang dapat diparalelkan ($0 \le f \le 1$); $(1 - f)$: fraksi kode yang harus berjalan serial.
   - **Batas Maksimum Saat $N \to \infty$:** $\text{Speedup}_{\max} = \frac{1}{1 - f}$.

#### B. Contoh Hitungan Singkat
- **Contoh Hukum Amdahl:** Sebuah program memiliki $80\%$ bagian yang dapat diparalelkan ($f = 0,8$) dan $20\%$ serial ($1 - f = 0,2$), dijalankan pada prosesor *quad-core* ($N = 4$):
  $$\text{Speedup} = \frac{1}{(1 - 0,8) + \frac{0,8}{4}} = \frac{1}{0,2 + 0,2} = \frac{1}{0,4} = \mathbf{2,5\times}$$
  - Jika jumlah *core* dinaikkan menjadi tak terhingga ($N \to \infty$): $\text{Speedup}_{\max} = \frac{1}{1 - 0,8} = \frac{1}{0,2} = \mathbf{5\times}$ (tidak bisa lebih dari $5\times$ karena bottleneck $20\%$ bagian serial).
- **Contoh SPEC Speed & Geometric Mean:** Jika terdapat 2 *benchmark* dengan $Tref_1 = 100\text{ s}, Tsut_1 = 25\text{ s}$ dan $Tref_2 = 200\text{ s}, Tsut_2 = 100\text{ s}$, maka $r_1 = 100/25 = 4$, $r_2 = 200/100 = 2$, dan $r_G = (4 \times 2)^{1/2} = \sqrt{8} \approx \mathbf{2,83}$.

#### C. Diagram Teks Siklus Instruksi dengan Interrupt & Skema Bus
```text
Siklus Instruksi dengan Interrupt:
[START] --> [Fetch Next Instruction] --> [Execute Instruction] ---> [HALT]
                     ▲                        |             |
                     | (Interrupts Disabled)  |             | (Interrupts Enabled)
                     +------------------------+             ▼
                     ▲                         [Interrupt Cycle: Cek & Proses Interrupt]
                     +--------------------------------------+

Skema Bus Interconnection:
+-----+     +--------+     +--------+     +-----+     +-----+
| CPU |     | Memory | ... | Memory |     | I/O | ... | I/O |
+--+--+     +---+----+     +---+----+     +--+--+     +--+--+
   | | |        | | |          | | |         | | |       | | |
===+=+==========+=+=+==========+=+=+=========+=+=========+=+=== Control Lines (Perintah & Waktu)
===+=+==========+=+=+==========+=+=+=========+=+=========+=+=== Address Lines (Sumber/Tujuan & Port)
===+=+==========+=+=+==========+=+=+=========+=+=========+=+=== Data Lines    (Jalur Data 32/64/128 bit)
```

### 4. Tabel Perbandingan

**Tabel 1: Jenis Jalur pada Sistem Bus (*Bus Interconnection*)**

| Jenis Bus | Fungsi Utama | Faktor Penentu Kinerja / Kapasitas | Catatan Penting |
| :--- | :--- | :--- | :--- |
| **Data Bus** | Memindahkan data antar modul (CPU, Memori, I/O) | **Lebar bus data** (32, 64, 128+ jalur) = jumlah bit per transfer | Faktor kunci kecepatan transfer sistem secara keseluruhan |
| **Address Bus** | Menentukan alamat sumber/tujuan data di memori & *port* I/O | **Lebar bus alamat** ($k$ bit $\rightarrow$ maks $2^k$ lokasi) | Bit tinggi pilih modul di bus; bit rendah pilih lokasi/port di modul |
| **Control Bus** | Mengatur hak akses dan sinkronisasi Data & Address Bus | Membawa **sinyal waktu** (validitas) & **sinyal perintah** (operasi) | Wajib ada karena Data & Address Bus dipakai bersama |

**Tabel 2: Siklus Instruksi Tanpa Interrupt vs. Dengan Interrupt & Teknik Kecepatan CPU**

| Konsep | Mekanisme / Ciri | Dampak pada Sistem |
| :--- | :--- | :--- |
| **Tanpa Interrupt** | Siklus hanya `Fetch` ↔ `Execute` | CPU menganggur (*idle*) menunggu I/O yang lambat selesai |
| **Dengan Interrupt** | `Fetch` → `Execute` → cek `Interrupt` (jika *enabled*) → *Handler* OS → kembali ke $i+1$ | Efisiensi CPU meningkat; mendukung *Program, Timer, I/O, Hardware Failure* |
| **Pipelining vs. Superscalar** | *Pipelining*: 1 pipa tumpang tindih; *Superscalar*: banyak pipa paralel | Meningkatkan *throughput* eksekusi melampaui batas kenaikan *clock speed* |

### 5. Tips Menghafal & Poin Krusial (Cheat Sheet)
- **Bedakan Fungsi Lebar Bus (Sering Menjebak di UAS!):**
  - Lebar **Data Bus** = berapa banyak bit ditransfer **dalam satu waktu** (kecepatan).
  - Lebar **Address Bus** = **kapasitas memori maksimum** yang bisa dialamati sistem.
- **Mnemonik 4 Kelas Interrupt — "P-T-I-H":** **P**rogram (*overflow*/bagi nol), **T**imer (jadwal OS), **I**/O (selesai/error periferal), **H**ardware Failure (*power failure*/*parity error*).
- **Jebakan Hukum Amdahl:** Jika ditanya percepatan maksimal saat jumlah prosesor tak terbatas ($N \to \infty$), langsung hitung $\mathbf{1 / (1 - f)}$ atau $\mathbf{1 / \text{bagian serial}}$. Jangan lupa mengubah persen ke desimal!
- **Jebakan SPEC Metric:** Pada rumus $r_i = Tref_i / Tsut_i$, waktu sistem yang diuji ($Tsut_i$) berada di **penyebut**! Artinya **makin kecil waktu eksekusi → makin besar rasio SPEC → makin cepat**.
- **3 Kendala Kenaikan *Clock Speed*:** **Daya/Panas** ($\text{Watts/cm}^2$), **RC Delay** (kabel makin tipis $R\uparrow$ & rapat $C\uparrow$), dan **Memory Latency** (memori tertinggal dari CPU).

### 6. Prediksi Soal UAS

1. **Sebuah sistem komputer memiliki 64 jalur *Data Bus* dan 32 jalur *Address Bus*. Jelaskan fungsi dan dampak masing-masing lebar jalur bus tersebut terhadap performa dan kapasitas sistem!**
   - **Jawaban:** *Data Bus* 64 jalur memungkinkan transfer **64 bit data sekaligus dalam satu waktu**, yang menentukan *throughput* transfer data. *Address Bus* 32 jalur menentukan **kapasitas memori maksimum** yang dapat dialamati sistem, yaitu $2^{32}$ lokasi alamat (dengan bit tinggi memilih modul dan bit rendah memilih lokasi/port di dalam modul).

2. **Jelaskan apa yang terjadi pada CPU ketika sebuah *interrupt* muncul saat program utama sedang mengeksekusi instruksi ke-$i$, serta sebutkan 4 sumber pemicu *interrupt*!**
   - **Jawaban:** Saat *interrupt* muncul dan *interrupts enabled*, CPU menyelesaikan instruksi ke-$i$ lalu masuk ke *Interrupt Cycle*, menyimpan titik kembali ($i+1$), dan menjalankan *Interrupt Handler* (bagian OS) untuk mengenali serta melayani penyebab interupsi. Setelah selesai, CPU melanjutkan eksekusi program utama di instruksi ke-$(i+1)$. Empat pemicunya: **Program** (*overflow*, bagi nol), **Timer**, **I/O** (*controller* selesai/error), dan **Hardware Failure** (*power failure*, *parity error*).

3. **Mengapa prosesor modern tidak lagi hanya mengandalkan peningkatan *clock rate* untuk menaikkan kinerja? Sebutkan 3 kendala fisiknya dan 3 teknik arsitektural penggantinya!**
   - **Jawaban:** Karena peningkatan *clock rate* dan kepadatan logika menghadapi 3 kendala: (1) disipasi panas/kepadatan daya ($\text{Watts/cm}^2$), (2) *RC delay* akibat kawat interkoneksi makin tipis ($R\uparrow$) dan berdekatan ($C\uparrow$), serta (3) *memory latency* (kecepatan memori tertinggal jauh dari CPU). Teknik penggantinya antara lain: **perbesaran *cache* *on-chip***, **pipelining & superscalar**, serta **branch prediction / data flow analysis / speculative execution**.

4. **Sebuah program memiliki 25% kode yang bersifat serial murni dan 75% sisanya dapat diparalelkan sempurna. Hitung *speedup* jika dijalankan pada prosesor 5 *core*, serta hitung *speedup* maksimum teoritis jika jumlah *core* mendekati tak terhingga!**
   - **Jawaban:** Diketahui $1 - f = 0,25$ dan $f = 0,75$.
     - Untuk $N = 5$: $\text{Speedup} = \frac{1}{0,25 + (0,75 / 5)} = \frac{1}{0,25 + 0,15} = \frac{1}{0,40} = \mathbf{2,5\times}$.
     - Untuk $N \to \infty$: $\text{Speedup}_{\max} = \frac{1}{1 - f} = \frac{1}{0,25} = \mathbf{4\times}$.

5. **Dalam pengujian *benchmark* SPEC CPU2006, komputer A menyelesaikan program uji dalam 50 detik sedangkan komputer B dalam 25 detik, dengan waktu sistem referensi 200 detik. Hitung rasio *Speed Metric* masing-masing komputer dan jelaskan mana yang lebih cepat!**
   - **Jawaban:** Menggunakan rumus $r_i = Tref_i / Tsut_i$:
     - Komputer A: $r_A = 200 / 50 = \mathbf{4}$.
     - Komputer B: $r_B = 200 / 25 = \mathbf{8}$.
     - **Komputer B lebih cepat** (2× lebih cepat dari A) karena waktu eksekusi berada pada penyebut sehingga rasio yang lebih besar menunjukkan kecepatan lebih tinggi.

---
