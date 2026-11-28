# Customer Segmentation with RFM

Repository untuk penelitian segmentasi pelanggan e-commerce menggunakan fitur Recency, Frequency, dan Monetary (RFM), dengan implementasi algoritma clustering Python.

## Struktur repository

```text
rfm/
├── skripsi/
│   ├── bab-1/
│   ├── bab-2/
│   ├── bab-3/
│   ├── bab-4/
│   ├── bab-5/
│   ├── jurnal/
│   └── referensi/
├── logic/
│   ├── data/
│   │   └── raw/
│   ├── outputs/
│   ├── src/
│   │   ├── __init__.py
│   │   ├── data_loader.py
│   │   ├── preprocessing.py
│   │   ├── clustering.py
│   │   └── evaluation.py
│   ├── main.py
│   └── requirements.txt
├── .gitignore
└── README.md
```

## Folder skripsi

Simpan dokumen penelitian di folder `skripsi/`:
- `bab-1/` sampai `bab-5/`: draft setiap bab skripsi.
- `jurnal/`: artikel ilmiah yang menjadi bahan kajian.
- `referensi/`: bahan pendukung penelitian dan daftar referensi.

## Folder logic

Seluruh implementasi Python berada di `logic/`:
- `data/raw/`: dataset mentah. File dataset diabaikan Git dan tidak ikut di-push.
- `src/`: modul pemuatan data, pembentukan RFM, clustering, dan evaluasi.
- `outputs/`: hasil eksperimen yang dihasilkan saat program dijalankan.
- `main.py`: entry point pipeline.
- `requirements.txt`: dependensi Python.

## Dataset

Implementasi saat ini menggunakan Brazilian E-Commerce Public Dataset by Olist.

Unduh dataset dari [Kaggle - Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), lalu letakkan file berikut di `logic/data/raw/`:
- `olist_orders_dataset.csv`
- `olist_customers_dataset.csv`
- `olist_order_payments_dataset.csv`

Dataset mentah tidak disimpan di repository.

## Menjalankan program

Jalankan perintah dari root repository:

```bash
python -m venv .venv
```

Windows:
```powershell
.venv\\Scripts\\Activate.ps1
```

macOS/Linux:
```bash
source .venv/bin/activate
```

Install dependensi:

```bash
pip install -r logic/requirements.txt
```

Jalankan pipeline:

```bash
python logic/main.py
```

Contoh konfigurasi:

```bash
python logic/main.py --clusters 4 --sample-size 5000 --linkage ward
```

Argumen:
- `--clusters`: jumlah cluster (default 4).
- `--sample-size`: jumlah pelanggan untuk eksperimen (default 5.000); gunakan 0 untuk seluruh pelanggan.
- `--linkage`: metode linkage Hierarchical, yaitu `ward`, `complete`, `average`, atau `single`.
- `--random-state`: seed sampling (default 42).

## Output

Program menyimpan hasil di `logic/outputs/`:
- `rfm_customers.csv`: fitur RFM setiap pelanggan.
- `customer_segments.csv`: label cluster dari kedua algoritma.
- `metrics.csv`: Silhouette Score, Davies-Bouldin Index, Calinski-Harabasz Score, dan runtime.
- `kmeans_clusters.png` dan `hierarchical_clusters.png`: visualisasi PCA dua dimensi.

Hierarchical Clustering dapat membutuhkan memori dan waktu yang besar. Karena itu, pipeline menggunakan sampel pelanggan yang sama dan dapat direproduksi untuk kedua algoritma. Interpretasi cluster harus menggunakan nilai RFM asli, bukan hanya posisi pada plot PCA.

## Catatan penelitian

Implementasi ini masih merupakan baseline. Keputusan jumlah cluster, penanganan outlier, transformasi fitur, dan parameter eksperimen perlu dijelaskan serta divalidasi dalam penelitian.
