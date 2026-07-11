# 03_CODING_STANDARD.md

# XppgDesk Enterprise Coding Standard

Version : 1.0.0
Status : Active
Priority : High

---

# 1. Purpose

Dokumen ini menetapkan standar penulisan kode yang wajib diikuti oleh seluruh AI Agent dan Developer pada proyek XppgDesk.

Tujuannya adalah menghasilkan codebase yang:

- Konsisten
- Mudah dibaca
- Mudah dipelihara
- Mudah diuji
- Mudah dikembangkan
- AI Friendly

Seluruh source code harus terlihat seolah ditulis oleh satu Senior Software Engineer.

---

# 2. General Principles

AI wajib menghasilkan kode yang:

- Simple
- Explicit
- Readable
- Predictable
- Testable
- Reusable

AI tidak boleh menghasilkan kode yang terlalu pintar tetapi sulit dipahami.

---

# 3. Language Rules

Backend

PHP 8.4+

Frontend

TypeScript

JavaScript tidak diperbolehkan kecuali file konfigurasi tertentu.

---

# 4. Naming Convention

## Class

PascalCase

Contoh

PurchaseOrderService

MenuRepository

GenerateNutritionJob

---

## Interface

Diawali huruf I

IUserRepository

IPurchaseOrderService

---

## Trait

Diakhiri Trait

AuditTrait

HasUuidTrait

---

## Enum

PascalCase

UserRole

ApprovalStatus

PurchaseOrderStatus

---

## Method

camelCase

createPurchaseOrder()

calculateNutrition()

generateHpp()

---

## Variable

camelCase

menuDetail

supplierName

totalProtein

---

## Constant

UPPER_SNAKE_CASE

MAX_UPLOAD_SIZE

DEFAULT_PAGE_SIZE

---

## Database Table

snake_case

master_bahan

purchase_order

barang_masuk

---

## Database Column

snake_case

created_at

supplier_id

menu_id

hpp_total

---

## Route

kebab-case

purchase-orders

master-bahan

laporan-hpp

---

## API Endpoint

/api/v1/purchase-orders

/api/v1/master-bahan

---

# 5. Folder Structure

Backend

app/

    Models/

    Repositories/

    Services/

    Actions/

    DTO/

    Enums/

    Policies/

    Jobs/

    Events/

    Listeners/

    Notifications/

    Rules/

    Traits/

    Helpers/

Frontend

src/

    app/

    components/

    modules/

    hooks/

    services/

    stores/

    types/

    utils/

    constants/

    lib/

---

# 6. File Naming

React Component

PascalCase

PurchaseOrderForm.tsx

DashboardCard.tsx

Hook

camelCase

useAuth.ts

useMenu.ts

Utility

camelCase

formatCurrency.ts

calculateNutrition.ts

---

# 7. Function Rules

Satu function hanya memiliki satu tanggung jawab.

Function ideal maksimal ±40 baris.

Jika lebih panjang harus dipertimbangkan untuk dipecah.

---

# 8. Controller Rules

Controller hanya boleh:

- menerima request
- validasi melalui Form Request
- memanggil Service
- mengembalikan Response

Controller tidak boleh:

- Query Database
- Business Logic
- Perhitungan

---

# 9. Service Rules

Seluruh Business Rule berada di Service.

Service harus:

- Stateless
- Reusable
- Mudah diuji

---

# 10. Repository Rules

Repository hanya bertanggung jawab terhadap:

- Query
- CRUD
- Persistence

Repository tidak boleh memiliki Business Rule.

---

# 11. Model Rules

Model hanya berisi:

- Relationship
- Scope
- Cast
- Accessor
- Mutator sederhana

Model tidak boleh menjadi tempat utama Business Logic.

---

# 12. DTO Rules

Data yang berpindah antar layer menggunakan DTO bila kompleksitas meningkat.

DTO bersifat immutable.

---

# 13. Validation Rules

Backend

Form Request

Frontend

Zod

Tidak boleh melakukan validasi manual di Controller.

---

# 14. API Response Standard

Seluruh endpoint menggunakan format:

{
  "success": true,
  "message": "Success",
  "data": {}
}

Error:

{
  "success": false,
  "message": "Validation failed",
  "errors": {}
}

---

# 15. Error Handling

Tidak menggunakan try-catch berlebihan.

Gunakan Exception sesuai jenisnya.

Custom Exception untuk Business Rule.

---

# 16. Logging

Gunakan level log yang tepat:

INFO

WARNING

ERROR

CRITICAL

Tidak boleh menggunakan log sebagai debugging permanen.

---

# 17. Comment Rules

Komentar hanya ditulis jika:

- algoritma kompleks
- alasan bisnis
- keputusan arsitektur

Jangan mengomentari hal yang sudah jelas dari nama fungsi.

---

# 18. PHPDoc / TSDoc

Semua Public Class dan Public Method wajib memiliki dokumentasi singkat.

Private method cukup bila diperlukan.

---

# 19. Magic Number

Dilarang.

Gunakan:

Constant

Configuration

Enum

---

# 20. Hardcode Rules

Tidak boleh hardcode:

- Role
- Status
- Nominal
- Formula
- Target Gizi

Semua berasal dari Configuration atau Enum.

---

# 21. Enum Rules

Seluruh Status menggunakan Enum.

Contoh:

PurchaseOrderStatus

ApprovalStatus

AttendanceStatus

---

# 22. Transaction Rules

Seluruh proses penting wajib menggunakan Database Transaction.

Contoh:

Generate PO

Generate Gaji

Generate Insentif

Approval

---

# 23. Performance Rules

Gunakan:

Pagination

Chunk

Cursor

Eager Loading

Index

Cache

Hindari:

N+1 Query

Loop Query

Repeated Query

---

# 24. Security Rules

Seluruh input divalidasi.

Gunakan Policy.

Gunakan Authorization.

Jangan mempercayai input client.

---

# 25. Testing Rules

Business Rule penting wajib memiliki Unit Test.

API penting wajib memiliki Feature Test.

Workflow utama wajib memiliki Integration Test.

---

# 26. Git Commit Convention

Gunakan Conventional Commits.

Contoh:

feat:

fix:

refactor:

docs:

test:

perf:

chore:

---

# 27. Code Review Checklist

Sebelum kode dianggap selesai:

□ Naming konsisten.

□ Tidak ada duplikasi.

□ Tidak ada Business Logic di Controller.

□ Repository bersih.

□ Service bersih.

□ Validation benar.

□ Logging benar.

□ Testing tersedia.

□ Dokumentasi diperbarui.

---

# 28. Definition of Clean Code

Kode dianggap bersih apabila:

- Mudah dibaca.
- Mudah diuji.
- Tidak berulang.
- Nama jelas.
- Dependency rendah.
- Cohesion tinggi.
- Mengikuti seluruh standar proyek.

---

# 29. Final Statement

Seluruh kode XppgDesk harus mengikuti dokumen ini.

Jika AI menghasilkan kode yang bertentangan dengan Coding Standard, maka kode tersebut harus diperbaiki meskipun secara teknis sudah berjalan.