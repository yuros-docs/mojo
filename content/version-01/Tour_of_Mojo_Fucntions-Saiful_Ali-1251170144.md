---
date: 2026-12-28T22:00:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"
sorts: 9
terms: "Tour of Mojo (Fucntions) - Mojo"
owner: Saiful Ali
description:  "Dokumentasi mengenai fungsi dalam bahasa pemrograman Mojo, meliputi pembuatan fungsi, penggunaan argumen, nilai kembalian, argumen default, dan parameter yang diproses pada waktu kompilasi"
---

## General
Functions menjelaskan cara membuat dan menggunakan fungsi untuk menyusun perintah program ke dalam bagian-bagian yang lebih terorganisasi. Mojo menggunakan kata kunci def untuk mendefinisikan fungsi. Fungsi dapat memiliki parameter, argumen, tipe data masukan, serta nilai keluaran yang ditentukan menggunakan tanda ->. Pembahasan pada bagian ini meliputi cara membuat fungsi sederhana, menentukan tipe data parameter, mengembalikan nilai menggunakan return, menggunakan parameter default, dan memberikan argumen berdasarkan nama parameter atau keyword arguments. Selain itu, pengguna mempelajari penggunaan Optional untuk hasil yang mungkin tidak tersedia, argumen mutable menggunakan mut, serta parameter kompilasi yang digunakan untuk menghasilkan fungsi dengan karakteristik tertentu pada waktu kompilasi.

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| def | kata kunci untuk mendefinisikan fungsi |
| return | Digunakan untuk mengembalikan nilai dari fungsi |
| -> | Menunjukkan tipe data yang dikembalikan oleh fungsi |
| mut | Menandai argumen sebagai referensi yang dapat dimodifikasi |
| Optional[T] | Tipe data yang dapat menyimpan nilai bertipe T atau tidak memiliki nilai |
| None | Menunjukkan bahwa tidak terdapat nilai yang dikembalikan|
| raises | Menandakan bahwa fungsi dapat meneruskan error |
| [] | Digunakan utuk menuliskan parameter yang ditentukan pada waktu konpilasi |
| () | Digunakan untuk menuliskan argumen ketika fungsi dipanggil |

## Example

### Code Snipet 1
```
def calculate_total(price: Int, quantity: Int) -> Int:
    return price * quantity

def main():
    total = calculate_total(5000, 3)
    print(total)
```
### Code Snipet 2
```
def calculate_discount(price: Int, discount: Int = 10) -> Int:
    return price - (price * calculate discount // 100)

def main():
    print(calculate_discount(100000)
    print(calculate_discount(100000, discount=20))
    print(calculate_discount(discount=25, price=80000)
```
### Code Snipet 3
```
def find_score(score: Int) -> Optional[Int}:
    if score < 0:
        return None
    return score

def main():
    var result = find_score(85)

    if result:
        print(result, value())
    else:
        print("Nilai tidak tersedia")
```
### Code Snipet 4
```
def increase_stock(mut stock: Int, amount: Int):
    stock += amount

def main():
    var available_stock = 20

    increase_score(available_stock, 5)

    print(available_stock)
```
### Code Snipet 5
```
def create_values[size: Int](value: Int) -> Array[Int, size]:
    return Array[Int, size](fill=value)

def main():
    print(create_values[4](6))
```

## Security and Privacy
Penggunaan fungsi dengan tipe data yang jelas dapat membantu mengurangi kesalahan dalam pengolahan nilai, pemgembangan tetap perlu memastikan bahwa data yang diterima fungsi telah divalidasi, terutama apabila berasal dari masukan pengguna atau sumber eksternal.

## Technical Summary
Fungsi dalam Mojo mendukung pemrograman yang terstruktur melalui deklarasi fungsi, parameter bertipe, nilai kembalian, argumen bawaan, keyword arguments, mutable arguments, serta parameter waktu kompilasi. Fitur-fitur tersebut membantu pengembang membuat kode yang dapat digunakan kembali, lebih terorganisasi, dan diperiksa oleh compiler.

## Spesifications
|  Spesifikasi | Keterangan |
| :--- | :---: |
| Kata kunci deklarasi | def |
| Penulisan parameter waktu kompilasi | Mengguakan tanda [] |
| Penentuan tipe data paraeter | Menggunakan nama: TipeData |
| Penentuan tipe hasil | Menggunakan -> |
| Pengembalian nilai | Menggunakan return |
| Argumen bawaan | Ditentukan dengan memberikan nilai pada deklarasi parameter |
| Argumen yang dapat diubah | Menggunakan kata kunci |
| Nilai opsional | Menggunakan Opsional[T] dan None |

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Python | Sama-sama menggunakan konsep fungsi dan mendukung parameter, argumen, serta nilai kembalian |
| C/C++ | Memiliki konsep fungsi dengan parameter dan return value, meskipun aturan tipe serta sintaksnya berbeda |
| Mojo Standard Library | Menyediakan tipe dan fasilitas yang dapat digunakan oleh fungsi, seperti Optional, List, dan Array |
| Static Type System | Informasi tipe pada parameter dan return value digunakan compiler untuk memeriksa kesesuaian operasi |
| Generic Programming | Type parameter memungkinkan fungsi digunakan dengan berba tipe data yang memenuhi batasan tertentu |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation
https://mojolang.org/
