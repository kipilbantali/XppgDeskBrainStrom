# HR_DATABASE.md

# XppgDesk Database Blueprint
## Domain : Human Resource (Volunteer Management)

Version : 1.0.0

Status : Draft

Priority : Critical

---

# 1. Domain Overview

Domain HR mengelola seluruh proses administrasi relawan SPPG, mulai dari penjadwalan, kehadiran, perhitungan honorarium, hingga pembentukan payroll.

Domain ini hanya menangani administrasi relawan. Proses persetujuan pembayaran dan pencetakan kwitansi berada pada Domain Finance.

---

# 2. Domain Owner

Pengawas Keuangan

Asisten Lapangan

---

# 3. Entity List

| Entity | Table |
|---------|--------------------------------|
| Volunteer Schedule | volunteer_schedules |
| Volunteer Schedule Detail | volunteer_schedule_details |
| Attendance | attendances |
| Attendance Detail | attendance_details |
| Payroll | payrolls |
| Payroll Detail | payroll_details |
| Payroll Calculation | payroll_calculations |
| Payroll Adjustment | payroll_adjustments |
| Payroll Adjustment Detail | payroll_adjustment_details |
| Payroll Payment | payroll_payments |

Total Entity : 10

---

# 4. Entity Detail

## 4.1 Volunteer Schedules

Table

volunteer_schedules

Function

Jadwal kerja relawan berdasarkan Periode Operasional.

---

## 4.2 Volunteer Schedule Details

Table

volunteer_schedule_details

Function

Rincian relawan yang dijadwalkan bekerja pada hari operasional tertentu.

---

## 4.3 Attendances

Table

attendances

Function

Dokumen absensi harian.

Dibuat oleh Asisten Lapangan.

---

## 4.4 Attendance Details

Table

attendance_details

Function

Status kehadiran setiap relawan.

Contoh status:

- Hadir
- Izin
- Sakit
- Alpha

Dapat menyimpan jam masuk dan jam selesai bila diperlukan di masa depan.

---

## 4.5 Payrolls

Table

payrolls

Function

Dokumen payroll untuk satu Periode Operasional.

Status:

Draft

Calculated

Submitted

Approved

Paid

Closed

---

## 4.6 Payroll Details

Table

payroll_details

Function

Daftar relawan yang menerima honor pada payroll tersebut.

Snapshot yang disimpan:

- Nama relawan
- Divisi
- Honor harian
- Tunjangan kesehatan
- Jumlah hadir
- Total honor
- Total tunjangan
- Total dibayar

---

## 4.7 Payroll Calculations

Table

payroll_calculations

Function

Menyimpan hasil perhitungan payroll.

Rumus:

(Honor Harian × Kehadiran) + Tunjangan Kesehatan

Disimpan sebagai snapshot agar histori tetap konsisten.

---

## 4.8 Payroll Adjustments

Table

payroll_adjustments

Function

Dokumen koreksi payroll.

Digunakan bila ada revisi setelah perhitungan.

---

## 4.9 Payroll Adjustment Details

Table

payroll_adjustment_details

Function

Rincian perubahan nilai payroll.

Seluruh perubahan wajib menghasilkan Audit Log.

---

## 4.10 Payroll Payments

Table

payroll_payments

Function

Pencatatan realisasi pembayaran payroll.

Menjadi referensi Domain Finance untuk pencetakan kwitansi.

---

# 5. Relationship

Volunteer Schedule

↓

Attendance

↓

Payroll

↓

Payroll Calculation

↓

Payroll Payment

Payroll

↓

Payroll Adjustment

---

# 6. Shared Tables

Digunakan oleh:

Finance

Reporting

System (Audit)

---

# 7. Business Rules

- Jadwal dibuat berdasarkan Periode Operasional.
- Kehadiran hanya dapat diinput pada Hari Operasional.
- Payroll dihitung berdasarkan data kehadiran yang telah dikunci.
- Rumus payroll:
  (Honor Harian × Jumlah Kehadiran) + Tunjangan Kesehatan.
- Honor harian dan tunjangan kesehatan disimpan sebagai snapshot pada Payroll Detail.
- Payroll yang telah berstatus Approved tidak dapat diubah.
- Revisi dilakukan melalui Payroll Adjustment dengan persetujuan Kepala SPPG.
- Seluruh perubahan menghasilkan Audit Log.

---

# 8. Estimated Table Count

10 Tables

±180 Columns

±40 Foreign Keys

---

# 9. Final Statement

Domain HR bertanggung jawab atas administrasi relawan dan pembentukan payroll yang akurat berdasarkan kehadiran selama Periode Operasional.