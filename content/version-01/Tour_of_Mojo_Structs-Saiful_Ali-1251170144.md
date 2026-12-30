---
date: 2026-12-28T23:50:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"
sorts: 12
terms: "Tour of Mojo (Structs) - Mojo"
owner: Saiful Ali
description: "Pembahasan penggunaan structs dalam Mojo untuk membentuk tipe data sendiri dengan menggabungkan data dan operasi yang berkaitan"
---

## General
Structs membahas cara membuat tipe data sendiri dengan menggabungkan data dan fungsi yang berkaitan dalam satu struktur. Dalam Mojo, struct merupakan cara utama untuk mendefinisikan tipe data khusus. Sebuah struct dapat memiliki fields untuk menyimpan informasi, methods untuk menjalankan operasi terhadap informasi tersebut, serta static methods dan dunder methods untuk mendefinisikan perilaku khusus.

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| Structs | Struktur untuk mendefinisikan tipe data buatan sendiri |
| Field | Variabel di dalam struct yang digunakan untuk menyimpan data |
| Initializer | Metode untuk memberikan nilai awal pada field ketika instance dibuat |
| __init__()  | Metode khusus yang digunakan untuk menginisialisasi instance |
| out self | Parameter yang merepresentasikan instance baru dalam initializer |
| @fieldwise_init | Decorator yang menghasilkan initializer berdasarkan field secara otomatis |
| Instance | Objek atau nilai yang dibuat berdasarkan suatu struct |
| Method | Fungsi yang dideklarasikan di dalam struct |
| self | Parameter yang merujuk pada instance saat ini |
| mut self | Parameter yang memungkinkan method mengubah instance |
| Trait | Kumpulan persyaratan atau kemampuan yang dapat dipenuhi oleh suatu tipe |
| Writable | Trait yang mendukung penulisan atau representasi nilai |
| Equatable | Trait yang memungkinkan objek dibandingkan menggunakan operator kesetaraan |
| __deinit__() | Metode khusus untuk melakukan pembersihan tambahan ketika nilai dihancurkan |

## Example

### Code Snipet 1
```
struct Book:
    var title: String
    var pages: Int

    def __init__(out self, title: String, pages: Int):
        self.title = title
        self.pages = pages

def main():
    var book = Book("Introduction to Programming", 250)

    print(book.title)
    print(book.pages)
```
### Code Snipet 2
```
@fieldwise_init
struct Student:
    var name: String
    var semester: Int
    var active: Bool

def main():
    var student = Student("Veta", 3, True)

    print(student.name)
    print(student.semester)
    print(student.active)
```
### Code Snipet 3
```
@fieldwise_init
struct Rectangle:
    var width: Int
    var height: Int

def calculate_area(self) -> Int:
    return self.width * self.height
    
def resize(mut self, new_width: Int, new_height: Int):
    self.width = new_width
    self.height = new_height

def main():
    var shape = Rectangle(5, 4)

    print(shape.calculate_area())

    shape.resize(8, 6)

    print(shape.calculate_area())
```
### Code Snipet 4
```
@fieldwise init
struct Product (Equatable, Writable):
    var code: Int
    var price: Int

def main():
    var first Product (101, 50000)
    var second = Product (102, 50000)
    var third Product(101, 50000)

    print(first)
    print(first == second)
    print(first == third)
```
### Code Snipet 5
```
@fieldwise_init
struct Session:
    var username: String

    def __deinit__(deinit self):

        print(t"Session for {self.username} is closed")

def main():
    var current_session = Session("Veta")

    print(t"User: {current_session.username}")
```

## Security and Privacy
Mekanisme ownership dan penghancuran nilai pada Mojo membantu mengatur masa hidup data dalam memori. Namun, struct sendiri bukan mekanisme enkripsi atau pengaturan hak akses. Perlindungan informasi tetap memerlukan penerapan kebijakan keamanan pada tingkat aplikasi.

## Technical Summary
Tidak ada

## Spesifications
Tidak ada

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Python | Memiliki konsep pengelompokan data melalui class, yang dapat memiliki atribut dan metode |
| C/C++ | Memiliki konsep struct untuk mengelompokkan beberapa field dalam satu tipe data |
| Object-Oriented Programming | Memiliki konsep objek yang menggabungkan data dan operasi, meskipun model struct Mojo memiliki aturan tersendiri |
| Mojo Traits | Digunakan untuk menyatakan kemampuan yang dapat dipenuhi oleh struct, seperti Writable dan Equatable |
| Mojo Ownership | Mengatur kepemilikan, masa hidup, dan penghancuran instance struct |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation
https://mojolang.org/
