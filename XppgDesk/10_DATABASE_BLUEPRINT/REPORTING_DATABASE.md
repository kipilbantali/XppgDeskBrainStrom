# REPORTING_DATABASE.md

# XppgDesk Database Blueprint
## Domain : Reporting

Version : 1.0.0

Status : Final

Priority : High

---

# 1. Domain Overview

Domain Reporting bertanggung jawab menghasilkan seluruh laporan operasional XppgDesk.

Domain ini tidak menjadi sumber transaksi.

Seluruh data laporan berasal dari domain-domain lain melalui proses agregasi dan snapshot.

---

# 2. Domain Owner

Kepala SPPG

Pengawas Keuangan

Pengawas Gizi

---

# 3. Entity List

| Entity | Table |
|----------|------------------------------------|
| Report Definitions | report_definitions |
| Report Templates | report_templates |
| Generated Reports | generated_reports |
| Report Snapshots | report_snapshots |
| Report Exports | report_exports |
| Dashboard Widgets | dashboard_widgets |
| Dashboard Layouts | dashboard_layouts |
| Dashboard Preferences | dashboard_preferences |

Total Entity : 8

---

# 4. Entity Detail

## 4.1 Report Definitions

Daftar seluruh jenis laporan.

Contoh

- Laporan HPP
- Laporan Gizi
- Laporan Pengadaan
- Laporan Kehadiran
- Rekap Gaji
- Rekap Insentif
- Laporan Distribusi
- Laporan Penggunaan Bahan

---

## 4.2 Report Templates

Template laporan.

Format

PDF

Excel

Print

---

## 4.3 Generated Reports

Riwayat laporan yang pernah dibuat.

Field utama

Nama

Parameter

Tanggal

User

---

## 4.4 Report Snapshots

Snapshot hasil laporan.

Digunakan agar laporan lama tetap sama walaupun data master berubah.

---

## 4.5 Report Exports

Riwayat export.

PDF

Excel

CSV

---

## 4.6 Dashboard Widgets

Master widget dashboard.

Contoh

Total PM

Total HPP

Total Distribusi

Total Pengadaan

---

## 4.7 Dashboard Layouts

Layout dashboard.

Per Role.

---

## 4.8 Dashboard Preferences

Preferensi dashboard masing-masing user.

---

# 5. Business Rules

- Seluruh laporan berasal dari data transaksi.
- Snapshot digunakan untuk menjaga konsistensi histori.
- Export dicatat sebagai audit.
- Dashboard hanya membaca data.

---

# 6. Estimated Table Count

8 Tables

±130 Columns

---

# 7. Final Statement

Reporting Domain hanya melakukan agregasi, visualisasi, snapshot, dan export data.