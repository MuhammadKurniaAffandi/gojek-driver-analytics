# 🛵 Gojek Driver Operations Analytics Dashboard

> A professional end-to-end data analytics portfolio project analyzing 37 months of simulated
> ride-hailing operational data — from raw dataset design to interactive dashboard to
> actionable business insights.
>
> _(Proyek portofolio analitik data profesional yang menganalisis 37 bulan data operasional
> ride-hailing simulasi — mulai dari desain dataset mentah, dashboard interaktif, hingga
> insight bisnis yang dapat ditindaklanjuti.)_

---

## 📌 Project Overview

| Attribute         | Details                                                       |
| ----------------- | ------------------------------------------------------------- |
| **Dataset Type**  | Simulated / dummy dataset — not personal data                 |
| **Period**        | January 2023 – February 2026                                  |
| **Total Records** | 19.174 trips                                                  |
| **Primary Tools** | Microsoft Excel, Power Query, PivotTables                     |
| **Domain**        | Ride-hailing Operations, Driver Economics                     |
| **Output**        | Interactive Dashboard + Insight Report + GitHub Documentation |

---

## 🎯 Business Questions Answered

1. How has driver earned fare trended year-over-year, and what drives per-trip economics?
   _(Bagaimana tren pendapatan driver dari tahun ke tahun, dan apa yang mendorong ekonomi per perjalanan?)_

2. Which service types — GoRide, GoFood, GoSend — deliver the highest fare efficiency?
   _(Jenis layanan mana yang memberikan efisiensi tarif tertinggi?)_

3. When are completed trips most profitable, by time of day, day of week, and hour category?
   _(Kapan trip yang selesai paling menguntungkan, berdasarkan waktu, hari, dan kategori jam?)_

4. What is the financial impact of cancellations on total earned fare?
   _(Apa dampak finansial dari pembatalan terhadap total pendapatan yang diterima?)_

5. How does payment method correlate with tip behavior and overall trip value?
   _(Bagaimana metode pembayaran berkorelasi dengan perilaku tips dan nilai perjalanan keseluruhan?)_

6. Are there seasonal or anomalous patterns in earned fare that require operational attention?
   _(Apakah ada pola musiman atau anomali dalam pendapatan yang memerlukan perhatian operasional?)_

---

## 📊 Dashboard Features

**KPI Cards**

> Note: Except for **Total Trips** and **Trip Status Distribution**, all metrics are based on
> **Completed trips only** — consistent with how the Gojek Driver app displays earnings data
> in the daily revenue menu.
>
> _(Catatan: Kecuali Total Trips dan Trip Status Distribution, semua metrik didasarkan pada
> trip Completed saja — konsisten dengan cara aplikasi Gojek Driver menampilkan data
> pendapatan di menu Pendapatan Harian.)_

| KPI                  | Value         | Scope                |
| -------------------- | ------------- | -------------------- |
| 🛵 Total Trips       | 19.174        | All trips            |
| 💰 Total Earned Fare | Rp355.190.292 | Completed trips only |
| 📏 Total Distance    | 139.500,1 km  | Completed trips only |
| 🎁 Total Tips        | Rp22.607.000  | Completed trips only |

**Interactive Filters**

- Year slicer (2023–2026)
- Month slicer (Jan–Dec)
- Day-of-Week slicer

**Visualizations**

- Monthly Earned Fare Trend Line — Completed trips only _(Garis tren pendapatan bulanan — hanya trip selesai)_
- Trip Status Distribution — All trips, showing Completed vs. 3 cancellation types _(Distribusi status — semua trip)_
- Payment Method Distribution — Completed trips only _(Distribusi metode pembayaran — hanya trip selesai)_

---

## 🔍 Key Findings

### 💰 Earned Fare Performance

- **Rp355,2M** total earned fare from 18.203 completed trips over 37 months
  _(Total pendapatan yang diterima Rp355,2 juta dari 18.203 trip selesai selama 37 bulan)_
