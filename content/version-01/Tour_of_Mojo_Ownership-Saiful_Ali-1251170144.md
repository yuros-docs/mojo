---
date: 2026-12-28T23:30:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"
sorts: 13
Terms: "Tour of Mojo (Ownership) - Mojo"
owner: Saiful Ali
description: "Pembahasan sistem kepemilikan nilai dalam Mojo, termasuk proses penyalinan pemindahan kepemilikan, penggunaan reference, dan pengelolaan masa hidup nilai"
---

## General
Ownership membahas sistem kepemilikan nilai yang menjadi salah satu fitur penting dalam bahasa pemrograman Mojo. Setiap nilai dalam Mojo mempunyai satu pemilik, meskipun nilai tersebut dapat diakses melalui beberapa referensi. Sistem ini mengatur bagaimana nilai disalin, dipindahkan, diberikan kepada fungsi, dan dikembalikan dari fungsi. Pengguna mempelajari penyalinan nilai secara otomatis untuk tipe tertentu, penggunaan copy() untuk membuat salinan secara eksplisit, serta pemindahan kepemilikan menggunakan simbol. Selain itu, fungsi dapat menerima nilai melalui referensi atau mengambil alih kepemilikannya. Pengaturan tersebut membantu Mojo mengelola masa penggunaan nilai dan mengurangi risiko kesalahan memori.

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| Ownership | Kepemilikan suatu nilai oleh variabel, field, atau argumen fungsi |
| Owner | Pihak yang bertanggung jawab atas kepemilikan suatu nilai |
| Copy | Proses membuat salinan nilai sehingga terdapat nilai terpisah |
| copy() | Metode untuk membuat salinan secara eksplisit pada tipe yang mendukungnya |
| Transfer Ownership |  Proses memindahkan kepemilikan nilai dari satu variabel ke variabel lain |
| ^ | Simbol transfer yang digunakan untuk memindahkan kepemilikan nilai |
| Reference | Akses atau rujukan terhadap nilai yang dimiliki pihak lain |
| Immutable | Reference yang hanya dapat digunakan untuk membaca nilai |
| Mutable Reference | Reference yang memungkinkan perubahan terhadap nilai |
| mut | Penanda argumen fungsi yang menerima mutable reference |
| var Argument | Argumen fungsi yang kepemilikannya diambil alih oleh fungsi |
| Lifetime | Rentang waktu sejak nilai diinisialisasi sampai penggunaan terakhirnya |
| Uninitialized | Kondisi variabel yang belum memiliki nilai atau telah memindahkan nilainya kepada pemilik lain |
| ImplicitlyCopyable | Trait yang menunjukkan bahwa suatu tipe dapat disalin secara otomatis |

## Example

### Code Snipet 1
```
def main():
    var original = 12
    var duplicate = original

    duplicate += 8

    print(original)
    print(duplicate)
```
### Code Snipet 2
```
def main():
    var original: List [String] = ["catalog", "archive"]
    var backup = original.copy()
    
    original.append("index")

    print(original)
    print(backup)
```
### Code Snipet 3
```
def main():
    var tasks: List [String] ["scan" "index"]
    
    var processing_queue = tasks^

    processing_queue.append("publish")

    print(processing_queue)
```
### Code Snipet 4
```
def show_items (items: List[Int]):
    print(items)

def add_item(mut items: List[Int]):
    items.append(40)

def main():
    var numbers: List [Int] = [10, 20, 30]

    show_items(numbers)
    add_item(numbers)

    print(numbers)
```
### Code Snipet 5
```
def process_orders (var orders: List [String]):
    orders.append("delivery")
    print(orders)

def main():
    var orders: List [String] = ["payment", "packing"]

    process_orders (orders^)
```

## Security and Privacy
Dengan memastikan setiap nilai memiliki satu pemilik pada satu waktu, sistem ini dapat mengurangi risiko penggunaan nilai yang sudah tidak valid atau perubahan data yang tidak terkendali. Penggunaan immutable reference dan mutable reference juga membantu mengatur bagaimana fungsi dapat mengakses suatu nilai. Mojo menerapkan aturan mutable argument exclusivity, yaitu fungsi yang menerima mutable reference tidak dapat menerima reference lain terhadap nilai yang sama pada saat yang sama. Aturan ini membantu mencegah perubahan data yang saling bertentangan akibat beberapa akses terhadap nilai yang sama.

## Technical Summary
Tidak ada

## Spesifications
Tidak ada

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Rust | Memiliki konsep ownership dan borrowing untuk mengatur kepemilikan serta akses terhadap nilai |
| C++ | Memiliki konsep pemindahan nilai melalui move semantics dan pengelolaan objek selama masa hidupnya |
| Python | Menggunakan model reference dan garbage collection, sehingga pendekatan pengelolaan nilainya berbeda dari Mojo |
| Mojo Standard Library | Tipe seperti List, Dict, dan String mengikuti aturan ownership dan kemampuan copy masing-masing |
| Compiler Mojo | Menganalisis penggunaan variabel, reference, dan transfer untuk mendeteksi kesalahan sebelum program dijalankan |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation
https://mojolang.org/
