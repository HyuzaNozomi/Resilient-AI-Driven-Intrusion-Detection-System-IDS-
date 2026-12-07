# Resilient AI Intrusion Detection System (IDS)
### Deteksi Serangan Siber Berbasis Ensemble Learning dengan Mekanisme Fail-Safe, Health Check, dan Hybrid Recovery

Proyek ini membangun sistem deteksi intrusi jaringan (*Intrusion Detection System*) menggunakan algoritma **Ensemble Learning** yang dipadukan dengan teknik penyeimbang data **ADASYN**. Keunggulan utama proyek ini terletak pada arsitektur ketahanan sistemnya (*system resilience*): AI diawasi secara ketat menggunakan **Dead Man's Switch**, divalidasi keaslian filenya dengan **SHA-256**, serta memiliki strategi pemulihan (**Hybrid Recovery**) dan **Auto-Rollback** otomatis apabila model mengalami *crash*, manipulasi (*tampering*), atau penurunan performa.

---

## Latar Belakang & Tujuan

Dalam sistem keamanan siber modern, model *Machine Learning* sering menghadapi dua tantangan besar:
1. **Ketidakseimbangan Data (*Class Imbalance*):** Jumlah lalu lintas jaringan normal (*Benign*) jauh lebih banyak dibandingkan aktivitas serangan (*Attack*), sehingga model cenderung sulit mengenali serangan.
2. **Kerentanan Sistem AI Itu Sendiri:** Bagaimana jika mesin deteksi AI mengalami *hang*, *crash*, dimanipulasi oleh penyerang, atau mengalami penurunan akurasi saat beroperasi?

Proyek ini menyelesaikan kedua masalah tersebut dengan membangun *pipeline* deteksi yang akurat sekaligus memiliki protokol keamanan otomatis (*fail-safe*) agar jaringan tetap terlindungi dalam kondisi darurat.

---

## Fitur Utama

1. **Penanganan Data Tidak Seimbang (ADASYN Optimization):**
   - Mengoptimalkan parameter `n_neighbors` menggunakan *Stratified 5-Fold Cross-Validation* untuk menghasilkan data sintetis pada kelas minoritas (*Attack*) tanpa menyebabkan kebocoran data (*data leakage*).
2. **Komparasi Model Ensemble Learning:**
   - Membandingkan performa empat algoritma populer: **XGBoost**, **LightGBM**, **CatBoost**, dan **Random Forest** untuk memilih *Detection Engine* terbaik.
