# Rangkuman Lengkap UAS Statistika & Teori Peluang (CIF61302)

> **Info Pelaksanaan UAS:**
> - **Format:** 5 soal essay
> - **Perlengkapan:** Kalkulator (non-HP) + **Open 1 lembar A4 (1 halaman/muka)** (dari file `Cheatsheet_A4_UAS_STP.html`)
> - **Cakupan Materi (Setelah UTS):**
>   1. Pencacahan dan Kombinatorika (`9. Ruang Sampel (1).pdf`)
>   2. Teori Peluang (`10.Teori Peluang (1).pdf`)
>   3. Teorema Bayes & Implementasi Naïve Bayes (`11.Teorema Bayes.pdf` & `12. Implementasi Teorema Bayes.pdf`)
>   4. Regresi Linier Sederhana (`Tambahan Regresi Korelasi.pdf`)
>   5. Korelasi Pearson & Spearman (`Tambahan Regresi Korelasi.pdf` & `7. Eksplorasi Data Sederhana.pdf`)

---

## Peta Cepat Keterkaitan 5 Topik

1. **Pencacahan & Kombinatorika** digunakan untuk menghitung banyaknya anggota ruang sampel $n(S)$ dan banyaknya kejadian $n(A)$ pada soal **Teori Peluang**.
2. **Teori Peluang** membahas peluang dasar $P(A) = \frac{n(A)}{n(S)}$, peluang majemuk (saling lepas, tidak saling lepas, komplemen, saling bebas), serta **peluang bersyarat** $P(A \mid B)$.
3. **Teorema Bayes** membalik peluang bersyarat yang sudah diketahui ($P(B \mid A_i)$) untuk mencari probabilitas sebabnya ($P(A_i \mid B)$), dan diperluas ke banyak fitur menjadi **Naïve Bayes Classifier**.
4. **Korelasi** mengukur **arah dan kekuatan** hubungan dua variabel ($r$ untuk linier/numerik, $\rho$ untuk peringkat/monotonik).
5. **Regresi Linier Sederhana** membangun **persamaan prediksi** $\hat{Y} = a + bX$ serta mengukur seberapa besar variasi $Y$ dijelaskan oleh $X$ melalui **Koefisien Determinasi ($R^2$ / $KD$)**, di mana $R^2 = r^2$.

---

## Topik 1: Pencacahan dan Kombinatorika

> **Inti Konsep (Versi Bahasa Simpel):**
> Pencacahan itu intinya **menghitung ada berapa banyak cara/kemungkinan** tanpa harus menuliskannya satu per satu secara manual.
> - Kalau soal menyuruh **pilih salah satu saja** (*"atau"*), tinggal **ditambah**.
> - Kalau harus **dilakukan semua bertahap** (*"dan"*), tinggal **dikalikan**.
> - Kalau ambil beberapa objek dari kumpulan tanpa pengembalian, cek satu pertanyaan saja: **urutannya ngaruh tidak?** (misal Ketua vs Wakil itu beda = **Permutasi**; kalau cuma pilih 3 anggota tim tanpa jabatan = **Kombinasi**).

### 1.1 Definisi Inti
- **Ruang Sampel ($S$):** Himpunan semua kemungkinan hasil dari suatu eksperimen acak. Banyak anggotanya disimbolkan $n(S)$.
- **Enumerasi:** Proses memperoleh dan menghitung semua anggota ruang sampel secara langsung, dapat dilakukan dengan:
  1. **Mendaftar** seluruh elemen himpunan, misalnya 2 bit paket WiFi: $S = \{00, 01, 10, 11\}$, $n(S) = 4$.
  2. **Diagram pohon (tree diagram)** untuk percobaan bertahap.
  3. **Tabel** untuk kombinasi dua kategori.

### 1.2 Rumus-Rumus Utama

1. **Aturan Penjumlahan** *(pilihan saling terpisah / tidak bisa dilakukan bersamaan)*:
   $$\text{Total cara} = n_1 + n_2 + \dots + n_m$$
2. **Aturan Perkalian** *(tahapan berurutan / dilakukan bersama-sama)*:
   $$\text{Total cara} = n_1 \times n_2 \times \dots \times n_m$$
   *(Khusus penyusunan $r$ posisi dari $n$ pilihan dengan **pengembalian / boleh berulang**: $n^r$).*
3. **Faktorial:**
   $$n! = n \times (n-1) \times (n-2) \times \dots \times 3 \times 2 \times 1, \quad \text{dengan } 0! = 1$$
4. **Permutasi** *(tanpa pengembalian, **urutan diperhatikan** sehingga $AB \neq BA$)*:
   $${}_nP_r = P(n, r) = \frac{n!}{(n - r)!}$$
   - *Catatan tambahan:* Jika menyusun $n$ objek dengan ada unsur kembar sebanyak $k_1, k_2, \dots$: $P = \frac{n!}{k_1! \, k_2! \cdots}$. Jika disusun melingkar (siklis): $P_{\text{siklis}} = (n-1)!$.
5. **Kombinasi** *(tanpa pengembalian, **urutan tidak diperhatikan** sehingga $AB = BA$)*:
   $${}_nC_r = C(n, r) = \binom{n}{r} = \frac{n!}{r!\,(n - r)!}$$

### 1.3 Kapan Memakai Rumus yang Mana? (Ciri-Ciri Soal)

| Kondisi / Kata Kunci pada Soal | Metode / Rumus | Contoh Kasus di Slide |
| :--- | :--- | :--- |
| Memilih **salah satu saja**, ada kata **"atau"**, pekerjaan tidak bisa bersamaan | **Aturan Penjumlahan** ($n_1 + n_2$) | Memilih 1 dari 9 merk celana *atau* 5 merk kemeja ($9+5=14$); naik pesawat (5) *atau* kapal (3). |
| Tahapan **berurutan**, ada kata **"dan"**, **boleh berulang** / ada pengembalian | **Aturan Perkalian** ($n_1 \times n_2 \times \dots$) | PIN 4 digit bebas berulang ($10^4 = 10.000$); format `LX-NN` ($5 \times 10 \times 10 = 500$); 9 kemeja dan 6 celana ($9\times 6=54$). |
| Tanpa pengembalian ("harus berbeda"), **urutan/posisi/jabatan penting** (PIN berbeda, password, ketua–wakil, juara 1–2–3) | **Permutasi** $P(n, r)$ | PIN 4 digit berbeda: $P(10,4) = 5040$; Password 3 huruf beda & 2 angka beda: $P(6,3) \times P(5,2)$. |
| Tanpa pengembalian, **urutan tidak penting** (memilih tim, panitia, supplier, himpunan bagian) | **Kombinasi** $C(n, r)$ | Memilih 3 dari 5 supplier: $C(5,3)=10$; tim *code review* 3 dari 8 programmer: $C(8,3)=56$. |