- **Rp9,86M/month** average steady-state earned fare from 2023–2025 (completed trips only)
  _(Rata-rata pendapatan bulanan Rp9,86 juta pada periode stabil 2023–2025)_
- **+5,3% YoY improvement** in per-trip earned fare from 2023 to 2024
  _(Peningkatan 5,3% YoY dalam pendapatan per trip dari 2023 ke 2024)_
- **Rp19.222.299** in fare lost to 971 cancellations — the gap between system-assigned fare
  and actual earned fare
  _(Rp19.222.299 tarif yang hilang akibat 971 pembatalan — selisih antara tarif sistem dan pendapatan aktual)_

### 🔀 Service Mix Insight

| Service | Trip Share | Avg Earned Fare/Trip              |
| ------- | ---------- | --------------------------------- |
| GoRide  | 95,7%      | Rp19.746                          |
| GoSend  | 1,1%       | **Rp28.173** (+43% above average) |
| GoFood  | 3,2%       | Rp9.725 (lowest efficiency)       |

GoSend generates the highest per-trip earned fare at **43% above the GoRide average**,
representing a strategic revenue optimization opportunity.
_(GoSend menghasilkan nilai per trip tertinggi, 43% di atas rata-rata GoRide, merepresentasikan
peluang optimasi pendapatan strategis.)_

### ⚙️ Operational Efficiency

- **94,9% trip completion rate** across 37 months _(Tingkat penyelesaian trip 94,9%)_
- **139.500,1 km** total distance covered by completed trips _(Total jarak dari trip yang selesai)_
- **38,8% tip rate** — when tipped, average tip = Rp3.200 _(Tingkat tipping 38,8%)_
- **Morning sessions** (06:00–11:59) have the highest volume and best average tips
  _(Sesi pagi memiliki volume tertinggi dan rata-rata tips terbaik)_

### ⚠️ Anomaly Detected

November–December 2025 showed a **–15% to –19% drop** in average earned fare per trip
vs. the 2025 baseline — the largest deviation in the dataset, flagged for further investigation.
_(November–Desember 2025 menunjukkan penurunan 15%–19% dalam rata-rata pendapatan per trip
dibandingkan baseline 2025 — deviasi terbesar dalam dataset.)_

---

## 🗂️ Repository Structure

```
gojek-driver-analytics/
│
├── data/
│   └── gojek_trip_data_master.xlsx     # Main dataset + pivot tables + dashboard
│                                        # (Dataset utama + pivot table + dashboard)
│
├── dashboard/
│   └── dashboard_preview.png           # Dashboard screenshot (Tangkapan layar dashboard)
│
├── insights/
│   └── analytical_insights.md          # Full written insight report (Laporan insight lengkap)
│
└── README.md                           # This file (File ini)
```

---

## 📐 Data Schema

**Main Table:** `Trip_History` — 19.174 rows × 25 columns
_(Tabel Utama: 19.174 baris × 25 kolom)_

