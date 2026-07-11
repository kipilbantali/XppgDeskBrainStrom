# 10_DATABASE_BLUEPRINT/README.md

# XppgDesk Database Blueprint

Version : 1.0.0

Status : Active

Priority : Critical

---

# 1. Purpose

Dokumen ini merupakan blueprint resmi seluruh struktur database XppgDesk.

Blueprint disusun berdasarkan Business Domain yang telah didefinisikan pada:

09_DOMAIN_MODEL.md

Blueprint menjadi acuan utama untuk:

- Entity Relationship Diagram (ERD)
- Laravel Migration
- Model Eloquent
- Factory
- Seeder
- Repository
- API Development

---

# 2. Blueprint Philosophy

Blueprint disusun berdasarkan Domain.

Setiap domain memiliki:

- Entity
- Table
- Relationship
- Ownership
- Business Responsibility

Blueprint tidak berisi implementasi teknis.

Implementasi dilakukan pada Migration.

---

# 3. Domain List

Database dibagi menjadi sepuluh domain utama.

1. System
2. Master
3. Operational
4. Nutrition
5. Procurement
6. Inventory
7. Distribution
8. HR
9. Finance
10. Reporting

---

# 4. Domain Ownership

| Domain | Owner |
|----------|----------------|
| System | Administrator |
| Master | Administrator |
| Operational | Pengawas Gizi |
| Nutrition | Pengawas Gizi |
| Procurement | Pengawas Keuangan |
| Inventory | Asisten Lapangan |
| Distribution | Asisten Lapangan |
| HR | Pengawas Keuangan |
| Finance | Pengawas Keuangan |
| Reporting | Kepala SPPG |

---

# 5. Blueprint Structure

Setiap domain memiliki dokumen tersendiri.

SYSTEM_DATABASE.md

MASTER_DATABASE.md

OPERATIONAL_DATABASE.md

NUTRITION_DATABASE.md

PROCUREMENT_DATABASE.md

INVENTORY_DATABASE.md

DISTRIBUTION_DATABASE.md

HR_DATABASE.md

FINANCE_DATABASE.md

REPORTING_DATABASE.md

GLOBAL_RELATIONSHIP.md

---

# 6. Table Definition Standard

Setiap tabel wajib mendefinisikan:

- Nama Entity
- Nama Tabel
- Fungsi
- Domain
- Owner
- Primary Key
- Foreign Key
- Relationship
- Status
- Audit
- Business Rule

---

# 7. Relationship Standard

Seluruh relasi diklasifikasikan menjadi:

One to One

One to Many

Many to Many

Reference

Snapshot

---

# 8. Naming Convention

Table

snake_case

Column

snake_case

Foreign Key

entity_id

Pivot

entity_entity

---

# 9. Audit Standard

Seluruh tabel transaksi memiliki:

created_at

updated_at

created_by

updated_by

Status

Audit Log

---

# 10. Migration Strategy

Migration dibuat berdasarkan Domain.

Bukan berdasarkan seluruh database sekaligus.

Urutan:

System

↓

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

---

# 11. Entity Lifecycle

Entity dibuat melalui:

Migration

↓

Model

↓

Factory

↓

Seeder

↓

Repository

↓

Service

↓

API

---

# 12. Database Expansion

Blueprint dirancang agar dapat mendukung:

- Multi SPPG
- Multi Gudang
- Multi Cabang
- Integrasi API
- Mobile App
- Business Intelligence
- AI Recommendation

tanpa perubahan struktur besar.

---

# 13. Final Statement

Seluruh tabel pada XppgDesk wajib berasal dari blueprint domain resmi.

Tidak diperbolehkan membuat tabel baru tanpa memperbarui blueprint domain terkait.