### 1.4 Jebakan Umum Topik 1
- **Tertukar "atau" vs "dan":** Jangan mengalikan kasus yang bersifat pilihan eksklusif (hanya boleh pilih salah satu).
- **Lupa mengecek pengulangan:** Kata *"berbeda"* / *"tidak berulang"* memaksa slot berkurang ($10 \times 9 \times 8 \times 7$), sedangkan *"boleh berulang"* tetap ($10 \times 10 \times 10 \times 10$).
- **Soal gabungan Kombinasi + Permutasi:** Sering muncul soal memilih anggota tim (tanpa urutan $\to$ Kombinasi), lalu menunjuk jabatan di dalam tim (ada urutan $\to$ Permutasi).

---

### 1.5 Contoh Soal Essay & Pembahasan (Topik 1)

**Soal (Adaptasi Latihan 5 PDF 9):**
Sebuah tim kompetisi pemrograman terdiri dari **7 mahasiswa**. Akan dipilih **4 mahasiswa** untuk mengikuti kompetisi. Dari empat mahasiswa yang terpilih, **satu orang** ditunjuk sebagai **ketua tim** dan **satu orang** sebagai **wakil ketua**. Berapa banyak cara membentuk tim sekaligus menentukan ketua dan wakil ketua tersebut?

**Pembahasan Langkah demi Langkah:**

1. **Identifikasi masalah:**
   Proses terdiri dari dua tahap berurutan (harus dilakukan keduanya $\to$ gunakan **Aturan Perkalian**):
   - **Tahap 1:** Memilih 4 orang dari 7 mahasiswa tanpa memperhatikan urutan $\to$ **Kombinasi**.
   - **Tahap 2:** Menunjuk 2 jabatan berbeda (ketua dan wakil ketua) dari 4 orang terpilih. Karena posisi ketua $\neq$ wakil ketua (urutan diperhatikan) $\to$ **Permutasi**.

2. **Hitung Tahap 1 (Memilih 4 anggota tim dari 7 mahasiswa):**
   $$C(7, 4) = \frac{7!}{4!\,(7 - 4)!} = \frac{7 \times 6 \times 5 \times 4!}{4! \times 3 \times 2 \times 1} = \frac{7 \times 6 \times 5}{6} = 35 \text{ cara}$$

3. **Hitung Tahap 2 (Memilih 1 ketua dan 1 wakil ketua dari 4 anggota terpilih):**
   $$P(4, 2) = \frac{4!}{(4 - 2)!} = \frac{4 \times 3 \times 2!}{2!} = 4 \times 3 = 12 \text{ cara}$$

4. **Gabungkan dengan Aturan Perkalian:**
   $$\text{Total cara} = C(7, 4) \times P(4, 2) = 35 \times 12 = 420 \text{ cara}$$

5. **Cek Silang (Cara Alternatif):**
   Tunjuk ketua & wakil dulu dari 7 mahasiswa ($P(7,2) = 7 \times 6 = 42$), lalu pilih 2 anggota biasa dari 5 mahasiswa tersisa ($C(5,2) = 10$). Total $= 42 \times 10 = 420$ cara (cocok!).

**Kesimpulan:** Terdapat **420 cara** membentuk tim sekaligus menentukan ketua dan wakil ketuanya.

---

## Topik 2: Teori Peluang

> **Inti Konsep (Versi Bahasa Simpel):**
> Peluang itu cuma **membandingkan bagian yang kita inginkan terhadap total semua kemungkinan**, nilainya selalu antara $0$ (mustahil) sampai $1$ (pasti).
> - Trik paling sering keluar di UAS: kalau ditanya **"minimal 1 berhasil"**, jangan hitung satu-satu—hitung saja **$1 - P(\text{semua gagal})$**!
> - Cara baca notasi $P(A \mid B)$ dengan suara: **"Peluang $A$ terjadi, JIKA SUDAH DIKETAHUI $B$ terjadi."** Yang di kanan garis `|` itu selalu menjadi patokan baru (penyebut).

