---
date: 2026-12-27T21:30:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"
sorts: 2
terms: "Get Started (Hands-on with Mojo) - Mojo"
owner: Saiful Ali
description: "Penerapan konsep dasar Mojo melalui pembuatan simulasi Conway's Game of Life"
---

## General
Hands-on with Mojo memberikan latihan pemrograman secara langsung dengan membuat simulasi Conway's Game of Life. Pengguna akan mempelajari cara membuat grid dua dimensi, menyimpan keadaan sel menggunakan angka 1 untuk sel hidup dan 0 untuk sel tidak aktif, serta menghitung jumlah tetangga setiap sel. Materi ini juga memperkenalkan penggunaan Lidt, struct, fungsi perulangan, kondisi, dan parameter kompilasi. Selanjutnya, pengguna akan memperbarui keadaan sel berdasarkan aturan permainan, menangani koordinat yang tidak valid dan menggunakan mekanisme transfer nilai dalam proses perubahan generasi.

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| Conway's Game of Life | Simulasi yang menggunakan aturan perubahan keadaan sel |
| Grid | Susunan sel dalam baris dan kolom |
| Cell | Unit terkecil dalam grid yang memiliki keadaan hidup atau mati |
| List[int] | Koleksi integer untuk menyimpan keadaan sel |
| Indexing | Teknik mengakses elemen berdasarkan posisi |
| Lambda | Fungsi ringkas yang dapat digunakan untuk menghitung indeks |
| Glider | Pola awal sel yang bergerak dalam simulasi Game of Life |
| List Comprehension | Cara membentuk daftar melalui ekspresi dan perulangan |

## Example

### Code Snipet 1
```
def main():
    var cells: List[int] = [0, 1, 0, 1, 1, 0, 0, 1]

    print(cells)
```
### Code Snipet 2
```
def main():
    var to_index = lambda row, col: row * 4 + col
    
    print(to_index(1, 2))
```
### Code Snipet 3
```
def main():
    var cells: List[int] = [0, 1, 0, 1, 1, 0, 0, 1]

    var position = 3
    print(cells[position])
```
### Code Snipet 4
```
def main():
    var cells = [0 for _ in range(8)]

    print(cells)
```
### Code Snipet 5
```
def main():
    var neighbors = 3
    var cell = 0

    if neighbors == 3:
        cell = 1
        
    print(cell)
```

## Security and Privacy
Tidak ada

## Technical Summary
Tidak ada

## Spesifications
Tidak ada

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Mojo | Digunakan untuk menulis dan menjalankan simulasi |
| Terminal | Digunakan untuk menjalankan program dan melihat hasil simulasi |
| Phyton | Memiliki beberapa konsep sintaks yang serupa, seperti perulangan, list, dan lambda, tetapi implementasi dan aturan tipe Mojo tetap berbeda |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation
https://mojolang.org/
