# MASTER_DATABASE.md

# XppgDesk Database Blueprint
## Domain : Master

Version : 1.0.0

Status : Draft

Priority : Critical

---

# 1. Domain Overview

Domain Master menyimpan seluruh data referensi dan data bisnis dasar yang digunakan oleh seluruh modul XppgDesk.

Domain ini tidak menyimpan transaksi.

Seluruh transaksi harus mereferensikan data dari domain Master.

---

# 2. Domain Owner

Administrator

Pengawas Gizi

Pengawas Keuangan

---

# 3. Domain Classification

Master dibagi menjadi dua kategori.

## Reference Data

- Units
- Food Categories
- Supplier Categories
- Volunteer Divisions
- Beneficiary Groups
- Education Levels
- Village Categories
- Operational Status

## Business Master

- Food Ingredients
- Suppliers
- Schools
- Posyandu
- Villages
- Volunteers

---

# 4. Entity List

| Entity | Table |
|---------|----------------------------|
| Unit | units |
| Food Category | food_categories |
| Food Ingredient | food_ingredients |
| Food Price History | food_price_histories |
| Supplier Category | supplier_categories |
| Supplier | suppliers |
| School | schools |
| Village | villages |
| Posyandu | posyandus |
| Beneficiary Group | beneficiary_groups |
| Volunteer Division | volunteer_divisions |
| Volunteer | volunteers |

Total Entity : 12

---

# 5. Entity Detail

## 5.1 Units

Table

units

Function

Master satuan.

Contoh:

kg

gram

liter

ml

pcs

ikat

pack

---

## 5.2 Food Categories

Table

food_categories

Function

Kategori bahan pangan.

Contoh:

Karbohidrat

Protein Hewani

Protein Nabati

Sayur

Buah

Susu

Bumbu

Minuman

Lainnya

---

## 5.3 Food Ingredients

Table

food_ingredients

Function

Master bahan pangan nasional.

Estimasi data:

±1000 bahan.

Field utama:

- Kode Bahan
- Nama
- Kategori
- %BDD
- Energi
- Protein
- Lemak
- Karbohidrat
- Serat
- Default Unit
- Harga Aktif

Catatan:

Harga aktif hanya sebagai referensi cepat.

Riwayat harga disimpan terpisah.

---

## 5.4 Food Price Histories

Table

food_price_histories

Function

Riwayat harga bahan.

Satu bahan dapat memiliki banyak harga.

Harga yang digunakan dalam transaksi akan disalin (snapshot) ke detail transaksi agar histori tetap akurat.

---

## 5.5 Supplier Categories

Table

supplier_categories

Function

Kategori supplier.

Contoh:

Sayur

Buah

Daging

Ayam

Sembako

Susu

Bumbu

Lainnya

---

## 5.6 Suppliers

Table

suppliers

Function

Master supplier.

Field utama:

Nama

Alamat

Telepon

PIC

Status

---

## 5.7 Schools

Table

schools

Function

Master sekolah penerima manfaat.

Field utama:

NPSN

Nama

Jenjang

Alamat

Penanggung Jawab

---

## 5.8 Villages

Table

villages

Function

Master desa.

Digunakan untuk distribusi Posyandu.

---

## 5.9 Posyandus

Table

posyandus

Function

Master Posyandu.

Relasi:

Posyandu

↓

Desa

---

## 5.10 Beneficiary Groups

Table

beneficiary_groups

Function

Master kelompok penerima manfaat.

Data awal:

Balita

PAUD/TK/RA/SD 1-3

SD 4-6/SMP/SMA

Ibu Hamil & Menyusui

Konfigurasi seperti pagu HPP dan target gizi **tidak disimpan di tabel ini**, tetapi di domain konfigurasi (System Settings).

---

## 5.11 Volunteer Divisions

Table

volunteer_divisions

Function

Master divisi relawan.

Data awal:

Asisten Lapangan

Persiapan Bahan

Pengolahan

Pemorsian

Distribusi

Pencuci Alat

Kebersihan

Keamanan

---

## 5.12 Volunteers

Table

volunteers

Function

Master relawan.

Field utama:

NIK (opsional)

Nama

Divisi

Honor Harian

Tunjangan Kesehatan

Status

Catatan:

Honor yang digunakan pada penggajian akan disalin (snapshot) ke payroll agar perubahan honor tidak memengaruhi histori.

---

# 6. Relationship

Food Categories

↓

Food Ingredients

↓

Food Price Histories

Supplier Categories

↓

Suppliers

Villages

↓

Posyandus

Volunteer Divisions

↓

Volunteers

Beneficiary Groups

↓

Operational

---

# 7. Shared Tables

Digunakan oleh seluruh domain:

food_ingredients

suppliers

schools

villages

posyandus

beneficiary_groups

volunteers

units

---

# 8. Business Rules

- Bahan pangan tidak boleh dihapus jika sudah digunakan dalam transaksi.
- Harga bahan harus memiliki riwayat.
- Setiap perubahan harga membuat record histori baru.
- Supplier dapat memasok banyak kategori bahan.
- Relawan hanya memiliki satu divisi aktif.
- Master data dapat dinonaktifkan tanpa dihapus.
- Seluruh perubahan master menghasilkan Audit Log.

---

# 9. Estimated Table Count

12 Tables

±230 Columns

±40 Foreign Keys

---

# 10. Final Statement

Domain Master merupakan sumber referensi utama bagi seluruh modul XppgDesk.

Seluruh transaksi wajib menggunakan data master yang telah ditetapkan dan tidak diperbolehkan membuat duplikasi data master.