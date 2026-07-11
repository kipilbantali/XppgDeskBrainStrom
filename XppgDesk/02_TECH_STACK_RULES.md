# 02_TECH_STACK_RULES.md

# XppgDesk — Technology Stack Rules

Version : 1.0.0
Status : Active
Priority : High

---

# 1. Purpose

Dokumen ini menetapkan seluruh teknologi resmi yang digunakan dalam proyek XppgDesk.

AI tidak boleh mengganti framework, library, maupun arsitektur tanpa persetujuan Project Owner.

Seluruh implementasi harus mengikuti standar yang ditetapkan dalam dokumen ini.

---

# 2. Technology Philosophy

Pemilihan teknologi didasarkan pada prinsip:

- Stability over Trend
- Maintainability over Popularity
- AI Compatibility
- Enterprise Ready
- Long Term Support
- Open Source
- Community Driven

---

# 3. Official Technology Stack

## Backend

Framework

Laravel 12

Language

PHP 8.4+

Reason

- Enterprise Ready
- Excellent ORM
- Strong Validation
- Queue
- Scheduler
- Storage
- Notification
- Authentication
- Sangat didukung AI

---

## Frontend

Framework

Next.js 15

Library

React 19

Language

TypeScript

Reason

- Modern
- SEO Ready
- PWA Friendly
- Reusable Component
- Sangat stabil

---

## UI Framework

Tailwind CSS

Reason

- Utility First
- Konsisten
- Mudah dipelihara
- Sangat cocok dengan AI Generated Code

---

## Component Library

shadcn/ui

Reason

- Open Source
- Tidak terkunci vendor
- Mudah dikustomisasi
- Accessibility baik

---

## Icon Library

Lucide React

---

## Animation

Framer Motion

Hanya digunakan bila benar-benar diperlukan.

---

# 4. Database

Official Database

PostgreSQL 17

Reason

- ACID
- JSON Support
- Full Text Search
- Powerful Indexing
- Materialized View
- Enterprise Ready

---

## ORM

Laravel Eloquent

Tidak menggunakan ORM lain.

---

# 5. Cache

Redis

Digunakan untuk:

- Cache
- Queue
- Session (opsional)

---

# 6. Queue

Laravel Queue

Driver

Redis

---

# 7. Authentication

Laravel Sanctum

Tidak menggunakan JWT kecuali ada kebutuhan integrasi eksternal.

---

# 8. Authorization

Laravel Policy

Laravel Gate

Role Based Access Control (RBAC)

---

# 9. State Management

Zustand

Digunakan untuk:

- Global State
- User Session
- UI State

Business Data tetap berasal dari API.

---

# 10. Data Fetching

TanStack Query

Digunakan untuk:

- API Cache
- Background Refresh
- Retry
- Pagination
- Mutation

---

# 11. Form

React Hook Form

Validation

Zod

---

# 12. HTTP Client

Axios

Tidak menggunakan fetch secara langsung pada business layer.

---

# 13. Table Component

TanStack Table

---

# 14. Chart

Recharts

---

# 15. Date Library

Day.js

---

# 16. PDF

Backend

Laravel DomPDF

Untuk laporan sederhana.

Apabila memerlukan tampilan kompleks:

Spatie Browsershot.

---

# 17. Excel

Laravel Excel

OpenSpout bila diperlukan untuk file sangat besar.

---

# 18. File Storage

Laravel Storage

Driver

Local

Mudah diganti ke S3 di masa depan.

---

# 19. Image Processing

Intervention Image

---

# 20. Scheduler

Laravel Scheduler

Digunakan untuk:

- Backup
- Reminder
- Cleanup
- Generate Report

---

# 21. Notification

Laravel Notification

Channel

- Database
- Email

WhatsApp dan Telegram dapat ditambahkan di masa depan.

---

# 22. Logging

Monolog

Audit Log dibuat melalui modul internal.

---

# 23. API Style

REST API

JSON

Tidak menggunakan GraphQL pada versi pertama.

---

# 24. Testing

Backend

Pest PHP

PHPUnit

Frontend

Playwright

React Testing Library

---

# 25. Documentation

Markdown

OpenAPI

ER Diagram

Database Blueprint

---

# 26. Containerization

Docker

Docker Compose

---

# 27. Web Server

Nginx

PHP-FPM

---

# 28. CI/CD

GitHub Actions

Tahap awal cukup:

- Lint
- Test
- Build

Deployment manual tetap diperbolehkan.

---

# 29. Version Control

Git

Branch Strategy

GitHub Flow

---

# 30. Package Manager

Backend

Composer

Frontend

pnpm

---

# 31. AI Tools

Direkomendasikan:

- ChatGPT
- Claude
- Cursor
- Windsurf
- GitHub Copilot

Semua AI harus mengikuti AI Constitution.

---

# 32. Technology Restrictions

AI tidak boleh menggunakan framework atau library lain tanpa persetujuan.

Contoh:

❌ Vue

❌ Angular

❌ jQuery

❌ Bootstrap

❌ MobX

❌ Redux (kecuali benar-benar diperlukan)

---

# 33. Future Ready

Seluruh arsitektur harus siap apabila suatu saat ditambahkan:

- Elasticsearch
- MinIO
- RabbitMQ
- Kubernetes
- S3 Storage
- Multi Tenant
- Mobile App
- AI Recommendation Engine

tanpa perubahan besar.

---

# 34. Final Statement

Seluruh implementasi teknologi pada XppgDesk harus mengikuti dokumen ini.

Jika terdapat teknologi baru yang lebih baik, perubahan hanya dapat dilakukan melalui pembaruan dokumen ini.