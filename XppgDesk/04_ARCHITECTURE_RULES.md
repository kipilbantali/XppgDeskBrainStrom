# 04_ARCHITECTURE_RULES.md

# XppgDesk Enterprise Architecture Rules

Version : 1.0.0
Status : Active
Priority : Critical

---

# 1. Purpose

Dokumen ini mendefinisikan arsitektur resmi aplikasi XppgDesk.

Seluruh AI Agent dan Developer wajib mengikuti struktur ini.

Tidak diperbolehkan membuat arsitektur alternatif tanpa persetujuan Project Owner.

---

# 2. Architecture Philosophy

XppgDesk menggunakan pendekatan:

Pragmatic Layered Architecture

Prinsip utama:

- Separation of Concern
- Low Coupling
- High Cohesion
- Modular Design
- Reusable Business Logic
- Easy Testing
- AI Friendly

---

# 3. High Level Architecture

Frontend

↓

REST API

↓

Controller

↓

Service

↓

Repository

↓

Model (Eloquent)

↓

PostgreSQL

Seluruh Business Rule berada pada Service Layer.

---

# 4. Backend Layer

Backend terdiri dari layer berikut:

Presentation Layer

↓

Application Layer

↓

Domain Layer

↓

Infrastructure Layer

---

# 5. Presentation Layer

Berisi:

- Route
- Controller
- Form Request
- API Resource

Tanggung jawab:

- menerima request
- validasi
- authorization
- memanggil service
- mengembalikan response

Tidak boleh:

- query database
- business rule
- perhitungan

---

# 6. Application Layer

Berisi:

- Service
- Action
- DTO

Tanggung jawab:

- workflow
- business process
- business rule
- orchestration

Layer ini merupakan inti aplikasi.

---

# 7. Domain Layer

Berisi:

- Model
- Enum
- Value Object
- Policy
- Rule

Layer ini mewakili konsep bisnis.

---

# 8. Infrastructure Layer

Berisi:

- Repository
- Storage
- Queue
- Notification
- External Service
- Cache

Layer ini menangani implementasi teknis.

---

# 9. Repository Pattern

Repository hanya bertugas:

- CRUD
- Query
- Persistence

Repository tidak boleh:

- menghitung HPP
- menghitung Gizi
- Approval
- Workflow

---

# 10. Service Pattern

Service bertanggung jawab terhadap:

- seluruh Business Rule
- validasi bisnis
- transaksi
- workflow

Contoh:

CreatePurchaseOrderService

GeneratePayrollService

CalculateNutritionService

GenerateHppService

---

# 11. Action Pattern

Action digunakan apabila:

- proses panjang
- reusable
- digunakan beberapa service

Contoh:

CalculateNutritionAction

GeneratePdfAction

CreateAuditLogAction

---

# 12. DTO

Seluruh data kompleks dikirim menggunakan DTO.

DTO immutable.

DTO tidak memiliki Business Logic.

---

# 13. Event Driven

Event digunakan untuk proses asynchronous.

Contoh:

PurchaseOrderCreated

PayrollApproved

MaterialReceived

AttendanceSubmitted

---

# 14. Listener

Listener bertanggung jawab:

- notification
- logging
- audit
- activity

Listener tidak boleh mengubah Business Rule.

---

# 15. Queue

Queue digunakan untuk:

Generate PDF

Export Excel

Import Excel

Email

Notification

Backup

Heavy Calculation

---

# 16. Notification Flow

Service

↓

Event

↓

Listener

↓

Notification

↓

User

---

# 17. Audit Flow

Business Process

↓

Audit Service

↓

Audit Table

↓

History

Seluruh perubahan penting wajib menghasilkan Audit Log.

---

# 18. Approval Flow

Draft

↓

Submitted

↓

Approved

↓

Locked

↓

Printed

Setelah status Locked,

Data tidak boleh diubah.

---

# 19. File Upload Flow

Client

↓

Validation

↓

Storage

↓

Database

↓

Response

Seluruh file disimpan menggunakan Laravel Storage.

---

# 20. Error Flow

Exception

↓

Handler

↓

Standard API Response

↓

Logging

↓

Monitoring

---

# 21. Frontend Architecture

Menggunakan:

Feature Based Architecture

Struktur:

modules/

master/

nutrition/

procurement/

inventory/

distribution/

finance/

report/

system/

Setiap module bersifat independen.

---

# 22. React Component Hierarchy

Page

↓

Layout

↓

Section

↓

Container

↓

Component

↓

Primitive Component

Komponen reusable ditempatkan pada shared component.

---

# 23. API Communication

Frontend

↓

Axios

↓

TanStack Query

↓

REST API

↓

Laravel

Tidak boleh ada business rule di frontend.

---

# 24. State Management

Global State

↓

Zustand

Server State

↓

TanStack Query

Form State

↓

React Hook Form

---

# 25. Configuration Driven System

Seluruh parameter bisnis berasal dari Configuration.

Contoh:

Target Gizi

HPP

Insentif

Honor

BDD

Role

Status

Tidak boleh hardcode.

---

# 26. Module Isolation

Setiap domain:

Nutrition

Procurement

Inventory

HR

Finance

Reporting

tidak boleh saling mengakses Repository.

Interaksi dilakukan melalui Service.

---

# 27. Dependency Rule

Dependency hanya boleh mengarah ke bawah.

Controller

↓

Service

↓

Repository

↓

Model

Tidak boleh sebaliknya.

---

# 28. Database Transaction

Seluruh proses penting wajib menggunakan Transaction.

Contoh:

Generate PO

Generate Payroll

Approval

Generate Report

Import Data

---

# 29. Caching Strategy

Gunakan Cache untuk:

Master Data

Configuration

Dashboard

Statistik

Jangan cache:

Draft

Approval

Transaksi aktif

---

# 30. Security Architecture

Authentication

↓

Authorization

↓

Validation

↓

Business Rule

↓

Repository

↓

Database

---

# 31. Reporting Architecture

Report

↓

Report Service

↓

Query

↓

Formatter

↓

PDF / Excel

Report tidak boleh membaca database langsung dari Controller.

---

# 32. Formula Engine

Seluruh perhitungan:

HPP

Nutrition

Gramasi

Payroll

Insentif

ditempatkan pada Formula Service.

Formula tidak boleh tersebar di berbagai module.

---

# 33. Future Scalability

Arsitektur harus mendukung:

- Multi SPPG
- Multi Gudang
- Multi Cabang
- AI Recommendation
- Forecasting
- API Integration
- Mobile App

tanpa perubahan fundamental.

---

# 34. Final Statement

Arsitektur XppgDesk dibangun dengan prinsip modular, scalable, maintainable, dan AI-friendly.

Seluruh implementasi wajib mengikuti struktur layer dan dependency yang telah ditetapkan dalam dokumen ini.