### 2.1 Definisi & Sifat-Sifat Peluang
- **Probabilitas ($P(A)$):** Besarnya kemungkinan terjadinya kejadian $A$.
- **Sifat-sifat dasar:**
  1. $0 \le P(A) \le 1$ (inklusif).
  2. $P(A) = 1$ berarti kejadian $A$ pasti terjadi; $P(A) = 0$ berarti $A$ mustahil terjadi.
  3. Jumlah peluang semua titik sampel di $S$ sama dengan $1$: $P(S) = 1$.
  4. **Aturan Komplemen:** Jika $\bar{A}$ (atau $A'$) adalah kejadian bukan $A$, maka:
     $$P(A) + P(\bar{A}) = 1 \iff P(\bar{A}) = 1 - P(A)$$
- **Persamaan Umum Peluang Klasik:**
  $$P(A) = \frac{n(A)}{n(S)}$$
  *(Contoh: pengiriman 1 byte = 8 bit WiFi, peluang salah paling banyak 2 bit $\to$ $n(S)=2^8=256$, $n(A) = {}_8C_0 + {}_8C_1 + {}_8C_2 = 1 + 8 + 28 = 37$, sehingga $P(A) = \frac{37}{256}$).*

### 2.2 Rumus Peluang Majemuk (2 Kejadian atau Lebih)

1. **Kejadian Saling Lepas (*Mutually Exclusive*):**
   Kedua kejadian **tidak dapat terjadi bersamaan** ($A \cap B = \emptyset$).
   $$P(A \cap B) = 0 \qquad \text{dan} \qquad P(A \cup B) = P(A) + P(B)$$

2. **Kejadian Tidak Saling Lepas:**
   Terdapat **irisan** antara $A$ dan $B$ (bisa terjadi bersamaan).
   $$P(A \cup B) = P(A) + P(B) - P(A \cap B)$$
   $$P(A \cap B) = P(A) + P(B) - P(A \cup B)$$

3. **Kejadian Saling Komplementer:**
   $$P(A) + P(\bar{A}) = 1 \implies P(\bar{A}) = 1 - P(A)$$
   *Trik "Paling Sedikit 1":* $P(\text{minimal 1 berhasil}) = 1 - P(\text{semua gagal})$.

4. **Kejadian Saling Bebas (*Independent*):**
   Terjadinya $A$ **tidak memengaruhi** peluang terjadinya $B$.
   $$P(A \cap B) = P(A) \times P(B)$$
   $$P(A \cup B) = P(A) + P(B) - P(A) \times P(B)$$
   > **Peringatan Penting:**
   > - **Saling Lepas $\neq$ Saling Bebas!** Jika dua kejadian saling lepas ($P(A \cap B)=0$) dan keduanya punya peluang $>0$, mereka justru **tidak** saling bebas karena terjadinya $A$ membuat $B$ mustahil terjadi.
   > - Pada slide kuliah (`10.Teori Peluang (1).pdf` hal. 16), tertulis $P(A \cup B) = P(A) + P(B)$ untuk kejadian saling bebas—itu adalah *typo* karena dua kejadian independen tetap bisa terjadi bersamaan ($P(A \cap B) = P(A)P(B) > 0$), sehingga irisannya **wajib dikurangi**.

5. **Peluang Bersyarat (*Conditional Probability / Dependent*):**
   Peluang terjadinya $A$ **dengan syarat** kejadian $B$ sudah diketahui terjadi ($P(B) > 0$):
   $$P(A \mid B) = \frac{P(A \cap B)}{P(B)}$$
   Dari sini diperoleh **Aturan Perkalian Umum**:
   $$P(A \cap B) = P(A \mid B) \times P(B) = P(B \mid A) \times P(A)$$

### 2.3 Panduan Cepat Memilih Rumus (dan Membaca Tabel Kontingensi)
- Ada kata **"atau"** $\to$ gunakan gabungan ($\cup$). Cek dulu: bisakah terjadi bersamaan? Jika tidak bisa $\to$ Saling Lepas ($+$); jika bisa $\to$ kurangi irisan ($- P(A \cap B)$).
- Ada kata **"dan"** / **"keduanya"** $\to$ gunakan irisan ($\cap$). Cek: apakah independen (misal 2 dadu, 2 sistem terpisah)? Jika ya $\to P(A) \times P(B)$. Jika saling lepas dalam 1 percobaan (misal 1 pertandingan: Andi menang *dan* Joni menang) $\to 0$.
- Ada frasa **"dengan syarat..."**, **"jika diketahui..."**, **"bila pada suatu hari..."** $\to$ gunakan **Peluang Bersyarat**. Peristiwa setelah kata *"jika diketahui"* menjadi **penyebut** $P(B)$!
- **Membaca Tabel Kontingensi (2 arah):**
  - *Peluang marginal* $P(A)$ = Total baris/kolom $A \div$ Grand Total.
  - *Peluang irisan* $P(A \cap B)$ = Sel perpotongan $(A,B) \div$ Grand Total.
  - *Peluang bersyarat* $P(A \mid B)$ = Sel perpotongan $(A,B) \div$ **Total baris/kolom $B$** (ruang sampel menyempit hanya pada $B$).

---

### 2.4 Contoh Soal Essay & Pembahasan (Topik 2)

**Soal (Gabungan Latihan PDF 10 — Tabel Pertandingan & Sistem ATM):**
Tabel berikut mencatat hasil **20 pertandingan** bulutangkis antara Andi dan Joni (tidak ada hasil seri):

| Cuaca | Andi Menang ($A$) | Joni Menang ($J$) | Total |
| :--- | :---: | :---: | :---: |
| **Cerah ($C$)** | 4 | 9 | **13** |
| **Mendung ($M$)** | 5 | 2 | **7** |
| **Total** | **9** | **11** | **20** |

Tentukan:
a) Tanpa memperhatikan cuaca, berapa peluang Andi menang?
b) Tanpa memperhatikan cuaca, berapa peluang Andi dan Joni menang pada satu pertandingan yang sama?
c) Jika dipilih satu pertandingan acak, berapa peluang Andi menang **atau** cuaca cerah?
d) Jika ramalan menyatakan Selasa cerah dan Rabu mendung, pada hari apa sebaiknya Andi menantang Joni?
e) Jika suatu hari diketahui Joni menang, berapa peluang hari itu cuacanya mendung?

*(Bonus Sistem Independen — Latihan PDF 10 hal. 20):* Suatu sistem ATM memiliki sistem utama (peluang rusak $6\%$) dan sistem cadangan (peluang rusak $10\%$) yang bekerja terpisah. Berapa peluang ATM berjalan normal (paling tidak 1 sistem berjalan normal)?

**Pembahasan Langkah demi Langkah:**

- **a) Peluang Andi menang ($P(A)$) — Peluang Klasik / Marginal:**
  $$P(A) = \frac{n(A)}{n(S)} = \frac{9}{20} = 0{,}45 \text{ (atau } 45\%)$$

- **b) Peluang Andi dan Joni menang bersamaan ($P(A \cap J)$) — Kejadian Saling Lepas:**
  Dalam satu pertandingan hanya ada satu pemenang, sehingga $A$ dan $J$ saling lepas ($A \cap J = \emptyset$):
  $$P(A \cap J) = 0$$

- **c) Peluang Andi menang atau cuaca cerah ($P(A \cup C)$) — Tidak Saling Lepas:**
  Karena ada pertandingan saat cuaca cerah dan Andi menang ($n(A \cap C) = 4$), gunakan rumus tidak saling lepas:
  $$P(A \cup C) = P(A) + P(C) - P(A \cap C) = \frac{9}{20} + \frac{13}{20} - \frac{4}{20} = \frac{18}{20} = 0{,}90 \text{ (atau } 90\%)$$

- **d) Memilih hari bertanding — Perbandingan Peluang Bersyarat:**
  - Peluang Andi menang jika hari **Cerah** (Selasa):
    $$P(A \mid C) = \frac{P(A \cap C)}{P(C)} = \frac{4/20}{13/20} = \frac{4}{13} \approx 0{,}3077 \text{ (atau } 30{,}77\%)$$
  - Peluang Andi menang jika hari **Mendung** (Rabu):
    $$P(A \mid M) = \frac{P(A \cap M)}{P(M)} = \frac{5/20}{7/20} = \frac{5}{7} \approx 0{,}7143 \text{ (atau } 71{,}43\%)$$
  - **Kesimpulan:** Karena $P(A \mid M) > P(A \mid C)$, sebaiknya Andi menantang Joni pada **hari Rabu (mendung)**.

