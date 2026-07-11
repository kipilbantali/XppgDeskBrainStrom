# OPERATIONAL_DATABASE.md

# XppgDesk Database Blueprint
## Domain : Operational

Version : 1.0.0

Status : Draft

Priority : Critical

---

# 1. Domain Overview

Domain Operational mengatur seluruh kalender operasional SPPG.

Domain ini menjadi dasar bagi seluruh transaksi operasional.

Semua modul transaksi wajib mengacu pada domain ini.

---

# 2. Domain Owner

Administrator

Pengawas Gizi

---

# 3. Entity List

| Entity | Table |
|---------|------------------------------|
| Operational Period | operational_periods |
| Operational Day | operational_days |
| Holiday | holidays |
| Calendar Exception | calendar_exceptions |
| Beneficiary Allocation | beneficiary_allocations |
| Beneficiary Allocation Detail | beneficiary_allocation_details |

Total Entity : 6

---

# 4. Entity Detail

## 4.1 Operational Period

Table

operational_periods

Function

Menyimpan periode operasional.

Contoh

Periode 1

1 Juni

14 Juni

Status

Draft

Running

Closed

Locked

Field utama

Kode Periode

Nama

Tanggal Mulai

Tanggal Selesai

Jumlah Hari Operasional

Status

---

## 4.2 Operational Day

Table

operational_days

Function

Menyimpan seluruh hari dalam periode.

Contoh

1 Juni

Operasional

Ya

Distribusi

Ya

Sekolah

Ya

Posyandu

Tidak

Hari Ke

1

---

## 4.3 Holidays

Table

holidays

Function

Master hari libur.

Contoh

Minggu

Libur Nasional

Hari Besar

---

## 4.4 Calendar Exceptions

Table

calendar_exceptions

Function

Override kalender.

Contoh

Sabtu tetap masuk.

Sekolah libur.

Distribusi tetap berjalan.

---

## 4.5 Beneficiary Allocations

Table

beneficiary_allocations

Function

Jumlah penerima manfaat untuk satu periode.

Field

Periode

Kelompok

Total

---

## 4.6 Beneficiary Allocation Details

Table

beneficiary_allocation_details

Function

Rincian penerima manfaat.

Contoh

SDN 01

120 siswa

SDN 02

230 siswa

Posyandu Mawar

45 Balita

---

# 5. Relationship

Operational Period

↓

Operational Day

↓

Beneficiary Allocation

↓

Beneficiary Allocation Detail

Operational Day

↓

Calendar Exception

Holiday

↓

Operational Day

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

- Satu periode memiliki satu tanggal mulai dan satu tanggal selesai.
- Satu periode terdiri dari maksimal 14 hari kalender.
- Hari operasional ditentukan pada tabel `operational_days`.
- Hari Minggu otomatis ditandai sebagai hari libur, namun tetap termasuk dalam periode.
- Hari Sabtu dapat ditandai sebagai operasional atau libur melalui `calendar_exceptions`.
- Jumlah penerima manfaat berlaku selama satu periode.
- Perubahan data pada periode yang berstatus **Locked** hanya dapat dilakukan setelah proses pembukaan kunci oleh Kepala SPPG.
- Seluruh perubahan menghasilkan Audit Log.

---

# 8. Estimated Table Count

6 Tables

±95 Columns

±18 Foreign Keys

---

# 9. Final Statement

Domain Operational menjadi sumber referensi utama seluruh transaksi harian XppgDesk.

Tidak ada transaksi yang boleh dibuat tanpa mengacu pada Periode Operasional dan Hari Operasional yang valid.