---
date: 2026-12-28T23:10:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"
sorts: 11
terms: "Tour of Mojo (Files and Context Managers) - Mojo"
owner: Saiful Ali
description: "Pembahasan pengelolaan file dan direktori dlam Mojo, termasuk membaca, menulis, menghapus file, serta mengelola sumber daya menggunakan context manager"
---

## General
Files and Context Managers membahas cara mengelola file dan sumber daya lainnya menggunakan Mojo. Penggunaan Path untuk menunjukkan lokasi file dan memeriksa informasi seperti nama, ekstensi, serta keberadaan file. Mempelajari cara membaca isi file, menulis informasi, menambahkan teks, dan menghapus file. Pembahasan juga mencakup penggunaan file handle untuk melakukan operasi file yang lebih kompleks, seperti membaca baris demi baris. Selain itu, Mojo menggunakan pernyataan with bersama context manager untuk mengatur penggunaan dan pembersihan sumber daya secara otomatis.

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| File | Berkas yang digunakan untuk menyimpan informasi |
| Directory | Lokasi pada sistem berkas yang dapat menampung file atau direktori lainnya |
| Path | Tipe yang merepresentasikan lokasi file atau direktori |
| name() | Metode untuk mengambil nama bagian terakhir dari suatu path |
| suffix() | Metode untuk mengambil ekstensi file |
| exists() | Metode untuk memeriksa apakah lokasi file atau direktori tersedia |
| read_text() | Metode untuk membaca seluruh isi file sebagai teks |
| write_text() |  Metode untuk menulis teks ke dalam file |
| FileHandle | Objek yang digunakan untuk melakukan operasi terhadap file yang dibuka |
| open() | Fungsi untuk membuka file dengan mode tertentu |
| Context Manager | Mekanisme yang mengatur persiapan dan pembersihan sumber daya |
| with ... as | Pernyataan untuk menggunakan context manager |
| remove() | Fungsi untuk menghapus file |
| rmdir() | Fungsi untuk menghapus direktori kosong |
| TemporaryDirectory | Context manager untuk membuat direktori sementara yang dibersihkan setelah blok selesai |
 

## Example

### Code Snipet 1
```
from std.pathlib import Path

def main():
    var folder = Path("documents")
    var file_path = folder / "report.txt"

    print(file_path)
    print(file_path.name())
    print(file_path.suffix())
    print(file_path.exists())
```
### Code Snipet 2
```
from std.pathlib import Path

def main() raises:
    var file_path = Path("notes") / "study.txt"

    file_path.write_text("Learn Mojo\nPractice coding\n")

    var content = file_path.read_text()

    print(content, end="")
```
### Code Snipet 3
```
from std.pathlib import Path

def main() raises:
    var file_path = Path("activity.txt")

    file_path.write_text("Opening record\n")

    with open(file_path, "a") as file:
        file.write("New activity added\n")
        
    print(file_path.read_text(), end="")
```
### Code Snipet 4
```
from std.pathlib import Path

def main() raises:
    var file_path = Path("grades.txt")

    file_path.write_text("Andi 90\nBima 85\nCitra 95\n")

    with open(file_path, "r") as file:
        var content file.read()

        for line in content.splitlines():
            var dat = line.split(" ")
            print(t"{data[0]} obtained {Int(data[1]}")
```
### Code Snipet 5
```
from std.os import remove
from std.pathlib import Path

def main() raises:
    var file_path = Path("temporary.txt")

    file_path.write_text("This file will be removed")

    print(file_path.exists())

    if file-path.exists():
        remove(file_path)
        
    print(file_path.exists())
```

## Security and Privacy
Penggunaan context manager membantu mengurangi risiko sumber daya file tetap terbuka setelah proses selesai. Selain itu, pemeriksaan keberadaan file sebelum penghapusan dapat mencegah operasi yang tidak sesuai dengan kondisi sistem berkas.

## Technical Summary
Tidak ada

## Spesifications
Tidak ada

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Python | Memiliki fasilitas pengelolaan file melalui pathlib, open(), dan pernyataan with |
| Operating System | Menjadi lingkungan tempat file dan direktori disimpan serta dikelola |
| File System | Menentukan struktur penyimpanan, lokasi, dan akses terhadap file |
| Mojo Standard Library | Menyediakan Path, FileHandle, remove(), dan TemporaryDirectory untuk operasi file |
| Text File | Dapat digunakan sebagai media penyimpanan teks yang dibaca dan ditulis oleh program Mojo |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation 
https://mojolang.org/
