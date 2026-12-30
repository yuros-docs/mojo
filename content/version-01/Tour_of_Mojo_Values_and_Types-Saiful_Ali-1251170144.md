---
date: 2026-12-28T18:50:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"
sorts: 6
terms: "Tour of Mojo (Values and Types)  - Mojo"
owner: Saiful Ali
description: "Penerapan nilai dan tipe data yang digunakan untuk menyimpan serta mengolah informasi dalam Mojo"
---

## General
Values and Types membahas nilai dan tipe data yang digunakan dalam Mojo. Setiap nilai mempunyai tipe tertentu yang diketahui oleh compiler ketika proses kompilasi berlangsung. Mojo memungkinkan pengguna menentukan tipe data secara langsung maupun membiarkan compiler mengenali tipe berdasarkan nilai yang diberikan. Pembahasan utamanya mencakup penggunaan var untuk membuat variabel yang dapat diubah, ref untuk memberikan nama referensi terhadap nilai yang sudah ada, dan comptime untuk menentukan nilai pada waktu kompilasi. Selain itu, pengguna mempelajari konversi tipe data secara eksplisit, operasi terhadap nilai, serta perbedaan antara nilai yang dapat diubah dan nilai yang hanya dapat dibaca melalui referensi.

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| Value | Data atau informasi yang digunakan dalam program |
| Type | Kategori yang menentukan karakteristik suatu nilai |
| Int | Tipe data untuk bilangan desimal |
| Float64 | Tipe data untuk bilangan desimal presisi 64-bit |
| Bool | Tipe data untuk nilai benar atau salah |
| String | Tipe data untuk teks |
| var | kata kunci untuk membuat variabel yang dapat diubah |
| let | Kata kunci untuk membuat binding yang tidak dapat diterapkan ulang |
| Type Inference | Proses penentuan tipe secara otomatis oleh compiler |

## Example

### Code Snipet 1
```
def main():
    var quantity: Int = 25
    print(quantity)
```
### Code Snipet 2
```
def main():
    var weight = Float64 = 62.70
    print(weight)
```
### Code Snipet 3
```
def main():
    var is_available: Bool = True

    if is_available:
        print("Item is available")
    else:
        print("Item is unavailable")
```
### Code Snipet 4
```
def main():
    let university = "UIN Jakarta"
    print(university)
```
### Code Snipet 5
```
def main():
    var student_name = "Ali"
    var semester = 3
    var grade = 90
    
    print(student_name)
    print(semester)
    print(grade)
```

## Security and Privacy
Penggunan tipe data membantu compiler mendeteksi ketidaksesuaian tipe dalam opersi program. Hal ini dapat mengurangi sejumlah kesalahan yang berkaitan dengan penggunaan nilai. Namun, ini tidak secara langsung menyediakan enkripsi, autentikasi, dan perlidungan privasi.

## Technical Summary
Tidak ada

## Spesifications
Tidak ada

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Python | Memiliki tipe data dasar yang serupa, tetapi aturan deklarasi dan pemeriksaan tipe berbeda |
| NumPy | Menyediakan tipe data numerik dan array yang dapat digunakan melalui interoperabilitas python |
| Compiler Mojo | Memeriksa informasi tipe dan kesesuaian pada kode |
| C/C++ | Memiliki konsep tipe data statis yang juga dapat ditemukan dalam Mojo, meskipun sintaks dan sistem tipenya berbeda |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation
https://mojolang.org/