- **e) Peluang mendung jika diketahui Joni menang ($P(M \mid J)$) — Peluang Bersyarat:**
  Syaratnya adalah *Joni menang* ($J$), sehingga penyebutnya adalah $P(J) = \frac{11}{20}$:
  $$P(M \mid J) = \frac{P(M \cap J)}{P(J)} = \frac{2/20}{11/20} = \frac{2}{11} \approx 0{,}1818 \text{ (atau } 18{,}18\%)$$

- **Pembahasan Bonus (Sistem ATM — Saling Bebas + Komplemen):**
  Misal $U_r = \text{sistem utama rusak}$ ($P(U_r)=0{,}06$) dan $C_r = \text{cadangan rusak}$ ($P(C_r)=0{,}10$). Keduanya bekerja terpisah (**saling bebas**).
  ATM gagal total hanya jika **keduanya rusak bersamaan**:
  $$P(\text{gagal total}) = P(U_r \cap C_r) = P(U_r) \times P(C_r) = 0{,}06 \times 0{,}10 = 0{,}006$$
  Dengan **aturan komplemen**, peluang paling tidak 1 sistem berjalan normal adalah:
  $$P(\text{normal}) = 1 - P(\text{gagal total}) = 1 - 0{,}006 = 0{,}994 \text{ (atau } 99{,}4\%)$$

---

## Topik 3: Teorema Bayes & Implementasi Naïve Bayes

> **Inti Konsep (Versi Bahasa Simpel):**
> - **Teorema Bayes** dipakai untuk **membalik peluang**. Contoh: kita tahu *"kalau sakit TBC, hasil X-ray positifnya $90\%$."* Tapi pasien datang dengan **hasil X-ray sudah positif**, lalu tanya: *"berapa peluang saya benar-benar sakit TBC?"* Caranya: hitung `(peluang jalur yang ditanya) ÷ (jumlah peluang semua jalur yang bikin hasil positif)`.
> - **Naïve Bayes** itu versi banyak cirinya (dipakai komputer untuk tebak Spam/Ham atau Malware). Tinggal kalikan **peluang kelas** dikali **peluang tiap ciri**, bandingkan skornya antar kelas, lalu ubah jadi persentase!
> - **Trik Laplace Smoothing:** Kalau ada satu ciri yang angkanya **0**, perkalian skor bakal hancur jadi **0** semua. Obatnya: tambah **`+1`** di atas (pembilang), dan tambah **`+2`** (kalau fiturnya Ya/Tidak), **`+k`** (kalau ada $k$ pilihan), atau **`+|V|`** (kalau hitung kata teks) di bawah (penyebut). Contoh: $\frac{0}{4}$ berubah jadi $\frac{0+1}{4+2} = \frac{1}{6}$.

### 3.1 Hukum Peluang Total & Teorema Bayes (PDF 11)
Misalkan $A_1, A_2, \dots, A_n$ adalah kejadian yang saling lepas dan mempartisi ruang sampel ($\sum P(A_i) = 1$), dan $B$ adalah suatu kejadian/bukti yang diamati:

1. **Hukum Peluang Total (*Law of Total Probability*):**
   $$P(B) = \sum_{i=1}^{n} P(B \mid A_i) \, P(A_i) = P(B \mid A_1)P(A_1) + P(B \mid A_2)P(A_2) + \dots + P(B \mid A_n)P(A_n)$$

2. **Teorema Bayes:**
   Digunakan untuk memperbarui keyakinan tentang penyebab $A_i$ setelah bukti $B$ teramati (membalik $P(B \mid A_i)$ menjadi $P(A_i \mid B)$):
   $$P(A_i \mid B) = \frac{P(B \mid A_i) \, P(A_i)}{P(B)} = \frac{P(B \mid A_i) \, P(A_i)}{\sum_{j=1}^{n} P(B \mid A_j) \, P(A_j)}$$

3. **Arti 4 Komponen dalam Bayes:**
   - **Prior $P(A_i)$:** Peluang awal hipotesis/kelas $A_i$ sebelum melihat bukti baru.
   - **Likelihood $P(B \mid A_i)$:** Peluang bukti/fitur $B$ muncul jika diketahui hipotesis $A_i$ benar.
   - **Evidence $P(B)$:** Peluang total munculnya bukti $B$ (sama untuk semua kelas; menjadi penyebut normalisasi).
   - **Posterior $P(A_i \mid B)$:** Peluang akhir hipotesis $A_i$ setelah memperhitungkan bukti $B$.

### 3.2 Implementasi: Naïve Bayes Classifier (PDF 12)
Jika bukti terdiri dari banyak fitur/atribut $x = (x_1, x_2, \dots, x_n)$ pada kelas/kategori $C$:
- **Asumsi Naïve:** Setiap fitur dianggap **independen secara bersyarat** terhadap kelas $C$:
  $$P(x_1, x_2, \dots, x_n \mid C) = P(x_1 \mid C) \times P(x_2 \mid C) \times \dots \times P(x_n \mid C)$$
- **Skor Kelas & Normalisasi Persentase:**
  $$\text{Skor}(C) = P(C) \times \prod_{i=1}^{n} P(x_i \mid C)$$
  $$P(C \mid x) = \frac{\text{Skor}(C)}{\sum_{k} \text{Skor}(C_k)}$$
  **Keputusan:** Pilih kelas $C$ dengan $\text{Skor}(C)$ (dan $P(C \mid x)$) terbesar.

- **Dua Variasi Penghitungan Fitur di Slide Kuliah (Wajib Dibedakan!):**
  1. **Fitur Biner/Atribut Tabel (Spam 1/0, Login, Deteksi Malware):**
     - Setiap fitur dicek bernilai "Ada/Ya" atau "Tidak".
     - Jika pada data baru sebuah fitur biner bernilai **0 / Tidak**, gunakan **komplemennya**: $P(\text{tidak ada } x_i \mid C) = 1 - P(x_i \mid C)$ (lihat PDF 12 hal. 12–13).
  2. **Frekuensi Kata / Bag-of-Words (Sentimen Review Aplikasi):**
     - Hanya kata kunci $w \in V$ yang **muncul** pada kalimat baru yang dikalikan (jika sebuah kata muncul 2 kali, dikalikan 2 kali; kata yang tidak muncul tidak dikalikan komplemennya — lihat PDF 12 hal. 22–24).

