# SYSTEM_DATABASE.md

# XppgDesk Database Blueprint
## Domain : System

Version : 1.0.0

Status : Draft

Priority : Critical

---

# 1. Domain Overview

Domain System merupakan fondasi utama aplikasi.

Seluruh modul bergantung pada domain ini.

Domain ini bertanggung jawab terhadap:

- Authentication
- Authorization
- User Management
- Permission
- Configuration
- Audit
- Activity
- Notification
- Session

---

# 2. Domain Owner

Administrator

---

# 3. Entity List

| Entity | Table |
|----------|-------------------------|
| User | users |
| Role | roles |
| Permission | permissions |
| Role Permission | role_permissions |
| User Role | user_roles |
| User Session | user_sessions |
| Personal Access Token | personal_access_tokens |
| Configuration | configurations |
| Audit Log | audit_logs |
| Activity Log | activity_logs |
| Notification | notifications |
| Notification Recipient | notification_recipients |

Total Entity : 12

---

# 4. Entity Detail

## 4.1 Users

Table

users

Function

Menyimpan seluruh akun pengguna aplikasi.

Owner

System

Used By

Semua Modul

Relationship

User
↓
Role
↓
Audit
↓
Activity

---

## 4.2 Roles

Table

roles

Function

Daftar Role Sistem.

Contoh

Administrator

Kepala SPPG

Pengawas Gizi

Pengawas Keuangan

Asisten Lapangan

---

## 4.3 Permissions

Table

permissions

Function

Daftar seluruh permission aplikasi.

Contoh

menu.view

menu.create

menu.update

menu.delete

purchase_order.approve

payroll.print

---

## 4.4 Role Permissions

Table

role_permissions

Function

Mapping Role dengan Permission.

Many to Many.

---

## 4.5 User Roles

Table

user_roles

Function

Mapping User terhadap Role.

Mendukung apabila suatu saat satu user memiliki lebih dari satu role.

---

## 4.6 User Sessions

Table

user_sessions

Function

Menyimpan riwayat login.

Informasi:

- Login Time
- Logout Time
- Device
- Browser
- IP Address
- Status

---

## 4.7 Personal Access Tokens

Table

personal_access_tokens

Function

Laravel Sanctum Token.

Digunakan untuk API Authentication.

---

## 4.8 Configurations

Table

configurations

Function

Parameter aplikasi.

Contoh

Target Gizi

Pagu HPP

Insentif

BDD

Nama Instansi

Logo

Alamat

Nomor Rekening

dll.

---

## 4.9 Audit Logs

Table

audit_logs

Function

Menyimpan perubahan data penting.

Data yang dicatat:

Nama Tabel

Record ID

Field

Old Value

New Value

User

Timestamp

---

## 4.10 Activity Logs

Table

activity_logs

Function

Riwayat aktivitas pengguna.

Contoh

Login

Logout

Generate PO

Cetak Laporan

Generate Payroll

Approval

Export

Import

---

## 4.11 Notifications

Table

notifications

Function

Master notifikasi sistem.

---

## 4.12 Notification Recipients

Table

notification_recipients

Function

Penerima notifikasi.

Mendukung satu notifikasi dikirim ke banyak pengguna.

---

# 5. Relationship

Users

↓

User Roles

↓

Roles

↓

Role Permissions

↓

Permissions

Users

↓

Audit Logs

Users

↓

Activity Logs

Users

↓

User Sessions

Users

↓

Notifications

↓

Notification Recipients

---

# 6. Shared Tables

Tabel berikut digunakan seluruh domain:

users

roles

permissions

configurations

audit_logs

activity_logs

notifications

---

# 7. Business Rules

- Username dan Email harus unik.
- Password disimpan menggunakan hashing Argon2id.
- User dapat memiliki lebih dari satu Role.
- Permission diberikan melalui Role.
- Seluruh perubahan penting menghasilkan Audit Log.
- Seluruh login menghasilkan User Session.
- Konfigurasi bersifat versioned.
- Notifikasi dapat ditandai sebagai sudah dibaca.

---

# 8. Future Expansion

Domain ini dirancang untuk mendukung:

- Multi Faktor Authentication (MFA)
- Single Sign-On (SSO)
- OAuth2
- API Key
- Mobile Login
- Push Notification
- Email Notification

tanpa perubahan struktur besar.

---

# 9. Estimated Table Count

12 Tables

±180 Columns

±45 Foreign Keys

---

# 10. Final Statement

Domain System merupakan fondasi seluruh aplikasi XppgDesk.

Seluruh modul wajib menggunakan layanan autentikasi, otorisasi, audit, konfigurasi, dan notifikasi yang disediakan oleh domain ini.