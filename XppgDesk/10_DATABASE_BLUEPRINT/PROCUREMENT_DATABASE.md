# PROCUREMENT_DATABASE.md

# XppgDesk Database Blueprint
## Domain : Procurement

Version : 1.0.0

Status : Draft

Priority : Critical

---

# 1. Domain Overview

Domain Procurement mengelola seluruh proses pengadaan bahan pangan dan barang operasional.

Domain ini menerima kebutuhan bahan dari Domain Nutrition dan menghasilkan Purchase Order serta pencatatan penerimaan barang.

---

# 2. Domain Owner

Pengawas Keuangan

---

# 3. Entity List

| Entity | Table |
|---------|----------------------------------|
| Purchase Request | purchase_requests |
| Purchase Request Detail | purchase_request_details |
| Purchase Order | purchase_orders |
| Purchase Order Detail | purchase_order_details |
| Goods Receipt | goods_receipts |
| Goods Receipt Detail | goods_receipt_details |
| Purchase Return | purchase_returns |
| Purchase Return Detail | purchase_return_details |
| Supplier Quotation (Opsional) | supplier_quotations |
| Supplier Quotation Detail | supplier_quotation_details |

Total Entity : 10

---

# 4. Entity Detail

## 4.1 Purchase Requests

Table

purchase_requests

Function

Dokumen kebutuhan pembelian yang dihasilkan otomatis dari Domain Nutrition.

Status

Draft

Generated

Processed

Cancelled

---

## 4.2 Purchase Request Details

Table

purchase_request_details

Function

Daftar kebutuhan bahan.

Field utama:

- Bahan
- Jumlah Bersih
- Jumlah Kotor
- Satuan Dasar

---

## 4.3 Purchase Orders

Table

purchase_orders

Function

Dokumen pesanan ke supplier.

Field utama:

- Nomor PO
- Supplier
- Tanggal PO
- Status

Status

Draft

Sent

Partially Received

Completed

Cancelled

---

## 4.4 Purchase Order Details

Table

purchase_order_details

Function

Rincian item yang dipesan.

Snapshot yang disimpan:

- Nama bahan
- Harga
- Satuan beli
- Faktor konversi
- Total harga

---

## 4.5 Goods Receipts

Table

goods_receipts

Function

Dokumen penerimaan barang.

Mengacu ke Purchase Order.

---

## 4.6 Goods Receipt Details

Table

goods_receipt_details

Function

Rincian barang yang diterima.

Field utama:

- Qty dipesan
- Qty diterima
- Qty ditolak
- Catatan

---

## 4.7 Purchase Returns

Table

purchase_returns

Function

Retur pembelian.

Jika ada barang yang ditolak atau dikembalikan.

---

## 4.8 Purchase Return Details

Table

purchase_return_details

Function

Rincian retur.

---

## 4.9 Supplier Quotations

Table

supplier_quotations

Function

Menyimpan penawaran harga supplier.

Opsional, tetapi disiapkan untuk pengembangan.

---

## 4.10 Supplier Quotation Details

Table

supplier_quotation_details

Function

Rincian harga penawaran.

---

# 5. Relationship

Purchase Request

↓

Purchase Request Detail

↓

Purchase Order

↓

Purchase Order Detail

↓

Goods Receipt

↓

Goods Receipt Detail

↓

Inventory

Goods Receipt

↓

Purchase Return

↓

Purchase Return Detail

---

# 6. Shared Tables

Digunakan oleh:

Inventory

Finance

Reporting

---

# 7. Business Rules

- Purchase Request dibuat otomatis dari Material Requirement.
- Satu Purchase Request dapat menghasilkan beberapa Purchase Order.
- Satu Purchase Order hanya ditujukan ke satu supplier.
- Satu supplier dapat menerima banyak Purchase Order.
- Harga pembelian disimpan sebagai snapshot pada Purchase Order Detail.
- Barang diterima dapat lebih sedikit atau lebih banyak dari jumlah yang dipesan sesuai kebijakan.
- Selisih jumlah harus dicatat pada Goods Receipt Detail.
- Barang yang ditolak dapat dibuatkan Purchase Return.
- Setelah Purchase Order berstatus Completed, data tidak dapat diubah.

---

# 8. Estimated Table Count

10 Tables

±190 Columns

±45 Foreign Keys

---

# 9. Final Statement

Domain Procurement bertanggung jawab memastikan seluruh kebutuhan bahan dari Domain Nutrition dipenuhi melalui proses pengadaan yang terdokumentasi dan dapat diaudit.