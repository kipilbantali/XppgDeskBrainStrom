# XppgDesk Folder Structure

Version : 1.0.0

Status : Active

Priority : High

---

# 1. Purpose

Dokumen ini mendefinisikan struktur folder resmi proyek XppgDesk.

Seluruh AI Agent dan Developer wajib mengikuti struktur ini.

Tidak diperbolehkan membuat folder baru tanpa alasan yang jelas.

---

# 2. Project Structure

XPPGDESK/

├── backend/
├── frontend/
├── docs/
├── deployment/
├── scripts/
├── storage/
├── backups/
├── testing/
└── tools/

---

# 3. Backend Structure

backend/

├── app/
│
├── bootstrap/
│
├── config/
│
├── database/
│
├── public/
│
├── resources/
│
├── routes/
│
├── storage/
│
├── tests/
│
└── vendor/

---

# 4. Laravel App Structure

app/

├── Actions/
│
├── Console/
│
├── DTO/
│
├── Enums/
│
├── Events/
│
├── Exceptions/
│
├── Helpers/
│
├── Http/
│
├── Jobs/
│
├── Listeners/
│
├── Mail/
│
├── Models/
│
├── Notifications/
│
├── Observers/
│
├── Policies/
│
├── Providers/
│
├── Repositories/
│
├── Rules/
│
├── Services/
│
├── Traits/
│
├── ValueObjects/
│
└── ViewModels/

---

# 5. HTTP Structure

Http/

├── Controllers/
│
├── Middleware/
│
├── Requests/
│
└── Resources/

---

# 6. Controller Structure

Controllers/

System/

Master/

Nutrition/

Procurement/

Inventory/

Distribution/

Finance/

Reporting/

Dashboard/

---

# 7. Service Structure

Services/

System/

Master/

Nutrition/

Procurement/

Inventory/

Distribution/

Finance/

Reporting/

Shared/

---

# 8. Repository Structure

Repositories/

System/

Master/

Nutrition/

Procurement/

Inventory/

Distribution/

Finance/

Reporting/

Shared/

---

# 9. Model Structure

Models/

System/

Master/

Nutrition/

Procurement/

Inventory/

Distribution/

Finance/

Reporting/

Shared/

---

# 10. Database Structure

database/

factories/

migrations/

seeders/

blueprints/

---

# 11. Seeder Structure

seeders/

System/

Master/

Nutrition/

Demo/

Testing/

---

# 12. Testing Structure

tests/

Feature/

Unit/

Integration/

Performance/

Security/

---

# 13. Frontend Structure

frontend/

src/

---

# 14. React Structure

src/

app/

components/

constants/

hooks/

lib/

modules/

services/

stores/

styles/

types/

utils/

---

# 15. Modules Structure

modules/

system/

master/

nutrition/

procurement/

inventory/

distribution/

finance/

report/

dashboard/

shared/

---

# 16. Module Structure

Setiap module memiliki struktur:

Module/

components/

hooks/

pages/

services/

types/

schemas/

utils/

constants/

---

# 17. Shared Component

components/

ui/

layout/

form/

table/

dialog/

chart/

icons/

common/

---

# 18. Store Structure

stores/

auth/

dashboard/

layout/

notification/

---

# 19. API Structure

services/

api/

master/

nutrition/

procurement/

inventory/

distribution/

finance/

report/

---

# 20. Documentation Structure

docs/

00_AI/

01_SRD/

02_SDD/

03_DATABASE/

04_API/

05_FRONTEND/

06_TESTING/

07_DEPLOYMENT/

08_PROMPTS/

09_AIKB/

---

# 21. Deployment Structure

deployment/

docker/

nginx/

supervisor/

scripts/

---

# 22. Storage Structure

storage/

uploads/

exports/

imports/

reports/

backups/

temp/

---

# 23. Backup Structure

backups/

database/

storage/

configuration/

---

# 24. Script Structure

scripts/

install/

migration/

seed/

cleanup/

deployment/

---

# 25. Naming Rules

Folder

lowercase

Jika lebih dari satu kata

kebab-case

Contoh

purchase-order/

master-bahan/

File

PascalCase

Component

camelCase

Hook

camelCase

Constant

UPPER_SNAKE_CASE

---

# 26. Import Rules

Gunakan absolute import.

Hindari relative import bertingkat panjang.

---

# 27. Maximum Nesting

Maksimal kedalaman folder:

4 level

Jika lebih,

pertimbangkan refactor.

---

# 28. Forbidden Structure

Tidak boleh:

Misc/

Temp/

New/

Folder Baru Tanpa Tujuan

Copy/

BackupOld/

Test2/

---

# 29. Future Expansion

Seluruh struktur harus mendukung:

Plugin

Package

Microservice

Native Mobile

AI Module

tanpa perubahan besar.

---

# 30. Final Statement

Seluruh file dan folder XppgDesk wajib mengikuti struktur ini.

AI tidak boleh membuat struktur alternatif tanpa pembaruan dokumen ini.