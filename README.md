# Sistem Pakar Diagnosis Penyakit Gigi dan Mulut
### Implementasi Metode *Backward Chaining* dan *Analytical Hierarchy Process* (AHP)

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](#lisensi)

---

## 📌 Deskripsi Proyek

**Sistem Pakar Diagnosis Penyakit Gigi dan Mulut** adalah aplikasi berbasis kecerdasan buatan (*Expert System*) yang dirancang untuk membantu mengidentifikasi potensi penyakit gigi dan rongga mulut berdasarkan gejala-gejala yang dialami oleh pasien.

Sistem ini memadukan dua pendekatan komplementer:
1. **Backward Chaining (Goal-Driven Reasoning)**: Digunakan sebagai mesin inferensi (*inference engine*) yang bekerja dengan menentukan hipotesis (penyakit) sebagai tujuan (*goal*), kemudian menelusuri mundur fakta-fakta premis (gejala) yang harus dibuktikan.
2. **Analytical Hierarchy Process (AHP)**: Digunakan untuk memberikan pembobotan prioritas gejala pada masing-masing penyakit berdasarkan tingkat kepentingannya (*patognomonik* / kekhasan gejala), serta menghitung skor kepastian diagnosis dengan verifikasi rasio konsistensi (*Consistency Ratio / CR < 0.1*).

Aplikasi dikemas dalam bentuk **Jupyter Notebook interaktif** yang dilengkapi dengan antarmuka formulir *checklist* berbasis `ipywidgets` dan visualisasi grafik perangkingan.

---

## 🚀 Fitur Utama

- **Basis Pengetahuan Komprehensif**:
  - Mencakup **21 Penyakit Gigi & Mulut** yang dikelompokkan ke dalam 4 kategori klinis.
  - Mengintegrasikan kode diagnosa standar medis internasional (**ICD-10** dan **ICD-11**), deskripsi medis, serta rekomendasi tindakan/solusi pengobatan.
  - Memuat **43 Gejala Terstandarisasi** dan **21 Aturan Produksi (IF-THEN Rules)**.
- **Inferensi Cerdas (Backward Chaining)**:
  - Penelusuran berbasis tujuan (*goal-driven*) dengan *working memory* (menghindari redundansi pertanyaan).
  - Mendukung mode penelusuran **Lengkap** (mengevaluasi semua premis untuk akurasi perangkingan) dan mode **Cepat**.
- **Pembobotan Matematis AHP & Uji Konsistensi**:
  - Penentuan skala kepentingan gejala (1–5) dikonversi ke matriks perbandingan berpasangan Saaty (1–9).
  - Perhitungan bobot prioritas (*Eigenvector Method*).
  - Pengujian konsistensi otomatis menggunakan *Consistency Index* (CI) dan *Consistency Ratio* (CR) terhadap *Random Index* (RI) Saaty.
- **Antarmuka Interaktif (*Interactive Checklist*)**:
  - Pengguna cukup mencentang gejala yang dirasakan melalui widget interaktif, tanpa perlu konfirmasi berulang `y/n`.
- **Hasil Diagnosis Multi-Tingkat & Transparan**:
  - Status diagnosis:
    * **TERBUKTI**: 100% premis aturan terpenuhi.
    * **Kemungkinan**: Skor AHP $\ge 0.50$.
    * **Kurang mungkin**: Skor AHP $> 0$ dan $< 0.50$.
  - Rincian penelusuran inferensi, jejak pembuktian rule, matriks AHP, dan visualisasi diagram batang (Matplotlib) untuk 5 ranking teratas.

---

## 🩺 Daftar Penyakit & Kategori Klinis

Sistem mencakup 21 diagnosis penyakit yang terbagi dalam 4 kategori besar:

| Kode | Nama Penyakit | Kategori | Kode ICD-10 |
|:---:|:---|:---|:---:|
| **P1** | Pulpitis Reversibel | Penyakit Pulpa & Periapikal | K04.0 |
| **P2** | Pulpitis Ireversibel | Penyakit Pulpa & Periapikal | K04.0 |
| **P3** | Nekrosis Pulpa | Penyakit Pulpa & Periapikal | K04.1 |
| **P4** | Abses Periapikal | Penyakit Pulpa & Periapikal | K04.6 / K04.7 |
| **P5** | Gingivitis | Penyakit Periodontal | K05.0 / K05.1 |
| **P6** | Periodontitis | Penyakit Periodontal | K05.2 / K05.3 |
| **P7** | Abses Periodontal | Penyakit Periodontal | K05.2 |
| **P8** | Perikoronitis | Penyakit Periodontal | K05.2 |
| **P9** | Karies Email | Kerusakan Jaringan Keras Gigi | K02.0 |
| **P10** | Karies Dentin | Kerusakan Jaringan Keras Gigi | K02.1 |
| **P11** | Abrasi Gigi | Kerusakan Jaringan Keras Gigi | K03.1 |
| **P12** | Atrisi Gigi | Kerusakan Jaringan Keras Gigi | K03.0 |
| **P13** | Erosi Gigi | Kerusakan Jaringan Keras Gigi | K03.2 |
| **P14** | Abfraksi | Kerusakan Jaringan Keras Gigi | K03.8* |
| **P15** | Hipersensitivitas Dentin | Kerusakan Jaringan Keras Gigi | K03.8 |
| **P16** | Fraktur Gigi | Kerusakan Jaringan Keras Gigi | S02.5 |
| **P17** | Stomatitis Aftosa Rekuren (Sariawan) | Mukosa Mulut, Pertumbuhan, Oklusi & Bedah | K12.0 |
| **P18** | Angular Cheilitis | Mukosa Mulut, Pertumbuhan, Oklusi & Bedah | K13.0 |
| **P19** | Impaksi Gigi | Mukosa Mulut, Pertumbuhan, Oklusi & Bedah | K01.1 |
| **P20** | Maloklusi | Mukosa Mulut, Pertumbuhan, Oklusi & Bedah | K07.0–K07.4 |
| **P21** | Alveolitis (*Dry Socket*) | Mukosa Mulut, Pertumbuhan, Oklusi & Bedah | K10.3 |

---

## 🧠 Alur & Metodologi Sistem

```mermaid
flowchart TD
    A([Mulai: Pasien Memilih Gejala]) --> B[Checklist Gejala G1 - G43]
    B --> C[Mesin Inferensi Backward Chaining]
    
    subgraph Inferensi [Proses Backward Chaining]
        C --> D{Tetapkan Hipotesis Penyakit P_i}
        D --> E[Evaluasi Premis Rule R_i]
        E --> F[Cek Gejala yang Terpenuhi]
    end
    
    subgraph AHP_Calc [Perhitungan Bobot AHP]
        F --> G[Matriks Perbandingan Berpasangan Skala Saaty]
        G --> H[Hitung Bobot Prioritas Eigenvector]
        H --> I[Uji Konsistensi: CI & CR < 0.1]
    end
    
    I --> J[Kalkulasi Skor Kepastian & Pemeringkatan]
    J --> K{Status Diagnosis}
    
    K -->|Semua premis cocok| L[Status: TERBUKTI]
    K -->|Skor AHP >= 0.50| M[Status: KEMUNGKINAN]
    K -->|Skor AHP < 0.50| N[Status: KURANG MUNGKIN]
    
    L --> O[Tampilkan Hasil, Solusi Medis, dan Grafik Visualisasi]
    M --> O
    N --> O
    O --> P([Selesai])
```

### 1. Pembobotan Gejala & Skala Saaty
Tingkat kepentingan gejala dinilai dalam rentang 1–5 berdasarkan kekhasannya:
- **1–2**: Gejala umum / pendukung
- **3**: Gejala penting
- **4**: Gejala sangat penting
- **5**: Gejala patognomonik (sangat khas pada penyakit tersebut)

Rasio nilai kepentingan dikonversikan ke skala 1–9 Saaty. Nilai bobot prioritas dihitung menggunakan vektor eigen, lalu diuji rasio konsistensinya:
$$\text{CI} = \frac{\lambda_{\max} - n}{n - 1}$$
$$\text{CR} = \frac{\text{CI}}{\text{RI}}$$
*(Matriks dinyatakan konsisten secara logis jika $\text{CR} < 0.10$)*.

### 2. Penentuan Skor Diagnosa
Skor kepastian diperoleh dari akumulasi bobot prioritas AHP dari seluruh gejala premis yang dialami pasien pada penyakit terkait.

---

## 📁 Struktur Berkas

```text
Sistem Pakar/
│
├── README.md                                                # Dokumentasi proyek
└── sistem_pakar_gigi_menggunakan_backward_chaining_ahp.ipynb # Notebook utama sistem pakar
```

---

## 🛠️ Prasyarat & Instalasi

### 1. Kebutuhan Sistem
- **Python 3.8** atau versi yang lebih baru
- Lingkungan eksekusi Notebook: **Jupyter Notebook**, **JupyterLab**, atau **Visual Studio Code** (dengan ekstensi Jupyter)

### 2. Kloning atau Unduh Repositori
Jika menggunakan Git:
```bash
git clone <URL_REPOSITORI_ANDA>
cd "Sistem Pakar"
```

### 3. Buat dan Aktifkan Virtual Environment (Disarankan)
```bash
# macOS / Linux
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

### 4. Instalasi Dependensi
Instal pustaka Python yang diperlukan:
```bash
pip install numpy pandas matplotlib ipywidgets notebook
```

*(Opsional jika menggunakan JupyterLab)*:
```bash
pip install jupyterlab
```

---

## 💻 Panduan Penggunaan

1. **Jalankan Jupyter Notebook**:
   ```bash
   jupyter notebook sistem_pakar_gigi_menggunakan_backward_chaining_ahp.ipynb
   ```
   *Atau buka file `.ipynb` langsung di Visual Studio Code.*

2. **Jalankan Sel (*Run All Cells*)**:
   - Klik menu **Run > Run All Cells** (atau jalankan sel secara berurutan dari atas ke bawah).
   - Sel awal akan memuat basis pengetahuan (Gejala, Penyakit, Aturan, dan Matriks AHP).

3. **Gunakan Widget Konsultasi (Bagian 7)**:
   - Centang kotak gejala yang sedang dialami pasien pada daftar **Konsultasi Checklist**.
   - Klik tombol **Diagnosa**.

4. **Lihat Hasil Diagnosis**:
   - Sistem akan menampilkan tabel peringkat penyakit beserta statusnya (**TERBUKTI**, **Kemungkinan**, atau **Kurang mungkin**), persentase kecocokan bobot AHP, deskripsi klinis, serta saran tindakan/solusi medis.
   - Grafik batang visualisasi 5 penyakit dengan kecocokan tertinggi akan ditampilkan secara otomatis.
   - Sel Bagian 8 dapat dijalankan untuk menginspeksi matriks perbandingan berpasangan, nilai $\lambda_{\max}$, indeks konsistensi (CI), dan rasio konsistensi (CR).

---

## ⚠️ Penafian Medis (*Medical Disclaimer*)

> **PENTING**:
> Sistem pakar ini dibuat untuk keperluan **penelitian akademis, edukasi, dan penapisan awal (*preliminary screening*)**. Hasil yang diberikan oleh sistem ini merupakan analisis berbasis probabilitas dan aturan pakar, **bukan diagnosis medis definitif**. Untuk penegakan diagnosis yang akurat dan penanganan medis lebih lanjut, pasien disarankan untuk tetap berkonsultasi langsung dengan **dokter gigi profesional**.

---

## 📄 Lisensi

Proyek ini didistribusikan di bawah lisensi **MIT License**. Silakan gunakan, pelajari, dan kembangkan sesuai kebutuhan akademis dan penelitian Anda.
