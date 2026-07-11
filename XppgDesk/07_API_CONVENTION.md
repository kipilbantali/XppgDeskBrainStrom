# 07_API_CONVENTION.md

# XppgDesk API Convention

Version : 1.0.0

Status : Active

Priority : Critical

---

# 1. Purpose

Dokumen ini menetapkan standar resmi seluruh REST API pada XppgDesk.

Seluruh endpoint wajib mengikuti aturan yang ditetapkan dalam dokumen ini.

API harus konsisten, mudah dipahami, mudah diuji, dan mudah didokumentasikan.

---

# 2. API Philosophy

RESTful

Predictable

Consistent

Secure

Versioned

Documented

---

# 3. Base URL

/api/v1

Contoh

/api/v1/master/bahan

/api/v1/nutrition/menu

/api/v1/procurement/purchase-orders

---

# 4. API Versioning

Seluruh endpoint menggunakan prefix versi.

Contoh

/api/v1/...

Jika terdapat perubahan breaking change:

/api/v2/...

---

# 5. URL Convention

Gunakan noun.

Bukan verb.

Benar

GET /purchase-orders

Salah

GET /getPurchaseOrders

---

# 6. Resource Naming

Gunakan plural.

Contoh

/users

/suppliers

/purchase-orders

/menu-items

---

# 7. HTTP Method

GET

Mengambil data

POST

Membuat data

PUT

Mengubah seluruh data

PATCH

Mengubah sebagian data

DELETE

Soft Delete bila diperbolehkan

---

# 8. Standard Response

Success

{
    "success": true,
    "message": "Success",
    "data": {}
}

---

Success Collection

{
    "success": true,
    "message": "Success",
    "data": [],
    "meta": {}
}

---

Validation Error

{
    "success": false,
    "message": "Validation failed",
    "errors": {}
}

---

Business Error

{
    "success": false,
    "message": "Business rule violation"
}

---

Server Error

{
    "success": false,
    "message": "Internal server error"
}

---

# 9. Pagination

Gunakan format

?page=1

&per_page=20

Response

meta

current_page

per_page

total

last_page

---

# 10. Sorting

Gunakan

sort=name

sort=-created_at

Minus berarti descending.

---

# 11. Filtering

Gunakan query parameter.

Contoh

?status=approved

?role=admin

?supplier_id=10

---

# 12. Searching

Gunakan

search=

Contoh

?search=ayam

---

# 13. Date Filter

Contoh

start_date

end_date

---

# 14. Include Relationship

Gunakan

include=

Contoh

include=supplier

include=details

---

# 15. Sparse Field

Gunakan

fields=

Contoh

fields=id,name,status

---

# 16. Status Code

200 OK

201 Created

204 No Content

400 Bad Request

401 Unauthorized

403 Forbidden

404 Not Found

409 Conflict

422 Validation Error

500 Internal Server Error

---

# 17. Authentication

Laravel Sanctum

Bearer Token

---

# 18. Authorization

RBAC

Policy

Gate

---

# 19. Validation

Seluruh input menggunakan Form Request.

Tidak ada validasi di Controller.

---

# 20. Error Format

Selalu konsisten.

Tidak boleh mengembalikan HTML.

---

# 21. Business Rule Error

Gunakan HTTP 409 bila konflik business rule.

Contoh

Periode sudah dikunci.

PO sudah disetujui.

Gaji sudah dicetak.

---

# 22. File Upload

Gunakan multipart/form-data.

Response selalu mengembalikan URL dan metadata file.

---

# 23. Download

Gunakan endpoint khusus.

Contoh

/reports/payroll/export

---

# 24. Bulk Operation

Gunakan endpoint khusus.

Contoh

POST

/bulk-delete

/bulk-update

/bulk-approve

---

# 25. Idempotency

Endpoint yang dapat dipanggil berulang tanpa efek tambahan wajib bersifat idempotent.

Contoh

Approve

Generate

Posting

---

# 26. API Documentation

Seluruh endpoint wajib memiliki dokumentasi OpenAPI.

Minimal berisi:

Request

Response

Parameter

Status Code

Contoh

---

# 27. Rate Limit

Gunakan Rate Limiting untuk endpoint autentikasi dan endpoint sensitif.

---

# 28. Audit

Seluruh endpoint transaksi penting menghasilkan Audit Log.

---

# 29. API Naming

Gunakan:

master/

nutrition/

procurement/

inventory/

distribution/

finance/

reporting/

system/

---

# 30. Endpoint Group

Contoh

/api/v1/master

/api/v1/nutrition

/api/v1/procurement

---

# 31. Long Running Process

Gunakan Queue.

Response

202 Accepted

---

# 32. Export

PDF

Excel

CSV

Endpoint dipisahkan.

---

# 33. Import

Endpoint import dipisahkan.

Gunakan asynchronous bila file besar.

---

# 34. API Security

Semua endpoint harus:

Authentication

Authorization

Validation

Audit

Logging

---

# 35. API Deprecation

Endpoint lama tetap dipertahankan selama masa transisi.

Tambahkan header deprecation jika diperlukan.

---

# 36. Final Statement

Seluruh REST API XppgDesk wajib mengikuti standar ini.

Perubahan pada kontrak API harus disertai pembaruan dokumentasi dan persetujuan Project Owner.