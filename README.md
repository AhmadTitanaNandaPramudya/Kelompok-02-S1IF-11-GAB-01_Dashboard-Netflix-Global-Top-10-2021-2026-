<div align="center">

# Netflix Global Top 10 (2021-2026)

Dashboard visualisasi data penayangan global resmi Netflix Tudum Top 10 dari Juli 2021 hingga Desember 2026, mencakup 11.440 baris data global dan 532.660 baris data 94 negara.

**Proyek Akhir CAK4XBB3 Visualisasi Data** · Fakultas Informatika, Telkom University
Kelompok 02 · Kelas S1IF-11-GAB-01

[![Demo Live](https://img.shields.io/badge/Demo-Live%20di%20Vercel-E50914?style=for-the-badge)](https://netflix-dashboard-gray.vercel.app)
[![Sumber Data](https://img.shields.io/badge/Data-Netflix%20Tudum%20Top%2010-141414?style=for-the-badge)](https://www.netflix.com/tudum/top10)

<img src="docs/screenshot-dashboard.png" alt="Tampilan dashboard Netflix Global Top 10" width="100%" />

</div>

## Isi Dashboard

| Visualisasi | Data yang Ditampilkan |
| --- | --- |
| Chart 1: Line Chart | Tren jam tayang global kuartalan 2021-2026 dan bulanan per tahun menurut format atau bahasa |
| Chart 2: Doughnut Chart | Bauran empat kategori resmi TV English, TV Non-English, Film English, dan Film Non-English |
| Chart 3: Bar Chart | Top 12 judul terpopuler berdasarkan total jam tayang atau jumlah views |
| Chart 4: Scatter Plot | Daya tahan minggu di Top 10 terhadap total jam tayang serta durasi terhadap views |
| Globe 3D (Three.js WebGL) | Tiga mode: Pilar 94 Negara, Gelombang Hit, dan Ekspor lintas negara dengan busur animasi 3D, poster berbendera negara asal, dan popover rincian jangkauan saat hover |

- **Fitur interaktif:** filter popover (desktop) dan bottom drawer (mobile) dengan chip filter aktif, tooltip hover, klik area daratan/pulau atau pilar 3D, Cross-Chart Title Spotlight, klik legenda, dan pencarian tabel.
- **Animasi:** Timeline Playback otomatis 2021-2026, animasi entrance Chart.js, count-up angka KPI, busur 3D dan pulsa cahaya pada globe, serta CSS fade-in.

## Sumber Data

- Nama dataset: Netflix Tudum Global Top 10 dan Country Top 10 94 negara (4 Jul 2021 s.d. 20 Des 2026)
- URL sumber: https://www.netflix.com/tudum/top10
- File TSV Global: https://www.netflix.com/tudum/top10/data/all-weeks-global.tsv
- File TSV Negara: https://www.netflix.com/tudum/top10/data/all-weeks-countries.tsv

Data TSV resmi di atas diolah menjadi `data/tudum.json` (agregat global dan negara) dan `data/globe.json` (geometri globe dan jangkauan negara) yang dimuat dashboard.

## Cara Jalankan di Lokal

Karena data dimuat dari `data/tudum.json` dan `data/globe.json` menggunakan `fetch()`, jalankan melalui server HTTP lokal (misalnya Live Server di VS Code atau Python):

```bash
python3 -m http.server 8080
```

Lalu buka `http://localhost:8080` di browser.

## Struktur Folder

```text
.
├── index.html
├── style.css
├── app.js
├── data/
│   ├── tudum.json
│   └── globe.json
├── docs/
│   └── screenshot-dashboard.png
└── README.md
```

## Teknologi

- HTML + CSS + JavaScript
- Chart.js (visualisasi)
- Three.js WebGL (globe 3D)
- Vercel (deployment)

## Anggota

| Nama | NIM |
| --- | --- |
| Wildan Daffa Hakim Putra Antara | 2311102055 |
| Bintang Yudhistira | 2311102052 |
| Ahmad Titana Nanda Pramudya | 2311102042 |
| Alfin Ilham Berlianto | 2311102047 |
