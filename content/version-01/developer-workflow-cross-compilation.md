---
date: 2026-12-24T09:00:00+07:00
title: "Compilation di Mojo"
group: "Developer Workflow"
sorts: 3
terms: "programing"
owner: "Lulu Sholihatul Haya"
description: "Panduan ringkas mengenai proses kompilasi kode Mojo menjadi file executable (binary) yang siap dijalankan."
---

## General
Berbeda dengan Python yang murni di-interpretasikan baris per baris, Mojo adalah bahasa yang dikompilasi (*compiled language*). Kita bisa mengompilasi file `.mojo` langsung menjadi file *binary executable* mandiri (seperti di C/C++ atau Rust) menggunakan perintah `mojo build`. File hasil kompilasi ini berjalan sangat cepat dan tidak membutuhkan *runtime* Python terinstal untuk bagian kode murni Mojo.

## Attribute
- **Perintah Utama**: `mojo build`.
- **Arsitektur Backend**: Berbasis LLVM dan MLIR.
- **Tingkat Optimasi**: Mendukung flag `-O0` (tanpa optimasi) sampai `-O3` (optimasi maksimal).
- **Output Default**: File executable dengan nama yang sama seperti file sumber (tanpa ekstensi).

## Example

### code snipet 1
Kompilasi dasar satu file Mojo menjadi binary:
```bash
mojo build main.mojo
```

### code snipet 2
Menentukan nama file output secara custom menggunakan flag -o:
```bash
mojo build main.mojo -o aplikasi_ku
```

### code snipet 3
Kompilasi dengan menyertakan path package tambahan (-I):
```bash
mojo build main.mojo -I ./lib_tambahan
```

### code snipet 4
Kompilasi dengan optimasi kecepatan maksimal dan mematikan simbol debug:
```bash
mojo build main.mojo -O3 -o aplikasi_rilis
```

### code snipet 5
Menghasilkan file LLVM IR atau assembly untuk keperluan analisis performa:
```bash
mojo build main.mojo --emit=llvm -o main.ll
```

## Security and Privacy
Saat melakukan kompilasi untuk kebutuhan produksi (production), sebaiknya hindari menyertakan informasi debug symbol (-g) karena bisa membocorkan struktur internal kode, nama variabel, dan lokasi file di komputer developer. Selain itu, selalu periksa dependensi C/C++ atau library statis yang di-link ke dalam binary agar bebas dari celah keamanan (vulnerability).

## Technical Summary
Proses kompilasi Mojo melewati beberapa tahap: parsing kode sumber menjadi AST, diturunkan ke dialek MLIR untuk optimasi tingkat tinggi (seperti vectorization dan parallelization SIMD), lalu diubah ke LLVM IR, dan terakhir di-kompilasi menjadi machine code spesifik arsitektur CPU (x86_64 atau ARM64) oleh backend LLVM.

## Spesifications
- Perintah CLI: mojo build <file.mojo> [options]
- Target Arsitektur: Native host CPU secara default (bisa diatur via --target-triple).
- Flag Optimasi: -O0, -O1, -O2, -O3.

## Compability
| Teknologi/Sistem | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| x86_64 (Intel/AMD) | Didukung Penuh | Menghasilkan instruksi SIMD (AVX2/AVX-512) otomatis. |
| ARM64 (Apple) | Didukung Penuh | Optimasi penuh untuk chip M-series. |
| Docker Containers | Sangat Kompatibel | Hasil binary kecil, cocok untuk image berbasis distroless atau Alpine. |

## Reference
- Modular. (2026). Compilation. Mojo Documentation. https://mojolang.org/docs/tools/compilation/