- **Masalah Nilai 0 (*Zero Frequency Problem*) & Laplace Smoothing:**
  Jika ada satu saja likelihood bernilai $0$, maka seluruh hasil perkalian $\text{Skor}(C)$ menjadi $0$. Solusinya adalah **Laplace Smoothing (+1)**:
  - **Fitur Biner (Ada/Tidak, 2 nilai):**
    $$P(x_i \mid C) = \frac{\text{count}(x_i, C) + 1}{N_C + 2}$$
    *(di mana $N_C =$ banyak data di kelas $C$)*
  - **Fitur Kategorikal dengan $k$ kemungkinan nilai:**
    $$P(x_i \mid C) = \frac{\text{count}(x_i, C) + 1}{N_C + k}$$
  - **Teks / Bag-of-Words (Multinomial) dengan kosakata $V$:**
    $$P(w \mid C) = \frac{\text{banyak}(w, C) + 1}{\text{Total semua kemunculan kata di } C + |V|}$$

### 3.3 Membedakan Peluang Bersyarat Biasa vs Teorema Bayes vs Naïve Bayes
- **Peluang Bersyarat Biasa:** Irisan $P(A \cap B)$ dan $P(B)$ sudah bisa dibaca langsung dari tabel kontingensi atau ruang sampel.
- **Teorema Bayes:** Soal memberi **prior** $P(A_i)$ dan peluang bersyarat maju $P(B \mid A_i)$ (misal akurasi tes medis, tingkat cacat per supplier, gangguan per lokasi), lalu menanyakan **peluang terbalik** $P(A_i \mid B)$ setelah hasil/gejala $B$ terjadi.
- **Naïve Bayes:** Diberikan **tabel data latih** (beberapa baris data dengan **banyak fitur** + kolom label/kelas), lalu diminta mengklasifikasikan **1 data baru** beserta persentase posteriornya.

---

### 3.4 Contoh Soal Essay & Pembahasan (Topik 3)

#### Contoh 3A — Teorema Bayes Klasik (Latihan 5 PDF 11: Uji Sinar-X TBC)
**Soal:**
Diketahui pada suatu populasi hanya $0{,}1\%$ penduduknya menderita penyakit TBC. Jika seorang penderita TBC diuji dengan sinar-X, peluang hasil pemeriksaan mendeteksi TBC adalah $90\%$ (dan $10\%$ gagal mendeteksi). Jika orang bukan penderita TBC diuji, $99\%$ hasilnya negatif dan $1\%$ positif palsu mendeteksi TBC. Bila seseorang dipilih secara acak, diperiksa sinar-X, dan **hasilnya terdeteksi menderita TBC**, berapakah probabilitas orang tersebut **benar-benar menderita TBC**?

**Pembahasan Langkah demi Langkah:**

1. **Definisikan kejadian & data yang diketahui:**
   - $T$ = benar-benar menderita TBC $\implies P(T) = 0{,}1\% = 0{,}001$ *(Prior)*
   - $T'$ = tidak menderita TBC $\implies P(T') = 1 - 0{,}001 = 0{,}999$
   - $+$ = hasil sinar-X mendeteksi TBC (positif)
   - Likelihood: $P(+ \mid T) = 90\% = 0{,}90$, dan $P(+ \mid T') = 1\% = 0{,}01$.
   - Ditanya: $P(T \mid +)$ *(Posterior)*.

2. **Hitung Peluang Total hasil positif $P(+)$ (*Evidence*):**
   $$P(+) = P(+ \mid T)P(T) + P(+ \mid T')P(T')$$
   $$P(+) = (0{,}90)(0{,}001) + (0{,}01)(0{,}999) = 0{,}0009 + 0{,}00999 = 0{,}01089$$

3. **Hitung Posterior dengan Teorema Bayes:**
   $$P(T \mid +) = \frac{P(+ \mid T) \, P(T)}{P(+)} = \frac{0{,}0009}{0{,}01089} \approx 0{,}08264 = 8{,}26\%$$

4. **Kesimpulan:** Meskipun tes sinar-X terdeteksi positif, peluang orang tersebut benar-benar menderita TBC hanya sekitar **$8{,}26\%$** (karena prior penderita TBC di populasi sangat kecil, yakni $0{,}1\%$).

---

#### Contoh 3B — Naïve Bayes (Latihan PDF 12 hal. 26: Deteksi Malware)
**Soal:**
Sebuah antivirus memiliki data latih **10 file**, terdiri dari **3 Malware ($M$)** dan **7 Bukan Malware ($B$)** dengan karakteristik sebagai berikut:

| Karakteristik (Fitur) | Malware ($N_M = 3$) | Bukan Malware ($N_B = 7$) |
| :--- | :---: | :---: |
| Didownload dari internet ($D$) | 3 | 3 |
| File Executable `.exe` ($E$) | 2 | 2 |
| Terenkripsi ($K$) | 1 | 5 |

Ada **file baru** dengan ciri: **didownload dari internet ($D=\text{Ya}$), bertipe `.exe` ($E=\text{Ya}$), dan TIDAK terenkripsi ($K=\text{Tidak}$)**.
1) Hitung Prior $P(M)$ dan $P(B)$.
2) Tentukan Likelihood setiap kelas untuk ciri file baru tersebut.
3) Hitung skor masing-masing kategori & normalisasikan menjadi probabilitas (%).
4) Tentukan klasifikasi file baru tersebut!

**Pembahasan Langkah demi Langkah:**

1. **Hitung Peluang Prior:**
   $$P(M) = \frac{3}{10} = 0{,}3 \qquad P(B) = \frac{7}{10} = 0{,}7$$

2. **Hitung Likelihood dari Tabel Latih (cek ada nilai 0 atau tidak):**
   Tidak ada frekuensi yang bernilai 0 untuk komponen yang dibutuhkan (bahkan komplemennya pun tidak 0), sehingga **tidak perlu Laplace Smoothing**.
   - Untuk kelas **Malware ($M$)** ($N_M = 3$):
     - $P(D=\text{Ya} \mid M) = \frac{3}{3} = 1$
     - $P(E=\text{Ya} \mid M) = \frac{2}{3} \approx 0{,}6667$
     - Karena $K=\text{Ya}$ berpeluang $\frac{1}{3}$, maka $P(K=\text{Tidak} \mid M) = 1 - \frac{1}{3} = \frac{2}{3} \approx 0{,}6667$
   - Untuk kelas **Bukan Malware ($B$)** ($N_B = 7$):
     - $P(D=\text{Ya} \mid B) = \frac{3}{7} \approx 0{,}4286$
     - $P(E=\text{Ya} \mid B) = \frac{2}{7} \approx 0{,}2857$
     - Karena $K=\text{Ya}$ berpeluang $\frac{5}{7}$, maka $P(K=\text{Tidak} \mid B) = 1 - \frac{5}{7} = \frac{2}{7} \approx 0{,}2857$

