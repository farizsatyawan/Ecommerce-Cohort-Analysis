# Cohort Analysis E-Commerce Dataset

Proyek ini merupakan analisis cohort pada dataset transaksi e-commerce yang diperoleh dari Kaggle. Analisis dilakukan sebagai bagian dari learning path Data Analysis di MySkill, dengan pengembangan dan interpretasi insight secara mandiri.

## Latar Belakang

Cohort analysis digunakan untuk memahami perilaku pelanggan dari waktu ke waktu, khususnya dalam mengukur tingkat retensi dan pola pembelian ulang. Dengan pendekatan ini, pelanggan dikelompokkan berdasarkan periode transaksi pertama (first purchase) dan dianalisis aktivitasnya pada periode-periode berikutnya.

## Tujuan Analisis

- Mengidentifikasi pola retensi pelanggan berdasarkan cohort bulanan  
- Mengukur tingkat pembelian ulang dari waktu ke waktu  
- Menemukan insight perilaku pelanggan berdasarkan data transaksi  
- Memberikan interpretasi berbasis data terhadap pola retensi  

## Dataset

Dataset yang digunakan merupakan dataset transaksi e-commerce dari Kaggle yang mencakup informasi seperti:

- CustomerID  
- Tanggal transaksi  
- Periode (bulan dan tahun)  
- Informasi transaksi  

Data diolah menggunakan pendekatan cohort bulanan berdasarkan transaksi pertama pelanggan.

## Metodologi

Langkah-langkah analisis yang dilakukan:

1. Data preprocessing dan pembersihan data  
2. Penentuan cohort berdasarkan transaksi pertama pelanggan  
3. Perhitungan periode cohort  
4. Pembuatan retention table  
5. Visualisasi cohort menggunakan heatmap  
6. Interpretasi hasil analisis  

## Tools dan Library

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Google Colab  

## Hasil dan Insight

Analisis menunjukkan adanya variasi tingkat retensi antar cohort. Beberapa cohort awal menunjukkan tingkat retensi yang lebih tinggi dibanding cohort berikutnya. Terlihat pula penurunan signifikan pada periode-periode awal setelah pembelian pertama, yang mengindikasikan pentingnya strategi retensi pelanggan pada bulan-bulan awal.

Insight ini dapat digunakan sebagai dasar untuk strategi peningkatan loyalitas pelanggan dan optimalisasi marketing.

## Catatan

Proyek ini dikerjakan sebagai bagian dari learning path Data Analysis di MySkill dengan pengembangan analisis dan interpretasi dilakukan secara mandiri.
