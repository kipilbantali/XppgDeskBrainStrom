# DISTRIBUTION_DATABASE.md

# XppgDesk Database Blueprint
## Domain : Distribution

Version : 1.0.0

Status : Draft

Priority : Critical

---

# 1. Domain Overview

Domain Distribution mengelola seluruh proses penyaluran makanan, mulai dari produksi hingga makanan diterima oleh lokasi tujuan.

Domain ini memastikan setiap porsi makanan dapat ditelusuri berdasarkan periode operasional, hari operasional, dan tujuan distribusi.

---

# 2. Domain Owner

Asisten Lapangan

---

# 3. Entity List

| Entity | Table |
|---------|--------------------------------------|
| Production Order | production_orders |
| Production Order Detail | production_order_details |
| Portioning | portionings |
| Portioning Detail | portioning_details |
| Distribution Manifest | distribution_manifests |
| Distribution Manifest Detail | distribution_manifest_details |
| Delivery | deliveries |
| Delivery Detail | delivery_details |
| Delivery Receipt | delivery_receipts |
| Delivery Receipt Detail | delivery_receipt_details |
| Distribution Incident | distribution_incidents |
| Distribution Incident Detail | distribution_incident_details |

Total Entity : 12

---

# 4. Entity Detail

## 4.1 Production Orders

Table

production_orders

Function

Dokumen produksi makanan berdasarkan Menu Harian.

---

## 4.2 Production Order Details

Table

production_order_details

Function

Jumlah makanan yang diproduksi untuk setiap kelompok penerima manfaat.

---

## 4.3 Portionings

Table

portionings

Function

Dokumen proses pemorsian makanan.

---

## 4.4 Portioning Details

Table

portioning_details

Function

Jumlah porsi yang berhasil diporsikan.

Disimpan per kelompok penerima manfaat.

---

## 4.5 Distribution Manifests

Table

distribution_manifests

Function

Dokumen daftar pengiriman.

Berisi tujuan distribusi dan kendaraan (jika digunakan).

---

## 4.6 Distribution Manifest Details

Table

distribution_manifest_details

Function

Rincian jumlah porsi yang dikirim ke setiap tujuan.

---

## 4.7 Deliveries

Table

deliveries

Function

Dokumen pengiriman.

Status:

Draft

Loading

In Transit

Delivered

Closed

---

## 4.8 Delivery Details

Table

delivery_details

Function

Rincian pengiriman.

---

## 4.9 Delivery Receipts

Table

delivery_receipts

Function

Konfirmasi penerimaan makanan oleh sekolah atau Posyandu.

---

## 4.10 Delivery Receipt Details

Table

delivery_receipt_details

Function

Jumlah porsi yang diterima.

Jumlah rusak.

Jumlah kurang.

Catatan penerima.

---

## 4.11 Distribution Incidents

Table

distribution_incidents

Function

Pencatatan kejadian selama distribusi.

Contoh:

Terlambat

Kemasan rusak

Makanan tumpah

Kendaraan bermasalah

---

## 4.12 Distribution Incident Details

Table

distribution_incident_details

Function

Rincian kejadian dan tindak lanjut.

---

# 5. Relationship

Production Order

↓

Portioning

↓

Distribution Manifest

↓

Delivery

↓

Delivery Receipt

↓

Reporting

Distribution Incident

↓

Delivery

---

# 6. Shared Tables

Digunakan oleh:

Operational

Nutrition

Inventory

Reporting

---

# 7. Business Rules

- Production Order dibuat berdasarkan Menu Harian yang telah dikunci.
- Jumlah porsi produksi mengacu pada jumlah penerima manfaat.
- Pemorsian tidak boleh melebihi jumlah produksi.
- Distribution Manifest dapat memiliki banyak tujuan distribusi.
- Setiap Delivery mengacu pada satu Distribution Manifest.
- Delivery Receipt mencatat jumlah yang diterima, rusak, atau kurang.
- Setelah Delivery berstatus Closed, data tidak dapat diubah.
- Seluruh aktivitas menghasilkan Audit Log.

---

# 8. Estimated Table Count

12 Tables

±210 Columns

±50 Foreign Keys

---

# 9. Final Statement

Domain Distribution memastikan seluruh proses produksi hingga penerimaan makanan tercatat secara lengkap, dapat diaudit, dan terhubung dengan laporan operasional.