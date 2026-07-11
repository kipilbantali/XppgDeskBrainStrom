# XppgDesk Database Convention

Version : 1.0.0

Status : Active

Priority : Critical

---

# 1. Purpose

Dokumen ini menetapkan standar resmi desain database untuk seluruh modul XppgDesk.

Seluruh AI Agent dan Developer wajib mengikuti aturan ini.

Tidak diperbolehkan membuat tabel, kolom, relasi, atau index yang bertentangan dengan dokumen ini.

---

# 2. Database Philosophy

Database harus:

- Konsisten
- Mudah dipelihara
- Mudah di-scale
- Mudah diaudit
- Mudah dipahami AI

Database adalah Single Source of Truth.

---

# 3. Official Database

PostgreSQL 17

Tidak diperbolehkan menggunakan database lain pada versi pertama.

---

# 4. Naming Convention

Database

snake_case

Table

snake_case

Column

snake_case

Foreign Key

table_id

Contoh

supplier_id

menu_id

periode_id

---

# 5. Primary Key

Semua tabel menggunakan:

id

UUID v7

UUID dibuat oleh aplikasi.

Tidak menggunakan auto increment untuk tabel transaksi.

---

# 6. Audit Columns

Seluruh tabel wajib memiliki:

created_at

updated_at

created_by

updated_by

deleted_at (jika soft delete)

deleted_by

---

# 7. Soft Delete Policy

Master Data

Soft Delete

Transaksi

Tidak boleh dihapus

Gunakan Status

atau Lock.

---

# 8. Timestamp Rules

Gunakan timezone UTC di database.

Konversi timezone dilakukan pada aplikasi.

---

# 9. Foreign Key Rules

Seluruh relasi wajib menggunakan Foreign Key.

Tidak boleh menggunakan relasi implisit.

---

# 10. Unique Rules

Gunakan Unique Index bila:

Kode

Email

Username

Nomor Dokumen

harus unik.

---

# 11. Index Rules

Minimal Index:

Primary Key

Foreign Key

Search Column

Date Column

Status

---

# 12. Data Type Rules

Text pendek

varchar

Text panjang

text

Nominal uang

numeric(18,2)

Persentase

numeric(5,2)

Berat

numeric(12,3)

Jumlah

integer

Tanggal

date

Tanggal Waktu

timestamp

Boolean

boolean

---

# 13. Decimal Standard

Harga

numeric(18,2)

Gram

numeric(12,3)

Gizi

numeric(12,3)

BDD

numeric(5,2)

---

# 14. Status Rules

Status tidak menggunakan string bebas.

Gunakan Enum.

Contoh

Draft

Approved

Rejected

Locked

Closed

---

# 15. Configuration Driven

Seluruh parameter bisnis disimpan pada tabel konfigurasi.

Tidak boleh hardcode.

---

# 16. Snapshot Rules

Data penting wajib memiliki snapshot.

Contoh:

Harga Bahan

Target Gizi

HPP

Honor

Insentif

---

# 17. History Rules

Data berikut wajib memiliki riwayat:

Harga

Approval

Perubahan Konfigurasi

Gaji

Insentif

---

# 18. Transaction Rules

Seluruh transaksi memiliki:

Nomor Dokumen

Tanggal

Status

User

Audit

---

# 19. Master Data Rules

Master Data bersifat reusable.

Tidak boleh diduplikasi.

---

# 20. Lookup Table

Lookup dipisahkan dari Master bila digunakan lintas modul.

---

# 21. Relationship Rules

One to One

One to Many

Many to Many

Gunakan Pivot Table bila diperlukan.

---

# 22. Migration Rules

Satu migration

Satu tabel.

Nama migration mengikuti Laravel Convention.

---

# 23. Seeder Rules

Pisahkan:

Master

Configuration

Demo

Testing

---

# 24. Factory Rules

Seluruh transaksi penting memiliki Factory.

---

# 25. Constraint Rules

Gunakan:

Foreign Key

Unique

Check Constraint

bila memungkinkan.

---

# 26. Formula Storage

Formula tidak disimpan di database.

Yang disimpan:

Parameter Formula.

Implementasi Formula berada pada Service.

---

# 27. Versioning

Konfigurasi penting memiliki Version.

---

# 28. Large Data Rules

Gunakan:

Pagination

Chunk

Cursor

Batch Insert

---

# 29. Reporting Rules

Laporan membaca View atau Query Service.

Tidak langsung dari Controller.

---

# 30. Backup Rules

Backup:

Harian

Mingguan

Bulanan

---

# 31. Future Ready

Database harus siap mendukung:

Multi SPPG

Multi Gudang

Multi Cabang

API Nasional

Tanpa redesign besar.

---

# 32. Final Statement

Seluruh database XppgDesk wajib mengikuti dokumen ini.