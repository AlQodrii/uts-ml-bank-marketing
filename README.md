# UTS Machine Learning — Bank Marketing

## Judul
**Prediksi Keberhasilan Kampanye Telemarketing Bank Menggunakan Metode Supervised Learning pada Dataset Bank Marketing**

## Identitas
- Nama: Kgs. Ajieb Al Qodri
- NIM: 251552010036
- Program Studi: Teknik Informatika, STMIK Tazkia
- Pengerjaan: individu (1 orang)
- Pembagian kerja: seluruh pekerjaan (EDA, pemodelan, analisis, laporan, slide) dikerjakan oleh penulis

## Deskripsi
Proyek klasifikasi biner untuk memprediksi apakah seorang klien akan berlangganan deposito berjangka (`yes`) atau tidak (`no`) berdasarkan karakteristik klien dan riwayat kontak kampanye telemarketing.

## Dataset dan paper rujukan
- Dataset: UCI Bank Marketing, 45.211 observasi dan 16 fitur masukan.
- Dataset DOI: https://doi.org/10.24432/C5K306
- Paper: S. Moro, P. Cortez, and P. Rita, “A data-driven approach to predict the success of bank telemarketing,” Decision Support Systems, vol. 62, pp. 22–31, 2014. DOI: https://doi.org/10.1016/j.dss.2014.03.001

## Cara menjalankan
1. Gunakan Python 3.10 atau lebih baru.
2. Buat virtual environment (opsional tetapi disarankan).
3. Install dependensi: `pip install -r requirements.txt`
4. Jalankan Jupyter: `jupyter notebook`
5. Jalankan berurutan:
   - `notebooks/01_eda.ipynb`
   - `notebooks/02_model.ipynb`
   - `notebooks/03_analisis.ipynb`
6. Pastikan koneksi internet tersedia saat pertama kali mengambil dataset dari UCI.

## Metode
- Train-test split 80:20, stratified, random_state=42.
- Preprocessing dengan imputasi, standardisasi fitur numerik, dan one-hot encoding fitur kategorikal.
- Model: Logistic Regression, Decision Tree, Random Forest.
- Evaluasi: Precision, Recall, F1, ROC-AUC, PR-AUC, confusion matrix.
- Analisis: Stratified 5-Fold CV, paired t-test pada F1 antar-fold, bootstrap 95% CI, dan estimasi biaya kesalahan klasifikasi.

## Hasil utama (data uji, hasil dari notebook yang dijalankan)
Random Forest terbaik: F1 0,457 (CI 95% 0,435–0,481), ROC-AUC 0,789, PR-AUC 0,438, biaya 3.228 unit (FN=5, FP=1). Rincian di `laporan/laporan.pdf` dan folder `hasil/`.

## Catatan penting
Kolom `duration` dikeluarkan untuk menghindari target leakage pada skenario prediksi sebelum panggilan. Cost FN=5 dan FP=1 pada notebook hanyalah asumsi ilustratif dan harus dijelaskan/diubah berdasarkan pertimbangan penulis.

## Struktur
- `notebooks/`: EDA, pemodelan, analisis
- `data/README.md`: sumber, lisensi, cara unduh, deskripsi dataset
- `hasil/`: otomatis terisi setelah notebook dijalankan
- `laporan/`: template laporan
- `slides/`: outline presentasi
- `AI-USAGE.md`: catatan penggunaan AI