3. **Hitung Skor Naïve Bayes Tiap Kelas:**
   $$\text{Skor}(M) = 0{,}3 \times 1 \times \frac{2}{3} \times \frac{2}{3} = \frac{3}{10} \times \frac{4}{9} = \frac{2}{15} \approx 0{,}1333$$
   $$\text{Skor}(B) = 0{,}7 \times \frac{3}{7} \times \frac{2}{7} \times \frac{2}{7} = \frac{7}{10} \times \frac{12}{343} = \frac{6}{245} \approx 0{,}0245$$

4. **Normalisasi ke Persentase & Keputusan:**
   $$\text{Total Skor} = 0{,}1333 + 0{,}0245 = 0{,}1578 \quad \left(\text{eksak: } \frac{116}{735}\right)$$
   $$P(M \mid \text{file}) = \frac{0{,}1333}{0{,}1578} \approx 0{,}8448 = \mathbf{84{,}48\%}$$
   $$P(B \mid \text{file}) = \frac{0{,}0245}{0{,}1578} \approx 0{,}1552 = \mathbf{15{,}52\%}$$
   **Kesimpulan:** Karena $P(M \mid \text{file}) > P(B \mid \text{file})$ ($84{,}48\% > 15{,}52\%$), maka file baru tersebut diklasifikasikan sebagai **Malware**.

---

## Topik 4: Regresi Linier Sederhana

> **Inti Konsep (Versi Bahasa Simpel):**
> Regresi itu membuat **rumus garis lurus** ($\hat{Y} = a + bX$) supaya kita bisa **menebak/memprediksi nilai $Y$** (misal Nilai UAS) kalau diketahui $X$ (misal Jam Belajar).
> - **$a$** = titik awal (nilai $\hat{Y}$ saat $X=0$); **$b$** = kenaikan/penurunan $\hat{Y}$ tiap $X$ nambah $1$.
> - **Jangan hafalkan rumus panjang satu-satu!** Di ujian, cukup buat **tabel 5 kolom** ($X, Y, X^2, XY, Y^2$), jumlahkan ke bawah, lalu hitung **3 angka bantu ($A, B, C$)** di kalkulator. Ingat di kalkulator: **kuadratkan dulu per baris lalu jumlah ($\sum X^2$), jangan jumlahkan dulu baru dikuadrat ($\sum X)^2$!**
> - **Koefisien Determinasi ($KD$)** mengukur seberapa bagus rumus tebakan kita (makin dekat $100\%$, makin akurat).

### 4.1 Definisi Inti
- **Regresi Linier Sederhana:** Metode untuk memodelkan hubungan linier antara satu variabel bebas/prediktor ($X$) dan satu variabel terikat/respon ($Y$) guna **memprediksi nilai $Y$** berdasarkan $X$.
- **Bentuk Umum Persamaan Regresi:**
  $$\hat{Y} = a + bX$$
  - $\hat{Y}$ (*Y-topi*): Nilai prediksi variabel terikat.
  - $X$: Variabel bebas (input).
  - $a$: **Konstanta / Intersep** (nilai prediksi $\hat{Y}$ saat $X = 0$).
  - $b$: **Koefisien Regresi / Slope / Kemiringan** (perubahan rata-rata $\hat{Y}$ setiap $X$ bertambah $1$ satuan).
  - $n$: Banyaknya pasangan data $(X_i, Y_i)$.

### 4.2 Rumus Regresi & Koefisien Determinasi

Agar **cepat dan minim salah pencet di kalkulator**, hitung dulu 3 besaran bantu $A, B, C$ dari tabel 5 kolom ($X, Y, X^2, XY, Y^2$):
$$A = n\sum XY - (\sum X)(\sum Y)$$
$$B = n\sum X^2 - (\sum X)^2$$
$$C = n\sum Y^2 - (\sum Y)^2$$

1. **Koefisien Kemiringan ($b$):**
   $$b = \frac{n\sum XY - (\sum X)(\sum Y)}{n\sum X^2 - (\sum X)^2} = \frac{A}{B}$$
2. **Konstanta ($a$):** *(Wajib hitung $b$ dulu baru $a$!)*
   $$a = \frac{\sum Y - b\sum X}{n} = \bar{Y} - b\bar{X}$$
3. **Nilai Prediksi & Galat/Residual ($e_i$):**
   $$\hat{Y}_i = a + bX_i, \qquad e_i = Y_i - \hat{Y}_i$$
4. **Koefisien Determinasi ($R^2$ dan $KD$):**
   Mengukur seberapa baik model regresi menjelaskan variasi data $Y$ (bernilai $0 \le R^2 \le 1$, atau $0\% \le KD \le 100\%$):
   $$R^2 = \frac{\left[n\sum XY - (\sum X)(\sum Y)\right]^2}{\left[n\sum X^2 - (\sum X)^2\right]\left[n\sum Y^2 - (\sum Y)^2\right]} = \frac{A^2}{B \cdot C} = r^2$$
   $$KD = R^2 \times 100\%$$

### 4.3 Kapan Memakai Regresi Linier & Template Kalimat Interpretasi Essay
- **Ciri Soal:** Diberikan tabel data pasangan numerik $(X, Y)$ lalu diminta mencari *persamaan regresi*, *memprediksi/memperkirakan* nilai $Y$ untuk suatu $X$ tertentu, atau menghitung *koefisien determinasi ($R^2$ / $KD$)*.
- **Template Interpretasi (Wajib ditulis di Essay agar poin penuh!):**
  - *Slope ($b$):* "Jika $b > 0$, setiap kenaikan 1 satuan $X$ akan meningkatkan prediksi $Y$ sebesar $b$ satuan (jika $b < 0$, menurunkan sebesar $|b|$ satuan)."
  - *Determinasi ($KD$):* "Koefisien determinasi sebesar $KD\%$ menunjukkan bahwa $KD\%$ variasi nilai $Y$ dapat dijelaskan oleh variasi $X$ melalui model regresi linier, sedangkan sisanya $(100 - KD)\%$ dijelaskan oleh faktor lain di luar model."

---

### 4.4 Contoh Soal Essay & Pembahasan (Topik 4)

**Soal:**
Berikut data 5 mahasiswa mengenai lama waktu belajar per minggu ($X$, dalam jam) dan nilai UAS ($Y$):

| Mahasiswa | Jam Belajar ($X$) | Nilai UAS ($Y$) |
| :---: | :---: | :---: |
| 1 | 2 | 55 |
| 2 | 4 | 65 |
| 3 | 6 | 70 |
| 4 | 8 | 85 |
| 5 | 10 | 95 |

