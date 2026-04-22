# 🚲 Bike Sharing Data Analysis 

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-red.svg)](https://streamlit.io/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0+-green.svg)](https://pandas.pydata.org/)

Selamat datang di proyek **Bike Sharing Data Analysis**! Proyek ini bertujuan untuk menggali *insight* tersembunyi dari data histori peminjaman sepeda pada tahun 2011-2012 di Washington D.C., USA. Melalui *Exploratory Data Analysis* (EDA) dan visualisasi yang interaktif, kita akan memahami perilaku pengguna serta dampak perubahan cuaca dan musim terhadap tren bersepeda.

Proyek ini dibangun dari tahap awal (*data wrangling*, *cleaning*, visualisasi) hingga pembuatan **Dashboard Interaktif** berbasis web menggunakan framework **Streamlit**! ✨

---

## 🎯 Fokus Bisnis Terkait (Business Questions)
Analisis dalam proyek ini dikembangkan secara spesifik untuk membedah pertanyaan-pertanyaan strategis berikut:
1. **Bagaimana performa penggunaan sepeda saat kondisi cuaca sedang tidak menentu (fluktuatif) di beberapa bulan terakhir (2011-2012)?**
2. **Apakah tren bersepeda masih *hype* (populer) dan mengalami peningkatan menjelang akhir tahun?**

---

## 🛠️ Instalasi & Persiapan (Setup)
Untuk menjalankan dashboard super keren ini secara lokal di dalam komputermu, ikuti langkah-langkah mudah di bawah ini:

### 1. Clone Repository Secara Lokal
Unduh keseluruhan file sumber ke laptop kamu.
```bash
git clone https://github.com/khalifumar/proyek_analisis_data.git
cd proyek_analisis_data\proyek_analisis_data-main
```

### 2. Install Dependencies (Library yang Dibutuhkan)
Pastikan kamu telah menginstal Python di komputer. Direkomendasikan untuk menjalankan instalasi *requirements* via *Terminal* atau *Command Prompt*:
```bash
pip install -r requirements.txt
```

### 3. Jalankan Aplikasi Dashboard ✨
Setelah proses instalasi modul-*library* selesai, eksekusi perintah berikut untuk merender UI-nya.
```bash
streamlit run dashboard/dashboard.py
```
> **Tautan Lokal:** Secara otomatis *browser* kamu akan terbuka ke alamat `http://localhost:8501`. Visualisasi datamu siap untuk dieksplorasi!

---

## 📊 Fitur Aplikasi (Dashboard Insight)
Dashboard yang telah dibangun menampilkan panel visual fungsional yang mudah dimengerti, di antaranya:
- 🌤 **Analisis Cuaca & Musim**: Panel berisi analisis *Pie Chart* dan *Bar Chart* yang memetakan lonjakan jumlah pengguna saat musim panas dan memvisualisasi kemerosotan penyewaan saat kondisi badai/hujan salju.
- 📈 **Pemantauan Tren Bulanan**: Tampilan kurva *Line Chart* per bulan untuk melacak peningkatan konstan *Registered Users*.
- 👥 **Analisis Clustering Lanjutan**: Menentukan segmentasi *Working day vs Weekend* untuk mengambil strategi bisnis penyedia sepeda di masa depan!

---
*Dikembangkan dengan ❤️ oleh **[Khalif Umar Al Faruq](https://github.com/khalifumar)*** 🚀
