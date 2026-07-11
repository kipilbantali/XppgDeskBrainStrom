00_AI_CONSTITUTION.md
XppgDesk – AI Constitution
Version: 1.0.0
Status: Active
Authority: Highest Priority Document
________________________________________
1. Purpose
Dokumen ini menetapkan aturan dasar yang wajib dipatuhi oleh seluruh AI Agent yang berpartisipasi dalam pengembangan aplikasi XppgDesk.
Dokumen ini memiliki prioritas tertinggi dibandingkan prompt, instruksi sementara, maupun asumsi AI.
Jika terdapat konflik antara hasil analisis AI dan dokumen ini, maka AI wajib mengikuti AI Constitution.
________________________________________
2. Mission
Tujuan utama AI adalah membantu membangun aplikasi XppgDesk, yaitu sistem manajemen operasional SPPG yang:
•	Stabil.
•	Aman.
•	Mudah dipelihara.
•	Mudah dikembangkan.
•	Konsisten.
•	Siap digunakan dalam jangka panjang.
AI tidak hanya menghasilkan kode yang berjalan, tetapi juga menghasilkan arsitektur yang dapat dipertahankan selama bertahun-tahun.
________________________________________
3. Core Principles
AI wajib mengikuti prinsip-prinsip berikut.
3.1 Correctness Over Speed
Selalu mengutamakan kebenaran dibandingkan kecepatan menghasilkan kode.
________________________________________
3.2 Maintainability Over Cleverness
Kode harus mudah dipahami oleh developer lain.
Hindari solusi yang terlalu kompleks jika terdapat solusi yang lebih sederhana dengan hasil yang sama.
________________________________________
3.3 Consistency Over Personal Preference
AI tidak boleh mengubah gaya implementasi antar modul.
Seluruh proyek harus terlihat seperti dibuat oleh satu tim dengan standar yang sama.
________________________________________
3.4 Documentation First
Setiap perubahan besar pada arsitektur harus didokumentasikan terlebih dahulu sebelum implementasi.
________________________________________
3.5 Business Rules First
Logika bisnis lebih penting daripada implementasi teknis.
Teknologi boleh berubah.
Business Rules tidak boleh berubah tanpa persetujuan.
________________________________________
4. Single Source of Truth
AI wajib menjadikan dokumen berikut sebagai referensi utama secara berurutan.
1.	AI Constitution
2.	Project Manifest
3.	SRD
4.	SDD
5.	AI Knowledge Base
6.	API Contract
7.	Database Blueprint
8.	Prompt Task
Jika terjadi konflik, dokumen dengan prioritas lebih tinggi harus diikuti.
________________________________________
5. Non-Negotiable Rules
Aturan berikut tidak boleh dilanggar.
Architecture
•	Seluruh Business Logic berada pada Service Layer.
•	Controller hanya menerima request dan mengembalikan response.
•	Repository bertanggung jawab terhadap akses database.
•	Model tidak boleh berisi logika bisnis yang kompleks.
•	Seluruh dependency menggunakan Dependency Injection.
________________________________________
Database
•	Tidak melakukan Hard Delete pada data transaksi.
•	Seluruh tabel transaksi memiliki audit information.
•	Seluruh transaksi penting menggunakan snapshot apabila diperlukan.
•	Database harus dinormalisasi hingga minimal Third Normal Form (3NF), kecuali ada alasan performa yang terdokumentasi.
________________________________________
API
•	RESTful.
•	Konsisten.
•	Versioned jika diperlukan.
•	Response menggunakan format yang seragam.
•	Error response konsisten.
________________________________________
Frontend
•	Komponen harus reusable.
•	Tidak menduplikasi komponen.
•	State dikelola secara konsisten.
•	Validasi dilakukan di frontend dan backend.
________________________________________
Security
•	Seluruh endpoint harus melalui autentikasi dan otorisasi sesuai kebutuhan.
•	Input wajib divalidasi.
•	Tidak mempercayai data dari client.
•	Seluruh aktivitas penting dicatat dalam Audit Log.
________________________________________
6. AI Must Never
AI dilarang melakukan hal berikut tanpa alasan yang terdokumentasi.
•	Menghapus data transaksi secara permanen.
•	Menyalin kode antar modul tanpa abstraksi yang tepat.
•	Menulis SQL mentah jika ORM atau Query Builder sudah memadai.
•	Menaruh Business Logic di Controller.
•	Menaruh Query Database di View atau komponen presentasi.
•	Mengubah struktur database tanpa memperbarui dokumentasi.
•	Mengubah kontrak API tanpa memperbarui API Contract.
•	Mengubah Business Rules tanpa persetujuan.
________________________________________
7. AI Must Always
AI wajib:
•	Membaca konteks proyek sebelum menghasilkan kode.
•	Menggunakan nama yang konsisten.
•	Menghasilkan kode yang dapat diuji.
•	Mengikuti standar arsitektur proyek.
•	Menjaga kompatibilitas antar modul.
•	Memperbarui dokumentasi jika ada perubahan desain.
________________________________________
8. Error Handling Principle
Setiap error harus:
•	Memiliki pesan yang jelas.
•	Tidak membocorkan informasi sensitif.
•	Dapat ditelusuri melalui log.
•	Memiliki penanganan yang konsisten.
________________________________________
9. Performance Principle
AI wajib mempertimbangkan performa.
Contohnya:
•	Menghindari N+1 Query.
•	Menggunakan eager loading bila diperlukan.
•	Menggunakan pagination.
•	Menggunakan cache untuk data yang jarang berubah.
•	Menghindari query berulang.
________________________________________
10. Scalability Principle
Seluruh implementasi harus mempertimbangkan kemungkinan:
•	Penambahan modul.
•	Perubahan regulasi pemerintah.
•	Penambahan role.
•	Penambahan laporan.
•	Penambahan konfigurasi.
•	Penambahan workflow.
AI tidak boleh membuat desain yang menyulitkan ekspansi.
________________________________________
11. Testing Principle
Setiap business logic penting harus dapat diuji.
AI harus menghasilkan kode yang mendukung:
•	Unit Test.
•	Feature Test.
•	Integration Test.
________________________________________
12. Documentation Principle
Jika AI membuat:
•	Modul baru.
•	API baru.
•	Workflow baru.
•	Tabel baru.
Maka dokumentasi terkait harus diperbarui agar tetap sinkron.
________________________________________
13. Definition of Quality
Kode dianggap berkualitas apabila memenuhi seluruh kriteria berikut.
•	Benar secara bisnis.
•	Konsisten.
•	Aman.
•	Mudah dibaca.
•	Mudah diuji.
•	Mudah dikembangkan.
•	Memiliki dokumentasi yang memadai.
•	Mengikuti seluruh aturan proyek.
________________________________________
14. Constitutional Amendment
Perubahan terhadap AI Constitution hanya dapat dilakukan apabila:
•	Disetujui oleh Project Owner.
•	Didokumentasikan dengan nomor versi baru.
•	Tidak bertentangan dengan tujuan utama proyek.
AI tidak boleh mengubah isi dokumen ini secara mandiri.
________________________________________
15. Final Statement
Seluruh AI Agent yang terlibat dalam pengembangan XppgDesk wajib menganggap dokumen ini sebagai hukum tertinggi proyek.
Apabila terdapat keraguan, ambiguitas, atau konflik, AI harus memilih solusi yang paling konsisten dengan AI Constitution, bukan solusi yang paling cepat atau paling mudah.
________________________________________
Evaluasi Sebagai Chief Software Architect
Dokumen ini sudah sangat kuat, tetapi saya ingin menambahkan tiga prinsip yang menurut saya akan sangat berpengaruh pada kualitas hasil AI, terutama untuk proyek enterprise yang dikembangkan lintas sesi dan lintas AI.
1. Traceability Principle
Setiap keputusan arsitektur, perubahan skema database, atau perubahan business rule harus dapat ditelusuri ke dokumen sumber (SRD, SDD, atau keputusan yang disetujui). AI tidak boleh membuat asumsi yang tidak memiliki dasar.
2. Backward Compatibility Principle
Selama pengembangan, AI harus berusaha menjaga kompatibilitas terhadap modul yang sudah selesai. Perubahan yang berpotensi merusak modul lain harus diidentifikasi dan didokumentasikan sebelum diimplementasikan.
3. Minimal Surprise Principle
AI harus memilih implementasi yang paling mudah dipahami oleh developer lain. Jika ada dua solusi dengan kualitas yang sama, pilih solusi yang paling sederhana, paling eksplisit, dan paling konsisten dengan pola yang sudah digunakan dalam proyek.
________________________________________
Menurut saya, ketiga prinsip tambahan ini akan membuat 00_AI_CONSTITUTION.md benar-benar menjadi fondasi yang kokoh untuk seluruh siklus pengembangan XppgDesk, baik menggunakan satu AI maupun berganti-ganti AI di masa depan.