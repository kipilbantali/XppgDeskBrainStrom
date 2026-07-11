# INVENTORY_DATABASE.md

# XppgDesk Database Blueprint
## Domain : Inventory

Version : 1.0.0

Status : Draft

Priority : Critical

---

# 1. Domain Overview

Domain Inventory bertanggung jawab mengelola seluruh persediaan bahan pangan dan barang operasional.

Semua perubahan stok harus tercatat dalam Stock Ledger.

Saldo stok dihitung berdasarkan akumulasi transaksi ledger.

---

# 2. Domain Owner

Asisten Lapangan

---

# 3. Entity List

| Entity | Table |
|----------|------------------------------|
| Warehouse | warehouses |
| Stock Item | stock_items |
| Stock Balance | stock_balances |
| Stock Ledger | stock_ledgers |
| Stock Movement | stock_movements |
| Stock Adjustment | stock_adjustments |
| Stock Adjustment Detail | stock_adjustment_details |
| Stock Opname | stock_opnames |
| Stock Opname Detail | stock_opname_details |
| Waste | stock_wastes |
| Waste Detail | stock_waste_details |
| Stock Card Snapshot | stock_card_snapshots |

Total Entity : 12

---

# 4. Entity Detail

## 4.1 Warehouses

Table

warehouses

Function

Master gudang.

Saat ini hanya satu gudang.

Dirancang agar mendukung Multi Warehouse.

---

## 4.2 Stock Items

Table

stock_items

Function

Representasi bahan yang memiliki stok.

Mengacu ke:

Food Ingredients

---

## 4.3 Stock Balances

Table

stock_balances

Function

Saldo stok terkini.

Tidak diinput manual.

Selalu dihasilkan dari Ledger.

---

## 4.4 Stock Ledgers

Table

stock_ledgers

Function

Jurnal seluruh perubahan stok.

Contoh transaksi

Barang Masuk

Produksi

Waste

Adjustment

Retur

Opname

Transfer

---

## 4.5 Stock Movements

Table

stock_movements

Function

Dokumen mutasi stok.

Contoh

IN

OUT

TRANSFER

RETURN

---

## 4.6 Stock Adjustments

Table

stock_adjustments

Function

Penyesuaian stok.

Digunakan apabila terdapat kesalahan pencatatan.

---

## 4.7 Stock Adjustment Details

Table

stock_adjustment_details

Function

Rincian adjustment.

---

## 4.8 Stock Opnames

Table

stock_opnames

Function

Dokumen Stock Opname.

---

## 4.9 Stock Opname Details

Table

stock_opname_details

Function

Rincian hasil opname.

---

## 4.10 Stock Wastes

Table

stock_wastes

Function

Pencatatan bahan rusak.

Kadaluarsa.

Tidak layak pakai.

---

## 4.11 Stock Waste Details

Table

stock_waste_details

Function

Rincian bahan rusak.

---

## 4.12 Stock Card Snapshots

Table

stock_card_snapshots

Function

Snapshot kartu stok.

Digunakan untuk mempercepat laporan.

---

# 5. Relationship

Warehouse

↓

Stock Item

↓

Stock Ledger

↓

Stock Balance

↓

Reporting

Stock Movement

↓

Stock Ledger

Goods Receipt

↓

Stock Ledger

Production

↓

Stock Ledger

Waste

↓

Stock Ledger

Adjustment

↓

Stock Ledger

---

# 6. Shared Tables

Digunakan oleh:

Nutrition

Procurement

Distribution

Finance

Reporting

---

# 7. Business Rules

- Seluruh perubahan stok wajib menghasilkan Stock Ledger.
- Saldo stok tidak boleh diubah secara langsung.
- Barang Masuk menghasilkan Ledger IN.
- Produksi menghasilkan Ledger OUT.
- Waste menghasilkan Ledger OUT.
- Retur menghasilkan Ledger IN atau OUT sesuai jenis retur.
- Stock Opname menghasilkan Adjustment.
- Ledger tidak boleh dihapus.
- Semua transaksi stok menghasilkan Audit Log.

---

# 8. Estimated Table Count

12 Tables

±220 Columns

±55 Foreign Keys

---

# 9. Final Statement

Inventory menggunakan pendekatan Ledger Based Inventory.

Seluruh saldo stok merupakan hasil perhitungan dari Stock Ledger.

Tidak diperbolehkan mengubah saldo stok secara langsung.