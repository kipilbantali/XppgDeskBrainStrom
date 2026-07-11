# 09_DOMAIN_MODEL.md

# XppgDesk Business Domain Model

Version : 1.0.0

Status : Active

Priority : Critical

---

# 1. Purpose

Dokumen ini mendefinisikan seluruh Business Domain XppgDesk.

Domain Model menjadi dasar untuk:

- Database Blueprint
- ERD
- Module Specification
- REST API
- UI Blueprint
- Testing
- Prompt Engineering

Seluruh pengembangan aplikasi harus mengacu pada domain yang didefinisikan di sini.

---

# 2. Domain Philosophy

XppgDesk dibangun menggunakan pendekatan Domain-Oriented Architecture.

Setiap domain:

- Memiliki tanggung jawab yang jelas.
- Memiliki data sendiri.
- Memiliki business rule sendiri.
- Tidak bergantung langsung pada domain lain.
- Berinteraksi melalui Service Layer.

---

# 3. Domain Hierarchy

System
│
├── Authentication
├── Authorization
├── User Management
├── Role & Permission
├── Configuration
├── Audit Log
└── Notification

Master
│
├── Master Bahan
├── Master Supplier
├── Master Menu
├── Master Relawan
├── Master Divisi
├── Master Sekolah
├── Master Posyandu
├── Master Desa
├── Master Kecamatan
├── Master Kabupaten
├── Master Satuan
└── Master Konfigurasi

Operational
│
├── Periode Operasional
├── Hari Operasional
├── Kalender Operasional
└── Penerima Manfaat

Nutrition
│
├── Siklus Menu
├── Menu Harian
├── Detail Menu
├── Gramasi
├── Kandungan Gizi
├── Target Gizi
├── HPP
├── Formula Gizi
└── Formula HPP

Procurement
│
├── Purchase Order
├── Supplier Order
├── Barang Masuk
├── Retur
└── Riwayat Harga

Inventory
│
├── Stok
├── Mutasi
├── Penyesuaian
├── Stock Opname
└── Kartu Stok

Distribution
│
├── Produksi
├── Pemorsian
├── Distribusi
├── Penerimaan
└── Riwayat Distribusi

HR
│
├── Kehadiran Relawan
├── Jadwal
├── Honor
├── Payroll
└── Divisi Relawan

Finance
│
├── Insentif Sekolah
├── Insentif Posyandu
├── Approval
├── Kwitansi
└── Rekap Pembayaran

Reporting
│
├── Dashboard
├── Laporan
├── Export
├── Snapshot
└── Riwayat Cetak

---

# 4. Domain Responsibility

## System

Mengelola seluruh kebutuhan sistem.

Owner:

Administrator

---

## Master

Menyimpan seluruh master data.

Master Data bersifat reusable.

Digunakan oleh seluruh domain.

---

## Operational

Mengelola periode operasional.

Menentukan hari operasional.

Menentukan jumlah penerima manfaat.

---

## Nutrition

Mengelola seluruh proses penyusunan menu.

Menghasilkan:

- Gramasi
- Kandungan Gizi
- HPP
- Kebutuhan Bahan

---

## Procurement

Mengubah kebutuhan bahan menjadi Purchase Order.

Mengelola supplier.

Mengelola barang datang.

---

## Inventory

Mengelola seluruh stok bahan pangan.

Menghasilkan saldo stok.

Mencatat mutasi stok.

---

## Distribution

Mengelola distribusi makanan.

Mulai dari:

Produksi

↓

Pemorsian

↓

Distribusi

↓

Penerimaan

---

## HR

Mengelola SDM.

Relawan.

Kehadiran.

Payroll.

---

## Finance

Mengelola:

Insentif

Approval

Pembayaran

Kwitansi

---

## Reporting

Menghasilkan seluruh laporan.

Dashboard.

Export.

PDF.

Excel.

---

# 5. Domain Dependency

Master

↓

Operational

↓

Nutrition

↓

Procurement

↓

Inventory

↓

Distribution

↓

HR

↓

Finance

↓

Reporting

Dependency hanya boleh mengarah ke bawah.

---

# 6. Shared Services

Service berikut dapat digunakan lintas domain:

Audit Service

Configuration Service

File Service

Notification Service

PDF Service

Excel Service

Formula Service

---

# 7. Shared Entities

Entity berikut dapat digunakan seluruh domain:

User

Configuration

Audit Log

Attachment

Status

Reference Number

---

# 8. Cross Domain Flow

Master Data

↓

Periode Operasional

↓

Penerima Manfaat

↓

Menu

↓

Gramasi

↓

Perhitungan Gizi

↓

Perhitungan HPP

↓

Kebutuhan Bahan

↓

Purchase Order

↓

Barang Masuk

↓

Stok

↓

Produksi

↓

Distribusi

↓

Kehadiran

↓

Payroll

↓

Insentif

↓

Reporting

---

# 9. Domain Ownership

System

Administrator

Master

Administrator
Pengawas Gizi
Pengawas Keuangan

Operational

Administrator
Pengawas Gizi

Nutrition

Pengawas Gizi

Procurement

Pengawas Keuangan

Inventory

Asisten Lapangan

Distribution

Asisten Lapangan

HR

Pengawas Keuangan
Asisten Lapangan

Finance

Pengawas Keuangan

Approval

Kepala SPPG

Reporting

Kepala SPPG

---

# 10. Business Rule Ownership

Perhitungan Gizi

Nutrition

Perhitungan HPP

Nutrition

Purchase Order

Procurement

Stok

Inventory

Kehadiran

HR

Payroll

HR

Insentif

Finance

Approval

Finance

---

# 11. Domain Isolation Rules

Setiap domain:

Tidak boleh membaca database domain lain secara langsung.

Interaksi dilakukan melalui Service Layer.

Repository hanya boleh digunakan oleh domain pemilik.

---

# 12. Future Expansion

Domain Model dirancang agar dapat mendukung:

- Multi SPPG
- Multi Gudang
- Multi Cabang
- Integrasi API BGN
- Mobile Application
- AI Recommendation Engine
- Forecasting Kebutuhan Bahan
- Business Intelligence Dashboard

tanpa perubahan besar.

---

# 13. Final Statement

Domain Model merupakan sumber kebenaran utama (Source of Truth) mengenai struktur bisnis XppgDesk.

Seluruh Database Blueprint, ERD, API, UI, dan implementasi kode wajib mengikuti dokumen ini.