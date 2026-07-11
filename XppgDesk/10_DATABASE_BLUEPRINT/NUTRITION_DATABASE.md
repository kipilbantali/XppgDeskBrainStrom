# NUTRITION_DATABASE.md

# XppgDesk Database Blueprint
## Domain : Nutrition

Version : 1.0.0

Status : Draft

Priority : Critical

---

# 1. Domain Overview

Domain Nutrition merupakan Core Business Domain XppgDesk.

Domain ini mengelola:

- Menu
- Siklus Menu
- Gramasi
- Target Gizi
- Kandungan Gizi
- HPP
- Kebutuhan Bahan

Seluruh kebutuhan bahan baku berasal dari domain ini.

---

# 2. Domain Owner

Pengawas Gizi

---

# 3. Entity List

| Entity | Table |
|----------|--------------------------------|
| Menu Template | menu_templates |
| Menu Component | menu_components |
| Cycle Menu | cycle_menus |
| Daily Menu | daily_menus |
| Daily Menu Variant | daily_menu_variants |
| Daily Menu Ingredient | daily_menu_ingredients |
| Gramasi | ingredient_gramasi |
| Nutrition Snapshot | nutrition_snapshots |
| HPP Snapshot | hpp_snapshots |
| Material Requirement | material_requirements |
| Material Requirement Detail | material_requirement_details |

Total Entity : 11

---

# 4. Entity Detail

## 4.1 Menu Templates

Table

menu_templates

Function

Master resep/menu.

Contoh

Nasi Ayam Teriyaki

Nasi Pecel

Nasi Soto

---

## 4.2 Menu Components

Table

menu_components

Function

Komponen menu.

Contoh

Karbohidrat

Protein Hewani

Protein Nabati

Sayur

Buah

Susu

---

## 4.3 Cycle Menus

Table

cycle_menus

Function

Siklus menu dalam satu periode.

---

## 4.4 Daily Menus

Table

daily_menus

Function

Menu yang dijalankan pada satu hari operasional.

Relasi

Periode

↓

Hari

↓

Menu

---

## 4.5 Daily Menu Variants

Table

daily_menu_variants

Function

Varian menu berdasarkan kelompok penerima manfaat.

Data

Balita

PAUD

SD

Bumil

---

## 4.6 Daily Menu Ingredients

Table

daily_menu_ingredients

Function

Daftar bahan.

Setiap bahan mengacu ke Master Bahan.

---

## 4.7 Ingredient Gramasi

Table

ingredient_gramasi

Function

Gramasi setiap bahan.

Per kelompok penerima manfaat.

---

## 4.8 Nutrition Snapshots

Table

nutrition_snapshots

Function

Snapshot hasil perhitungan gizi.

Disimpan saat menu disetujui.

---

## 4.9 HPP Snapshots

Table

hpp_snapshots

Function

Snapshot HPP.

Disimpan saat menu selesai.

---

## 4.10 Material Requirements

Table

material_requirements

Function

Kebutuhan bahan untuk satu hari.

---

## 4.11 Material Requirement Details

Table

material_requirement_details

Function

Rincian kebutuhan bahan.

Menjadi sumber Purchase Order.

---

# 5. Relationship

Menu Template

↓

Cycle Menu

↓

Daily Menu

↓

Daily Menu Variant

↓

Daily Menu Ingredient

↓

Ingredient Gramasi

↓

Nutrition Snapshot

↓

HPP Snapshot

↓

Material Requirement

↓

Material Requirement Detail

---

# 6. Shared Tables

Digunakan oleh:

Procurement

Inventory

Distribution

Reporting

---

# 7. Business Rules

- Satu menu dapat digunakan berkali-kali dalam satu periode.
- Setiap hari memiliki satu atau lebih menu.
- Setiap menu memiliki varian berdasarkan kelompok penerima manfaat.
- Gramasi dihitung per bahan dan per kelompok.
- Kandungan gizi dihitung dari gramasi dan data TKPI.
- HPP dihitung menggunakan snapshot harga bahan aktif.
- Kebutuhan bahan dihitung berdasarkan jumlah penerima manfaat.
- Snapshot gizi dan HPP tidak boleh berubah setelah menu dikunci.
- Perubahan setelah status Locked memerlukan persetujuan Kepala SPPG.

---

# 8. Estimated Table Count

11 Tables

±240 Columns

±55 Foreign Keys

---

# 9. Final Statement

Domain Nutrition merupakan pusat seluruh proses penyusunan menu, perhitungan gizi, HPP, dan kebutuhan bahan.

Seluruh modul hilir wajib menggunakan hasil perhitungan dari domain ini.