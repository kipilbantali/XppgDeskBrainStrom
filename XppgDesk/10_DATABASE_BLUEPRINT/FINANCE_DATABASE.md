# FINANCE_DATABASE.md

# XppgDesk Database Blueprint
## Domain : Finance

Version : 1.0.0

Status : Draft

Priority : Critical

---

# 1. Domain Overview

Domain Finance mengelola seluruh transaksi pembayaran operasional SPPG.

Domain ini bertanggung jawab terhadap:

- Persetujuan Payroll
- Pembayaran Payroll
- Perhitungan Insentif
- Pembayaran Insentif
- Kwitansi
- Pengeluaran Operasional Non Persediaan

Domain ini tidak mengelola jurnal akuntansi.

---

# 2. Domain Owner

Pengawas Keuangan

Kepala SPPG

---

# 3. Entity List

| Entity | Table |
|---------|-------------------------------------------|
| Payroll Approval | payroll_approvals |
| Payroll Payment | payroll_payments |
| Payroll Receipt | payroll_receipts |
| School Incentive | school_incentives |
| School Incentive Detail | school_incentive_details |
| Village Incentive | village_incentives |
| Village Incentive Detail | village_incentive_details |
| Incentive Approval | incentive_approvals |
| Incentive Payment | incentive_payments |
| Incentive Receipt | incentive_receipts |
| Operational Expense | operational_expenses |
| Operational Expense Detail | operational_expense_details |
| Payment Methods | payment_methods |

Total Entity : 13

---

# 4. Entity Detail

## 4.1 Payroll Approvals

Table

payroll_approvals

Function

Persetujuan payroll oleh Kepala SPPG.

Status:

Pending

Approved

Rejected

---

## 4.2 Payroll Payments

Table

payroll_payments

Function

Realisasi pembayaran payroll.

Field utama:

- Tanggal
- Nominal
- Metode Pembayaran
- Status

---

## 4.3 Payroll Receipts

Table

payroll_receipts

Function

Kwitansi payroll.

Dapat dicetak ulang.

Nomor kwitansi bersifat unik.

---

## 4.4 School Incentives

Table

school_incentives

Function

Dokumen insentif penanggung jawab sekolah.

Perhitungan:

Jumlah Hari Distribusi × Tarif Harian.

---

## 4.5 School Incentive Details

Table

school_incentive_details

Function

Daftar sekolah dan nilai insentif.

---

## 4.6 Village Incentives

Table

villages_incentives

Function

Dokumen insentif penanggung jawab Posyandu/Desa.

---

## 4.7 Village Incentive Details

Table

village_incentive_details

Function

Perhitungan:

Jumlah Hari Distribusi

×

Jumlah Penerima Manfaat

×

Tarif

---

## 4.8 Incentive Approvals

Table

incentive_approvals

Function

Approval Kepala SPPG.

---

## 4.9 Incentive Payments

Table

incentive_payments

Function

Pembayaran insentif.

---

## 4.10 Incentive Receipts

Table

incentive_receipts

Function

Kwitansi insentif.

---

## 4.11 Operational Expenses

Table

operational_expenses

Function

Biaya operasional non persediaan.

Contoh

Gas

ATK

Sabun

Transportasi

Listrik

Air

Perawatan

---

## 4.12 Operational Expense Details

Table

operational_expense_details

Function

Rincian pengeluaran.

---

## 4.13 Payment Methods

Table

payment_methods

Function

Master metode pembayaran.

Tunai

Transfer

QRIS

Lainnya

---

# 5. Relationship

Payroll

↓

Payroll Approval

↓

Payroll Payment

↓

Payroll Receipt

School Incentive

↓

Approval

↓

Payment

↓

Receipt

Village Incentive

↓

Approval

↓

Payment

↓

Receipt

Operational Expense

↓

Reporting

---

# 6. Shared Tables

Digunakan oleh:

HR

Reporting

System

---

# 7. Business Rules

- Payroll wajib memperoleh Approval sebelum dibayarkan.
- Insentif wajib memperoleh Approval sebelum dibayarkan.
- Kwitansi hanya dapat dicetak setelah pembayaran berhasil.
- Nomor kwitansi tidak boleh berubah.
- Snapshot nominal pembayaran disimpan permanen.
- Pengeluaran operasional tidak dapat diubah setelah disetujui.
- Seluruh transaksi menghasilkan Audit Log.

---

# 8. Estimated Table Count

13 Tables

±220 Columns

±50 Foreign Keys

---

# 9. Final Statement

Domain Finance mengelola seluruh pembayaran operasional SPPG secara terintegrasi, terdokumentasi, dan dapat diaudit tanpa mencakup fungsi akuntansi umum.