| Column               | Type     | Scope     | Description                                                                                                       |
| -------------------- | -------- | --------- | ----------------------------------------------------------------------------------------------------------------- |
| `trip_date`          | Date     | All       | Trip date _(Tanggal perjalanan)_                                                                                  |
| `transaction_id`     | String   | All       | Unique trip identifier _(ID unik perjalanan)_                                                                     |
| `service_type`       | Int (FK) | All       | 1=GoRide, 2=GoFood, 3=GoSend                                                                                      |
| `pickup_location`    | String   | All       | Origin address _(Alamat penjemputan)_                                                                             |
| `dropoff_location`   | String   | All       | Destination address _(Alamat tujuan)_                                                                             |
| `distance_km`        | Float    | All       | System-assigned route distance _(Jarak rute yang ditetapkan sistem)_                                              |
| `fare`               | Float    | All       | System-assigned trip fare, recorded for all statuses _(Tarif yang ditetapkan sistem, dicatat untuk semua status)_ |
| `customer_tip`       | Int      | Completed | Tip received — only present on completed trips _(Tips diterima — hanya ada di trip selesai)_                      |
| `payment_method`     | Int (FK) | All       | 1=GoPay, 2=Cash                                                                                                   |
| `trip_status`        | Int (FK) | All       | 1=Completed, 2=Cancelled by Customer, 3=Cancelled by Driver, 4=Cancelled by System                                |
| `trip_duration_hour` | Float    | All       | Duration in decimal hours _(Durasi dalam jam desimal)_                                                            |
| `earned_fare`        | Float    | Completed | Fare actually earned — zero if cancelled _(Tarif yang benar-benar diterima — nol jika dibatalkan)_                |
| `total_income`       | Float    | Completed | earned_fare + customer_tip _(Pendapatan total = tarif diterima + tips)_                                           |
| `hour_category`      | String   | All       | Morning / Afternoon / Evening / Night                                                                             |
| `is_peak_hour`       | String   | All       | Yes / No                                                                                                          |
| `is_weekend`         | String   | All       | Yes / No                                                                                                          |

**Dimension Tables**:
`Service_Types` · `Payment_Methods` · `Trip_Status`

---

## 🧠 Analytical Methodology

1. **Data Auditing** — Identified dtype inconsistencies, validated FK relationships, flagged null records
   _(Audit Data — Mengidentifikasi inkonsistensi tipe data, validasi relasi FK, menandai record null)_

2. **Feature Engineering** — Derived columns: `earned_fare` (fare × completion flag),
   `total_income` (earned_fare + customer_tip), `hour_category`, `is_peak_hour`, `is_weekend`
   _(Rekayasa Fitur — Kolom turunan: earned_fare, total_income, kategori jam, jam puncak, akhir pekan)_

3. **Scope Separation** — Dashboard KPIs and charts consistently scoped to Completed trips only,
   except Total Trips and Trip Status Distribution which intentionally reflect all trip statuses
   _(Pemisahan Cakupan — KPI dan chart Dashboard konsisten pada trip Completed saja, kecuali
   Total Trips dan distribusi status yang memang mencerminkan semua status trip)_

4. **Aggregation & Pivot Analysis** — Year / Month / Day / Hour-level PivotTable summaries
   _(Agregasi & Analisis Pivot — Ringkasan PivotTable per tahun, bulan, hari, dan jam)_

5. **Dashboard Design** — Dynamic interactive dashboard with slicer-connected charts
   _(Desain Dashboard — Dashboard interaktif dinamis dengan chart terhubung ke slicer)_

6. **Insight Generation** — Pattern identification across 8 business dimensions with
   actionable recommendations
   _(Generasi Insight — Identifikasi pola pada 8 dimensi bisnis dengan rekomendasi yang dapat ditindaklanjuti)_

---

## ⚠️ Data Disclaimer

> This project uses a **simulated / dummy dataset** created solely for portfolio demonstration
> purposes. It does not represent real personal operational data. All figures, transaction IDs,
> and location names are illustrative and do not reflect actual Gojek platform data.
>
> _(Proyek ini menggunakan dataset simulasi / dummy yang dibuat khusus untuk demonstrasi
> portofolio. Tidak merepresentasikan data operasional pribadi yang nyata. Semua angka, ID
> transaksi, dan nama lokasi bersifat ilustratif.)_

---

## 👤 Author

**Muhammad Kurnia Affandi**
📧 mkurniaaffandi6@gmail.com
🔗 [LinkedIn](https://linkedin.com/in/muhammadkurniaaffandi)
💻 [GitHub](https://github.com/MuhammadKurniaAffandi)
📍 Jakarta, Indonesia

---

_Built as part of a professional Data Analyst portfolio transition project._
_(Dibuat sebagai bagian dari proyek transisi portofolio Data Analyst profesional.)_
