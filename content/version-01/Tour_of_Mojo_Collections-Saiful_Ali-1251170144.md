---
date: 2026-12-28T22:20:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"
sorts: 8
terms: "Tour of Mojo (Collections) - Mojo"
owner: Saiful Ali
description: "Pembahasan struktur data koleksi untuk menyimpan, mengakses, dan mengelola sekumpulan nilai dalam Mojo"
---

## General
Collections membahas struktur data yang digunakan untuk menyimpan dan mengelola sekumpulan nilai dalam Mojo. Setiap jenis koleksi memiliki cara penyimpanan dan penggunaan yang berbeda. Array digunakan untuk menyimpan elemen dengan jumlah tetap, sedangkan List dapat bertambah atau berkurang ukurannya selama program berjalan. Selain itu, Dict digunakan untuk menyimpan pasangan data berupa kunci dan nilai. Koleksi dalam Mojo memiliki tipe elemen yang ditentukan pada waktu kompilasi. Membahas cara membuat koleksi, mengakses elemen menggunakan indeks, mengambil sebagian data melalui slicing, melakukan perulangan, menggunakan comprehension, serta mengurutkan data menggunakan fungsi sort()

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| Collections | Struktur yang digunakan untuk menyimpan sekumpulan nilai |
| List | Koleksi yang ukurannya dapat berubah |
| Dict | Koleksi pasangan kunci dan nilai |
| Set | Koleksi yang menyimpan elemen unik |
| Tuple | Kumpulan nilai yang dikelompokkan dalam satu struktur |
| Array | Koleksi dengan ukuran tetap |
| Indexing | Cara mengakses elemen berdasarkan posisi |
| Iteration | Proses membaca elemen koleksi secara berurutan |

## Example

### Code Snipet 1
```
def main():
    var books: List[String] = [
        "Database"
        "Algorithms"
        "Networking"
      ]
      
    print(books)
```
### Code Snipet 2
```
def main():
    var subjects: List[String] = ["Mathematics", "English"]

    subjects.append("Programming")
    
    print(subjects)
```
### Code Snipet 3
```
def main():
    var student: Dict[String, Int] = {
        "Ali"
        "Andi"
        "Budi"
    }
    
    print(student:["Andi"])
```
### Code Snipet 4
```
def main():
    var numbers: Set[Int] = [2, 4, 6, 8]
    
    print(4 in numbers)
    print(5 in numbers)
```
### Code Snipet 5
```
def main():
    var student_info = ("Andi", 19, "Library Science")
    
    print(student_info[0])
    print(student_info[1])
    print(student_info[2])
```

## Security and Privacy
Keamanan data tetap bergantung pada pengelolaan akses, validasi masukan, serta mekanisme perlindungan yang diterapkan pada aplikasi.

## Technical Summary
Tidak ada

## Spesifications
Tidak ada

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Python | Memiliki struktur data list, dictionary, set, dan tuple yang konsepnya serupa |
| NumPy | Menyediakan array numerik untuk kebutuhan informasi |
| C/C++ | Memiliki struktur koleksi seperti array dan container dalam standard library |
| Mojo Standard Library | Menyediakan tipe koleksi yang dapat langsung dalam program Mojo |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation
https://mojolang.org/
