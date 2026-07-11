# 08_FRONTEND_CONVENTION.md

# XppgDesk Frontend Convention

Version : 1.0.0

Status : Active

Priority : Critical

---

# 1. Purpose

Dokumen ini menetapkan standar resmi pengembangan Frontend XppgDesk.

Seluruh halaman, komponen, layout, dan interaksi harus mengikuti standar ini agar aplikasi memiliki pengalaman pengguna yang konsisten.

---

# 2. Frontend Philosophy

XppgDesk menggunakan pendekatan:

Operational First UI

Prinsip utama:

- Fast
- Consistent
- Responsive
- Accessible
- Reusable
- Minimal Click
- Keyboard Friendly

---

# 3. Design System

Framework

Next.js

React

Tailwind CSS

shadcn/ui

Lucide React

---

# 4. Design Principles

Prioritaskan:

Readability

Consistency

Productivity

Accessibility

Data Density

---

# 5. Layout Structure

Seluruh halaman menggunakan layout:

Header

↓

Sidebar

↓

Breadcrumb

↓

Toolbar

↓

Content

↓

Footer (opsional)

---

# 6. Sidebar

Sidebar bersifat:

Collapsible

Persistent

Role Based

Responsive

---

# 7. Header

Header berisi:

Logo

Judul Halaman

Global Search

Notifikasi

Profil Pengguna

---

# 8. Dashboard

Dashboard harus menampilkan:

Ringkasan KPI

Grafik

Aktivitas Terbaru

Notifikasi

Shortcut

---

# 9. Navigation

Gunakan navigasi berdasarkan modul:

Dashboard

Master

Nutrition

Procurement

Inventory

Distribution

Finance

Reporting

System

---

# 10. Page Structure

Setiap halaman memiliki urutan:

Page Title

↓

Action Bar

↓

Filter

↓

Content

↓

Pagination

---

# 11. Form Standard

Gunakan:

React Hook Form

Zod

Label selalu berada di atas input.

Field wajib diberi tanda (*).

---

# 12. Validation

Validasi dilakukan:

Realtime

Saat Submit

Error ditampilkan di bawah field.

---

# 13. Button Convention

Primary

Simpan

Secondary

Batal

Danger

Hapus

Outline

Kembali

---

# 14. Table Standard

Gunakan TanStack Table.

Fitur wajib:

Sorting

Filtering

Pagination

Search

Column Visibility

Export

---

# 15. Dialog Standard

Gunakan Dialog untuk:

Konfirmasi

Edit ringan

Preview

Gunakan halaman penuh untuk proses kompleks.

---

# 16. Drawer Standard

Gunakan Drawer pada:

Mobile

Quick Detail

Quick Edit

---

# 17. Toast Notification

Gunakan Toast untuk:

Berhasil menyimpan

Berhasil menghapus

Berhasil mencetak

Gagal memproses

---

# 18. Empty State

Setiap halaman tanpa data wajib menampilkan:

Ilustrasi sederhana

Pesan yang jelas

Tombol aksi bila relevan

---

# 19. Loading State

Gunakan Skeleton.

Hindari spinner penuh kecuali proses sangat lama.

---

# 20. Error State

Tampilkan:

Pesan

Penyebab (jika aman)

Tombol Coba Lagi

---

# 21. Search

Gunakan Debounce.

Minimal 300 ms.

---

# 22. Filtering

Filter ditempatkan di atas tabel.

Gunakan filter yang konsisten antar modul.

---

# 23. Pagination

Default:

20 baris.

Pilihan:

20

50

100

---

# 24. Responsive Rules

Desktop adalah prioritas utama.

Tablet dan Mobile menggunakan penyesuaian layout tanpa menghilangkan fungsi utama.

---

# 25. Accessibility

Seluruh komponen harus:

Mendukung Keyboard Navigation

Memiliki Focus State

Memiliki ARIA Label bila diperlukan

Kontras warna memenuhi standar WCAG

---

# 26. Icon Rules

Gunakan Lucide React.

Ikon digunakan untuk memperjelas aksi, bukan menggantikan teks.

---

# 27. Typography

Gunakan maksimal tiga tingkat heading.

Body text konsisten.

Hindari variasi ukuran font yang berlebihan.

---

# 28. Color Rules

Gunakan Accent Color sebagai identitas aplikasi.

Status menggunakan warna konsisten:

Success

Warning

Error

Info

Jangan menggunakan warna sebagai satu-satunya indikator status.

---

# 29. Chart Rules

Gunakan Recharts.

Grafik harus sederhana dan mudah dipahami.

---

# 30. Export

Export PDF dan Excel selalu tersedia pada halaman laporan yang relevan.

---

# 31. Printing

Sediakan tampilan cetak yang bersih.

Hilangkan elemen navigasi saat mode cetak.

---

# 32. PWA Rules

Aplikasi harus:

Installable

Offline untuk aset statis

Memiliki ikon dan splash screen

Mendukung update yang aman

---

# 33. Performance

Gunakan:

Lazy Loading

Dynamic Import

Code Splitting

Memoization bila diperlukan

---

# 34. State Management

Global UI State:

Zustand

Server State:

TanStack Query

Form State:

React Hook Form

---

# 35. Security

Jangan menyimpan data sensitif di Local Storage.

Token mengikuti mekanisme autentikasi yang ditetapkan.

---

# 36. Reusable Component

Komponen umum ditempatkan di folder shared/components.

Tidak boleh menduplikasi komponen yang fungsinya sama.

---

# 37. Internationalization

Seluruh teks antarmuka harus siap untuk mendukung multi-bahasa di masa depan.

Hindari hardcode teks langsung di dalam komponen.

---

# 38. Final Statement

Seluruh antarmuka XppgDesk harus mengikuti dokumen ini agar pengalaman pengguna tetap konsisten, efisien, dan mudah dipelihara.