a) Tentukan persamaan regresi linier sederhana $\hat{Y} = a + bX$.
b) Prediksikan nilai UAS mahasiswa yang belajar selama **7 jam** seminggu.
c) Hitung Koefisien Determinasi ($R^2$ dan $KD\%$) serta berikan interpretasinya!

**Pembahasan Langkah demi Langkah:**

1. **Buat Tabel Bantu 5 Kolom ($n = 5$):**

| No | $X$ | $Y$ | $X^2$ | $XY$ | $Y^2$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 2 | 55 | 4 | 110 | 3.025 |
| 2 | 4 | 65 | 16 | 260 | 4.225 |
| 3 | 6 | 70 | 36 | 420 | 4.900 |
| 4 | 8 | 85 | 64 | 680 | 7.225 |
| 5 | 10 | 95 | 100 | 950 | 9.025 |
| **$\sum$** | **30** | **370** | **220** | **2.420** | **28.400** |

2. **Hitung Besaran Bantu $A, B, C$:**
   $$A = n\sum XY - (\sum X)(\sum Y) = 5(2.420) - (30)(370) = 12.100 - 11.100 = 1.000$$
   $$B = n\sum X^2 - (\sum X)^2 = 5(220) - 30^2 = 1.100 - 900 = 200$$
   $$C = n\sum Y^2 - (\sum Y)^2 = 5(28.400) - 370^2 = 142.000 - 136.900 = 5.100$$

3. **a) Hitung $b$ dan $a$ untuk Persamaan Regresi:**
   $$b = \frac{A}{B} = \frac{1.000}{200} = 5$$
   $$a = \frac{\sum Y - b\sum X}{n} = \frac{370 - 5(30)}{5} = \frac{370 - 150}{5} = \frac{220}{5} = 44$$
   Jadi persamaan regresinya adalah:
   $$\hat{Y} = 44 + 5X$$
   *(Makna: setiap tambahan 1 jam belajar menaikkan prediksi nilai UAS sebesar 5 poin).*

4. **b) Prediksi untuk $X = 7$ jam:**
   $$\hat{Y} = 44 + 5(7) = 44 + 35 = 79$$
   Mahasiswa yang belajar 7 jam diperkirakan mendapat nilai UAS sebesar **79**.

5. **c) Koefisien Determinasi ($R^2$ dan $KD$):**
   $$R^2 = \frac{A^2}{B \cdot C} = \frac{1.000^2}{200 \times 5.100} = \frac{1.000.000}{1.020.000} \approx 0{,}98039$$
   $$KD = 0{,}98039 \times 100\% = \mathbf{98{,}04\%}$$
   **Interpretasi:** Sebesar **$98{,}04\%$** variasi nilai UAS dapat dijelaskan oleh variasi lama jam belajar melalui model regresi linier $\hat{Y} = 44 + 5X$, sedangkan sisanya sebesar **$1{,}96\%$** dipengaruhi oleh faktor lain yang tidak dimasukkan ke dalam model.

---

## Topik 5: Korelasi (Pearson & Spearman)

> **Inti Konsep (Versi Bahasa Simpel):**
> Kalau Regresi dipakai untuk *menebak angka*, **Korelasi** cuma dipakai untuk mengukur **seberapa erat hubungan dua hal dan arahnya ke mana** (nilainya selalu antara **$-1$ sampai $+1$**):
> - Mendekati **$+1$**: kalau $X$ naik, $Y$ ikut naik (searah).
> - Mendekati **$-1$**: kalau $X$ naik, $Y$ malah turun (berlawanan).
> - Mendekati **$0$**: tidak ada hubungan / acak.
> - **Bedanya Pearson vs Spearman:** **Pearson ($r$)** pakai angka aslinya langsung (pakai $A, B, C$ yang sama persis dengan Regresi!). **Spearman ($\rho$)** angkanya diubah dulu jadi **peringkat/ranking** (nilai paling kecil dikasih ranking 1), cocok kalau datanya berupa peringkat atau ada nilai pencilan (*outlier*).

### 5.1 Definisi Inti & Aturan Emas
- **Korelasi:** Ukuran statistik yang menunjukkan **arah** (positif/negatif) dan **kekuatan** hubungan antara dua variabel.
- **Rentang Nilai:** $-1 \le r \le +1$ (Pearson) dan $-1 \le \rho \le +1$ (Spearman).
  - Tanda **$+$** (*hubungan searah*): saat $X$ naik, $Y$ cenderung naik (pada scatter plot, titik miring ke kanan atas).
  - Tanda **$-$** (*hubungan berlawanan*): saat $X$ naik, $Y$ cenderung turun (pada scatter plot, titik miring ke kanan bawah).
  - Nilai **$0$**: tidak ada hubungan linier/monotonik (titik tersebar acak).
- **Aturan Emas (`7. Eksplorasi Data Sederhana.pdf` hal. 13): Korelasi $\neq$ Sebab-Akibat (*Correlation $\neq$ Causation*)!**
  Jangan menulis *"X menyebabkan Y meningkat"*; tulislah *"X dan Y memiliki hubungan/korelasi positif (atau negatif) yang kuat/lemah"*.

### 5.2 Rumus Korelasi Pearson ($r$) & Spearman ($\rho$)

#### A. Korelasi Pearson Product-Moment ($r$)
Mengukur hubungan **linier** pada data **numerik (interval/rasio)**:
$$r = \frac{n\sum XY - (\sum X)(\sum Y)}{\sqrt{\left[n\sum X^2 - (\sum X)^2\right]\left[n\sum Y^2 - (\sum Y)^2\right]}} = \frac{A}{\sqrt{B \cdot C}}$$
*Hubungan dengan Regresi:*
- $r^2 = R^2$ (kuadrat dari Pearson $r$ sama persis dengan Koefisien Determinasi $R^2$).
- **Tanda $r$ selalu sama dengan tanda slope $b$** pada regresi!

#### B. Korelasi Peringkat Spearman ($\rho$)
Mengukur hubungan **monotonik** berdasarkan **peringkat (rank)** (cocok untuk data ordinal atau data numerik yang tidak berdistribusi normal / memiliki outlier):
$$\rho = 1 - \frac{6\sum D_i^2}{n(n^2 - 1)}$$
- $R_X, R_Y$: Peringkat masing-masing data $X$ dan $Y$ (**nilai terkecil diberi peringkat 1**, berikutnya 2, dst.; atau konsisten terbesar = 1 untuk keduanya).
- *Jika ada nilai kembar (ties):* Beri **peringkat rata-rata** dari posisi yang ditempati.
- $D_i = R_{X_i} - R_{Y_i}$ (selisih peringkat tiap baris). **Cek wajib:** $\sum D_i$ harus selalu $= 0$!
- $n$: Banyaknya pasangan data.