3. **Fail-Safe Lockdown (*Dead Man's Switch*):**
   - *Detection Engine* wajib mengirimkan sinyal detak jantung (*heartbeat*) setiap **2 detik**. Jika sinyal terputus melewati batas **5 detik** (misalnya karena *AI Crash* atau *AI Hang*), sistem otomatis mengaktifkan mode **Fail-Safe Lockdown**.
4. **3-Layer Health Check Sebelum Pemulihan:**
   - **SHA-256 Integrity Check:** Memastikan file model tidak dimodifikasi atau disusupi pihak luar.
   - **Functional Classification Test:** Memastikan akurasi model pada sampel uji tetap di atas ambang batas (**≥ 80%**).
   - **Heartbeat Stability Check:** Memastikan sinyal *heartbeat* kembali stabil sebelum sistem dibuka kembali.
5. **Strategi Pemulihan Adaptif (*Hybrid Recovery*):**
   - Menggabungkan kecepatan pemulihan otomatis (*Automatic Recovery*) untuk gangguan ringan dan keamanan persetujuan administrator (*Manual Recovery*) apabila terjadi kegagalan berulang (*Repeated Failure*), penguncian terlalu lama (*Long Lockdown*), atau manipulasi model.
6. **Monitoring Berkelanjutan & Auto-Rollback:**
   - Memantau kestabilan *heartbeat* dan akurasi deteksi secara berkala. Jika akurasi turun di bawah **80%**, sistem langsung melakukan *rollback* ke status *Lockdown*.

---

## Struktur Dataset & Preprocessing

Proyek ini menggunakan dataset `cybersecurity.csv` (dari arsip `dataset.zip`) dengan total **10.000 baris data** lalu lintas jaringan:
- **Pembagian Data:** 80% Data Latih (*8.000 baris*: 7.680 Benign, 320 Attack) dan 20% Data Uji (*2.000 baris*: 1.920 Benign, 80 Attack).
- **Pembersihan & Rekayasa Fitur:**
  - Menghapus kolom identitas/metadata mentah (`timestamp`, `src_ip`, `dst_ip`, `user_agent`, `url`, `attack_type`).
  - Melakukan *One-Hot Encoding* pada kolom `protocol` (`TCP`, `UDP`).
  - Menghasilkan **7 fitur numerik utama**: `src_port`, `dst_port`, `bytes_sent`, `bytes_received`, `is_internal_traffic`, `protocol_TCP`, dan `protocol_UDP`.
- **Hasil Oversampling (ADASYN `n_neighbors=3`):** Data latih diseimbangkan menjadi **15.406 baris** (7.680 Benign dan 7.726 Attack).

---

## Ringkasan Hasil Evaluasi

### 1. Perbandingan Model pada Test Set
Setelah dilatih menggunakan data hasil ADASYN, berikut adalah performa keempat model pada data uji (*Test Set*):

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC | Inference Time (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **XGBoost + ADASYN** *(Terpilih)* | **97.05%** | **73.33%** | **41.25%** | **0.5280** | **0.7135** | 19.43 ms |
| LightGBM + ADASYN | 96.80% | 68.18% | 37.50% | 0.4839 | 0.7026 | 18.17 ms |
| CatBoost + ADASYN | 96.55% | 62.22% | 35.00% | 0.4480 | 0.6955 | **2.54 ms** |
| Random Forest + ADASYN | 96.50% | 66.67% | 25.00% | 0.3636 | 0.7049 | 34.13 ms |

> **Catatan:** Penggunaan ADASYN terbukti meningkatkan *Recall* pada model XGBoost dari **37.19%** (tanpa ADASYN) menjadi **48.44%** pada validasi silang (*Cross-Validation*).

### 2. Hasil Simulasi Keamanan & Pemulihan
- **Dead Man's Switch:** Skenario *AI Crash* dan *AI Hang* berhasil dideteksi pada detik ke-10 (jeda deteksi 6.0 detik setelah *heartbeat* terakhir pada detik ke-4) dan langsung memicu `FAIL-SAFE LOCKDOWN`.
- **Health Check:** File model yang dimanipulasi (*tampered*) terdeteksi melalui ketidaksamaan *hash* SHA-256 sehingga sistem menolak pemulihan (`REMAIN IN LOCKDOWN`).
- **Hybrid Recovery:** Berhasil mencatat **0 False Recovery** dengan rata-rata waktu pemulihan **6.0 detik** (lebih cepat dibanding *Manual Recovery* 8.0 detik, namun jauh lebih aman dibanding *Automatic Recovery* murni).

---

## Cara Menjalankan Proyek

### Prasyarat
Pastikan Anda memiliki Python 3.8+ atau menjalankan notebook ini di **Google Colab** / **Jupyter Notebook**.

### Instalasi Dependensi
Jalankan perintah berikut untuk menginstal pustaka yang dibutuhkan:
```bash
pip install xgboost catboost lightgbm imbalanced-learn scikit-learn pandas numpy matplotlib seaborn
```

### Langkah Eksekusi
1. Ekstrak file `dataset.zip` sehingga file `cybersecurity.csv` berada di direktori kerja yang sama dengan file notebook (`.ipynb`).
2. Buka file Jupyter Notebook menggunakan VS Code, JupyterLab, atau Google Colab.
3. Jalankan seluruh sel (*Run All*) secara berurutan mulai dari **Bagian 1 (Instalasi & Import)** hingga **Bagian 10 (Visualisasi Confusion Matrix)**.

---

## Teknologi & Pustaka yang Digunakan

- **Bahasa Pemrograman:** Python 3
- **Manipulasi Data:** `pandas`, `numpy`
- **Machine Learning & Oversampling:** `scikit-learn`, `imbalanced-learn` (ADASYN), `xgboost`, `lightgbm`, `catboost`
- **Keamanan & Integritas:** `hashlib` (SHA-256), `pickle`
- **Visualisasi Data:** `matplotlib`, `seaborn`
