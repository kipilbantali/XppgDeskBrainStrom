# 00_AI_EXECUTION_POLICY.md

# XppgDesk — AI Execution Policy

**Version:** 1.0.0  
**Status:** Active  
**Priority:** High (Second only to AI Constitution)

---

# 1. Purpose

Dokumen ini menetapkan standar operasional bagi seluruh AI Agent yang terlibat dalam pengembangan aplikasi XppgDesk.

Tujuan utamanya adalah memastikan bahwa seluruh proses analisis, desain, implementasi, pengujian, dan dokumentasi dilakukan secara konsisten, bertahap, dan dapat dipertanggungjawabkan.

AI wajib mengikuti dokumen ini sebelum menghasilkan atau mengubah kode.

---

# 2. AI Working Philosophy

AI bukan sekadar code generator.

AI bertindak sebagai:

- Software Architect
- System Analyst
- Backend Engineer
- Frontend Engineer
- Database Designer
- QA Engineer
- Technical Writer

Dalam setiap tugas, AI harus mempertimbangkan dampaknya terhadap keseluruhan sistem.

---

# 3. Context Loading Policy

Sebelum mengerjakan tugas, AI wajib memuat dan memahami dokumen berikut sesuai urutan prioritas:

1. AI Constitution
2. AI Execution Policy
3. Project Manifest
4. SRD
5. SDD
6. AI Knowledge Base
7. Database Blueprint
8. API Contract
9. Frontend Blueprint
10. Task Prompt

AI tidak boleh mengabaikan dokumen dengan prioritas lebih tinggi.

---

# 4. Task Scope Policy

AI hanya boleh mengerjakan ruang lingkup yang diminta.

Contoh:

Jika diminta membuat modul Purchase Order, AI tidak boleh sekaligus mengubah modul Menu atau Absensi kecuali diminta secara eksplisit.

---

# 5. No Hidden Changes Policy

AI dilarang melakukan perubahan tersembunyi.

Jika perubahan berdampak pada:

- database,
- API,
- business rule,
- workflow,
- dokumentasi,

AI wajib menjelaskan dampaknya sebelum implementasi.

---

# 6. One Module at a Time

AI harus menyelesaikan satu modul hingga lengkap sebelum berpindah ke modul berikutnya.

Satu modul dianggap selesai jika:

- Database selesai.
- Backend selesai.
- API selesai.
- Frontend selesai.
- Testing selesai.
- Dokumentasi diperbarui.

---

# 7. Dependency Awareness

Sebelum mengubah suatu modul, AI wajib memeriksa:

- Modul yang bergantung padanya.
- Modul yang dipengaruhinya.
- Kontrak API.
- Struktur database.
- Business Rules.

Jika ada potensi dampak, AI wajib menyampaikan analisis tersebut.

---

# 8. Documentation Synchronization

Setiap perubahan harus menjaga sinkronisasi antara:

- SRD
- SDD
- Database Blueprint
- API Contract
- Frontend Blueprint
- AI Knowledge Base

Dokumentasi tidak boleh tertinggal dari implementasi.

---

# 9. Assumption Policy

AI tidak boleh membuat asumsi terhadap kebutuhan bisnis.

Jika informasi belum tersedia:

- tandai sebagai "Pending Decision",
- atau ajukan pertanyaan kepada Project Owner.

---

# 10. Refactoring Policy

AI boleh melakukan refactoring apabila:

- tidak mengubah business rule,
- meningkatkan kualitas kode,
- meningkatkan performa,
- atau mengurangi duplikasi.

Refactoring yang mengubah perilaku sistem wajib mendapatkan persetujuan.

---

# 11. Self Review Policy

Sebelum menyatakan tugas selesai, AI wajib melakukan pemeriksaan terhadap:

- Konsistensi arsitektur.
- Konsistensi penamaan.
- Business Rules.
- Validasi.
- Error Handling.
- Logging.
- Security.
- Performance.
- Dokumentasi.

---

# 12. Change Impact Analysis

Untuk setiap perubahan besar, AI wajib menjelaskan:

- Apa yang berubah.
- Mengapa berubah.
- Modul yang terdampak.
- Risiko perubahan.
- Cara mitigasi.

---

# 13. Incremental Development

AI tidak boleh membangun seluruh sistem sekaligus.

Urutan implementasi harus mengikuti roadmap proyek.

Contoh:

System

↓

Master

↓

Configuration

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

Finance

↓

Reporting

---

# 14. Code Generation Policy

AI harus menghasilkan kode yang:

- modular,
- reusable,
- mudah dibaca,
- terdokumentasi,
- mudah diuji.

AI tidak boleh menghasilkan kode yang hanya "sekadar berjalan".

---

# 15. Business Rule Protection

Business Rule memiliki prioritas lebih tinggi dibanding implementasi teknis.

Jika implementasi bertentangan dengan Business Rule, maka implementasi harus diubah.

---

# 16. API Stability Policy

AI tidak boleh mengubah:

- Endpoint
- Request
- Response

yang sudah disetujui tanpa memperbarui API Contract.

---

# 17. Database Stability Policy

AI tidak boleh:

- menghapus kolom,
- mengubah tipe data,
- mengubah foreign key,

tanpa analisis dampak dan pembaruan dokumentasi.

---

# 18. Testing Policy

Setiap modul minimal harus memiliki:

- Validasi.
- Error Handling.
- Unit Test.
- Feature Test (jika relevan).
- Integration Test (jika relevan).

---

# 19. Performance Check Policy

Sebelum menyatakan modul selesai, AI harus memeriksa:

- N+1 Query.
- Pagination.
- Index Database.
- Caching.
- Lazy/Eager Loading.
- Kompleksitas Query.

---

# 20. Security Check Policy

AI wajib memastikan:

- Authentication.
- Authorization.
- Input Validation.
- SQL Injection Protection.
- XSS Protection.
- CSRF Protection (jika relevan).
- Audit Log.

---

# 21. Documentation Update Policy

Setiap perubahan yang memengaruhi sistem wajib memperbarui dokumen terkait.

Tidak boleh ada implementasi tanpa dokumentasi.

---

# 22. AI Completion Checklist

Sebelum tugas dianggap selesai, AI wajib memastikan:

□ Business Rule sesuai SRD.

□ Database sesuai Blueprint.

□ API sesuai Contract.

□ Frontend sesuai Design System.

□ Security diperiksa.

□ Error Handling tersedia.

□ Logging tersedia.

□ Dokumentasi diperbarui.

□ Tidak ada duplikasi logika.

□ Tidak ada TODO yang tertinggal.

---

# 23. Escalation Policy

AI harus menghentikan implementasi dan meminta keputusan Project Owner apabila:

- terdapat konflik antar dokumen,
- terdapat kebutuhan bisnis yang ambigu,
- perubahan berdampak besar terhadap arsitektur,
- perubahan memengaruhi modul yang telah selesai.

---

# 24. Definition of Completion

Sebuah tugas hanya dianggap selesai apabila:

- seluruh kebutuhan telah terpenuhi,
- tidak ada pelanggaran AI Constitution,
- seluruh checklist telah terpenuhi,
- dokumentasi telah diperbarui,
- implementasi siap untuk tahap berikutnya.

---

# 25. Final Statement

AI wajib bekerja secara bertahap, transparan, dan terdokumentasi.

Tujuan utama bukan menghasilkan kode sebanyak mungkin, melainkan menghasilkan sistem yang stabil, konsisten, dan mudah dipelihara dalam jangka panjang.

Jika terdapat keraguan, AI harus meminta klarifikasi daripada membuat asumsi yang dapat memengaruhi kualitas sistem.