### 5.3 Tabel Interpretasi Kekuatan Korelasi ($|r|$ atau $|\rho|$)

| Rentang Nilai Mutlak | Kekuatan Korelasi |
| :---: | :--- |
| $0{,}00 - 0{,}19$ | Sangat lemah / hampir tidak ada korelasi |
| $0{,}20 - 0{,}39$ | Korelasi lemah |
| $0{,}40 - 0{,}59$ | Korelasi sedang / cukup |
| $0{,}60 - 0{,}79$ | Korelasi kuat |
| $0{,}80 - 1{,}00$ | Korelasi sangat kuat ($1{,}00 =$ sempurna) |

### 5.4 Kapan Memakai Pearson vs Spearman?
- Gunakan **Korelasi Pearson ($r$)** jika data berbentuk angka kontinu/interval-rasio, hubungan tampak lurus (linier), dan soal menanyakan *"korelasi linier"* atau sudah berkaitan dengan tabel hitung regresi ($X^2, XY, Y^2$).
- Gunakan **Korelasi Spearman ($\rho$)** jika data berupa **peringkat/ordinal** (misal skala kepuasan, ranking lomba), data numerik memiliki **outlier ekstrem**, atau soal secara eksplisit meminta *Spearman Rank Correlation*.

---

### 5.5 Contoh Soal Essay & Pembahasan (Topik 5)

#### Contoh 5A — Korelasi Pearson ($r$)
**Soal:** Menggunakan data Jam Belajar ($X$) dan Nilai UAS ($Y$) pada Topik 4 ($\sum X=30, \sum Y=370, \sum X^2=220, \sum XY=2.420, \sum Y^2=28.400, n=5$), hitunglah Koefisien Korelasi Pearson ($r$) dan interpretasikan hasilnya!

**Pembahasan:**
1. Gunakan nilai bantu yang sudah diperoleh: $A = 1.000$, $B = 200$, $C = 5.100$.
2. Substitusikan ke rumus Pearson:
   $$r = \frac{A}{\sqrt{B \cdot C}} = \frac{1.000}{\sqrt{200 \times 5.100}} = \frac{1.000}{\sqrt{1.020.000}} \approx \frac{1.000}{1.009{,}95} \approx \mathbf{+0{,}9901}$$
   *(Cek silang: $r^2 = (0{,}9901)^2 \approx 0{,}9803 = R^2$, dan tanda $r$ positif sama seperti tanda $b = +5$).*
3. **Interpretasi:** Nilai $r = +0{,}9901$ menunjukkan adanya **korelasi linier positif yang sangat kuat** antara jam belajar dan nilai UAS (semakin tinggi jam belajar, nilai UAS cenderung semakin tinggi).

#### Contoh 5B — Korelasi Spearman ($\rho$)
**Soal:**
Diketahui data 5 mahasiswa mengenai rata-rata jam bermain game per hari ($X$) dan nilai ujian ($Y$):

| Mahasiswa | Jam Main Game ($X$) | Nilai Ujian ($Y$) |
| :---: | :---: | :---: |
| A | 1 | 92 |
| B | 2 | 85 |
| C | 4 | 78 |
| D | 5 | 80 |
| E | 7 | 65 |

Hitunglah koefisien korelasi Spearman ($\rho$) dan berikan interpretasinya!

**Pembahasan Langkah demi Langkah:**

1. **Beri peringkat ($1 =$ nilai terkecil):**
   - Data $X$: $1(1), 2(2), 4(3), 5(4), 7(5)$
   - Data $Y$ diurutkan: $65(1), 78(2), 80(3), 85(4), 92(5)$

2. **Susun Tabel Bantu Spearman ($n = 5$):**

| Mhs | $X$ | $Y$ | Peringkat $X$ ($R_X$) | Peringkat $Y$ ($R_Y$) | $D_i = R_X - R_Y$ | $D_i^2$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A | 1 | 92 | 1 | 5 | $-4$ | 16 |
| B | 2 | 85 | 2 | 4 | $-2$ | 4 |
| C | 4 | 78 | 3 | 2 | $+1$ | 1 |
| D | 5 | 80 | 4 | 3 | $+1$ | 1 |
| E | 7 | 65 | 5 | 1 | $+4$ | 16 |
| **$\sum$** | — | — | — | — | **$0$** *(Cek OK!)* | **38** |

3. **Hitung Nilai Spearman ($\rho$):**
   $$\rho = 1 - \frac{6\sum D_i^2}{n(n^2 - 1)} = 1 - \frac{6(38)}{5(5^2 - 1)} = 1 - \frac{228}{5(24)} = 1 - \frac{228}{120} = 1 - 1{,}9 = \mathbf{-0{,}90}$$

4. **Interpretasi:**
   Nilai $\rho = -0{,}90$ menunjukkan terdapat **korelasi negatif yang sangat kuat** antara jam bermain game dan nilai ujian. Artinya, semakin tinggi peringkat jam bermain game, peringkat nilai ujian cenderung semakin rendah (namun hasil korelasi saja tidak serta-merta membuktikan hubungan sebab-akibat langsung).

---

## Strategi Menjawab 5 Soal Essay UAS agar Poin Maksimal

Setiap mengerjakan 1 soal essay, ikuti pola 5 langkah ini:
1. **Tulis "Diketahui" & Definisikan Simbol:** Misalkan $A = \dots$, $X = \dots$, $Y = \dots$, $n = \dots$.
2. **Sebutkan Metode/Kondisi:** Misal *"Karena urutan diperhatikan, digunakan Permutasi"* atau *"Karena kejadian saling bebas..."* (dosen memberi poin proses di sini!).
3. **Tulis Rumus Umumnya:** Sebelum memasukkan angka, tuliskan rumusnya terlebih dahulu.
4. **Tunjukkan Tabel Bantu / Substitusi Angka:** Untuk Regresi/Korelasi, selalu gambar tabel 5 kolom atau tabel Spearman lengkap beserta baris $\sum$.
5. **Tulis Kesimpulan + Interpretasi Kalimat:** Jangan berhenti di angka akhir; ubah menjadi kalimat jawaban sesuai pertanyaan soal.
