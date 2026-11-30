# Rangkuman Lengkap Persiapan UAS: Pemrograman Dasar (Java)

> **Mata Kuliah:** COM60014 – Pemrograman Dasar (5 SKS) | **Fakultas Ilmu Komputer (FILKOM), Universitas Brawijaya**  
> **Cakupan Sumber:** Seluruh 31 file materi (`PD01a` s.d. `PD14` beserta kode sumber Java pada `PD11-Kode-Java-CPP (Mahasiswa).zip`).  
> **Target:** Persiapan belajar kilat H-1 UAS dengan fokus sintaks Java, pola *tracing*, *edge cases*, dan perancangan OOP.

---

## Strategi Belajar Kilat H-1 UAS

1. **Prioritas Utama (Bobot UAS Terbesar — Modul 9 s.d. 14):**
   - **Method & Rekursif (`PD09A`–`PD10b`):** *Pass-by-value* (primitif vs referensi array), *method overloading*, fase turun vs fase naik pada rekursi, *base case*, dan `StackOverflowError`.
   - **OOP Dasar & OO Thinking (`PD11a`–`PD11d`):** Class vs Object, `new`, konstruktor & `this`, UML Class Diagram (`+`, `-`, `#`, `~`), Kartu CRC (*Knowing* vs *Doing*, *Information Expert*).
   - **Abstraksi & Enkapsulasi (`PD12a`):** `private` vs `public`, getter/setter tervalidasi, atribut tanpa setter (*read-only* & transaksi), constructor chaining `this(...)`.
   - **Interaksi Objek & Array of Objects (`PD13a`–`PD14`):** Referensi/alias (`b = a`), `==` vs `.equals()`, *Tell, Don't Ask*, Sequence Diagram (aturan BCE), alokasi array `new Barang[N]` (slot masih `null`) vs instansiasi tiap elemen, dan *defensive programming* (`if (b != null)`).
2. **Penguat Anti-Jebakan (Modul 1 s.d. 8):**
   - Kuasai **pembagian `int`**, **silent overflow**, **Urutan `Short-Circuit`**, **Hukum De Morgan**, **fall-through `switch-case`**, **newline trap `Scanner`**, dan **batas indeks array (`0` s.d. `length - 1`)** karena sering diselipkan ke dalam soal *tracing* OOP/Method.
3. **Alur Belajar Disarankan:** Baca cepat **Peta Materi** → pelajari **Modul 9–14** sambil memindai **Modul 4–7** → hafalkan **Jebakan Umum** & **Cheat Sheet** → kerjakan **5 Soal Prediksi UAS** tanpa melihat kunci jawaban terlebih dahulu.

---

## 1. Daftar Isi & Peta Materi

