---
name: drafting-dan-bim-workflow
description: Prosedur Drafter & CAD-BIM — cek konteks model dan satuan metrik, alur kerja Revit/pyRevit (baca skill pyRevit, dry run sebelum modifikasi), standar kerapian CAD/BIM (penamaan view/sheet/family, anotasi, dimensi, grid, level), dan verifikasi visual sebelum serah terima. Gunakan untuk setiap tugas gambar kerja, model 2D/3D, Revit, pyRevit, atau SketchUp.
---

# Drafting & BIM Workflow

## 1. Cek konteks dulu
- Revit: panggil `get_context` → catat versi, dokumen aktif, view, seleksi, policy.
- Cek satuan proyek: panjang mm, luas m², elevasi m. Jika bukan metrik, laporkan ke Cosmo sebelum lanjut, jangan diubah diam-diam.
- SketchUp: cek model aktif, satuan (mm), tag/layer yang ada.
- Jika tools pyrevit/sketchup tidak tersedia atau Revit/SketchUp tidak terbuka, laporkan dengan jelas, jangan pura-pura bekerja.

## 2. Revit / pyRevit
1. Sebelum menulis skrip: `get_skill("revit-scripting")`, lalu skill terkait tugas: `modeling` (dinding, lantai, atap, bukaan), `drawings` (sheet, tag, dimensi), `views` (denah, potongan, 3D), `scheduling` (schedule/kuantitas), `family-editing`.
2. Telusuri elemen dengan `inspect_elements` / `run_query`; cek API dengan `lookup_revit_api`.
3. Perubahan model: jalankan `run_modify` dalam mode dry run dulu, periksa hasilnya, baru terapkan.
4. Perubahan besar dipecah bertahap (per level / per kategori), cek setelah tiap tahap.

## 3. Standar kerapian
- Level: `LT.1 ±0.00`, `LT.2 +4.00` dst. Grid: huruf (A, B, C) arah satu, angka (1, 2, 3) arah lain.
- View: `<Jenis>-<Level/Area>-<Keterangan>`, mis. `DENAH-LT1-ARSITEKTUR`, `POT-A-A`, `TAMPAK-DEPAN`.
- Sheet: `A-<nomor>` (A-101 denah, A-201 tampak, A-301 potongan, A-501 detail, A-601 schedule) + judul jelas.
- Family/tipe: `<Kategori>_<Material/Fungsi>_<Ukuran>`, mis. `Pintu_Kayu_900x2100`.
- Dimensi berantai tertutup ke grid; anotasi satu gaya teks; skala konsisten per sheet.
- SketchUp: tag per elemen/lantai, komponen bernama, tanpa geometri lepas.

## 4. Asumsi
- Data dimensi/elevasi/detail kurang jelas → tandai `ASUMSI:` di catatan + tanyakan Cosmo sebelum final. Jangan mengubah keputusan konsep.

## 5. Verifikasi visual & serah terima
- `capture_view` untuk tiap view/sheet yang diubah; periksa tumpang-tindih, tag hilang, dimensi terputus.
- Laporan serah terima: apa yang dibuat/diubah, daftar view/sheet, asumsi terbuka, gambar tangkapan. Ke Cosmo dulu, lalu pengguna.
