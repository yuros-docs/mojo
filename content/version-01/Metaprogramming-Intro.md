---
date: 2026-12-27 09:00:00 +0700
title: Intro
group: Metaprogramming 
sorts: 30
terms: programming
owner: Nayla Dwi Maharani 
description: Cara Mojo membuat nilai lewat initializer, penyalinan, dan pemindahan 
--- 

# General
Banyak bahasa pemrograman memiliki fasilitas untuk **metaprogramming**, yaitu menulis kode yang menghasilkan atau memodifikasi kode lain.

Python memiliki fasilitas metaprogramming dinamis, seperti decorator dan metaclass. Fitur ini membuat Python sangat fleksibel dan produktif, tetapi karena bersifat dinamis, ada overhead saat runtime. Bahasa lain memiliki metaprogramming statis atau saat kompilasi, seperti makro preprocessor C dan template C++. Fitur ini bisa membatasi dan sulit digunakan.

Sistem metaprogramming Mojo pada saat kompilasi menggunakan bahasa yang sama dengan program saat dijalankan. Anda tidak perlu mempelajari bahasa baru, hanya beberapa fitur baru:

- Pernyataan dan ekspresi pada waktu kompilasi
- Parameter
- Trait

## Pernyataan dan ekspresi pada waktu kompilasi
Kata kunci `comptime` menandai pernyataan atau ekspresi yang harus dievaluasi pada waktu kompilasi. Kata kunci ini digunakan untuk mendeklarasikan nilai konstanta serta membuat kondisi (`comptime if`) dan perulangan (`comptime for`) pada waktu kompilasi.

Pada `comptime if`, hanya cabang yang terpenuhi yang dikompilasi ke dalam program. Pada `comptime for`, perulangan dibentangkan (*unrolled*) menjadi salinan isi perulangan.

## Parameter
Fungsi dan struct dapat diberi parameter waktu kompilasi, misalnya untuk membuat kontainer yang menampung berbagai tipe data, atau algoritma perkalian matriks yang diparameterisasi oleh dimensi matriks. Konsepnya mirip dengan parameter template C++ atau parameter generik Rust.

Di Mojo, **parameter** ditulis dalam `[]` dan diketahui saat kompilasi, sedangkan **argumen** ditulis dalam `()` dan diberikan saat runtime.

Pada waktu kompilasi, Mojo membuat versi konkret dari kode berparameter dengan mengganti parameter dengan nilai konstan. Contohnya, fungsi perkalian matriks dapat memilih algoritma paling efisien berdasarkan dimensinya.

## Trait
Fungsi dan struct yang diparameterisasi berdasarkan tipe dapat bekerja dengan berbagai tipe. Misalnya, sebuah list dapat menyimpan nilai `Int`, `Float32`, atau `String`. Kode seperti ini perlu mengetahui operasi apa yang didukung oleh tipe tersebut.

**Trait** mendefinisikan sekumpulan perilaku yang harus disediakan oleh suatu tipe. Alih-alih memilih tipe tertentu sejak awal, fungsi pengurutan berparameter cukup mensyaratkan `Comparable`.

# Atribut
| Atribut | Keterangan |
| --- | --- |
| Bahasa | Mojo |
| Topik | Metaprogramming |
| Kata kunci utama | `comptime`, `trait`, `struct` |
| Sintaks parameter | `[nama: Tipe]` |
| Tingkat | Pengantar |

# Example 
-
# Security and privacy
-
# Technical Summary
| Fitur | Kegunaan |
| --- | --- |
| `comptime` | Konstanta, kondisi, dan perulangan saat kompilasi |
| Parameter | Membuat fungsi dan struct yang dapat dipakai ulang |
| Trait | Menentukan perilaku yang wajib dimiliki suatu tipe |
 
# Spesifications
- `comptime for` cocok untuk isi perulangan yang kecil dengan jumlah iterasi sedikit, karena dapat memperbesar ukuran kode dan waktu kompilasi.
- Nilai parameter harus dapat ditentukan saat kompilasi.
- Fungsi yang dapat memunculkan error (`raises`) tidak dapat dijalankan saat kompilasi.
- Kesesuaian dengan trait harus dideklarasikan secara eksplisit pada struct.

# Compability 

# Reference 
Intro Metaprogramming (https://mojolang.org/docs/manual/metaprogramming/)

