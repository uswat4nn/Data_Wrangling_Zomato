# Data Wrangling & Analisis Restoran Zomato (Bengaluru)

Proyek ini membersihkan dan menganalisis dataset restoran Zomato di Bengaluru, mulai dari lokasi, harga, rating, hingga popularitas restoran.

## Isi Project
- `uswatun_hasanah_restaurant.ipynb` – notebook utama (wrangling + analisis)
- `zomato.csv` – dataset (perlu disediakan sendiri)

## Alur Kerja
1. **Data Understanding** – melihat shape, 5 baris awal, dan tipe data.
2. **General Cleaning** – menghapus duplikat, cek missing values, dan membuang kolom tidak relevan (`url`, `address`, `phone`, `dish_liked`, `menu_item`, `reviews_list`, `listed_in(city)`).
3. **Specific Cleaning**
   - `rate`: format `4.1/5` diubah ke angka; `NEW` dan `-` diisi dengan rata-rata.
   - `approx_cost(for two people)`: koma dihapus dan diubah ke float.
4. **Feature Engineering**
   - `price_category`: Cheap (≤300), Medium (≤700), Expensive (>700).
   - `engagement_score`: `votes × rate` sebagai ukuran popularitas.
5. **Pipeline** – seluruh langkah dibungkus dalam `run_wrangling_pipeline()` dengan logging.

## Analisis (Business Use Case)
- **10 restoran terpopuler** berdasarkan engagement score (teratas: Byg Brewski Brewing Company).
- **Distribusi kategori harga** – mayoritas restoran berada di kategori Medium.
- **10 lokasi dengan restoran terbanyak** – menunjukkan pusat aktivitas kuliner.

## Cara Menjalankan
```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook uswatun_hasanah_restaurant.ipynb
```
Pastikan `zomato.csv` berada di folder yang sama dengan notebook.

## Library
`pandas`, `numpy`, `matplotlib`, `logging`
