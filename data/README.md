# Dataset

Dataset diambil saat notebook dijalankan dari UCI Machine Learning Repository, dataset ID 222: Bank Marketing.

- Observasi: 45.211
- Fitur masukan pada versi `bank-full`: 16
- Target: `y` (yes/no), apakah klien berlangganan deposito berjangka
- Tugas: binary classification
- Lisensi: CC BY 4.0 (cantumkan atribusi)
- DOI dataset: https://doi.org/10.24432/C5K306

Notebook mengambil dataset dengan `ucimlrepo` (`fetch_ucirepo(id=222)`) sehingga file data mentah tidak perlu dimasukkan ke GitHub. Simpan salinan lokal hanya bila diperlukan dan jangan mengubah data sumber tanpa dokumentasi.

PENTING: kolom `duration` dikeluarkan pada tahap pemodelan karena durasi panggilan baru diketahui setelah panggilan selesai. Untuk model prediksi sebelum panggilan dilakukan, fitur ini berpotensi menimbulkan target leakage.

## Indeks data uji dan hash
Data uji (20%, `random_state=42`, stratified) disimpan sebagai daftar indeks baris di `hasil/test_index.csv`. Hash SHA-256 dari daftar indeks terurut (digabung dengan koma) ada di `hasil/test_index.sha256` dan dicetak oleh `notebooks/02_model.ipynb`.

SHA-256 indeks data uji: `d7b284ce74a3ad35c4ef6aa3b27cd3954c3c4bfdc971466e982ee3721221d872`

Untuk memverifikasi, jalankan ulang notebook 02 dan bandingkan hash yang tercetak dengan nilai di atas.