### Daftar Isi
- [Strategi Belajar Kilat H-1 UAS](#strategi-belajar-kilat-h-1-uas)
- [1. Daftar Isi & Peta Materi](#1-daftar-isi--peta-materi)
  - [Peta Materi Terkelompok (31 File)](#peta-materi-terkelompok-31-file)
- [2. Inti Konsep & Sintaks Penting (Modul 1–14)](#2-inti-konsep--sintaks-penting-modul-114)
  - [Modul 1 — Konsep Pemrograman & Computational Thinking](#modul-1--konsep-pemrograman--computational-thinking)
  - [Modul 2 — Analisis Domain, Tabel IPO & Edge Case](#modul-2--analisis-domain-tabel-ipo--edge-case)
  - [Modul 3 — Notasi Algoritma & Error Analysis](#modul-3--notasi-algoritma--error-analysis)
  - [Modul 4 — Variabel, Tipe Data, Operator, Casting & I/O Java](#modul-4--variabel-tipe-data-operator-casting--io-java)
  - [Modul 5 — Percabangan & Logika Boolean](#modul-5--percabangan--logika-boolean)
  - [Modul 6 — Perulangan (Looping)](#modul-6--perulangan-looping)
  - [Modul 7 — Array 1D, 2D & Konsep String](#modul-7--array-1d-2d--konsep-string)
  - [Modul 8 — Code Styling & Tiga Jenis Error](#modul-8--code-styling--tiga-jenis-error)
  - [Modul 9 — Method, Modularitas & Rekursif](#modul-9--method-modularitas--rekursif)
  - [Modul 10 — Pengantar OOP, Konstruktor & OO Thinking](#modul-10--pengantar-oop-konstruktor--oo-thinking)
  - [Modul 11 — Studi Kasus FILKOM-Mart OOP & Kartu CRC](#modul-11--studi-kasus-filkom-mart-oop--kartu-crc)
  - [Modul 12 — Abstraksi Kelas, Relasi Asosiasi & Enkapsulasi](#modul-12--abstraksi-kelas-relasi-asosiasi--enkapsulasi)
  - [Modul 13 — Instansiasi, Referensi, Interaksi Objek & Sequence Diagram](#modul-13--instansiasi-referensi-interaksi-objek--sequence-diagram)
  - [Modul 14 — Array of Objects](#modul-14--array-of-objects)
- [3. Jebakan Umum (Common Pitfalls) & Edge Cases Ujian](#3-jebakan-umum-common-pitfalls--edge-cases-ujian)
- [4. Cheat Sheet Cepat](#4-cheat-sheet-cepat)
- [5. Latihan Soal Prediksi UAS (Kunci & Pembahasan)](#5-latihan-soal-prediksi-uas-kunci--pembahasan)
- [6. Rangkuman Khusus Teori (Tanpa Koding — Siap Hafal UAS)](#6-rangkuman-khusus-teori-tanpa-koding--siap-hafal-uas)
  - [6.1 Fondasi, Computational Thinking, IPO, Edge Case, Algoritma & Jenis Error](#61-fondasi-computational-thinking-ipo-edge-case-algoritma--jenis-error)
  - [6.2 Teori Dasar Java, Tipe Data, Kontrol Alur & Array](#62-teori-dasar-java-tipe-data-kontrol-alur--array)
  - [6.3 Teori Method, Modularitas, static vs Non-static, Pass-by-Value & Rekursif](#63-teori-method-modularitas-static-vs-non-static-pass-by-value--rekursif)
  - [6.4 Teori OOP Dasar, Konstruktor, Keyword this & Kartu CRC](#64-teori-oop-dasar-konstruktor-keyword-this--kartu-crc)
  - [6.5 Teori Abstraksi, Enkapsulasi, Getter/Setter, Interaksi Objek & Array of Objects](#65-teori-abstraksi-enkapsulasi-gettersetter-interaksi-objek--array-of-objects)
- [7. Bank Soal 50 Pilihan Ganda (PG) Teori + Kunci & Pembahasan](#7-bank-soal-50-pilihan-ganda-pg-teori--kunci--pembahasan)

### Peta Materi Terkelompok (31 File)

Seluruh file di folder `Materi Pemdas` dikelompokkan dalam 4 tahap belajar berurutan:

| Tahap & Fokus | Nama File | Topik Utama | Relevansi UAS |
| :--- | :--- | :--- | :--- |
| **Tahap 1: Fondasi Logika & Algoritma** | `PD01a - Kontrak Kuliah (Signed).pdf` | Aturan kuliah, bobot penilaian (UAS 15%), silabus | Referensi silabus |
| | `PD01ab - Konsep Pemrograman (Signed).pdf` | 4 pilar CT, 3 struktur kontrol, siklus problem solving | Teori dasar |
| | `PD02a - Logika program dan problem (Signed).pdf` | Observasi masalah (kantin FIFO), kerangka IPO | Teori analisis |
| | `PD02b - Analisis Domain Masalah, Tabel IPO, Edge Case (Arwan) (Signed).pdf` | Input/Intermediate/Output, prakondisi/pascakondisi, Normal/Boundary/Invalid | Uji batas (*edge case*) |
| | `PD03a - Notasi Algoritma (Signed).pdf` | 6 ciri algoritma, Pseudocode, 5 simbol Flowchart, Trace Table | *Tracing* algoritma |
| | `PD03b - Error Analysis dari Algoritma (Signed).pdf` | *Error analysis* tarif parkir (`floor` vs `ceil`), *desk checking* | Analisis bug logika |
| **Tahap 2: Pemrograman Terstruktur Java** | `PD04a - Pengantar Java - Variabel, Tipe Data, Input, Output, Proses (Signed).pdf` | Identifier, `final`, tipe primitif, casting, operator, `Scanner`/`printf` | Sintaks & *tracing* |
| | `PD04b - Pengantar Java - Studi Kasus (Signed).pdf` | *Truncation* (BMI) & *Silent Overflow* (`13!` di `int` vs `long`) | Jebakan tipe data |
| | `PD05a - Percabangan (Signed).pdf` | `if-else`, ternary, `.equals()`, *short-circuit*, De Morgan, `switch-case` | *Tracing* logika |
| | `PD05b - Studi_kasus_Percabangan (Signed).pdf` | Sistem Parkir Smart Brawijaya mark-I & *guard clause* | Pola seleksi |
| | `PD06a - Perulangan (Signed).pdf` | `for`, `while`, `do-while`, *nested loop*, `break`/`continue`, sentinel | *Tracing* loop |
| | `PD06b - Studi Kasus Perulangan (Signed).pdf` | Sistem Parkir Smart Brawijaya mark-II (sentinel `0`) | Pola loop menu |
| | `PD07a - Array .pdf` | Array 1D, 2D (*Row Major Order* & *jagged*), `.length`, `String` | Indeks & traversal |
| | `PD07b - Studi Kasus Array.pdf` | Parkir mark-III (array paralel, *linear search*, maks, denah 2D) | Pola array |
| | `PD08 - Additional-CodeStyling-ID.pdf` | Konvensi penamaan, *magic number*, Javadoc, 3 jenis error | Etika & debugging |
| **Tahap 3: Modularitas & Rekursif** | `PD09A - Method.pdf` | Modularitas (Fan-In/Fan-Out), `void` vs `return`, predikat, *call stack* | **Tinggi** |
| | `PD10a - Fungsi_Prosedur_Rekursif.pdf` | *Pass-by-value*, array parameter, overloading, *scope*, rekursi | **Sangat Tinggi** |
| | `PD10b - Studi_Kasus_Method_Parkir_V4_java_untuk mahasiswa.pdf` | Parkir mark-IV: dekomposisi 8 menu, overloading, rekursi naik/turun | **Sangat Tinggi** |
| **Tahap 4: OOP (Inti UAS)** | `PD11a - Intro_OOP_Class_Object.pdf` | Paradigma OOP, anatomi class, `new`, konstruktor, `this`, UML | **Sangat Tinggi** |
| | `PD11b - OO_Thinking_Contoh_Latihan.pdf` | Transformasi terstruktur → OOP (`Lingkaran`, `Bola`, `MesinAC`, `Rekening`) | **Sangat Tinggi** |
| | `PD11c - Studi Kasus FilkomMart - OOP.pdf` | Refactoring Kasus 1.7 → Kasus 1.8 (8 class), hapus elemen array objek | **Sangat Tinggi** |
| | `PD11d  - CRC_Pemdas.pptx.pdf` | Kartu CRC (Class, Responsibility, Collaborator), *role-play*, 4 kesalahan | **Tinggi** |
| | `PD11-Kode-Java-CPP (Mahasiswa).zip` | 42 file kode Java autentik untuk materi `11a`, `11b`, dan `11c` | Referensi kode |
| | `PD12a - Abstraksi_Kelas_Enkapsulasi.pdf` | Abstraksi, asosiasi & *multiplicity*, `private`/`public`, getter/setter, `this(...)` | **Sangat Tinggi** |
| | `PD13a - Instansiasi_dan_Interaksi_Objek_ringkas.pptx.pdf` | Referensi/alias vs salinan, *Tell Don't Ask*, Sequence Diagram (BCE) | **Sangat Tinggi** |
| | `PD14_Array_of_Objects.pptx.pdf` | Alokasi `new Barang[N]` vs instansiasi, `null` check, agregasi, search | **Sangat Tinggi** |

> **Catatan 5 File Padanan C/C++ (Tidak Wajib untuk UAS Java):**  
> - `PD04a - Pengantar C++ - Variabel, Tipe Data, Input, Output, Proses (Signed).pdf`
> - `PD04b - Pengantar C++ - Studi Kasus (Signed).pdf`
> - `PD07b_-_Studi_Kasus_Array_C.pdf`
> - `PD10b - Studi_Kasus_Method_Parkir_V4_Cpp_buat mahasiswa.pdf`
> - `PD14_Array_of_Objects_CPP.pdf`
>
> Kelima file di atas adalah versi C/C++ dari materi Java yang identik. Untuk UAS Java, fokuslah pada file Java; cukup ingat perbedaan konseptual utama: **Java selalu *pass-by-value*** (untuk objek/array yang dikirim adalah salinan referensinya, sehingga `b = a` membuat alias ke objek yang sama, bukan salinan objek seperti di C++).

---

## 2. Inti Konsep & Sintaks Penting (Modul 1–14)

### Modul 1 — Konsep Pemrograman & Computational Thinking
*Sumber: `PD01a`, `PD01ab`*

Pemrograman adalah proses menerjemahkan solusi dari **dunia manusia** (ambigu, dinamis) menjadi instruksi pasti tanpa ambiguitas bagi **komputer** (logika biner `0`/`1`).

- **4 Pilar *Computational Thinking* (CT):**
  1. **Dekomposisi (*Decomposition*):** Memecah masalah besar menjadi sub-masalah kecil yang mudah ditangani.
  2. **Pengenalan Pola (*Pattern Recognition*):** Mengenali kesamaan/pola berulang untuk memakai kembali solusi yang efektif.
  3. **Abstraksi (*Abstraction*):** Menyaring informasi penting yang dibutuhkan dan membuang detail yang tidak relevan.
  4. **Desain Algoritma (*Algorithm Design*):** Menyusun langkah logis berurutan untuk menyelesaikan masalah.
- **3 Struktur Kontrol Logika Dasar (Pembentuk Algoritma):**
  1. **Runtutan (*Sequence*):** Eksekusi baris demi baris dari atas ke bawah.
  2. **Pemilihan Kondisional (*Selection*):** Memilih cabang eksekusi berdasarkan syarat logika (`if-else`).
  3. **Perulangan (*Iteration*):** Mengulang blok langkah selama kondisi logika terpenuhi (`for`, `while`).
- **4 Tahap Siklus *Problem Solving*:** Analisis Masalah → Perancangan Logika (*Flowchart*/*Pseudocode*) → Implementasi (Kode) → Pengujian & Evaluasi (bila ada skenario gagal seperti bahan habis, kembali ke perancangan logika).

---

### Modul 2 — Analisis Domain, Tabel IPO & Edge Case
*Sumber: `PD02a`, `PD02b`*

Program yang benar lahir dari pemahaman domain masalah yang lengkap, bukan menebak format input.

- **Klasifikasi Data (3 Jenis):**
  1. **Data Masukan (*Input*):** Data yang diterima di awal dari pengguna/lingkungan (mis. `totalBelanja`, `statusMember`).
  2. **Data Antara (*Intermediate*):** Hasil hitung sementara yang dipakai proses lanjut (mis. `potongan`). **Aturan wajib:** hanya boleh muncul di kolom **PROSES**, **jangan** taruh di kolom INPUT atau OUTPUT.
  3. **Data Keluaran (*Output*):** Hasil akhir yang dijanjikan kepada pengguna (mis. `totalBayar`).
- **Tabel IPO (*Input–Process–Output*):** Kontrak masalah–solusi dengan kolom `No | INPUT | PROSES | OUTPUT`.
- **Prakondisi & Pascakondisi:**
  - **Prakondisi:** Syarat yang **harus benar** sebelum proses berjalan (mis. `totalBelanja >= 0`, `statusMember ∈ {"ya", "tidak"}`). Pelanggarannya = *input invalid*.
  - **Pascakondisi:** Jaminan yang **pasti benar** setelah proses selesai (alat cek manual/*desk checking*).
- **3 Kategori Kasus Uji (*Edge Case*):**
  1. **Normal:** Nilai wajar di tengah domain sah (mis. belanja `750.000`, `"ya"`).
  2. **Batas (*Boundary*):** Tepat di ambang atau **±1 satuan** dari ambang aturan (mis. ambang `500.000` → uji `500.000` dan `499.999`, serta kombinasi `500.000` dengan `"tidak"`).
  3. **Invalid:** Melanggar prakondisi (nilai negatif `-50.000` atau salah tipe `"lima ribu"`).

---

### Modul 3 — Notasi Algoritma & Error Analysis
*Sumber: `PD03a`, `PD03b`*

- **6 Ciri Algoritma yang Baik:** *Finiteness* (pasti berhenti), *Definiteness* (jelas & tak ambigu), *Input* (≥ 0), *Output* (≥ 1), *Effectiveness* (langkah dasar dapat dieksekusi), *Generality* (berlaku umum).
- **Konvensi Pseudocode:** Kata kunci HURUF BESAR (`MULAI`, `SELESAI`, `DEKLARASI`, `JIKA`, `LAINNYA`, `ULANGI SELAMA`), penugasan memakai panah `←`, indentasi menunjukkan *nesting*, satu baris = satu aksi.
- **5 Simbol Baku Flowchart:** Terminator/Oval (*Mulai/Selesai*), Jajar Genjang (*Input/Output*), Persegi Panjang (*Proses* — 1 kotak 1 aksi), Belah Ketupat/Diamond (*Keputusan* — pertanyaan Ya/Tidak, cabang wajib berlabel `Ya`/`Tidak`), Panah (*Garis Alur*).
- **Tabel Jejak (*Trace Table*) & *Desk Checking*:** Mencatat perubahan nilai setiap variabel **setelah** setiap baris/iterasi dieksekusi untuk menemukan bug *off-by-one*, *infinite loop*, salah urutan *update*, atau variabel belum diinisialisasi.
- **Pelajaran Utama Error Analysis (`PD03b` — Parkir Progresif):**
  - Bug logika klasik: memakai `floor(durasiJam)` padahal aturan mewajibkan pembulatan ke atas (`ceil(durasiJam)`).
  - **Mengapa bug sering lolos?** Karena uji awal hanya memakai angka bulat (`1.0`, `2.0`, `3.0` → `floor` == `ceil`) dan angka `0.5` tertutupi oleh *guard* `if (totalJam < 1) totalJam = 1`. Bug baru terbongkar pada uji kasus batas pecahan (`1.5`, `3.5`).

---

### Modul 4 — Variabel, Tipe Data, Operator, Casting & I/O Java
*Sumber: `PD04a`, `PD04b`*

#### Struktur Program, Identifier & Konstanta
```java
import java.util.Scanner;

public class HitungNilai {
    public static void main(String[] args) {
        final double PI = 3.14159; // konstanta: tidak bisa diubah lagi
        Scanner sc = new Scanner(System.in);

        System.out.print("Masukkan jari-jari: ");
        double r = sc.nextDouble();
        double luas = PI * r * r;

        System.out.printf("Luas lingkaran = %.2f%n", luas);
    }
}
```
- **Aturan Identifier (Compiler):** Hanya huruf, angka, `_`, `$`; **tidak boleh diawali angka**; bukan *reserved keyword* (`int`, `while`, `return`); bersifat *case-sensitive* (`Nilai ≠ nilai`).
- **Konvensi Penamaan:** `PascalCase` (Class: `RekeningBank`), `camelCase` (Variabel & Method: `totalBayar`, `hitungLuas()`), `UPPER_SNAKE_CASE` (Konstanta `final`: `MAX_SKS`).

#### Tipe Data Primitif, Casting, Truncation & Overflow
| Tipe | Ukuran | Rentang / Presisi | Catatan Literal & Penggunaan |
| :--- | :---: | :--- | :--- |
| `int` | 4 byte | `-2.147.483.648` s.d. `2.147.483.647` (±2,1 miliar) | Bilangan bulat utama; `7 / 2 = 3` (pecahan terpotong) |
| `long` | 8 byte | ±9,2 × 10¹⁸ | Bilangan bulat besar; akhiran `L` (mis. `1L`, cukup s.d. `20!`) |
| `float` | 4 byte | ~7 digit desimal | Pecahan presisi standar; **wajib** akhiran `f` (`3.5f`) |
| `double` | 8 byte | ~15 digit desimal | **Default** angka pecahan (`7.0 / 2 = 3.5`) |
| `char` | 2 byte | 1 karakter Unicode | Petik tunggal (`'A'`, `'5'`) |
| `boolean` | ~1 byte | `true` / `false` | Kondisi logika (tidak bisa diisi `0`/`1` seperti C) |

- **Casting:**
  - *Widening* (otomatis, aman): `int` → `double` (`double x = 9; // 9.0`).
  - *Narrowing* (wajib cast eksplisit, memotong desimal tanpa membulatkan): `int n = (int) 3.99; // 3`.
- **Truncation vs Silent Overflow (`PD04b`):**
  ```java
  // 1. Truncation & Integer Division
  int a = 7, b = 2;
  double salah = a / b;           // 3.0 (dibagi int dulu -> 3, baru jadi double!)
  double benar = (double) a / b;  // 3.5 (cast salah satu operand sebelum bagi)
  double fSalah = (9 / 5) * 30 + 32;   // 62.0 (SALAH: 9/5 = 1)
  double fBenar = (9.0 / 5) * 30 + 32; // 86.0 (BENAR)

  // 2. Silent Overflow (tidak crash, nilai berputar ke negatif/salah)
  int max = Integer.MAX_VALUE; // 2147483647
  System.out.println(max + 1); // -2147483648 (wrap-around!)

  // Kasus Faktorial 13! (6.227.020.800 > 2,1 miliar)
  long faktorial = 1L;         // WAJIB long; jika int menghasilkan 1932053504 (salah)
  for (int i = 1; i <= 13; i++) {
      faktorial *= i;
  }
  ```

#### Presedensi Operator & I/O Terformat
- **Urutan Prioritas (tinggi → rendah):** `(...)` → Unary (`!`, `++`, `--`, cast) → `*`, `/`, `%` → `+`, `-` → Relasi (`<`, `<=`, `>`, `>=`) → Persamaan (`==`, `!=`) → `&&` → `||` → Ternary (`? :`) → Penugasan (`=`, `+=`, dll.). Operator se-level dievaluasi **kiri → kanan** (`100 / 10 / 2 = 5`).
- **`printf`:** `%.2f` (2 desimal, dibulatkan), `%,.2f` (pemisah ribuan + 2 desimal), `%-10s` (string rata kiri lebar 10), `%d` (`int`/`long`), `%n` (baris baru portabel).

---

### Modul 5 — Percabangan & Logika Boolean
*Sumber: `PD05a`, `PD05b`*

- **Struktur Seleksi (`if`, `if-else`, `if-else if-else`, `nested if`):**
  - Evaluasi `if-else if` berjalan dari atas ke bawah; tempatkan syarat **paling spesifik/tinggi lebih dulu** agar cabang di bawahnya tidak menjadi *unreachable code*.
  - Gunakan **Guard Clause** (*Boundary Defense*) di baris awal untuk memblokir input invalid sebelum jatuh ke "tong sampah `else`":
    ```java
    if (jam <= 0) {
        System.out.println("Error: jam tidak valid!");
    } else if (jam == 1) {
        tarif = 5000;
    } else if (jam <= 24) {
        tarif = 5000 + (jam - 1) * 2000;
    } else {
        tarif = 5000 + (jam - 1) * 2000 + 50000; // denda inap > 24 jam
    }
    ```
- **Operator Ternary (`? :`):** *Shorthand* `if-else` yang menghasilkan nilai:
  ```java
  int potongan = isMember ? 2000 : 0;
  String status = (nilai >= 60) ? "Lulus" : "Gagal";
  ```
- **Perbandingan `String`:** `String` adalah objek. Operator `==` membandingkan **alamat memori**, bukan isi teks! Wajib gunakan `.equals()` atau `.equalsIgnoreCase()`:
  ```java
  if (pass.equals("admin123")) { ... }
  ```
- **Short-Circuit Evaluation (`&&` dan `||`):**
  - `A && B`: jika `A` bernilai `false`, `B` **tidak dievaluasi**.
  - `A || B`: jika `A` bernilai `true`, `B` **tidak dievaluasi**.
  - Sangat penting untuk mencegah `NullPointerException`:
    ```java
    if (data != null && data.length > 0) { ... } // AMAN
    ```
- **Hukum De Morgan:** Menyederhanakan negasi logika majemuk:
  - `!(A && B)` $\equiv$ `!A || !B`
  - `!(A || B)` $\equiv$ `!A && !B`
  - Operator relasi ikut berbalik: `>=` $\leftrightarrow$ `<`, `>` $\leftrightarrow$ `<=`, `==` $\leftrightarrow$ `!=`.
  - Contoh: `!(jam <= 0 || jenis < 1 || jenis > 2)` $\equiv$ `jam > 0 && jenis >= 1 && jenis <= 2`.
- **`switch-case`:** Untuk pencocokan nilai pasti (*exact match*: `int`, `char`, `String` di Java). Wajib beri **`break;`** di akhir tiap `case` agar tidak terjadi ***fall-through*** ke `case` berikutnya (kecuali jika menggunakan sintaks *arrow* `case 1 -> ...;` yang otomatis tidak *fall-through*).

---

### Modul 6 — Perulangan (*Looping*)
*Sumber: `PD06a`, `PD06b`*

- **Counted vs Uncounted Loop:**
  - `for` (*Counted*, *pre-test*): jumlah iterasi sudah diketahui; minimal jalan **0 kali**. Header menyatukan `(inisialisasi; kondisi; update)`.
  - `while` (*Uncounted*, *pre-test*): kondisi dicek di awal; minimal jalan **0 kali**. Inisialisasi sebelum loop, *update* wajib di dalam badan loop.
  - `do-while` (*Uncounted*, *post-test*): blok dijalankan dulu baru dicek; minimal jalan **1 kali** (ideal untuk menu & validasi input). **Wajib titik koma `;`** setelah `while (kondisi);`.
- **4 Pola Wajib Perulangan:**
  1. **Akumulator:** Menjumlah/mengali kumulatif (`total = 0` untuk `+`, `hasil = 1` untuk `*` di luar loop).
  2. **Pencacah (*Counter*):** Menghitung frekuensi kejadian (`jumlahGenap++`).
  3. **Sentinel Loop (*Priming Read*):** Berhenti pada nilai khusus (`-1` atau `0`) tanpa ikut memproses nilai sentinel tersebut:
     ```java
     int total = 0;
     int nilai = sc.nextInt(); // priming read
     while (nilai != -1) {
         total += nilai;
         nilai = sc.nextInt(); // baca berikutnya di akhir loop
     }
     ```
  4. **Nested Loop:** 1 iterasi *outer loop* menjalankan seluruh iterasi *inner loop* (pakai nama variabel berbeda, mis. `i` dan `j`).
- **`break` vs `continue`:**
  - `break;` → **keluar penuh** dari loop terdekat yang membungkusnya.
  - `continue;` → **melompati sisa baris** pada iterasi saat ini dan lanjut ke iterasi berikutnya (pada `for`, ekspresi *update* `i++` tetap dieksekusi).

---

### Modul 7 — Array 1D, 2D & Konsep String
*Sumber: `PD07a`, `PD07b`*

- **Konsep Array:** Kumpulan data **homogen** (satu tipe data) di memori bersebelahan (*contiguous memory*), mendukung *random access* lewat indeks **`0` sampai `arr.length - 1`**.
- **Array 1 Dimensi:**
  ```java
  int[] nilai = new int[5];            // deklarasi + alokasi (default semua elemen = 0)
  int[] skor = {10, 20, 30, 40, 50};   // inisialisasi langsung (length = 5)
  for (int i = 0; i < skor.length; i++) {
      System.out.println(skor[i]);
  }
  ```
  *(Catatan: di Java ukuran array **tidak** ditulis di dalam kurung siku saat deklarasi, mis. `int[5] a` adalah salah).*
- **Array 2 Dimensi & *Jagged Array* (Row Major Order):**
  ```java
  int[][] kursi = new int[3][4];       // 3 baris, 4 kolom
  int[][] jagged = { {1, 2}, {3}, {4, 5, 6} }; // panjang tiap baris berbeda
  for (int b = 0; b < jagged.length; b++) {
      for (int c = 0; c < jagged[b].length; c++) { // WAJIB jagged[b].length!
          System.out.print(jagged[b][c] + " ");
      }
      System.out.println();
  }
  ```
- **Operasi Standar (dari Parkir V3 `PD07b`):**
  - **Array Paralel terisi sebagian:** Iterasi selalu dibatasi `i < jumlahTransaksi` (bukan `.length`) agar tidak menyentuh elemen kosong/`null`.
  - **Linear Search:** Bandingkan `platNomor[i].equalsIgnoreCase(cari)` dan hentikan dengan `return i;` atau `break;`.
  - **Nilai Maksimum + Indeks:** Mulai `idxMax = 0`, loop `i = 1 .. jumlahTransaksi - 1`.
- **Perbandingan Array 1D vs Array 2D vs `String`:**
  - Array 1D: `tipe[] nama` → akses `nama[x]` → panjang `nama.length`
  - Array 2D: `tipe[][] nama` → akses `nama[x][y]` → panjang baris `nama.length`, kolom `nama[x].length`
  - `String` (Objek teks): `String s` → akses karakter `s.charAt(x)` → panjang `s.length()` (**pakai kurung `()`**!).

---

### Modul 8 — Code Styling & Tiga Jenis Error
*Sumber: `PD08`*

- **Penamaan & Konstanta:** Gunakan nama bermakna (`hitungLuas()`, `sudahLulus`, `NILAI_LULUS`); huruf tunggal (`i`, `j`, `k`) hanya untuk *counter loop*; hilangkan *magic number* dengan `static final`; komentar menjelaskan **mengapa (*why*)**, bukan **apa (*what*)**, serta gunakan Javadoc (`/** ... @param ... @return ... */`).
- **Tiga Jenis Error (Sering Ditanya di Soal Analisis):**
  1. **Syntax Error:** Pelanggaran tata bahasa Java; terdeteksi saat kompilasi (`';' expected`), program gagal dikompilasi.
  2. **Runtime Error:** Program lolos kompilasi tetapi *crash* saat berjalan (mis. `ArithmeticException: / by zero`, `ArrayIndexOutOfBoundsException`, `NullPointerException`, `InputMismatchException`, `StackOverflowError`).
  3. **Logic Error:** Program berjalan mulus tanpa pesan error, namun hasilnya salah (mis. `rata = a + b / 2;` lupa tanda kurung, `floor` alih-alih `ceil`, *silent overflow*).

---

### Modul 9 — Method, Modularitas & Rekursif
*Sumber: `PD09A`, `PD10a`, `PD10b`*

#### Pemrograman Modular & Sifat Modul yang Baik
- **Keuntungan Modularitas:** *Reusable*, mudah diuji terpisah, lokalisasi error, *main()* tetap ringkas, tim dapat bekerja paralel.
- **3 Sifat Modul yang Baik (`PD09A`):**
  1. **Fan-In Tinggi:** Sering dipanggil ulang oleh banyak modul/bagian lain (contoh: `hitungTarif()`, `cetakGaris()`).
  2. **Fan-Out Rendah:** Fokus pada tugas spesifik, sedikit tugas/ketergantungan (*satu method satu tugas*).
  3. **Self-Contained:** Dapat menuntaskan tugasnya sendiri tanpa bergantung pada pekerjaan modul lain.
- **Information Hiding:** Pemanggil cukup tahu *tujuan*, *input (parameter)*, dan *return value*, tanpa perlu tahu cara kerja internal.

#### Fungsi, Prosedur, Predikat, & Mekanisme *Call Stack*
- **Prosedur (`void`):** Menjalankan aksi tanpa mengembalikan nilai (`cetakGaris(10);`). Kata kunci `return;` tanpa nilai hanya untuk keluar lebih awal.
- **Fungsi (Non-`void`):** Mengembalikan **satu** nilai lewat `return ekspresi;`, dipanggil sebagai bagian ekspresi (`int x = maks(3, 9);`). Sisa pernyataan setelah `return` tidak dieksekusi; semua jalur percabangan **wajib** memiliki `return`.
- **Method Predikat:** Fungsi bertipe `boolean` dengan awalan konvensi **`is...`** atau **`has...`** (mis. `isGenap(int n)`, `hasZeroRemainder(int x, int y)`).
- **Argumen vs Parameter:** **Argumen** = nilai aktual yang dikirim pemanggil; **Parameter** = variabel penerima di deklarasi method.
- **Mekanisme *Stack Frame* (Call Stack):** Setiap pemanggilan method mengalokasikan *stack frame* baru untuk menampung salinan argumen (parameter) dan variabel lokal; saat `return` tercapai, *frame* dibebaskan dan kontrol kembali ke pemanggil.
- **Scope Variabel:** Variabel **lokal** (di dalam method/blok) hanya hidup selama method/blok aktif. Variabel **global** di Java berupa `static` di tingkat class (`static final int DENDA_INAP = 50000;`).

#### *Pass-by-Value*, Parameter Array & *Method Overloading*
- **Java Selalu *Pass-by-Value*:**
  - **Tipe Primitif (`int`, `double`, `boolean`):** Yang dikirim adalah **salinan nilainya**. Mengubah parameter di dalam method **tidak mengubah** variabel asli di `main()`.
    ```java
    static void tambahSatu(int n) { n = n + 1; } // variabel di main TIDAK berubah!
    static int tambahSatuBenar(int n) { return n + 1; } // tangkap return di main
    ```
  - **Array (dan Objek):** Yang dikirim adalah **salinan referensinya** (menunjuk array/objek yang sama di heap). Mengubah **elemen** `biaya[i]` di dalam method **terlihat di `main()`**!
    ```java
    static void diskonMassal(int[] biaya, int persen) {
        for (int i = 0; i < biaya.length; i++) {
            biaya[i] -= biaya[i] * persen / 100; // mengubah array asli!
        }
    }
    ```
- **Method Overloading (Pengganti Parameter Default di Java):** Java tidak punya parameter default seperti C++; solusinya membuat beberapa method bernama sama dengan **jumlah atau tipe parameter berbeda** (dipilih oleh compiler saat kompilasi):
  ```java
  static int hitungTarif(int jenis, int jam) {
      int denda = (jam > 24) ? 50000 : 0;
      return tarifDasar(jenis) + (jam - 1) * tarifLanjut(jenis) + denda;
  }
  static int hitungTarif(int jenis, int jam, boolean member) {
      int total = hitungTarif(jenis, jam); // reuse versi 1, hindari duplikasi rumus
      return member ? Math.max(0, total - 2000) : total;
  }
  ```

#### Rekursif (*Recursion*)
- **2 Syarat Wajib Rekursif:**
  1. **Base Case (Kasus Dasar):** Kondisi berhenti yang langsung mengembalikan jawaban tanpa memanggil diri sendiri.
  2. **Recursive Case (Kasus Rekursif):** Memanggil diri sendiri dengan input lebih kecil yang **bergerak menuju *base case***.
- **Tracing Fase Turun vs Fase Naik:**
  ```java
  // 1. Fungsi Rekursif (Faktorial)
  static int faktorial(int n) {
      if (n == 0) return 1;            // base case
      return n * faktorial(n - 1);     // fase turun menumpuk frame, fase naik mengalikan
  }

  // 2. Prosedur Rekursif: Cetak SEBELUM vs SESUDAH pemanggilan rekursif (PD10b)
  static void cetakRincianJam(int jam) {
      if (jam == 0) return;            // base case
      cetakRincianJam(jam - 1);        // turun dulu sampai 0
      System.out.println("Jam ke-" + jam); // dicetak saat FASE NAIK -> 1, 2, 3, ...
  }
  ```
- **Rekursif pada Array (`PD10b`):**
  ```java
  static int totalPendapatanRek(int[] biaya, int n) {
      if (n == 0) return 0;
      return biaya[n - 1] + totalPendapatanRek(biaya, n - 1);
  }
  ```
- **Variasi & Catatan Penting:**
  - *Fibonacci rekursif* (`fib(n-1) + fib(n-2)`) punya kompleksitas eksponensial (banyak perhitungan ulang) → gunakan iterasi/*memoization* untuk `n` besar.
  - *Tail Recursion* (hasil dibawa lewat parameter akumulator, mis. `faktorial(n - 1, n * akum)`): **Java tidak mengoptimalkan *tail recursion***, sehingga tetap memakai 1 *stack frame* per panggilan.
  - **Kapan hindari rekursif:** Masalah linear berulang ribuan kali (mis. `biayaJamRek(1, 50000)`) akan memicu **`StackOverflowError`** — gunakan rumus langsung atau iterasi!

---

### Modul 10 — Pengantar OOP, Konstruktor & OO Thinking
*Sumber: `PD11a`, `PD11b`, `PD11-Kode-Java-CPP (Mahasiswa).zip`*

#### Terstruktur/Prosedural vs OOP & Pola Transformasi
- **Terstruktur/Prosedural:** Memisahkan data (variabel/array paralel) dan proses (fungsi `hitungLuas(r)`). Pertanyaan utama: *"Apa langkah-langkahnya?"*
- **OOP:** Menyatukan data (**atribut**) dan proses (**method**) di dalam **objek** (`l.hitungLuas()`). Pertanyaan utama: *"Objek apa yang terlibat dan apa tugasnya?"*
- **Pola Transformasi (`PD11b`):**
  - `r1, warna1, r2, warna2` → Atribut `jejari, warna` dalam class `Lingkaran` (banyak benda = banyak objek `l1, l2`).
  - Array paralel (`nama[], harga[]`) → Array of Objects (`Barang[]`).
  - Fungsi + parameter data (`hitungLuas(r)`) → Method yang memakai atribut objek sendiri (`l.hitungLuas()`).
- **5–6 Langkah Berpikir Objek (OO Thinking):**
  1. Baca kasus & pahami aturan bisnis.
  2. Tandai **kata benda** → kandidat **class / atribut / parameter**; tandai **kata kerja** → kandidat **method / konstruktor**; nilai tetap → **konstanta**.
  3. Gambar **Class Diagram (UML)**.
  4. Tulis kode class satu per satu.
  5. Buat `main()` untuk instansiasi objek & memanggil method.
  6. Uji banyak objek (state independen) & input invalid.

#### Class, Object, `new`, Konstruktor, `this` & UML
- **Class vs Object:** **Class** = cetakan/template; **Object** = wujud nyata (*instance*) di memori yang memiliki salinan atribut independen.
- **4 Bagian Anatomi Class:** (1) Nama Class (`PascalCase`), (2) Atribut (`private`), (3) Konstruktor, (4) Method.
- **Apa yang Terjadi Saat `new`?** (1) Memori dialokasikan untuk atribut objek di heap, (2) Konstruktor dijalankan untuk mengisi nilai awal, (3) Alamat/referensi objek dikembalikan ke variabel referensi (`Segitiga s2 = new Segitiga(10, 20);`).
- **Konstruktor:**
  - Nama **harus sama persis** dengan nama class dan **tanpa tipe kembalian** (bahkan `void` pun **tidak** boleh ditulis!).
  - **Aturan Default Constructor:** Jika class tidak punya konstruktor sama sekali, Java memberi konstruktor default tanpa parameter. **Begitu kita menulis 1 konstruktor berparameter, konstruktor default otomatis hilang!**
  - **Kata kunci `this`:** Merujuk ke objek saat ini untuk mengatasi *shadowing* ketika nama parameter sama dengan nama atribut:
    ```java
    public class Segitiga {
        int alas;
        int tinggi;

        Segitiga() { // konstruktor tanpa parameter
            alas = 1;
            tinggi = 1;
        }
        Segitiga(int alas, int tinggi) { // konstruktor overloading
            this.alas = alas;     // tanpa 'this.', atribut alas tetap 0!
            this.tinggi = tinggi;
        }
        double hitungLuas() {
            return alas * tinggi / 2.0; // pakai 2.0 agar tidak integer division
        }
    }
    ```
- **Contoh Objek Mengendalikan Objek Lain (`PD11b` — `MesinAC` & `RemoteAC`):**
  `RemoteAC` menyimpan atribut `private MesinAC ac;` yang diinisialisasi lewat konstruktor `new RemoteAC(acKelas)`. Ketika `remoteLab.tekanTurun()` dipanggil, hanya `acLab` yang berubah suhunya sementara `acKelas` tetap independen.
- **Notasi UML Class Diagram (Kotak 3 Bagian):**
  - Bagian 1: Nama Class (`Rekening`)
  - Bagian 2: Atribut (`- saldo: int`)
  - Bagian 3: Method (`+ setor(jumlah: int): void`)
  - **Simbol Visibility:** `+` = `public`, `-` = `private`, `#` = `protected`, `~` = *package-private* (*default*).

---

### Modul 11 — Studi Kasus FILKOM-Mart OOP & Kartu CRC
*Sumber: `PD11c`, `PD11d`, `PD11-Kode-Java-CPP (Mahasiswa).zip`*

#### Refactoring FILKOM-Mart: Kasus 1.7 (Terstruktur) → Kasus 1.8 (8 Class OOP)
- **Kelemahan Kasus 1.7:** Array paralel (`namaBarang[]`, `harga[]`) rawan tak sinkron, `beli[i][0..1]` tidak ekspresif, variabel `static` global diubah banyak method, fungsi wajib me-`return n` agar jumlah item terbarui, dan menambah fitur `stok` harus mengubah banyak array & method sekaligus.
- **Arsitektur 8 Class OOP (Kasus 1.8 — *Satu Class Satu Tanggung Jawab*):**
  1. `Barang`: entitas (`kode, nama, harga` + `setHarga` tervalidasi).
  2. `Kasir`: entitas (`id, nama`).
  3. `DaftarBarang`: katalog berisi `Barang[] daftar`, punya `cari(kode): Barang` (return `null` jika tidak ada).
  4. `BarangBeli`: 1 baris keranjang berisi referensi `Barang barang` dan `int jumlah`, punya `getSubtotal()`.
  5. `Transaksi`: mengelola `Kasir`, `BarangBeli[] keranjang`, `jumlahItem`, `idOrder`, diskon berjenjang (`>=500rb` 20%, `>=100rb` 10%, `>=50rb` 5%), dan `prosesBayar(uang)`. Transaksi baru di `main()` cukup `trx = new Transaksi(kasir);`.
  6. `StrukBelanja`: hanya **mencetak** struk dengan membaca `Transaksi` lewat getter (pemisahan tanggung jawab cetak vs hitung).
  7. `Rupiah`: class utilitas dengan method `public static String format(int nilai)` (dipanggil `Rupiah.format(...)`).
  8. `FilkomMartApp`: `main()` dan menu interaktif.
- **Pola Menghapus Item pada Array Objek (`Transaksi.hapusItem`, `PD11c`):**
  ```java
  public void hapusItem(int nomor) { // nomor tampilan 1..N -> indeks 0..N-1
      for (int i = nomor - 1; i < jumlahItem - 1; i++) {
          keranjang[i] = keranjang[i + 1]; // geser referensi ke kiri
      }
      jumlahItem--;
      keranjang[jumlahItem] = null;        // WAJIB null-kan slot sisa terakhir!
  }
  ```

#### Kartu CRC (Class – Responsibility – Collaborator) (`PD11d`)
Alat desain pra-koding (Kent Beck & Ward Cunningham, 1989) berupa kartu 3 bagian sebelum menulis kode:
1. **Class (Judul):** Kata benda **tunggal** (contoh: `Buku`, `Anggota`, `Peminjaman`, `Perpustakaan`).
2. **Responsibility (Kiri):**
   - **Mengetahui (*Knowing*):** menjadi **atribut `private`** (*"Tahu ISBN & judul"*).
   - **Melakukan (*Doing*):** menjadi **method** (*"Menandai buku dipinjam"*, *"Hitung denda"*).
3. **Collaborator (Kanan):** Class lain yang dimintai bantuan via **pengiriman pesan (memanggil method)** — **bukan pewarisan**.
- **6 Prinsip Kartu CRC:** (1) Satu kartu satu kelas, (2) **Kohesi tinggi** (tanggung jawab fokus satu hal), (3) **Information Expert** (tugas diberikan kepada pemilik datanya), (4) **Low Coupling** (kolaborator seminimal mungkin), (5) Maks ±5 tanggung jawab per kartu (cegah kelas terlalu gemuk), (6) Uji dengan skenario (*role-play*).
- **5 Langkah Penyaringan (Kasus Perpustakaan Kampus):**
  - Cari kata benda → Buang aktor luar (`Petugas`), buang kata benda yang hanya berupa atribut (`ISBN`, `NIM`, `Tanggal pinjam`) atau hasil hitungan (`Denda` → tanggung jawab `Peminjaman`).
  - Hasil 4 kartu: `Buku` (C: `–`), `Anggota` (C: `Peminjaman`), `Peminjaman` (C: `Anggota, Buku`), `Perpustakaan` (C: `Buku, Anggota, Peminjaman`).

---

### Modul 12 — Abstraksi Kelas, Relasi Asosiasi & Enkapsulasi
*Sumber: `PD12a`*

#### Abstraksi Kelas & Relasi Asosiasi
- **Abstraksi Kelas:** *"Ambil yang penting/sama, buang detail khas per objek."*
  - **Kontekstual terhadap sistem:** Class `Mahasiswa` di SIAKAD (`nim, nama, prodi, ipk`), di Klinik (`nama, tglLahir, golDarah, riwayat`), di Perpustakaan (`nim, nama, jumlahPinjaman`).
  - **Abstraksi sebagai Kontrak:** Pemakai cukup tahu *apa* yang bisa dilakukan (`setor()`, `tarik()`, `getSaldo()`), tidak perlu tahu *bagaimana* detail internalnya.
- **Relasi Asosiasi & Tabel Multiplicity:** Satu class memakai/menyimpan objek class lain (`Nasabah` `1` — *memiliki* — `1` `RekeningBank`).
  - `1` = tepat satu | `0..1` = nol atau satu | `*` = nol atau lebih | `1..*` = satu atau lebih.

#### Enkapsulasi, Access Modifier, Getter/Setter & Constructor Chaining
- **Bahaya "Kelas yang Bocor" (Atribut `public`):** Nilai invalid (`rek.saldo = -5000000`) bisa masuk langsung, aturan bisnis `tarik()` dilewati, dan identitas `nomor` bisa diubah.
- **Aturan Enkapsulasi:**
  - Semua **atribut data** → `private` (`-`).
  - **Konstanta bersama** → `public static final` (contoh: `public static final int SALDO_MINIMAL = 0;`, diakses via `RekeningBank.SALDO_MINIMAL`).
  - **Method antarmuka luar** → `public` (`+`); **method bantu internal** → `private` (`-`, mis. `private boolean cukup(int jumlah)`).
- **Getter & Setter Tervalidasi ("Pintu Resmi"):**
  - **Getter (`getNama()`, `isAktif()`):** hanya membaca dan me-`return` nilai tanpa mengubah state.
  - **Setter (`setNama(...)`, `setIpk(...)`):** wajib memvalidasi sebelum mengubah! Setter tanpa validasi (*Versi A*) sama saja dengan atribut `public`.
  - **Atribut Tanpa Setter:** Tidak semua atribut boleh punya setter!
    - *Read-only / Identitas:* `nomor` rekening atau `nim` mahasiswa hanya punya getter (diisi sekali lewat konstruktor).
    - *Berubah lewat transaksi:* `saldo` **tidak** diberi `setSaldo()`, melainkan hanya berubah lewat `setor()` dan `tarik()`.
- **Konstruktor Validasi & Constructor Chaining (`this(...)`):**
  *"Objek harus lahir dalam keadaan valid; satu aturan, satu tempat."*
  ```java
  public class RekeningBank {
      public static final int SALDO_MINIMAL = 0;
      private String nomor;
      private String nama = "(tanpa nama)";
      private int saldo;

      // Konstruktor default memanggil konstruktor 3 parameter
      public RekeningBank() {
          this("000", "BUDI", 0);
      }

      // Constructor chaining dengan this(...)
      public RekeningBank(String nomor, String nama) {
          this(nomor, nama, 0);
      }

      // Konstruktor utama: validasi + reuse setter
      public RekeningBank(String nomor, String nama, int saldoAwal) {
          this.nomor = nomor;
          setNama(nama); // reuse aturan validasi di satu tempat!
          this.saldo = (saldoAwal > 0) ? saldoAwal : SALDO_MINIMAL;
      }

      public void setNama(String nama) {
          if (nama != null && !nama.isBlank()) { // cek null dulu, lalu isBlank()!
              this.nama = nama;
          }
      }

      public boolean setor(int jumlah) {
          if (jumlah <= 0) return false;
          saldo += jumlah;
          return true;
      }

      public boolean tarik(int jumlah) {
          if (!cukup(jumlah)) return false;
          saldo -= jumlah;
          return true;
      }

      private boolean cukup(int jumlah) {
          return jumlah > 0 && jumlah <= saldo;
      }

      public String getNomor() { return nomor; }
      public String getNama()  { return nama; }
      public int getSaldo()    { return saldo; }
  }
  ```

---

### Modul 13 — Instansiasi, Referensi, Interaksi Objek & Sequence Diagram
*Sumber: `PD13a`*

- **Deklarasi vs Instansiasi (Java 2 Langkah):**
  - `Dokumen laporan;` → baru mendeklarasikan variabel referensi (belum ada objek; jika dipakai → compile error *"might not have been initialized"*).
  - `laporan = new Dokumen("Laporan", 12, 3);` → menginstansiasi objek di heap.
- **Referensi/Alias vs Salinan di Java:**
  - `Dokumen b = a;` **TIDAK** membuat objek baru! `a` dan `b` menunjuk **satu objek yang sama** (*alias*). Mengubah `b` otomatis mengubah `a`, dan `a == b` bernilai `true`.
  - Jika `c = new Dokumen("Laporan", 12, 3);`, maka `a == c` bernilai **`false`** karena `==` pada objek membandingkan **alamat memori**, bukan isi atribut.
  - Untuk membuat salinan objek terpisah di Java, buat **Copy Constructor**:
    ```java
    public Dokumen(Dokumen asal) {
        this.judul = asal.judul;
        this.jumlahHalaman = asal.jumlahHalaman;
        this.rangkap = asal.rangkap;
        this.tercetak = asal.tercetak;
    }
    // Pemakaian: Dokumen arsip = new Dokumen(laporan);
    ```
- **3 Cara Objek Mengenal Objek Lain:** (1) Sebagai **parameter** (`printerLab.cetak(laporan)`), (2) Sebagai **atribut** (`private MesinAC ac;`), (3) **Dibuat sendiri** di dalam method (`new BarangBeli(b, jml)`).
- **Balasan Pesan (`return`) & Prinsip Delegasi *Tell, Don't Ask*:**
  - **Jangan `println` di class model:** Method `boolean cetak(Dokumen dok)` sebaiknya me-`return true/false` agar `main()` yang memutuskan tampilan ke pengguna.
  - ***Tell, Don't Ask* (Suruh, Jangan Tanya):**
    - *Salah (Ask):* `Printer` memanggil `dok.getJumlahHalaman() * dok.getRangkap()` lalu `dok.setTercetak(true)` — jika aturan cetak berubah jadi bolak-balik, `Printer` ikut rusak.
    - *Benar (Tell):* `Printer` menyuruh `int butuh = dok.hitungLembar();` dan `dok.tandaiTercetak();`. `Dokumen` memegang sendiri logika datanya.
- **Sequence Diagram & Aturan Ketat Stereotipe BCE:**
  - Label objek **wajib memakai titik dua**: `printerLab : Printer`, `: Main`.
  - Pesan sinkron berlabel nama method valid (`cetak(dok)`), panah putus-putus balasan berlabel nilai return (`true`), percabangan memakai fragment `alt` dengan guard `[kondisi]`.
  - **Alur BCE:** `Actor` → `Boundary (: Main)` → `Control (printerLab : Printer)` → `Entity (laporan : Dokumen)`. **Aturan keras: Entity hanya boleh membalas ke Control**, tidak boleh membalas langsung ke Boundary/`Main`!

---

### Modul 14 — Array of Objects
*Sumber: `PD14`*

- **Mengapa Array of Objects?** Menggantikan *parallel arrays* yang rentan tidak sinkron. Berbeda dengan `int[]` yang langsung berisi angka `0`, **`new Barang[3]` baru membuat wadah 3 slot yang seluruhnya berisi `null`** (`null ≠ objek kosong`).
- **3 Langkah Fundamental:**
  ```java
  // 1. Deklarasi
  Barang[] daftar;
  // 2. Alokasi wadah array (seluruh slot masih null!)
  daftar = new Barang[3];
  // 3. Instansiasi SETIAP elemen dengan new
  daftar[0] = new Barang("B01", "Buku Tulis", 5000);
  daftar[1] = new Barang("B02", "Pensil 2B", 3000);
  // daftar[2] sengaja masih null
  ```
  *(Alternatif pengisian lain: constructor default `new Barang()` + setter, atau array initializer `{ new Barang(...), new Barang(...) }`)*.
- **Iterasi, *Defensive Programming*, Agregasi & *Linear Search*:**
  - Gunakan **Traditional `for`** jika butuh indeks (mengisi, mengganti, atau menukar slot); gunakan **Enhanced `for` (`for-each`)** untuk membaca laporan/agregasi tanpa indeks.
  - **Wajib cek `!= null` di sisi kiri `&&`** (*short-circuit*) pada array yang bisa terisi sebagian:
    ```java
    // 1. Agregasi Rata-rata (pembagi pakai jumlahItem, BUKAN daftar.length!)
    double total = 0;
    int jumlahItem = 0;
    for (Barang b : daftar) {
        if (b != null) {
            total += b.getHarga();
            jumlahItem++;
        }
    }
    double rata = (jumlahItem > 0) ? total / jumlahItem : 0;

    // 2. Linear Search (null-check wajib di kiri &&)
    Barang ketemu = null;
    for (Barang b : daftar) {
        if (b != null && b.getKodeBarang().equalsIgnoreCase("B02")) {
            ketemu = b;
            break;
        }
    }

    // 3. Mencari Nilai Maksimum (defensive saat array kosong)
    double maxSubtotal = -1;
    ItemTransaksi itemTertinggi = null;
    for (ItemTransaksi item : keranjang) {
        if (item != null && item.hitungSubtotal() > maxSubtotal) {
            maxSubtotal = item.hitungSubtotal();
            itemTertinggi = item;
        }
    }
    if (itemTertinggi != null) {
        System.out.println("Termahal: " + itemTertinggi.getBarang().getNamaBarang());
    }
    ```

---

## 3. Jebakan Umum (*Common Pitfalls*) & *Edge Cases* Ujian

Bagian ini merangkum kesalahan yang **paling sering menjebak** di soal analisis output, *error analysis*, dan penulisan kode UAS.

### A. Tipe Data, Operator & Casting
| Jebakan | Kode / Kasus Salah | Perbaikan Benar & Penjelasan |
| :--- | :--- | :--- |
| **Pembagian `int`** | `double h = 7 / 2;` → `3.0`<br>`(9 / 5) * C + 32` → `1 * C + 32`<br>`4 / 3 * Math.PI * r*r*r` | `double h = (double) 7 / 2;` (`3.5`)<br>`(9.0 / 5) * C + 32`<br>`4.0 / 3 * Math.PI * r * r * r` |
| **Silent Overflow (`int`)** | `int f = 1;` untuk `13!` (`1932053504`, tidak error!) | Gunakan `long f = 1L;` (muat s.d. `20!`), `int` maksimal `2.147.483.647`. |
| **Narrowing tanpa cast / Truncation** | `int n = 3.99;` (compile error)<br>`int n = (int) 3.99;` (dikira jadi `4`) | `(int) 3.99` bernilai `3` (desimal **dipotong**, bukan dibulatkan!). |
| **Prioritas Operator** | `double rata = a + b / 2.0;` | `double rata = (a + b) / 2.0;` (`/` lebih tinggi dari `+`). |
| **Pembulatan Terbalik (`PD03b`)** | `floor(durasiJam)` untuk tarif parkir progresif | Pakai `Math.ceil(durasiJam)` — bug pembulatan **sering lolos** bila hanya diuji angka bulat! |

### B. Percabangan, Logika Boolean & `Scanner`
| Jebakan | Kode / Kasus Salah | Perbaikan Benar & Penjelasan |
| :--- | :--- | :--- |
| **`String` pakai `==`** | `if (pass == "admin")` | `if (pass.equals("admin"))` atau `.equalsIgnoreCase(...)`. `==` membandingkan alamat memori! |
| **`Scanner` Newline Trap** | `int n = sc.nextInt();`<br>`String s = sc.nextLine();` (terlewat!) | Tambahkan `sc.nextLine();` untuk membuang sisa karakter `\n` setelah `nextInt()`/`nextDouble()`. |
| **Urutan `if-else if` Terbalik** | `if (nilai >= 60) "C" else if (nilai >= 80) "A"` | Taruh syarat tertinggi/tersempit dulu (`>= 80` baru `>= 60`), agar tidak *unreachable*. |
| **"Tong Sampah `else`"** | Input `-50` atau `150` masuk cabang `else` jadi `"C"` | Pasang **Guard Clause** di paling awal: `if (nilai < 0 \|\| nilai > 100) ...`. |
| **Negasi De Morgan** | `!(a > 5 && b == 1)` diubah jadi `!a > 5 && b != 1` | Balik **semua** operator: `a <= 5 \|\| b != 1` (`&&` ↔ `\|\|`, `>` ↔ `<=`). |
| **Lupa `break` di `switch`** | `case 1: x = 10; case 2: x = 20;` | Tambah `break;` (jika tidak, terjadi *fall-through*!). Hati-hati: `break;` di dalam `case 1 -> { ... }` di dalam loop akan **keluar dari loop luar**! |

### C. Perulangan & Array
- **Lupa titik koma `;` pada `do-while`:** `} while (pilihan != 0);` — tanda `;` wajib ada.
- ***Off-by-one* pada batas array:** Indeks valid adalah `0` s.d. `arr.length - 1`. Menulis `i <= arr.length` memicu `ArrayIndexOutOfBoundsException`.
- **Iterasi array penuh vs terisi sebagian (`PD07b`, `PD10b`):** Gunakan `i < jumlahTransaksi`, **bukan** `i < platNomor.length` agar elemen sisa yang masih `null`/`0` tidak ikut diproses.
- **Lupa reset atau inisialisasi akumulator:** Akumulator penjumlahan mulai dari `0`, perkalian dari `1`, pencari nilai maks mulai dari elemen pertama atau `-1` (dengan cek `!= null`).
- **Jagged Array 2D:** Kolom dalam loop dalam wajib pakai `arr[b].length`, bukan `arr[0].length`.

### D. Method & Rekursif
- **Mengira `int` berubah lewat method (*Pass-by-Value*):**
  ```java
  static void ubah(int n, int[] arr) {
      n = 99;       // HANYA mengubah salinan lokal di stack frame!
      arr[0] = 99;  // MENGUBAH elemen array asli di heap!
  }
  ```
- **Rekursif tanpa *base case* / tidak mendekati *base case*:** Memanggil `faktorial(n)` alih-alih `faktorial(n - 1)` → **`StackOverflowError`**.
- **Salah posisi cetak pada rekursif (`PD10b`):**
  - Cetak **sebelum** panggilan rekursif (**fase turun**) → urutan **terbalik** (`3, 2, 1`).
  - Cetak **setelah** panggilan rekursif (**fase naik**) → urutan **menaik** (`1, 2, 3`).
- **Rekursi linear untuk `n` raksasa:** Memanggil `biayaJamRek(1, 50000)` menumpuk 50.000 *stack frame* → `StackOverflowError`. Gunakan iterasi atau rumus langsung.

### E. OOP, Enkapsulasi, Interaksi Objek & Array of Objects
1. **Lupa `new` pada objek tunggal atau elemen array:**
   - `Mahasiswa m; m.info();` → compile error (*might not have been initialized*) atau `NullPointerException` jika `m = null;`.
   - `Barang[] b = new Barang[5]; b[0].setNama("X");` → **`NullPointerException`**! `new Barang[5]` baru membuat wadah isi `null`; wajib `b[0] = new Barang();` dulu.
2. **Urutan `&&` terbalik saat null-check:**
   - **SALAH:** `if (b.getKode().equals("A") && b != null)` → tetap *crash* `NullPointerException`.
   - **BENAR:** `if (b != null && b.getKode().equals("A"))` (cek `!= null` **wajib** di kiri).
3. **Rata-rata pada Array of Objects dibagi `.length`:** Jika kapasitas `10` tapi baru terisi `3` objek (`7` slot `null`), membagi dengan `daftar.length` menghasilkan rata-rata salah. Gunakan penghitung `jumlahItem` dan cek `jumlahItem > 0`.
4. **Lupa mengosongkan slot saat menghapus item array (`PD11c`):** Setelah menggeser elemen ke kiri dan `jumlahItem--`, wajib `keranjang[jumlahItem] = null;`.
5. **Shadowing tanpa `this`:** `Segitiga(int alas, int tinggi) { alas = alas; }` → atribut objek tetap `0`! Wajib `this.alas = alas;`.
6. **Menulis `void` pada konstruktor:** `public void Segitiga()` dianggap **method biasa**, bukan konstruktor, sehingga tidak dipanggil oleh `new`.
7. **Konstruktor default hilang:** Begitu Anda menulis `Rekening(String no, ...)`, pemanggilan `new Rekening()` tanpa argumen akan **compile error** kecuali konstruktor tanpa parameter ditulis eksplisit.
8. **Enkapsulasi Bocor & Setter Salah Kaprah:**
   - Memberikan `setSaldo()` pada `RekeningBank` atau `setNim()` pada `Mahasiswa` melanggar aturan bisnis/read-only.
   - Setter tanpa `if` validasi sama saja dengan `public`.
   - Menulis `!nama.isBlank()` tanpa `nama != null &&` bisa memicu `NullPointerException` saat argumen `null`.
9. **Alias Tak Disengaja (`PD13a`):** `Dokumen b = a;` membuat `a` dan `b` menunjuk **objek yang sama**. Mengubah `b` ikut mengubah `a`. Gunakan *copy constructor* `new Dokumen(a)` bila butuh objek terpisah.
10. **Melanggar *Tell, Don't Ask* & Mengabaikan Return (`PD13a`):** Mengurangi `getSisaKertas()` di `main()` tidak mengubah atribut `sisaKertas` di dalam `Printer`. Dan memanggil `printer.cetak(dok);` tanpa mengecek nilai balik `boolean`-nya membuat pesan sukses/gagal salah.

### F. Desain Kartu CRC & UML / Sequence Diagram
- **4 Kesalahan Kartu CRC (`PD11d`):** (1) *God class* (satu kelas memborong semua tugas), (2) Kelas pasif tanpa perilaku (cuma getter/setter), (3) Nama kelas pakai kata kerja (mis. `Meminjam` — harus kata benda `Peminjaman`), (4) Terlalu banyak kolaborator (*high coupling*).
- **4 Kesalahan Sequence Diagram (`PD13a`):** (1) Nama objek tanpa titik dua (`Printer` → harus `: Printer` atau `p : Printer`), (2) Pesan ditulis kalimat bebas bukan nama method (`hitung lembar` → `hitungLembar()`), (3) Panah balasan tanpa label nilai return, (4) **Entity membalas langsung ke Boundary (`: Main`)** — seharusnya Entity hanya membalas ke **Control**!

---

## 4. Cheat Sheet Cepat

### A. Tipe Data, Default Atribut & Format `printf`
| Tipe | Default Atribut Class | Format `printf` | Keterangan |
| :--- | :---: | :--- | :--- |
| `int` / `long` | `0` / `0L` | `%d` | Bilangan bulat (`long` pakai akhiran `L`) |
| `float` / `double` | `0.0f` / `0.0` | `%f`, `%.2f`, `%,.2f` | `%.2f` = 2 desimal (dibulatkan); `%,.2f` = + pemisah ribuan |
| `boolean` | `false` | `%b` | Hanya `true` / `false` |
| `char` | `'\u0000'` | `%c` | Petik tunggal `'A'` |
| `String` / Objek | `null` | `%s`, `%-10s` | `%-10s` = rata kiri lebar 10 karakter; `%n` = newline |

*(Catatan: variabel **lokal** di dalam method **tidak** punya nilai default dan wajib diinisialisasi sebelum dibaca!)*

### B. Hukum De Morgan & Short-Circuit
- `!(A && B)` $\equiv$ `!A || !B` *(jika A false pada `A && B`, B tidak dievaluasi)*
- `!(A || B)` $\equiv$ `!A && !B` *(jika A true pada `A || B`, B tidak dievaluasi)*

### C. Method Bawaan Java yang Sering Keluar
- **`Scanner` (`java.util.Scanner`):** `nextInt()`, `nextDouble()`, `next()` (1 kata), `nextLine()` (1 baris; panggil pembuang newline setelah `nextInt()`).
- **`String`:** `.length()`, `.charAt(i)`, `.equals(s)`, `.equalsIgnoreCase(s)`, `.isEmpty()` (`""`), `.isBlank()` (`""` & `"   "`), `.replace(',', '.')`, `String.format("%,d", nilai)`.
- **`Math` (`java.lang.Math`):** `Math.PI`, `Math.sqrt(x)`, `Math.pow(a, b)`, `Math.max(a, b)`, `Math.min(a, b)`, `Math.ceil(x)` (bulat atas), `Math.floor(x)` (bulat bawah).
- **Array:** `arr.length` (tanpa `()`), `arr2D[baris].length`.

### D. Notasi UML Class Diagram & Sequence Diagram (BCE)
- **Class Diagram:** `+` `public` | `-` `private` | `#` `protected` | `~` *package* | `{readOnly}` = `final`.  
  Multiplicity: `1` (tepat satu), `0..1` (nol/satu), `*` (nol/lebih), `1..*` (satu/lebih).
- **Sequence Diagram (BCE):** `Actor` → `Boundary (: Main)` → `Control` → `Entity`. Entity **hanya** membalas ke Control.

### E. Kumpulan Pola Kode Dasar Siap Pakai
```java
// 1. Guard Clause + Sentinel Loop (Do-While Menu)
int pilih;
do {
    pilih = sc.nextInt();
    if (pilih == 0) break;
    if (pilih < 1 || pilih > 3) { System.out.println("Invalid"); continue; }
    // proses pilihan valid
} while (pilih != 0);

// 2. Hapus Elemen Array of Objects (Geser Kiri + Null-kan Ekor)
for (int i = idxHapus; i < jumlahItem - 1; i++) {
    daftar[i] = daftar[i + 1];
}
jumlahItem--;
daftar[jumlahItem] = null;

// 3. Constructor Chaining & Setter Tervalidasi
public Produk(String kode, double harga) {
    this(kode, "Tanpa Nama", harga);
}
public Produk(String kode, String nama, double harga) {
    this.kode = kode;
    setNama(nama);
    setHarga(harga);
}

// 4. Copy Constructor (Membuat Salinan Objek Terpisah)
public Produk(Produk asal) {
    this.kode = asal.kode;
    this.nama = asal.nama;
    this.harga = asal.harga;
}
```

---

## 5. Latihan Soal Prediksi UAS (Kunci & Pembahasan)

> **Petunjuk:** Cobalah *tracing* atau tulis kode sendiri terlebih dahulu sebelum membuka bagian **Kunci Jawaban & Pembahasan** di bawah setiap soal.

---

### Soal 1 — Analisis Output (*Tracing*): Tipe Data, *Short-Circuit*, De Morgan & *Switch Fall-Through*

Tentukan output persis dari program Java berikut ini!

```java
public class Soal1 {
    public static void main(String[] args) {
        int a = 7, b = 2;
        double x = a / b;
        double y = (double) a / b;
        int[] arr = null;

        boolean ok = (arr != null && arr.length > 0) || !(x > 3.0 || y < 3.5);
        int skor = (y > x) ? 2 : 1;

        String hasil = "";
        switch (skor) {
            case 1:
                hasil += "A";
            case 2:
                hasil += "B";
            case 3:
                hasil += "C";
                break;
            default:
                hasil += "D";
        }

        System.out.println("x=" + x + ", y=" + y + ", ok=" + ok + ", hasil=" + hasil);
    }
}
```

<details>
<summary><strong>Kunci Jawaban & Pembahasan Soal 1</strong></summary>

**Output Persis:**
```text
x=3.0, y=3.5, ok=true, hasil=BC
```

**Penelusuran Langkah demi Langkah:**
1. `int a = 7, b = 2;`
2. `double x = a / b;` → Kedua operand bertipe `int`, sehingga `7 / 2` dihitung sebagai pembagian integer (`3`), lalu mengalami *widening* ke `double` menjadi **`3.0`**.
3. `double y = (double) a / b;` → `a` di-cast menjadi `7.0` sebelum dibagi `2`, menghasilkan **`3.5`**.
4. Evaluasi `ok`:
   - Sisi kiri `||`: `(arr != null && arr.length > 0)`. Karena `arr == null`, ekspresi kiri `arr != null` bernilai `false`. Berkat ***short-circuit evaluation*** `&&`, `arr.length > 0` **tidak dievaluasi** sehingga aman dari `NullPointerException`. Hasil sisi kiri = `false`.
   - Sisi kanan `||`: `!(x > 3.0 || y < 3.5)`. Dengan Hukum De Morgan menjadi `(x <= 3.0 && y >= 3.5)` → `(3.0 <= 3.0 && 3.5 >= 3.5)` → `true && true` = **`true`**.
   - `false || true` = **`true`**.
5. `int skor = (y > x) ? 2 : 1;` → `3.5 > 3.0` bernilai `true`, sehingga `skor = 2`.
6. `switch (skor)` masuk ke `case 2:`:
   - `hasil += "B"` → `hasil = "B"`.
   - **Jebakan *Fall-Through*:** `case 2` tidak punya `break;`, sehingga eksekusi tembus ke `case 3`: `hasil += "C"` → `hasil = "BC"`, barulah berhenti di `break;`.

</details>

---

### Soal 2 — Analisis Output (*Tracing*): *Pass-by-Value* Primitif vs Array & Rekursif Fase Turun/Naik

Tentukan output persis yang dicetak oleh program berikut, lengkap dengan jejak *call stack* method `rekursi(3)`!

```java
public class Soal2 {
    static void proses(int n, int[] data) {
        n = n + 10;
        data[0] = data[0] + n;
        data[1] = data[1] * 2;
    }

    static int rekursi(int k) {
        if (k <= 1) {
            System.out.print("B");
            return 1;
        }
        System.out.print(k);
        int h = k + rekursi(k - 1);
        System.out.print("[" + h + "]");
        return h;
    }

    public static void main(String[] args) {
        int angka = 5;
        int[] arr = {3, 4};
        proses(angka, arr);
        System.out.println(angka + " " + arr[0] + " " + arr[1]);
        int total = rekursi(3);
        System.out.println(" Total=" + total);
    }
}
```

<details>
<summary><strong>Kunci Jawaban & Pembahasan Soal 2</strong></summary>

**Output Persis:**
```text
5 18 8
32B[3][6] Total=6
```

**Penelusuran Langkah demi Langkah:**
1. **Pemanggilan `proses(angka, arr)`:**
   - `angka` (`5`) dikirim *by value* ke parameter lokal `n`. Di dalam method, `n` menjadi `5 + 10 = 15`, namun variabel `angka` di `main()` **tetap `5`**.
   - `arr` dikirim sebagai salinan referensi ke array yang sama `{3, 4}`:
     - `data[0] = 3 + 15 = 18`
     - `data[1] = 4 * 2 = 8`
   - Baris 1 mencetak: `5 18 8`.
2. **Tabel Jejak Rekursi `rekursi(3)`:**
   - **Fase Turun (sebelum pemanggilan rekursif):**
     - `rekursi(3)`: `3 <= 1` false → cetak `3` → tunggu `3 + rekursi(2)`
     - `rekursi(2)`: `2 <= 1` false → cetak `2` → tunggu `2 + rekursi(1)`
     - `rekursi(1)`: `1 <= 1` true (*base case*) → cetak `B` → return `1`
   - **Fase Naik (setelah pemanggilan rekursif kembali):**
     - Kembali ke `rekursi(2)`: `h = 2 + 1 = 3` → cetak `[3]` → return `3`
     - Kembali ke `rekursi(3)`: `h = 3 + 3 = 6` → cetak `[6]` → return `6`
   - Di `main()`, `total = 6`, lalu mencetak ` Total=6`.
   - Gabungan baris 2: `32B[3][6] Total=6`.

</details>

---

### Soal 3 — Analisis Output (*Tracing*): OOP Alias/Referensi, Enkapsulasi & Constructor Chaining

Perhatikan kode dua class berikut. Tentukan output persis yang tercetak!

```java
class AkunDompet {
    private String pemilik;
    private int saldo;

    public AkunDompet(String pemilik) {
        this(pemilik, 5000);
    }

    public AkunDompet(String pemilik, int saldoAwal) {
        setPemilik(pemilik);
        this.saldo = (saldoAwal >= 0) ? saldoAwal : 0;
    }

    public void setPemilik(String pemilik) {
        if (pemilik != null && !pemilik.isBlank()) {
            this.pemilik = pemilik;
        } else if (this.pemilik == null) {
            this.pemilik = "Anonim";
        }
    }

    public boolean topUp(int jml) {
        if (jml <= 0) return false;
        saldo += jml;
        return true;
    }

    public boolean bayar(int jml) {
        if (jml <= 0 || jml > saldo) return false;
        saldo -= jml;
        return true;
    }

    public String getPemilik() { return pemilik; }
    public int getSaldo() { return saldo; }
}

public class Soal3 {
    public static void main(String[] args) {
        AkunDompet a = new AkunDompet("Rina");
        AkunDompet b = a;
        AkunDompet c = new AkunDompet("   ", -2000);

        b.topUp(3000);
        boolean t1 = a.bayar(10000);
        boolean t2 = a.bayar(2500);
        c.setPemilik("Budi");

        System.out.println(a.getPemilik() + ":" + a.getSaldo() + " " + t1 + " " + t2);
        System.out.println(c.getPemilik() + ":" + c.getSaldo());
        System.out.println((a == b) + " " + (a == c));
    }
}
```

<details>
<summary><strong>Kunci Jawaban & Pembahasan Soal 3</strong></summary>

**Output Persis:**
```text
Rina:5500 false true
Budi:0
true false
```

**Penelusuran *State* Objek:**
1. `AkunDompet a = new AkunDompet("Rina");` → Memanggil konstruktor 1 parameter → `this("Rina", 5000)` → Objek #1 tercipta dengan `pemilik = "Rina"`, `saldo = 5000`.
2. `AkunDompet b = a;` → **Alias!** `b` menunjuk ke **Objek #1** yang sama dengan `a` (tidak ada `new`).
3. `AkunDompet c = new AkunDompet("   ", -2000);` → `"   ".isBlank()` bernilai `true`, sehingga masuk `else if (this.pemilik == null)` → `pemilik = "Anonim"`. `saldoAwal = -2000` ditolak ternary → `saldo = 0`. (Objek #2).
4. `b.topUp(3000);` → Menambah saldo Objek #1: `5000 + 3000 = 8000`.
5. `boolean t1 = a.bayar(10000);` → `10000 > 8000` → gagal, return **`false`**, saldo Objek #1 tetap `8000`.
6. `boolean t2 = a.bayar(2500);` → `2500 <= 8000` → berhasil, saldo Objek #1 menjadi `8000 - 2500 = 5500`, return **`true`**.
7. `c.setPemilik("Budi");` → Valid (`!isBlank()`), pemilik Objek #2 berubah menjadi `"Budi"`, saldo tetap `0`.
8. `a == b` membandingkan alamat referensi (sama-sama Objek #1) → **`true`**; `a == c` (Objek #1 vs Objek #2) → **`false`**.

</details>

---

### Soal 4 — Studi Kasus Program Singkat: Enkapsulasi, Interaksi Objek & *Tell, Don't Ask*

Sebuah sistem gerbang tol elektronik terdiri atas dua class: `KartuTol` dan `GerbangTol`.
- Setiap `KartuTol` memiliki nomor kartu (`String`, tetap/tidak boleh diubah setelah dibuat) dan saldo (`int`, minimal `0`). Kartu dapat diisi ulang (`isiSaldo`) dan dipotong saldonya (`potongSaldo`) hanya jika nominal valid (`> 0`) dan saldo mencukupi.
- `GerbangTol` memiliki nama gerbang (`String`) dan method `prosesMasuk(KartuTol kartu, int tarif)` yang mengembalikan `boolean` (`true` jika berhasil melewati gerbang, `false` jika kartu `null`, tarif tidak valid, atau saldo kurang).

**Pertanyaan:**
1. Atribut mana yang **tidak boleh** diberi method *setter*, dan mengapa?
2. Tuliskan kode Java lengkap untuk `KartuTol`, `GerbangTol`, dan method `main` yang menguji 1 transaksi berhasil dan 1 transaksi gagal dengan menerapkan enkapsulasi serta prinsip ***Tell, Don't Ask***!

<details>
<summary><strong>Kunci Jawaban & Pembahasan Soal 4</strong></summary>

**1. Analisis Setter (Enkapsulasi):**
- **`nomorKartu` tidak boleh punya setter** karena merupakan identitas kartu (*read-only* setelah inisialisasi di konstruktor).
- **`saldo` tidak boleh punya `setSaldo()`** karena perubahan saldo harus melewati aturan bisnis resmi (`isiSaldo()` dan `potongSaldo()`), bukan ditimpa langsung dari luar.

**2. Implementasi Kode Java:**
```java
class KartuTol {
    public static final int TARIF_DASAR = 10000;
    private final String nomorKartu;
    private int saldo;

    public KartuTol(String nomorKartu, int saldoAwal) {
        this.nomorKartu = nomorKartu;
        this.saldo = (saldoAwal > 0) ? saldoAwal : 0;
    }

    public void isiSaldo(int nominal) {
        if (nominal > 0) {
            saldo += nominal;
        }
    }

    // Tell, Don't Ask: KartuTol sendiri yang mengecek & memotong saldonya
    public boolean potongSaldo(int biaya) {
        if (biaya > 0 && biaya <= saldo) {
            saldo -= biaya;
            return true;
        }
        return false;
    }

    public String getNomorKartu() { return nomorKartu; }
    public int getSaldo() { return saldo; }
}

class GerbangTol {
    private String namaGerbang;

    public GerbangTol(String namaGerbang) {
        this.namaGerbang = namaGerbang;
    }

    public boolean prosesMasuk(KartuTol kartu, int tarif) {
        if (kartu == null || tarif <= 0) return false;
        return kartu.potongSaldo(tarif); // Delegasi perintah ke KartuTol
    }

    public String getNamaGerbang() { return namaGerbang; }
}

public class Soal4 {
    public static void main(String[] args) {
        KartuTol k1 = new KartuTol("KT-01", 25000);
        GerbangTol g1 = new GerbangTol("Singosari");

        System.out.println("Lewat 1: " + g1.prosesMasuk(k1, 15000) + ", Sisa: " + k1.getSaldo());
        System.out.println("Lewat 2: " + g1.prosesMasuk(k1, 15000) + ", Sisa: " + k1.getSaldo());
    }
}
```
**Output Pengujian:**
```text
Lewat 1: true, Sisa: 10000
Lewat 2: false, Sisa: 10000
```
*Poin Kunci Penilaian:* `GerbangTol` **tidak** memanggil `kartu.getSaldo()` lalu menghitung sendiri; melainkan langsung **menyuruh** `kartu.potongSaldo(tarif)` (*Tell, Don't Ask*) dan mengembalikan status `boolean` ke `main()`.

</details>

---

### Soal 5 — Studi Kasus Program Singkat: Array of Objects & *Defensive Programming*

Disediakan class `Produk` dengan atribut `private` (`kode`, `nama`, `harga`) serta konstruktor dan getter (`getKode()`, `getNama()`, `getHarga()`). Di `main()`, tersedia array `Produk[] katalog = new Produk[10];` yang **baru terisi sebagian** (sebagian slot bernilai `null`).

Buatlah **4 method `static`** beserta contoh pemanggilannya di `main()`:
1. `tambahProduk(Produk[] katalog, Produk p)`: mengisi slot `null` pertama yang tersedia; return `false` jika `p == null` atau katalog sudah penuh.
2. `hitungRataHarga(Produk[] katalog)`: menghitung rata-rata harga hanya untuk produk yang tidak `null` (mengembalikan `0` jika seluruh slot masih `null`).
3. `cariTermahal(Produk[] katalog)`: mengembalikan objek `Produk` dengan harga tertinggi (`null` jika katalog kosong).
4. `cariKode(Produk[] katalog, String kode)`: melakukan *linear search* tidak sensitif huruf besar/kecil (`equalsIgnoreCase`) yang aman dari `NullPointerException`.

<details>
<summary><strong>Kunci Jawaban & Pembahasan Soal 5</strong></summary>

```java
class Produk {
    private String kode;
    private String nama;
    private double harga;

    public Produk(String kode, String nama, double harga) {
        this.kode = kode;
        this.nama = nama;
        this.harga = (harga > 0) ? harga : 0;
    }

    public String getKode() { return kode; }
    public String getNama() { return nama; }
    public double getHarga() { return harga; }
}

public class Soal5 {
    static boolean tambahProduk(Produk[] katalog, Produk p) {
        if (p == null) return false;
        for (int i = 0; i < katalog.length; i++) {
            if (katalog[i] == null) {
                katalog[i] = p;
                return true;
            }
        }
        return false; // katalog penuh
    }

    static double hitungRataHarga(Produk[] katalog) {
        double total = 0;
        int jumlah = 0;
        for (Produk p : katalog) {
            if (p != null) {
                total += p.getHarga();
                jumlah++;
            }
        }
        return (jumlah > 0) ? total / jumlah : 0; // pembagi jumlah, BUKAN katalog.length!
    }

    static Produk cariTermahal(Produk[] katalog) {
        Produk max = null;
        for (Produk p : katalog) {
            if (p != null && (max == null || p.getHarga() > max.getHarga())) {
                max = p;
            }
        }
        return max;
    }

    static Produk cariKode(Produk[] katalog, String kode) {
        if (kode == null) return null;
        for (Produk p : katalog) {
            if (p != null && p.getKode().equalsIgnoreCase(kode)) {
                return p;
            }
        }
        return null;
    }

    public static void main(String[] args) {
        Produk[] katalog = new Produk[10];
        tambahProduk(katalog, new Produk("P01", "Buku", 15000));
        tambahProduk(katalog, new Produk("P02", "Pulpen", 5000));
        tambahProduk(katalog, new Produk("P03", "Tas", 85000));

        System.out.printf("Rata-rata: %.2f%n", hitungRataHarga(katalog));
        Produk mahal = cariTermahal(katalog);
        if (mahal != null) System.out.println("Termahal: " + mahal.getNama());

        Produk ketemu = cariKode(katalog, "p02");
        if (ketemu != null) System.out.println("Cari p02: " + ketemu.getNama());
    }
}
```

**Penjelasan *Edge Cases* yang Terjaga:**
- **Slot `null`:** Seluruh method melakukan `if (p != null)` sebelum memanggil getter `p` (*short-circuit* di sebelah kiri `&&`).
- **Pembagi Rata-Rata:** Menggunakan `jumlah` item yang terisi (`3`), bukan `katalog.length` (`10`), serta menjaga pembagian nol (`jumlah > 0`).
- **Array Kosong:** `cariTermahal()` dan `cariKode()` mengembalikan `null` jika tidak ada data; di `main()` wajib dicek `!= null` sebelum memanggil `.getNama()`.

</details>

---

## 6. Rangkuman Khusus Teori (Tanpa Koding — Siap Hafal UAS)

Bagian ini merangkum **konsep, definisi, perbedaan istilah, dan prinsip teoretis** dari seluruh materi `PD01a` s.d. `PD14` tanpa potongan kode panjang—dirancang khusus untuk menjawab soal teori/pilihan ganda UAS.

---

### 6.1 Fondasi, Computational Thinking, IPO, Edge Case, Algoritma & Jenis Error
*(Sumber: `PD01ab`, `PD02a`, `PD02b`, `PD03a`, `PD03b`, `PD08`)*

- **Mengapa Pemrograman Ada:** Menjembatani **dunia manusia** (ambigu, berbasis konteks) ke **dunia komputer** (kepastian, logika biner `0`/`1`, eksekusi mekanis tanpa ambiguitas). Bahasa tingkat tinggi mempermudah manusia berpikir logika, lalu diterjemahkan oleh *compiler*/*interpreter*.
- **4 Pilar *Computational Thinking* (CT):**
  1. **Dekomposisi (*Decomposition*):** Memecah masalah kompleks menjadi sub-masalah kecil.
  2. **Pengenalan Pola (*Pattern Recognition*):** Menemukan kesamaan/pola berulang untuk memakai ulang solusi.
  3. **Abstraksi (*Abstraction*):** Fokus pada informasi relevan dan mengabaikan detail yang tidak perlu.
  4. **Desain Algoritma (*Algorithm Design*):** Menyusun langkah logis berurutan sebagai solusi.
- **3 Struktur Kontrol Dasar Pembentuk Algoritma:** *Sequence* (runtutan berurutan), *Selection* (percabangan kondisi), dan *Iteration* (perulangan).
- **4 Tahap *Problem Solving*:** Analisis Masalah → Perancangan Logika → Implementasi → Pengujian & Evaluasi.
- **Klasifikasi Data & Tabel IPO:**
  - **Input:** Data masukan awal yang diketahui pengguna/lingkungan.
  - **Intermediate (Data Antara):** Hasil hitung sementara yang dipakai langkah berikutnya — **wajib ditulis di kolom PROSES**, **bukan** di kolom INPUT atau OUTPUT.
  - **Output:** Hasil akhir yang dijanjikan soal.
- **Prakondisi vs Pascakondisi:**
  - **Prakondisi (*Precondition*):** Syarat yang **harus benar sebelum** proses berjalan (menentukan domain sah input; pelanggaran = *input invalid*).
  - **Pascakondisi (*Postcondition*):** Kondisi yang **dijamin benar setelah** proses selesai (alat verifikasi *desk checking*).
- **3 Kategori Kasus Uji (*Edge Case*):**
  - **Normal:** Input wajar di dalam domain sah, jauh dari ambang batas.
  - **Batas (*Boundary*):** Input tepat di ambang aturan atau **±1 satuan** dari ambang (mis. ambang ≥ 500.000 → uji `500.000` dan `499.999`). Paling ampuh menangkap *bug off-by-one* atau salah pembulatan (`floor` vs `ceil`).
  - **Invalid:** Input yang melanggar prakondisi (negatif, di luar rentang, atau salah tipe data).
- **6 Ciri Algoritma yang Baik:** *Finiteness* (pasti berhenti), *Definiteness* (jelas & tidak ambigu), *Input* (≥ 0), *Output* (≥ 1), *Effectiveness* (langkah dasar dapat dieksekusi), *Generality* (berlaku umum untuk sekelompok masalah).
- **Notasi Algoritma:**
  - **Pseudocode:** Berbasis teks, huruf besar untuk kata kunci, `←` untuk penugasan, bebas sintaks bahasa tertentu (tidak bisa langsung dikompilasi).
  - **Flowchart:** Berbasis 5 simbol baku: **Oval/Terminator** (Mulai/Selesai), **Jajar Genjang** (Input/Output), **Persegi Panjang** (Proses — 1 kotak 1 aksi), **Belah Ketupat/Diamond** (Keputusan pertanyaan Ya/Tidak — cabang wajib berlabel `Ya`/`Tidak`), **Panah** (Garis alur, dibaca atas→bawah, kiri→kanan).
- **Verifikasi Manual:** *Trace Table* (mencatat nilai variabel setelah tiap langkah untuk mendeteksi *off-by-one*, *infinite loop*, salah urutan *update*, atau variabel belum diinisialisasi) dan *Desk Checking* (menguji skenario Normal, Batas, Invalid di atas kertas).
- **3 Jenis Error (`PD08`):**
  1. **Syntax Error:** Pelanggaran tata bahasa; terdeteksi *compiler*, program tidak dapat dikompilasi/dijalankan.
  2. **Runtime Error:** Lolos kompilasi, tetapi *crash* saat berjalan (mis. pembagian nol, `NullPointerException`, `ArrayIndexOutOfBoundsException`, `StackOverflowError`).
  3. **Logic Error:** Program berjalan tanpa pesan error, tetapi hasilnya keliru (mis. salah prioritas operator, `floor` alih-alih `ceil`, *silent overflow*).
- **Code Styling (`PD08`):** Komentar yang baik menjelaskan **mengapa (*why*)**, bukan **apa (*what*)**; hindari ***magic number*** (nilai angka literal tanpa makna) dengan menggantinya menjadi konstanta `final`.

---

### 6.2 Teori Dasar Java, Tipe Data, Kontrol Alur & Array
*(Sumber: `PD04a`, `PD04b`, `PD05a`, `PD05b`, `PD06a`, `PD06b`, `PD07a`, `PD07b`)*

- **Variabel vs Konstanta:** Variabel adalah lokasi memori bernama & bertipe yang nilainya dapat berubah; konstanta memakai `final` sehingga nilainya **tidak dapat diubah** setelah diinisialisasi.
- **Deklarasi vs Inisialisasi:** Deklarasi = memesan tempat (nama + tipe); Inisialisasi = memberi nilai awal. Variabel **lokal** wajib diinisialisasi sebelum dibaca (compiler error bila kosong), sedangkan **atribut class** otomatis diberi nilai default (`0`, `0.0`, `false`, `null`).
- **Tipe Primitif vs Tipe Referensi/Objek:**
  - Primitif (`int`, `long`, `float`, `double`, `char`, `boolean`) memiliki ukuran memori tetap dan menyimpan **nilai langsung**.
  - Objek (seperti `String` atau class buatan sendiri) menyimpan **referensi (alamat memori)** ke objek di *heap*.
- **Widening vs Narrowing Casting:** *Widening* (`int` → `double`) dilakukan otomatis dan aman; *Narrowing* (`double` → `int`) wajib cast eksplisit dan **memotong (*truncate*) bagian desimal**, bukan membulatkan.
- **Truncation vs Silent Overflow:**
  - *Truncation:* Pembagian dua bilangan `int` (`7 / 2 = 3`, `9 / 5 = 1`) membuang pecahan sebelum ditampung ke `double`.
  - *Silent Overflow:* Nilai melampaui kapasitas tipe (`int` maks `2.147.483.647`, mis. `13!`) berputar (*wrap-around*) ke nilai salah/negatif secara diam-diam tanpa crash.
- **Perbandingan `String` (`==` vs `.equals()`):** Pada `String` (dan objek umum), `==` membandingkan **alamat memori**, bukan isi teks. Membandingkan isi teks wajib menggunakan `.equals()` atau `.equalsIgnoreCase()`.
- **Short-Circuit Evaluation & Hukum De Morgan:**
  - Pada `A && B`, jika `A` bernilai `false`, `B` **tidak dievaluasi** (berguna untuk menaruh pengecekan `!= null` di kiri). Pada `A || B`, jika `A` bernilai `true`, `B` tidak dievaluasi.
  - Hukum De Morgan: `!(A && B) ≡ !A || !B` dan `!(A || B) ≡ !A && !B` (operator relasi ikut berbalik: `≥ ↔ <`, `> ↔ ≤`, `== ↔ ≠`).
- **`if-else` vs `switch-case`:** `if-else` mendukung rentang kondisi (`>=`, `&&`) dan dievaluasi berurutan dari atas; `switch-case` hanya untuk pencocokan nilai pasti (*exact match*: `int`, `char`, `String`). Tanpa `break;` pada `case` klasik, terjadi ***fall-through*** ke `case` di bawahnya.
- **Guard Clause:** Validasi di baris paling awal percabangan untuk memblokir input tidak valid agar tidak jatuh ke "tong sampah `else`".
- **Jenis Perulangan:**
  - `for` (*Counted Loop*, *pre-test*): jumlah iterasi sudah diketahui; minimal eksekusi **0 kali**.
  - `while` (*Uncounted Loop*, *pre-test*): kondisi dicek di awal; minimal eksekusi **0 kali**.
  - `do-while` (*Uncounted Loop*, *post-test*): blok dijalankan dulu, kondisi dicek di akhir; minimal eksekusi **1 kali** (cocok untuk menu/validasi input) dan wajib diakhiri `;`.
- **`break` vs `continue`:** `break` menghentikan loop terdekat sepenuhnya; `continue` hanya melompati sisa kode pada iterasi saat ini dan lanjut ke iterasi berikutnya.
- **Pola Loop:** Akumulator (`total += x`), Pencacah (`count++`), dan **Sentinel Loop** (berhenti saat bertemu nilai penanda khusus seperti `-1` atau `0` tanpa ikut memproses nilai sentinel tersebut, biasanya memakai *priming read*).
- **Karakteristik Array:** Struktur data **homogen** (satu tipe data), disimpan bersebelahan (*contiguous memory*), mendukung ***random access*** lewat indeks **`0` s.d. `length - 1`**. Array 2D disusun secara ***Row Major Order* (RMO)** dan mendukung *jagged array* (tiap baris punya jumlah kolom berbeda, diakses dengan `arr[baris].length`).

---

### 6.3 Teori Method, Modularitas, `static` vs Non-`static`, Pass-by-Value & Rekursif
*(Sumber: `PD09A`, `PD10a`, `PD10b`, `PD11c`, `PD12a`)*

- **3 Sifat Modul yang Baik (`PD09A`):**
  1. **Fan-In Tinggi:** Banyak dipanggil/dipakai ulang oleh modul lain.
  2. **Fan-Out Rendah:** Tugas spesifik dan terfokus (tidak mengerjakan terlalu banyak hal sekaligus).
  3. **Self-Contained:** Mampu menyelesaikan tugasnya secara mandiri tanpa bergantung pada tugas modul lain.
- **Information Hiding pada Method:** Pemanggil cukup tahu *tujuan*, *parameter masukan*, dan *nilai kembali*, tanpa perlu tahu detail instruksi di dalamnya.
- **Fungsi vs Prosedur:**
  - **Prosedur (`void`):** Menjalankan aksi tanpa mengembalikan nilai; dipanggil sebagai pernyataan berdiri sendiri.
  - **Fungsi (non-`void`):** Mengembalikan **satu** nilai melalui `return`; dipanggil sebagai bagian ekspresi. Semua cabang wajib punya `return`.
  - **Method Predikat:** Fungsi bertipe `boolean` dengan awalan `is...` atau `has...`.
- **Argumen vs Parameter & Call Stack:** **Argumen** adalah nilai aktual yang dikirim pemanggil; **Parameter** adalah variabel penerima pada deklarasi method. Setiap pemanggilan method membuat satu ***stack frame*** baru di *call stack* untuk menampung parameter & variabel lokal, lalu dibebaskan saat `return`.
- **Perbedaan Variabel & Method `static` vs Non-`static` (Instance) — WAJIB HAFAL:**

| Aspek | `static` (Milik Class) | Non-`static` / Instance (Milik Objek) |
| :--- | :--- | :--- |
| **Kepemilikan** | Dimiliki oleh **class** secara bersama (hanya ada 1 salinan untuk seluruh program). | Dimiliki masing-masing **objek** (setiap objek hasil `new` punya salinan atribut sendiri yang independen). |
| **Cara Akses** | Dipanggil langsung lewat **nama class** tanpa perlu membuat objek (`Rupiah.format(50000)`, `RekeningBank.SALDO_MINIMAL`, `Math.sqrt(16)`). | Wajib membuat **objek dulu dengan `new`**, lalu diakses lewat variabel objek (`rek.setor(5000)`). |
| **Akses Anggota Lain** | Method `static` (seperti `main`) **tidak bisa** langsung mengakses atribut/method non-`static` tanpa referensi objek. | Method non-`static` bebas mengakses atribut/method non-`static` objek tersebut maupun konstanta `static`. |
| **Contoh Penggunaan** | Konstanta global (`public static final`), method utilitas (`Rupiah.format`), dan titik awal `main()`. | Atribut keadaan objek (`saldo`, `nama`, `suhu`) dan perilaku objek (`tarik()`, `naikkanSuhu()`). |

- **Pass-by-Value di Java:** Java **selalu** menggunakan *pass-by-value*.
  - Untuk **tipe primitif** (`int`, `double`), yang disalin adalah **nilainya** → mengubah parameter di method **tidak mengubah** variabel pemanggil.
  - Untuk **array atau objek**, yang disalin adalah **alamat referensinya** → mengubah **isi elemen array atau atribut objek** di dalam method **terlihat di pemanggil** karena menunjuk objek yang sama di *heap*.
- **Method Overloading:** Beberapa method dalam satu class memiliki **nama sama** tetapi **daftar parameter (jumlah atau tipe) berbeda**. Pemilihan versi terjadi saat **kompilasi**. Dipakai di Java untuk menggantikan parameter default.
- **Scope Variabel:** Variabel lokal hanya hidup di dalam method/blok tempat ia dideklarasikan; variabel `static` tingkat class hidup selama program berjalan.
- **Rekursif:**
  - **2 Syarat Wajib:** (1) **Base case** (kondisi berhenti tanpa rekursi), (2) **Recursive case** (memanggil diri sendiri sambil bergerak mendekati *base case*). Pelanggaran menyebabkan **`StackOverflowError`**.
  - **Fase Turun vs Fase Naik:** Instruksi **sebelum** pemanggilan rekursif dieksekusi saat **fase turun** (urut dari besar ke kecil); instruksi **setelah** pemanggilan rekursif dieksekusi saat **fase naik** (urut dari kecil ke besar).
  - **Tail Recursion & Mutual Recursion:** Pada *tail recursion*, pemanggilan rekursif adalah langkah terakhir dengan akumulator — **Java tidak mengoptimalkan *tail recursion*** (tetap makan *stack frame*). *Mutual recursion* adalah dua fungsi saling memanggil (`genap` ↔ `ganjil`).
  - **Rekursif vs Iteratif:** Rekursif cocok untuk struktur bercabang/pohon/divide-and-conquer, tetapi boros memori *stack* untuk perulangan linear besar (lebih aman pakai iterasi).

---

### 6.4 Teori OOP Dasar, Konstruktor, Keyword `this` & Kartu CRC
*(Sumber: `PD11a`, `PD11b`, `PD11c`, `PD11d`)*

- **Terstruktur/Prosedural vs OOP:**
  - *Terstruktur/Prosedural:* Fokus pada langkah-langkah; memisahkan data (variabel/array paralel) dan proses (fungsi), lalu mengirim data ke fungsi.
  - *OOP:* Fokus pada "siapa terlibat dan apa tugasnya"; menyatukan data (**atribut/*state***) dan perilaku (**method/*behaviour***) di dalam **objek**.
- **Class vs Object:**
  - **Class:** Cetakan/blueprint/konsep yang mendefinisikan struktur atribut dan method.
  - **Object (*Instance*):** Wujud nyata dari class di memori yang memiliki nilai atribut independen satu sama lain.
- **Apa yang Terjadi Saat `new`:** (1) Ruang memori dialokasikan di *heap* untuk atribut objek, (2) Konstruktor dijalankan untuk memberi nilai awal, (3) Referensi (alamat objek) disimpan oleh variabel.
- **Constructor (Konstruktor) — Konsep Kunci:**
  - **Fungsi:** Method khusus yang otomatis dijalankan saat `new` untuk menginisialisasi kondisi awal agar **objek lahir dalam keadaan valid**.
  - **Aturan Sintaks:** Nama **sama persis** dengan nama class (termasuk huruf kapital) dan **tidak punya tipe kembalian** (bahkan `void` pun **dilarang** — jika ditulis `void`, itu dianggap method biasa!).
  - **Aturan Default Constructor:** Jika class tidak memiliki konstruktor sama sekali, Java otomatis menyediakan konstruktor default tanpa parameter. **Begitu programmer menulis minimal satu konstruktor berparameter, konstruktor default otomatis hilang** (harus ditulis manual jika masih dibutuhkan).
  - **Constructor Overloading:** Satu class boleh memiliki lebih dari satu konstruktor dengan daftar parameter berbeda.
- **Fungsi Keyword `this` — Konsep Kunci:**
  1. **`this.namaAtribut`:** Merujuk pada **objek yang sedang aktif/dibuat** untuk membedakan atribut objek dari parameter yang bernama sama (mengatasi ***shadowing***, mis. `this.alas = alas;`).
  2. **`this(argumen...)` (*Constructor Chaining*):** Dipanggil di **baris pertama** sebuah konstruktor untuk memanggil konstruktor lain di class yang sama agar aturan inisialisasi/validasi tidak diduplikasi.
- **Notasi UML Class Diagram:** Kotak 3 bagian (Nama Class | Atribut `visibility nama: Tipe` | Method `visibility nama(param: Tipe): ReturnTipe`). Simbol visibility: `+` (`public`), `-` (`private`), `#` (`protected`), `~` (*package-private*). Konstanta ditandai `{readOnly}`.
- **Kartu CRC (Class – Responsibility – Collaborator, Kent Beck & Ward Cunningham 1989):** Alat desain pra-koding 3 bagian:
  - **Class:** Kata benda **tunggal**.
  - **Responsibility:** Mencakup **Knowing** (apa yang diketahui → menjadi **atribut**) dan **Doing** (apa yang dilakukan → menjadi **method**).
  - **Collaborator:** Class lain yang dimintai bantuan lewat **pengiriman pesan (memanggil method)** — **bukan pewarisan**.
  - **Prinsip & Kesalahan Umum CRC:** Terapkan **kohesi tinggi**, ***Information Expert*** (tugas ditaruh di pemilik datanya), **low coupling**, maks ±5 tanggung jawab per kartu, dan uji dengan *role-play*. Hindari 4 kesalahan fatal: *God class* (1 kelas memborong semua tugas), kelas tanpa perilaku (cuma getter/setter), nama kelas berupa kata kerja, dan kolaborator berlebihan.

---

### 6.5 Teori Abstraksi, Enkapsulasi, Getter/Setter, Interaksi Objek & Array of Objects
*(Sumber: `PD12a`, `PD13a`, `PD14`)*

- **Abstraksi Kelas:** Mengambil kesamaan/ciri penting yang relevan dengan sistem dan menyembunyikan detail yang tidak perlu. Bersifat **kontekstual** (class `Mahasiswa` di SIAKAD berbeda atributnya dengan di Klinik atau Perpustakaan) dan berfungsi sebagai **kontrak** (pemakai tahu *apa* yang dilakukan, bukan *bagaimana* detail internalnya).
- **Relasi Asosiasi & Multiplicity:** Hubungan antarclass di mana satu class memakai/menyimpan referensi objek class lain (`1` = tepat satu, `0..1` = nol atau satu, `*` = nol atau lebih, `1..*` = satu atau lebih).
- **Enkapsulasi & Information Hiding:** Membungkus data (`private`) dan method penjaganya dalam satu class agar tidak terjadi **"kelas yang bocor"** (atribut `public` yang bisa diubah ke nilai ilegal seperti saldo negatif tanpa melewati aturan).
- **Access Modifiers:**
  - `private` (`-`): Hanya bisa diakses di dalam class itu sendiri (dipakai untuk seluruh atribut data dan method bantu/*helper* internal).
  - `public` (`+`): Bisa diakses dari mana saja (dipakai untuk konstruktor, konstanta bersama `static final`, dan method antarmuka resmi).
  - `protected` (`#`): Diakses dari class sendiri, package yang sama, dan class turunan (*inheritance*).
  - *Default / package-private* (`~`, tanpa kata kunci): Hanya dapat diakses oleh class dalam *package* yang sama.
- **Perbedaan Getter (Accessor) vs Setter (Mutator) — WAJIB HAFAL:**

| Aspek | Getter (*Accessor*) | Setter (*Mutator*) |
| :--- | :--- | :--- |
| **Tujuan** | **Membaca/mengambil** nilai atribut `private` secara aman. | **Mengubah/memperbarui** nilai atribut `private` secara terkontrol. |
| **Return Type** | Sesuai tipe atribut (`int`, `String`, `boolean`, dll.). | Umumnya `void` (atau `boolean` jika mengembalikan status sukses). |
| **Parameter** | Tidak memiliki parameter. | Menerima nilai baru sebagai parameter. |
| **Konvensi Nama** | `getNamaAtribut()` (khusus `boolean`: `isNamaAtribut()`). | `setNamaAtribut(nilaiBaru)`. |
| **Aturan Penting** | Tidak boleh mengubah *state* objek. | **Wajib memvalidasi** nilai baru (setter tanpa validasi sama saja dengan atribut `public`); konstruktor sebaiknya memanggil setter agar validasi hanya ada di satu tempat. |

- **Atribut Tanpa Setter:** Tidak semua atribut diberi setter!
  - Atribut identitas tetap (*read-only*, mis. `nomor` rekening, `nim`) → hanya punya **getter**.
  - Atribut yang diatur aturan transaksi (mis. `saldo`) → tidak diberi `setSaldo()`, hanya boleh berubah melalui method transaksi seperti `setor()` dan `tarik()`.
- **Deklarasi vs Instansiasi & Alias vs Salinan:**
  - Di Java, `Dokumen d;` baru mendeklarasikan variabel referensi (belum ada objek).
  - `Dokumen b = a;` membuat **alias** (dua variabel menunjuk satu objek yang sama di *heap*; `a == b` bernilai `true`). Untuk membuat salinan objek terpisah, diperlukan **Copy Constructor**.
- **Komunikasi Antarobjek & Prinsip *Tell, Don't Ask*:**
  - Memanggil method objek lain disebut ***message passing***; hasilnya dikembalikan melalui `return` (jangan langsung mencetak dengan `println` di dalam class model).
  - 3 cara objek mengenal objek lain: lewat **parameter**, lewat **atribut**, atau **dibuat sendiri** dengan `new`.
  - **Tell, Don't Ask (Suruh, Jangan Tanya):** Jangan meminta data internal objek lewat beberapa getter lalu menghitungnya di class luar; sebaliknya, **suruh** objek pemilik data melakukan operasinya sendiri lewat method (`dok.hitungLembar()`, `kartu.potongSaldo()`).
- **Sequence Diagram & Aturan BCE:** Menggunakan stereotipe **Actor → Boundary (`: Main`) → Control → Entity**. **Aturan ketat:** **Entity hanya boleh membalas ke Control**, tidak boleh langsung membalas ke Boundary/`Main`.
- **Array of Objects (`PD14`):**
  - Berbeda dengan array primitif, `new Barang[N]` **belum membuat objek `Barang`** — ia baru mengalokasikan wadah array di *heap* berisi **`N` referensi bernilai `null`** (`null ≠ objek kosong`).
  - Memanggil method pada slot yang masih `null` memicu **`NullPointerException`**.
  - **Defensive Programming:** Selalu periksa `if (item != null)` di sebelah **kiri** operator `&&` (*short-circuit*), gunakan pembagi `jumlahItem` (bukan `array.length`) untuk rata-rata pada array terisi sebagian, gunakan **Traditional `for`** bila butuh indeks (mengisi/mengganti/menghapus elemen), dan gunakan **Enhanced `for`** bila hanya membaca laporan atau agregasi.

---

## 7. Bank Soal 50 Pilihan Ganda (PG) Teori + Kunci & Pembahasan

> **Format Tampilan:** Seluruh kunci jawaban dan pembahasan ditampilkan langsung di bawah setiap soal agar cepat dibaca untuk belajar kilat.

---

### Bagian A: Fondasi, CT, IPO, Edge Case, Algoritma & Jenis Error (No. 1–8)

**1. Dalam empat pilar *Computational Thinking*, kegiatan menyaring informasi dengan hanya mengambil data yang relevan bagi sistem dan mengabaikan detail yang tidak dibutuhkan disebut...**
- A. Abstraksi
- B. Pengenalan Pola
- C. Dekomposisi
- D. Desain Algoritma

> **Kunci & Pembahasan No. 1 — Jawaban: A**  
> **Abstraksi** adalah proses menyaring detail yang tidak relevan dan memusatkan perhatian pada informasi penting (misalnya saat memodelkan kopi, kita fokus pada takaran air/kopi, bukan warna cangkir). Dekomposisi memecah masalah besar; pengenalan pola mencari kesamaan; desain algoritma menyusun langkah berurutan.

**2. Pada penyusunan Tabel IPO (*Input–Process–Output*), di manakah posisi yang tepat untuk meletakkan data antara (*intermediate*), seperti variabel `potongan` sebelum mendapatkan `totalBayar`?**
- A. Di kolom INPUT dan PROSES
- B. Di kolom PROSES dan OUTPUT
- C. Di semua kolom (INPUT, PROSES, dan OUTPUT)
- D. Hanya di kolom PROSES

> **Kunci & Pembahasan No. 2 — Jawaban: D**  
> Berdasarkan aturan Tabel IPO (`PD02b`), data antara (*intermediate*) adalah hasil perhitungan sementara untuk membantu proses lanjut, bukan masukan awal dan bukan jawaban akhir. Oleh karena itu, data antara **hanya muncul di kolom PROSES**, tidak di kolom INPUT maupun OUTPUT.

**3. Sebuah program memberi diskon hanya jika `totalBelanja >= 500000`. Jika penguji memasukkan angka `499999` dan `500000`, kedua data uji tersebut termasuk kategori...**
- A. Kasus Normal
- B. Kasus Invalid
- C. Kasus Batas (*Boundary Case*)
- D. Kasus Pascakondisi

> **Kunci & Pembahasan No. 3 — Jawaban: C**  
> **Kasus Batas (*Boundary Case* / *Edge Case*)** adalah masukan yang berada tepat pada nilai ambang atau berjarak ±1 satuan dari ambang aturan. Uji batas sangat efektif mendeteksi kesalahan operator relasional (`>` vs `>=`) atau *off-by-one*.

**4. Ciri algoritma yang menyatakan bahwa algoritma harus selalu berhenti setelah menjalankan sejumlah langkah yang berhingga (tidak mengalami *infinite loop*) disebut...**
- A. *Definiteness*
- B. *Finiteness*
- C. *Generality*
- D. *Effectiveness*

> **Kunci & Pembahasan No. 4 — Jawaban: B**  
> ***Finiteness*** (keterbatasan) menjamin algoritma berakhir dalam jumlah langkah terbatas. *Definiteness* berarti langkah jelas tanpa ambiguitas; *Effectiveness* berarti setiap langkah cukup dasar untuk dieksekusi; *Generality* berarti berlaku umum untuk himpunan input yang sah.

**5. Pada standar simbol *Flowchart*, simbol jajar genjang (paralelogram) dan belah ketupat (*diamond*) secara berturut-turut digunakan untuk menyatakan...**
- A. Input/Output dan Keputusan (percabangan kondisi)
- B. Proses perhitungan dan Mulai/Selesai
- C. Keputusan dan Proses perhitungan
- D. Mulai/Selesai dan Garis alur

> **Kunci & Pembahasan No. 5 — Jawaban: A**  
> Lima simbol baku flowchart (`PD03a`): Oval/Terminator = Mulai/Selesai, **Jajar Genjang = Input/Output**, Persegi Panjang = Proses, **Belah Ketupat (*diamond*) = Keputusan** (pertanyaan Ya/Tidak dengan cabang berlabel Ya/Tidak), dan Panah = Garis Alur.

**6. Pada studi kasus *Error Analysis* Tarif Parkir Progresif (`PD03b`), kesalahan memakai `floor` (pembulatan ke bawah) alih-alih `ceil` (pembulatan ke atas) sering lolos saat pengujian awal. Penyebab utamanya adalah...**
- A. Kesalahan tersebut termasuk *syntax error* yang diabaikan oleh JVM
- B. Compiler Java otomatis mengganti `floor` menjadi `ceil` pada angka bulat
- C. Angka pecahan tidak dapat disimpan dalam variabel bertipe `double`
- D. Data uji awal hanya menggunakan bilangan bulat (`1, 2, 3` jam) di mana `floor` dan `ceil` bernilai sama

> **Kunci & Pembahasan No. 6 — Jawaban: D**  
> Pada bilangan bulat (`1.0`, `2.0`, `3.0`), `floor(x)` dan `ceil(x)` memberi hasil identik, sehingga bug tersembunyi. Bug baru terbongkar ketika diuji dengan **kasus batas pecahan** (misal `1.5` atau `3.5` jam).

**7. Program berhasil dikompilasi dan berjalan lancar tanpa *crash*, tetapi hasil rata-rata yang tercetak keliru karena lupa memberi tanda kurung pada rumus penjumlahan sebelum dibagi. Jenis kesalahan ini disebut...**
- A. *Syntax Error*
- B. *Runtime Error*
- C. *Logic Error*
- D. *Compilation Error*

> **Kunci & Pembahasan No. 7 — Jawaban: C**  
> ***Logic Error*** terjadi ketika tata bahasa program valid dan tidak *crash* saat dijalankan, tetapi logika/rumusnya keliru sehingga output salah. *Syntax/Compilation error* ditolak compiler sebelum jalan; *Runtime error* membuat program berhenti paksa saat dieksekusi.

**8. Dalam praktik *Code Styling* (`PD08`), istilah *magic number* merujuk pada...**
- A. Bilangan acak yang dihasilkan oleh class `Random`
- B. Nilai angka literal tanpa penjelasan yang langsung ditulis di tengah kode dan sebaiknya diganti konstanta `final`
- C. Nilai maksimal tipe data `int` sebesar `2147483647`
- D. Nomor baris error yang ditampilkan oleh compiler Java

> **Kunci & Pembahasan No. 8 — Jawaban: B**  
> ***Magic number*** adalah angka literal mentah tanpa nama bermakna (misal langsung menulis `60` atau `50000` di banyak tempat). Menggantinya dengan konstanta bernama (`final int NILAI_LULUS = 60;`) membuat kode mudah dibaca dan mudah diubah di satu tempat.

---

### Bagian B: Dasar Java, Tipe Data, Kontrol Alur & Array (No. 9–16)

**9. Pernyataan manakah yang paling tepat mengenai perbedaan variabel lokal (di dalam method) dan atribut (di dalam class) di Java sebelum diberi nilai awal?**
- A. Variabel lokal wajib diinisialisasi sebelum dibaca agar tidak *compile error*, sedangkan atribut class otomatis mendapat nilai default
- B. Keduanya otomatis bernilai `0` atau `null`
- C. Atribut class wajib diinisialisasi di baris deklarasi, sedangkan variabel lokal otomatis bernilai `0`
- D. Variabel lokal otomatis bernilai `-1`, sedangkan atribut class bernilai `null`

> **Kunci & Pembahasan No. 9 — Jawaban: A**  
> Di Java, compiler menolak membaca **variabel lokal** yang belum diinisialisasi (*variable might not have been initialized*). Sebaliknya, **atribut (field) class** otomatis diinisialisasi ke nilai default (`0`, `0.0`, `false`, atau `null`) oleh JVM.

**10. Perbedaan mendasar antara fenomena *Truncation* dan *Silent Overflow* pada tipe data Java adalah...**
- A. *Truncation* membulatkan angka ke atas, sedangkan *Overflow* memotong angka di belakang koma
- B. *Truncation* menyebabkan *compile error*, sedangkan *Overflow* selalu menyebabkan `ArithmeticException`
- C. *Truncation* hanya terjadi pada tipe `String`, sedangkan *Overflow* hanya pada `boolean`
- D. *Truncation* adalah terpotongnya bagian desimal (misal pembagian `int` atau cast ke `int`), sedangkan *Overflow* adalah nilai melampaui kapasitas maksimum tipe sehingga berputar menjadi nilai salah secara diam-diam

> **Kunci & Pembahasan No. 10 — Jawaban: D**  
> *Truncation* memotong bagian pecahan (contoh `(int) 3.99` menjadi `3` atau `7 / 2` menjadi `3`). *Silent Overflow* terjadi ketika hasil melebihi kapasitas tipe (contoh `13!` di `int` melebihi `2.147.483.647`) dan nilainya *wrap-around* tanpa memicu error/crash.

**11. Mengapa membandingkan dua variabel `String` di Java tidak disarankan memakai operator `==`, melainkan menggunakan method `.equals()`?**
- A. Karena operator `==` hanya berlaku untuk bilangan pecahan (`double`)
- B. Karena `.equals()` mengubah kedua `String` menjadi huruf kecil secara otomatis
- C. Karena `String` adalah objek, sehingga `==` membandingkan alamat referensi memori, sedangkan `.equals()` membandingkan isi teks karakternya
- D. Karena `==` pada `String` selalu menyebabkan `NullPointerException`

> **Kunci & Pembahasan No. 11 — Jawaban: C**  
> Di Java, `String` adalah tipe referensi (objek). Operator `==` mengecek apakah kedua variabel menunjuk ke lokasi memori yang sama, bukan apakah urutan karakternya sama. Untuk membandingkan isi teks tanpa peduli huruf kapital, gunakan `.equalsIgnoreCase()`.

**12. Keuntungan utama *Short-Circuit Evaluation* pada operator `&&` (misal `data != null && data.length > 0`) adalah...**
- A. Kedua sisi kondisi selalu dievaluasi bersamaan agar lebih cepat
- B. Jika kondisi kiri bernilai `false`, kondisi kanan tidak dievaluasi sehingga mencegah *crash* seperti `NullPointerException`
- C. Operator `&&` otomatis mengubah nilai `null` menjadi array kosong
- D. Operator `&&` memiliki prioritas lebih tinggi daripada tanda kurung `()`

> **Kunci & Pembahasan No. 12 — Jawaban: B**  
> Pada `A && B`, jika `A` sudah `false`, hasil keseluruhan pasti `false` sehingga Java melewati evaluasi `B`. Ini menjadi dasar *defensive programming* untuk mengecek `!= null` di sisi kiri sebelum memanggil properti/method objek di sisi kanan.

**13. Berdasarkan Hukum De Morgan, bentuk penyederhanaan logika yang ekuivalen dengan ekspresi `!(umur >= 17 && punyaSim)` adalah...**
- A. `umur < 17 && !punyaSim`
- B. `umur <= 17 || !punyaSim`
- C. `umur < 17 || !punyaSim`
- D. `!(umur < 17 || !punyaSim)`

> **Kunci & Pembahasan No. 13 — Jawaban: C**  
> Menurut Hukum De Morgan, `!(A && B) ≡ !A || !B`. Negasi dari `umur >= 17` adalah `umur < 17`, `&&` berubah menjadi `||`, dan negasi `punyaSim` adalah `!punyaSim`. Kesalahan umum di opsi B adalah keliru membalik `>=` menjadi `<=`.

**14. Perbedaan perilaku perulangan `while` dan `do-while` yang paling tepat adalah...**
- A. `while` mengevaluasi kondisi di awal (*pre-test*, minimal 0 kali eksekusi), sedangkan `do-while` mengevaluasi kondisi di akhir (*post-test*, minimal 1 kali eksekusi)
- B. `while` adalah *counted loop*, sedangkan `do-while` tidak memakai kondisi boolean
- C. `do-while` tidak memerlukan titik koma di akhir blok, sedangkan `while` wajib
- D. `do-while` hanya boleh digunakan bersama pernyataan `switch-case`

> **Kunci & Pembahasan No. 14 — Jawaban: A**  
> `while` memeriksa kondisi sebelum masuk blok sehingga bila kondisi awal `false`, blok tidak dijalankan sama sekali (0 kali). `do-while` menjalankan blok minimal 1 kali baru memeriksa kondisi di akhir (`} while (kondisi);` — wajib diakhiri titik koma).

**15. Apa perbedaan antara pernyataan `break` dan `continue` di dalam sebuah perulangan `for`?**
- A. Keduanya memiliki fungsi identik dan hanya berbeda gaya penulisan
- B. `break` mengulang iterasi dari awal (`i = 0`), sedangkan `continue` menghentikan program
- C. `continue` keluar dari loop bagian dalam dan luar sekaligus, sedangkan `break` hanya satu iterasi
- D. `break` menghentikan seluruh perulangan terdekat dan keluar dari loop, sedangkan `continue` melompati sisa pernyataan pada iterasi saat ini dan langsung menuju langkah *update* (`i++`) untuk iterasi berikutnya

> **Kunci & Pembahasan No. 15 — Jawaban: D**  
> `break` langsung memutus perulangan terdekat (keluar total dari loop), sedangkan `continue` hanya melewatkan sisa badan loop pada putaran yang sedang berjalan, lalu `for` tetap mengeksekusi *update* dan melanjutkan putaran berikutnya.

**16. Pernyataan manakah yang BENAR mengenai karakteristik Array di Java?**
- A. Satu array dapat menampung campuran tipe `int`, `double`, dan `String` sekaligus
- B. Indeks array selalu dimulai dari `1` hingga `arr.length`
- C. Pada array 2D bertipe *jagged array*, panjang kolom tiap baris dapat berbeda dan diperoleh lewat `arr[baris].length`
- D. Ukuran array di Java wajib ditulis di sisi kiri saat deklarasi, misalnya `int[5] data;`

> **Kunci & Pembahasan No. 16 — Jawaban: C**  
> Array di Java bersifat **homogen** (satu tipe data, sehingga A salah), berindeks **`0` sampai `length - 1`** (sehingga B salah), dan ukurannya **tidak boleh** ditulis saat deklarasi (D salah). Pada array 2D, setiap baris adalah array 1D tersendiri sehingga panjang kolom baris ke-`b` diakses via `arr[b].length`.

---

### Bagian C: Method, Modularitas, `static` vs Non-`static`, Pass-by-Value & Rekursif (No. 17–25)

**17. Dalam teori pemrograman modular (`PD09A`), sebuah modul (method) yang dirancang dengan baik seharusnya memiliki karakteristik...**
- A. *Fan-In* rendah, *Fan-Out* tinggi, dan sangat bergantung pada modul lain
- B. *Fan-In* tinggi, *Fan-Out* tinggi, dan menyimpan semua variabel secara global
- C. *Fan-In* tinggi, *Fan-Out* rendah, dan bersifat *self-contained*
- D. Tidak menerima parameter maupun mengembalikan nilai apa pun

> **Kunci & Pembahasan No. 17 — Jawaban: C**  
> Modul yang baik memiliki ***Fan-In* tinggi** (sering dipakai ulang oleh banyak bagian program), ***Fan-Out* rendah** (tugas spesifik dan fokus, tidak mengerjakan terlalu banyak sub-tugas), serta ***self-contained*** (mampu menyelesaikan tugasnya sendiri).

**18. Perbedaan utama antara Fungsi dan Prosedur dalam bahasa pemrograman Java adalah...**
- A. Fungsi ditulis di luar class, sedangkan prosedur di dalam class
- B. Fungsi mengembalikan nilai menggunakan `return` (memiliki tipe kembalian selain `void`), sedangkan prosedur bertipe `void` dan melakukan aksi tanpa mengembalikan nilai
- C. Prosedur memakai kata kunci `procedure`, sedangkan fungsi memakai `function`
- D. Fungsi tidak boleh memiliki parameter, sedangkan prosedur wajib memiliki parameter

> **Kunci & Pembahasan No. 18 — Jawaban: B**  
> Java tidak memiliki kata kunci `procedure` maupun `function`. Method bertipe `void` berperan sebagai **prosedur** (dipanggil sebagai pernyataan berdiri sendiri), sedangkan method yang mengembalikan nilai (`int`, `boolean`, `String`, dll.) berperan sebagai **fungsi** (dipanggil dalam ekspresi).

**19. Apa fungsi utama *Call Stack* (*Stack Frame*) saat sebuah method dipanggil oleh program Java?**
- A. Mengalokasikan ruang sementara untuk salinan parameter dan variabel lokal method selama berjalan, lalu membebaskannya saat `return`
- B. Menyimpan seluruh kode sumber `.java` secara permanen di hard disk
- C. Menggabungkan seluruh array 1D menjadi array 2D secara otomatis
- D. Mengubah seluruh variabel lokal menjadi konstanta `final`

> **Kunci & Pembahasan No. 19 — Jawaban: A**  
> Setiap pemanggilan method membuat satu ***stack frame*** baru di *call stack* untuk menampung parameter dan variabel lokal milik pemanggilan tersebut (sangat penting dalam rekursi). Begitu method selesai (`return`), *frame* tersebut dibebaskan.

**20. Apa perbedaan mendasar antara variabel/method `static` dengan non-`static` (*instance*) di dalam sebuah class Java?**
- A. Anggota `static` hanya bisa diakses jika objek sudah dibuat dengan `new`, sedangkan non-`static` diakses lewat nama class
- B. Anggota `static` dimiliki oleh **class** secara bersama dan dapat dipanggil lewat nama class tanpa `new`, sedangkan anggota non-`static` dimiliki oleh masing-masing **objek** hasil instansiasi
- C. Variabel `static` nilainya tidak pernah bisa diubah, sedangkan non-`static` bisa diubah
- D. Method `static` bebas mengakses seluruh atribut non-`static` secara langsung tanpa menyebut nama objek

> **Kunci & Pembahasan No. 20 — Jawaban: B**  
> Anggota `static` menempel pada **class** (contoh utilitas `Rupiah.format(50000)` atau konstanta `RekeningBank.SALDO_MINIMAL`) sehingga bisa dipakai tanpa membuat objek. Anggota non-`static` (*instance*) melekat pada tiap **objek** individu (`rekBudi.setor(1000)`). Catatan: agar tidak bisa diubah, variabel harus diberi `final`, bukan sekadar `static` (opsi C salah), dan method `static` tidak bisa langsung mengakses anggota non-`static` tanpa referensi objek (opsi D salah).

**21. Mengapa method `main()` di Java dideklarasikan sebagai `public static void main(String[] args)` dan method pembantu di program prosedural Java juga sering diberi kata kunci `static`?**
- A. Agar variabel di dalam `main()` tidak perlu diinisialisasi
- B. Agar parameter di dalam `main()` otomatis berubah menjadi *pass-by-reference*
- C. Agar method di dalam class dapat didefinisikan di luar blok `class` seperti di C++
- D. Agar JVM dapat menjalankan `main()` tanpa harus membuat objek dari class tersebut terlebih dahulu, dan `main()` dapat langsung memanggil method pembantu `static`

> **Kunci & Pembahasan No. 21 — Jawaban: D**  
> Saat program dimulai, belum ada objek apa pun yang diinstansiasi. Dengan `static`, JVM bisa langsung memanggil `NamaClass.main(...)`. Karena `main()` bersifat `static`, method lain di class yang sama yang dipanggil langsung dari `main()` tanpa objek juga harus bertipe `static`.

**22. Bagaimana mekanisme pengiriman parameter (*Pass-by-Value*) di Java saat mengirim variabel primitif (`int`) dibandingkan dengan mengirim Array atau Objek ke sebuah method?**
- A. Array selalu disalin seluruh elemennya ke memori baru sehingga perubahan di method tidak pernah terlihat di `main()`
- B. Keduanya mengubah variabel asli di `main()` secara otomatis seperti `&` di C++
- C. Primitif dikirim *by value* (nilai disalin, variabel pemanggil aman), sedangkan untuk Array/Objek yang disalin adalah alamat referensinya sehingga perubahan elemen array atau atribut objek di dalam method terlihat oleh pemanggil
- D. Java hanya mendukung *pass-by-reference* untuk tipe `int` dan *pass-by-value* untuk Array

> **Kunci & Pembahasan No. 22 — Jawaban: C**  
> Java **selalu *pass-by-value***. Pada `int`, salinan angka dikirim sehingga mengubah parameter lokal tidak memengaruhi variabel di `main()`. Pada array/objek, salinan **referensi** dikirim sehingga parameter dan argumen tetap menunjuk array/objek yang sama di *heap*—mengubah `arr[i]` atau *state* objek di dalam method ikut mengubah data asli.

**23. Pernyataan manakah yang TEPAT mengenai konsep *Method Overloading* di Java?**
- A. Memiliki beberapa method dengan nama dan parameter persis sama, hanya dibedakan dari tipe kembaliannya (*return type*)
- B. Memiliki beberapa method dengan **nama sama** di satu class yang dibedakan oleh **jumlah atau tipe parameternya**, dan dipilih saat kompilasi
- C. Menulis ulang method yang sama pada class yang berbeda tanpa parameter
- D. Memanggil sebuah method dari dalam dirinya sendiri secara berulang

> **Kunci & Pembahasan No. 23 — Jawaban: B**  
> *Method Overloading* membolehkan beberapa method bernama sama asal daftar parameternya berbeda (jumlah dan/atau tipe parameter). Membedakan hanya *return type* dengan parameter identik akan ditolak compiler. Di Java, *overloading* juga menggantikan fitur *default parameter* yang ada di C++.

**24. Dua syarat wajib agar sebuah fungsi rekursif berjalan benar dan tidak menimbulkan `StackOverflowError` adalah...**
- A. Memiliki **kasus dasar (*base case*)** untuk berhenti dan **kasus rekursif (*recursive case*)** yang memanggil diri sendiri sambil bergerak mendekati *base case*
- B. Memiliki variabel global dan perulangan `while`
- C. Memiliki tipe kembalian `void` dan menggunakan *tail recursion*
- D. Tidak boleh memiliki percabangan `if-else` di dalam tubuh method

> **Kunci & Pembahasan No. 24 — Jawaban: A**  
> Tanpa *base case*, atau jika pemanggilan rekursif tidak mendekati *base case* (misal memanggil `f(n)` bukan `f(n - 1)`), tumpukan *stack frame* akan terus bertambah hingga kapasitas memori *stack* habis dan memicu **`StackOverflowError`**.

**25. Kapan sebaiknya kita menghindari penggunaan rekursif dan memilih pendekatan iteratif atau rumus langsung (seperti pada studi kasus `PD10b` untuk `jam = 50000`)?**
- A. Saat masalah memiliki struktur pohon (*tree*) atau *divide and conquer*
- B. Saat jumlah langkah iterasi kurang dari 5 kali
- C. Saat program menggunakan tipe data `double`
- D. Saat kedalaman pemanggilan linear sangat besar karena setiap panggilan rekursif memakan satu *stack frame* tambahan yang berisiko `StackOverflowError` (terlebih Java tidak mengoptimalkan *tail recursion*)

> **Kunci & Pembahasan No. 25 — Jawaban: D**  
> Berbeda dengan iterasi yang hanya memakai memori konstan (tetap), rekursif membuat satu *stack frame* baru di setiap pemanggilan. Di Java (yang tidak melakukan *tail-call optimization*), rekursi linear ribuan/puluhan ribu langkah sangat boros memori dan berisiko `StackOverflowError`.

---

### Bagian D: OOP Dasar, Constructor, Keyword `this` & Kartu CRC (No. 26–34)

**26. Perbedaan paradigma pemrograman Terstruktur/Prosedural dengan Pemrograman Berorientasi Objek (OOP) yang paling fundamental adalah...**
- A. OOP tidak mengenal percabangan `if-else` dan perulangan
- B. Terstruktur hanya dapat berjalan di C++, sedangkan OOP hanya di Java
- C. Terstruktur memisahkan data dan fungsi lalu mengirim data ke fungsi, sedangkan OOP membungkus data (atribut) dan perilaku (method) bersama di dalam objek yang independen
- D. OOP selalu membutuhkan baris kode lebih pendek daripada satu baris program sekuensial

> **Kunci & Pembahasan No. 26 — Jawaban: C**  
> Di dalam method OOP, kode terstruktur (`if-else`, `for`) tetap digunakan. Perbedaan intinya adalah cara organisasi: prosedural bertanya *"Apa langkah-langkahnya?"* (data & fungsi terpisah), sedangkan OOP bertanya *"Objek apa yang terlibat dan apa tugasnya?"* (data & method disatukan dalam class/objek).

**27. Analogi hubungan antara *Class* dan *Object* dalam OOP yang paling tepat adalah...**
- A. *Class* dan *Object* adalah istilah berbeda untuk hal yang persis sama
- B. *Class* adalah cetakan kue (rancangan/template), sedangkan *Object* adalah kue nyata hasil cetakan yang masing-masing punya nilai atribut sendiri
- C. *Object* adalah blueprint untuk membuat banyak *Class*
- D. Satu *Class* hanya boleh menghasilkan maksimal satu *Object* dalam satu program

> **Kunci & Pembahasan No. 27 — Jawaban: B**  
> **Class** mendefinisikan struktur atribut dan method (cetakan), sedangkan **Object (*instance*)** adalah wujud nyata di memori hasil instansiasi dengan `new`. Satu class bisa menghasilkan banyak objek independen (misal `rekBudi` dan `rekSari`).

**28. Apa definisi dan tujuan utama dari *Constructor* di dalam sebuah class Java?**
- A. Method khusus yang otomatis dijalankan sekali saat `new` untuk memberi nilai awal agar objek lahir dalam keadaan valid
- B. Method statis untuk menghapus objek dari memori secara manual
- C. Method bertipe `void` yang dipanggil secara manual setelah objek selesai dipakai
- D. Variabel khusus untuk menghitung jumlah baris kode dalam class

> **Kunci & Pembahasan No. 28 — Jawaban: A**  
> *Constructor* bertugas menginisialisasi kondisi awal atribut saat objek baru dibuat dengan `new`, sehingga objek langsung siap dipakai dalam kondisi valid (misalnya menolak saldo awal negatif menjadi `0`). Di Java, pembersihan memori dilakukan oleh *Garbage Collector*, bukan konstruktor.

**29. Manakah pernyataan yang SALAH mengenai aturan penulisan *Constructor* di Java?**
- A. Nama *constructor* harus sama persis dengan nama class (termasuk huruf kapital)
- B. *Constructor* **tidak boleh** memiliki tipe kembalian, bahkan kata kunci `void` pun tidak boleh ditulis
- C. Jika kita menulis `public void Mahasiswa()`, Java tetap menganggapnya sebagai *constructor* tanpa nilai kembali
- D. Sebuah class boleh memiliki lebih dari satu *constructor* dengan parameter berbeda (*constructor overloading*)

> **Kunci & Pembahasan No. 29 — Jawaban: C**  
> Jika ditulis `void` (`public void Mahasiswa()`), Java menganggapnya sebagai **method biasa**, bukan konstruktor, sehingga **tidak** dipanggil secara otomatis saat `new Mahasiswa()`. Pernyataan A, B, dan D semuanya benar.

**30. Apa yang terjadi terhadap *default constructor* (konstruktor bawaan tanpa parameter) ketika programmer mendefinisikan sebuah konstruktor berparameter, misalnya `Rekening(String no, String nama)`?**
- A. *Default constructor* tetap disediakan secara otomatis oleh Java selamanya
- B. Konstruktor berparameter tersebut akan diabaikan oleh compiler
- C. Java otomatis mengisi seluruh parameter yang kosong dengan angka `999`
- D. *Default constructor* **tidak lagi tersedia secara otomatis**, sehingga memanggil `new Rekening()` akan menghasilkan *compile error* kecuali ditulis ulang secara eksplisit

> **Kunci & Pembahasan No. 30 — Jawaban: D**  
> Java hanya menyisipkan *default constructor* tanpa parameter jika class tersebut **sama sekali tidak memiliki konstruktor tertulis**. Begitu kita menulis satu konstruktor custom (misal berparameter), konstruktor tanpa parameter harus ditulis manual bila tetap ingin dipakai.

**31. Apa dua fungsi utama kata kunci `this` pada Java (yaitu `this.atribut` dan `this(...)`)?**
- A. Menghapus objek lama dan membuat file `.java` baru secara otomatis
- B. `this.atribut` mengakses variabel `static` di class lain; `this(...)` memanggil method `main()`
- C. `this.atribut` merujuk ke objek aktif untuk mengatasi *shadowing* dengan parameter bernama sama; sedangkan `this(...)` memanggil konstruktor lain di class yang sama (*constructor chaining*)
- D. Keduanya berfungsi untuk membandingkan isi dua variabel `String`

> **Kunci & Pembahasan No. 31 — Jawaban: C**  
> Tanpa `this.` pada `Segitiga(int alas) { alas = alas; }`, parameter hanya menimpa dirinya sendiri (*shadowing*) dan atribut objek tetap `0` — wajib `this.alas = alas;`. Sedangkan `this(arg...)` diletakkan di baris pertama konstruktor untuk meneruskan ke konstruktor lain di class yang sama agar logika validasi tidak diduplikasi.

**32. Dalam notasi UML Class Diagram, simbol `-`, `+`, `#`, dan `~` di depan nama atribut atau method secara berturut-turut melambangkan tingkat akses...**
- A. `public`, `private`, `package`, `protected`
- B. `private`, `public`, `protected`, *package-private* (`default`)
- C. `protected`, `public`, `private`, `static`
- D. `private`, `final`, `public`, `void`

> **Kunci & Pembahasan No. 32 — Jawaban: B**  
> Standar notasi visibility UML (`PD11a`–`PD12a`): `-` = **`private`**, `+` = **`public`**, `#` = **`protected`**, dan `~` = ***package-private* (`default`)**. Di diagram, atribut idealnya bertanda `-` sedangkan method antarmuka publik bertanda `+`.

**33. Pada perancangan menggunakan Kartu CRC (*Class – Responsibility – Collaborator*), bagian *Responsibility* dibagi menjadi dua aspek yaitu *Knowing* dan *Doing*, yang saat diterjemahkan ke kode Java masing-masing menjadi...**
- A. *Knowing* menjadi **atribut (`private`)**, dan *Doing* menjadi **method**
- B. *Knowing* menjadi method, dan *Doing* menjadi konstruktor
- C. *Knowing* menjadi *Collaborator*, dan *Doing* menjadi nama class
- D. Keduanya menjadi variabel `static` di `main()`

> **Kunci & Pembahasan No. 33 — Jawaban: A**  
> Pada Kartu CRC (`PD11d`): *Knowing* (apa yang diketahui objek, misal *"tahu ISBN & judul"*) dipetakan menjadi **atribut**, sedangkan *Doing* (apa yang dilakukan objek, misal *"hitung denda"*) dipetakan menjadi **method**.

**34. Manakah di antara hal berikut yang merupakan *anti-pattern* atau kesalahan umum dalam penyusunan Kartu CRC (`PD11d`)?**
- A. Memberikan tanggung jawab kepada kelas yang memiliki datanya (*Information Expert*)
- B. Membuat satu *"God Class"* (kelas dewa) yang memborong hampir seluruh data dan logika sistem sendirian, atau menamai kelas dengan kata kerja (misal `Meminjam`)
- C. Menguji alur kerja antar-kartu menggunakan skenario *role-play*
- D. Memisahkan kelas berdasarkan kohesi tinggi dan *low coupling*

> **Kunci & Pembahasan No. 34 — Jawaban: B**  
> Empat kesalahan klasik Kartu CRC adalah: (1) ***God class***, (2) **Kelas tanpa perilaku** (hanya getter/setter), (3) **Nama kelas berupa kata kerja** (seharusnya kata benda tunggal seperti `Peminjaman`), dan (4) **Kolaborator berlebihan** (*high coupling*). Opsi A, C, dan D adalah praktik terbaik yang dianjurkan.

---

### Bagian E: Abstraksi, Enkapsulasi, Getter/Setter, Atribut Tanpa Setter & Access Modifier (No. 35–43)

**35. Konsep bahwa objek dunia nyata yang sama (misalnya `Mahasiswa`) dapat dimodelkan dengan atribut berbeda untuk sistem SIAKAD, Klinik Kampus, dan Perpustakaan menunjukkan sifat...**
- A. *Infinite Loop*
- B. *Fall-Through*
- C. *Constructor Chaining*
- D. **Abstraksi Kelas** (memilih hanya atribut dan perilaku yang relevan bagi sistem)

> **Kunci & Pembahasan No. 35 — Jawaban: D**  
> **Abstraksi** berarti mengambil ciri yang relevan untuk tujuan tertentu dan menyembunyikan detail lain (`PD11a` & `PD12a`). Klinik butuh golongan darah dan riwayat berobat; SIAKAD butuh NIM, prodi, dan IPK; Perpustakaan butuh daftar pinjaman dan denda.

**36. Dalam diagram kelas UML, notasi multiplisitas (`multiplicity`) `1` dan `*` pada garis relasi asosiasi antara dua class masing-masing berarti...**
- A. Minimal satu dan maksimal satu
- B. Nol atau satu (`1`) dan tepat satu (`*`)
- C. Tepat satu (`1`) dan nol atau lebih (`*`)
- D. Hanya satu kali dipanggil dan satu kali dihapus

> **Kunci & Pembahasan No. 36 — Jawaban: C**  
> Tabel multiplisitas (`PD12a`): `1` = **tepat satu**, `0..1` = nol atau satu, `*` = **nol atau lebih** (*banyak*), `1..*` = satu atau lebih.

**37. Mengapa membiarkan atribut seperti `saldo` berstatus `public` disebut sebagai *"kelas yang bocor"* dalam materi Enkapsulasi (`PD12a`)?**
- A. Karena atribut `public` menyebabkan ukuran file `.java` membengkak
- B. Karena kode dari luar class dapat mengubah `saldo` langsung ke nilai tidak sah (misal `-5000000`) dan melewati aturan validasi pada method bisnis (`tarik()`/`setor()`)
- C. Karena atribut `public` tidak bisa dicetak dengan `System.out.println()`
- D. Karena atribut `public` otomatis berubah menjadi `null` setiap kali method selesai

> **Kunci & Pembahasan No. 37 — Jawaban: B**  
> Enkapsulasi menggabungkan data `private` dan method penjaganya. Jika `saldo` dibiarkan `public`, siapa pun di `main()` bisa menulis `rek.saldo = -5000000;` tanpa melewati aturan `tarik()`, sehingga integritas data rusak.

**38. Perbedaan tingkat akses `private` dan `protected` di Java adalah...**
- A. `private` hanya dapat diakses dari dalam class itu sendiri, sedangkan `protected` dapat diakses dari class sendiri, package yang sama, dan class turunan (*inheritance*)
- B. `private` dapat diakses dari seluruh package, sedangkan `protected` hanya dari `main()`
- C. `protected` lebih tertutup daripada `private`
- D. Tidak ada perbedaan; keduanya identik di Java

> **Kunci & Pembahasan No. 38 — Jawaban: A**  
> Urutan keterbukaan dari paling tertutup ke paling terbuka: `private` (hanya class sendiri) → *default/package-private* (satu package) → `protected` (satu package + *subclass*/turunan) → `public` (seluruh program).

**39. Apa perbedaan mendasar antara method *Getter* (*Accessor*) dan *Setter* (*Mutator*) dalam konsep Enkapsulasi?**
- A. *Getter* berstatus `private`, sedangkan *Setter* selalu `static`
- B. *Getter* selalu bertipe `void`, sedangkan *Setter* selalu mengembalikan tipe atribut
- C. *Getter* wajib menerima minimal dua parameter, sedangkan *Setter* tanpa parameter
- D. *Getter* bertugas **membaca/mengembalikan** nilai atribut `private` tanpa mengubah data, sedangkan *Setter* bertugas **mengubah** nilai atribut `private` disertai validasi aturan

> **Kunci & Pembahasan No. 39 — Jawaban: D**  
> **Getter (*Accessor*)** hanya membaca nilai (`public int getSaldo()`, atau `isAktif()` untuk `boolean`) tanpa parameter dan tanpa mengubah *state*. **Setter (*Mutator*)** menerima nilai baru lewat parameter (`public void setNama(String nama)`), memvalidasinya, lalu memperbarui atribut `private`.

**40. Dalam praktik enkapsulasi yang baik (`PD12a`), mengapa menulis setter tanpa validasi (langsung `this.saldo = saldo;` tanpa `if`) dianggap keliru atau tidak efektif?**
- A. Karena menyebabkan *compile error* di Java
- B. Karena setter tanpa validasi akan menghapus nilai atribut lain secara otomatis
- C. Karena secara efek keamanannya sama saja dengan atribut `public`—nilai tidak sah tetap lolos masuk ke dalam objek
- D. Karena JVM menolak menjalankan method setter yang tidak punya `if`

> **Kunci & Pembahasan No. 40 — Jawaban: C**  
> Prinsip di slide `PD12a`: *"Setter bukan sekadar tempat menyalin nilai, tetapi tempat memeriksanya."* Tanpa pengecekan syarat (`if`), nilai negatif atau string kosong tetap dapat merusak *state* objek.

**41. Mengapa dalam studi kasus `RekeningBank` (`PD12a`) dan `Mahasiswa`, atribut seperti `nomor` rekening (atau `nim`) serta `saldo` TIDAK diberikan method `setNomor()` dan `setSaldo()`?**
- A. Karena tipe `String` dan `int` tidak mendukung method setter
- B. Karena `nomor`/`nim` adalah identitas tetap (*read-only* setelah konstruktor), sedangkan `saldo` hanya boleh berubah melalui aturan transaksi resmi (`setor()` dan `tarik()`)
- C. Karena jumlah maksimal method dalam satu class Java adalah 3 method
- D. Karena atribut `private` tidak boleh diubah dengan cara apa pun setelah objek dibuat

> **Kunci & Pembahasan No. 41 — Jawaban: B**  
> Tidak semua atribut harus punya setter! Atribut identitas tetap (*read-only*) hanya diberi getter, sementara atribut yang tunduk pada aturan transaksi bisnis (seperti `saldo`) dilindungi agar hanya berubah lewat operasi sah (`setor`/`tarik`), bukan ditimpa langsung lewat `setSaldo()`.

**42. Mengapa konstruktor disarankan memanggil method setter (misalnya `setNama(nama);`) daripada menulis ulang kode `if` validasi yang sama di dalam konstruktor?**
- A. Menerapkan prinsip *"satu aturan, satu tempat"* sehingga validasi tidak terduplikasi dan mudah dirawat jika aturannya berubah
- B. Agar program tidak perlu mengimpor `Scanner`
- C. Agar konstruktor otomatis berubah menjadi method `static`
- D. Karena di dalam konstruktor dilarang menggunakan pernyataan `if`

> **Kunci & Pembahasan No. 42 — Jawaban: A**  
> Dengan memanggil setter tervalidasi di dalam konstruktor (*reuse*), aturan validasi hanya ditulis dan dirawat di satu tempat (setter). Jika syarat validasi berubah, kita cukup mengedit di satu method saja.

**43. Kapan sebuah method pembantu di dalam class (seperti `cukup(int jumlah)` pada `RekeningBank` atau `pesanMati()` pada `MesinAC`) sebaiknya diberi modifier `private`?**
- A. Ketika method tersebut menjadi pintu utama yang harus dipanggil oleh class `Main`
- B. Ketika method tersebut mengembalikan tipe `boolean`
- C. Ketika method tersebut ingin diakses lewat nama class tanpa `new`
- D. Ketika method tersebut hanya merupakan *helper* internal bagi method lain di class yang sama dan tidak perlu diketahui/dipanggil dari luar class

> **Kunci & Pembahasan No. 43 — Jawaban: D**  
> Sesuai aturan praktis enkapsulasi (`PD11a` & `PD12a`): method yang menjadi antarmuka pemakai luar dibuat `public` (`+`), sedangkan method bantu internal yang hanya dipakai di dalam class sendiri disembunyikan dengan `private` (`-`).

---

### Bagian F: Interaksi Objek, *Tell Don't Ask*, Sequence Diagram (BCE) & Array of Objects (No. 44–50)

**44. Jika pada Java kita menulis `Dokumen a = new Dokumen("Lap", 10, 1);` lalu diikuti baris `Dokumen b = a;`, maka pernyataan yang BENAR adalah...**
- A. Tercipta dua objek `Dokumen` terpisah di memori heap, dan perubahan pada `b` tidak memengaruhi `a`
- B. Baris `Dokumen b = a;` menghasilkan *compile error* karena tidak ada kata kunci `new`
- C. `a` dan `b` menjadi **alias** yang menunjuk satu objek yang sama di memori; mengubah `state` lewat `b` otomatis mengubah `a`, dan `a == b` bernilai `true`
- D. Variabel `b` otomatis bernilai `null` sampai `b.setJudul(...)` dipanggil

> **Kunci & Pembahasan No. 44 — Jawaban: C**  
> Di Java, `b = a;` menyalin **referensi (alamat objek)**, bukan mengkloning objek (berbeda dengan C++ yang menyalin objek jika tanpa `&`). Hanya `new` yang menciptakan objek baru. Untuk membuat salinan independen di Java, gunakan *Copy Constructor* (`new Dokumen(a)`).

**45. Bagaimana penerapan prinsip delegasi ***Tell, Don't Ask*** (*Suruh, Jangan Tanya*) dalam interaksi antara class `Printer` dan `Dokumen` (`PD13a`)?**
- A. `Printer` memanggil `dok.getJumlahHalaman()` dan `dok.getRangkap()` lalu mengalikan sendiri dan memanggil `dok.setTercetak(true)`
- B. `Printer` langsung menyuruh `dok.hitungLembar()` dan `dok.tandaiTercetak()`, sehingga logika data `Dokumen` tetap berada di dalam class `Dokumen`
- C. `Main` mengakses langsung atribut `private` milik `Dokumen` dan `Printer`
- D. `Printer` mencetak pesan error langsung ke konsol tanpa mengembalikan nilai `boolean`

> **Kunci & Pembahasan No. 45 — Jawaban: B**  
> Opsi A adalah pola *Ask* (bertanya lalu mengerjakan sendiri), yang membuat aturan `Dokumen` tersebar ke `Printer`. Prinsip ***Tell, Don't Ask*** menyuruh pemilik data (`Dokumen`) melakukan operasinya sendiri lewat method sehingga perubahan aturan (mis. cetak bolak-balik) cukup diedit di `Dokumen`.

**46. Mengapa method transaksi pada class model (seperti `cetak(Dokumen dok)` atau `tarik(int jumlah)`) lebih disarankan mengembalikan `boolean` lewat `return` daripada langsung memanggil `System.out.println(...)`?**
- A. Karena `System.out.println` tidak bisa dijalankan di dalam class selain `Main`
- B. Agar objek membalas pesan secara bersih ke pemanggil (`Main`), sehingga class model lebih *reusable*, mudah diuji, dan pemanggil bebas menentukan cara menampilkan pesan ke pengguna
- C. Karena method yang memakai `System.out.println` tidak dapat menerima parameter objek
- D. Karena `return boolean` membuat program tidak membutuhkan konstruktor

> **Kunci & Pembahasan No. 46 — Jawaban: B**  
> Dalam desain interaksi objek yang baik (`PD13a`), class model bertanggung jawab pada aturan/logika dan membalas status lewat nilai `return` (mis. `true`/`false`), sedangkan urusan tampilan UI/cetak pesan ke pengguna ditangani oleh lapis *Boundary* (`Main`).

**47. Dalam *Sequence Diagram* berarsitektur BCE (*Boundary – Control – Entity*), aturan komunikasi yang WAJIB dipatuhi adalah...**
- A. Alur pesan mengalir dari `Actor → Boundary → Control → Entity`, dan ***Entity* hanya boleh membalas ke *Control***
- B. *Entity* mengirim balasan langsung ke *Boundary* (`: Main`) tanpa melewati *Control*
- C. Nama objek di bagian atas *lifeline* ditulis tanpa tanda titik dua (`:`)
- D. Panah balasan digambar sebagai garis tegas penuh tanpa label nilai return

> **Kunci & Pembahasan No. 47 — Jawaban: A**  
> Aturan ketat Sequence Diagram pada `PD13a`: label objek wajib memakai `:` (`nama : Class`), pesan sinkron memakai nama method valid dengan panah tegas, balasan memakai panah putus-putus berlabel nilai return, dan ***Entity* hanya boleh membalas ke *Control*** (tidak langsung ke *Boundary*).

**48. Setelah mengeksekusi perintah `Barang[] daftar = new Barang[5];` di Java, apakah isi dari elemen `daftar[0]` hingga `daftar[4]`?**
- A. Lima objek `Barang` yang sudah siap pakai dengan atribut `0` dan `""`
- B. Langsung memicu `ArrayIndexOutOfBoundsException` saat baris itu dijalankan
- C. Lima angka nol (`0`) bertipe `int`
- D. Lima slot referensi yang seluruhnya masih bernilai **`null`** (belum ada satu pun objek `Barang` yang dibuat)

> **Kunci & Pembahasan No. 48 — Jawaban: D**  
> `new Barang[5]` baru mengalokasikan **wadah array** di *heap* dengan 5 slot berisi `null` (`null ≠ objek kosong`). Setiap elemen tetap harus diinstansiasi secara eksplisit dengan `daftar[i] = new Barang(...);` sebelum method-nya dipanggil, jika tidak akan muncul **`NullPointerException`**.

**49. Mengapa pada *Linear Search* untuk Array of Objects kita wajib menulis `if (b != null && b.getKode().equalsIgnoreCase(cari))`, bukan membaliknya menjadi `if (b.getKode().equalsIgnoreCase(cari) && b != null)`?**
- A. Karena Java melarang pengecekan `!= null` diletakkan di sebelah kanan secara sintaksis
- B. Karena `.equalsIgnoreCase()` hanya berfungsi jika diletakkan di sisi kanan operator `||`
- C. Karena jika elemen `b` bernilai `null`, kondisi sebelah kiri (`b.getKode()`) dievaluasi lebih dulu dan langsung memicu `NullPointerException` sebelum pengecekan `b != null` sempat dijalankan
- D. Karena urutan `&&` menentukan apakah array diurutkan dari indeks 0 atau indeks terakhir

> **Kunci & Pembahasan No. 49 — Jawaban: C**  
> Operator `&&` dievaluasi dari **kiri ke kanan** dengan *short-circuit*. Menaruh `b != null` di sebelah kiri memastikan bahwa ketika `b` adalah `null`, bagian kanan (`b.getKode()`) dilewati sehingga program aman dari `NullPointerException`.

**50. Saat menghitung rata-rata harga dari `Produk[] katalog = new Produk[10];` yang baru terisi 4 objek (`6` slot lainnya masih `null`), serta saat memilih jenis loop yang tepat, pernyataan manakah yang BENAR?**
- A. Pembagi rata-rata harus selalu `katalog.length` (`10`), dan *Enhanced `for`* wajib dipakai saat ingin mengganti atau mengisi slot indeks tertentu
- B. Pembagi rata-rata harus menggunakan **penghitung jumlah elemen non-`null`** (yaitu `4`, serta dicek `> 0` sebelum membagi), dan **Traditional `for` (`for-i`)** dipakai jika membutuhkan posisi indeks sedangkan ***Enhanced `for`* (`for-each`)** cocok untuk membaca/agregasi tanpa indeks
- C. *Enhanced `for`* otomatis melewatkan elemen `null` tanpa perlu menulis `if (p != null)`
- D. Rata-rata tidak dapat dihitung jika ada satu saja elemen yang bernilai `null`

> **Kunci & Pembahasan No. 50 — Jawaban: B**  
> Pada array of objects terisi sebagian (`PD14`), membagi dengan `katalog.length` membuat rata-rata salah karena ikut menghitung slot kosong `null`; pembagi wajib memakai pencacah `jumlahItem` (dengan syarat `jumlahItem > 0`). Selain itu, *enhanced `for`* **tidak** otomatis melewatkan `null` (tetap wajib `if (p != null)`), dan jika kita perlu mengisi/mengubah/menghapus elemen berdasarkan posisi indeks, kita harus memakai *traditional `for`*.
