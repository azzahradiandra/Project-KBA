# 🛒 Project KBA — Olist Data Pipeline (Bronze → Silver → Gold)

Pipeline data end-to-end menggunakan dataset **Olist Brazilian E-Commerce** dengan arsitektur **Medallion (Bronze → Silver → Gold)** berbasis **DuckDB** dan **Jupyter Notebook**.

---

## 📁 Struktur Proyek

```
Project-KBA/
│
├── notebook/
│   └── olist_pipeline.ipynb     # Pipeline utama (Bronze → Silver → Gold)
│
├── dataset/                     # CSV mentah dari Kaggle (tidak di-track Git)
│   ├── olist_orders_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_customers_dataset.csv
│   ├── olist_sellers_dataset.csv
│   ├── olist_geolocation_dataset.csv
│   └── product_category_name_translation.csv
│
├── olist.duckdb                  # Database DuckDB (tidak di-track Git)
├── .gitignore
└── README.md
```

---

## 🏗️ Arsitektur Pipeline

### 🥉 Bronze — Raw Ingestion
Load seluruh CSV mentah ke dalam DuckDB sebagai staging tables:

| Table | Sumber |
|---|---|
| `stg_orders` | olist_orders_dataset.csv |
| `stg_order_items` | olist_order_items_dataset.csv |
| `stg_payments` | olist_order_payments_dataset.csv |
| `stg_reviews` | olist_order_reviews_dataset.csv |
| `stg_products` | olist_products_dataset.csv |
| `stg_customers` | olist_customers_dataset.csv |
| `stg_sellers` | olist_sellers_dataset.csv |
| `stg_geolocation` | olist_geolocation_dataset.csv |
| `stg_category_translation` | product_category_name_translation.csv |

### 🥈 Silver — Cleaning & Standardization
Data dibersihkan: handle null (`COALESCE`), cast tipe data, deduplication, dan filter record tidak valid:

| Table | Transformasi |
|---|---|
| `clean_orders` | Cast timestamp, filter `order_id IS NOT NULL` |
| `clean_order_items` | DISTINCT, COALESCE price & freight |
| `clean_products` | COALESCE category & dimensi produk |
| `clean_customers` | DISTINCT, COALESCE city & state |
| `clean_category_translation` | Mapping nama kategori ke Bahasa Inggris |

### 🥇 Gold — Dimensional Model (Star Schema)
Tabel siap analisis dalam format **Star Schema**:

| Table | Deskripsi |
|---|---|
| `dim_time` | Dimensi waktu (year, month, quarter, day name) |
| `dim_product` | Dimensi produk dengan kategori dalam Bahasa Inggris |
| `dim_customer` | Dimensi pelanggan (kota & state) |
| `fact_sales` | Fact table transaksi (revenue, freight, status) |

---

## 🔍 Validasi Data

Pipeline mencakup langkah validasi:
- **Row count** per tabel dimensi dan fakta
- **Summary metrics**: total transaksi, total revenue, rata-rata nilai transaksi
- **Orphan check**: deteksi foreign key yang tidak memiliki referensi di dimensi

---

## 🚀 Cara Menjalankan

### 1. Clone repo
```bash
git clone https://github.com/azzahradiandra/Project-KBA.git
cd Project-KBA
```

### 2. Download dataset
Download dari [Kaggle - Brazilian E-Commerce by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) dan letakkan semua file CSV di folder `dataset/`.

### 3. Install dependensi
```bash
pip install duckdb pandas jupyter
```

### 4. Jalankan notebook
```bash
jupyter notebook notebook/olist_pipeline.ipynb
```

---

## 🛠️ Tech Stack

| Tool | Kegunaan |
|---|---|
| **DuckDB** | In-process analytical database |
| **Pandas** | Eksplorasi & preview data |
| **Jupyter Notebook** | Pipeline & dokumentasi interaktif |
| **Python 3.x** | Bahasa pemrograman utama |

---

## 📊 Dataset

**[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)**
- ~100.000 orders (2016–2018)
- Mencakup informasi order, produk, pelanggan, pembayaran, ulasan, dan geolokasi

---

## 👤 Author

**Azzahra Diandra**
[github.com/azzahradiandra](https://github.com/azzahradiandra)
