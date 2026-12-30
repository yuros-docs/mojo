---
date: 2026-12-28T00:15:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"
sorts: 14
terms: "Value Ownership (Introdustion to Ownership) - Mojo"
owner: Saiful Ali
description: "Pengenalan sistem value ownership dalam Mojo, termasuk konsep kepemilikan nilai, keamanan memori, reference, proses penyalinan, pemindahan nilai, dan masa hidup data"
---

## General
Introduction to Ownership memberikan penjelasan dasar mengenai konsep kepemilikan nilai dalam Mojo dan alasan sistem tersebut digunakan. Ownership dirancang untuk membantu compiler mendeteksi kesalahan pengelolaan memori sebelum program dijalankan. Dalam konsep ini, variabel merupakan lokasi memori bernama yang menyimpan suatu nilai, sedangkan referensi merupakan nama lain yang memberikan akses terhadap nilai yang dimiliki oleh bagian program lain. Referensi dapat memberikan akses secara immutable atau mutable, bergantung pada apakah nilai hanya boleh dibaca atau juga dapat diubah. Pembahasan ini juga menjelaskan hubungan antara kepemilikan dan masa hidup nilai (lifetime), yaitu periode sejak nilai dibuat hingga terakhir kali digunakan. Dengan aturan kepemilikan yang jelas, Mojo dapat mengatur kapan suatu nilai perlu dipertahankan dan kapan nilai tersebut dapat dihancurkan secara otomatis.

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| Value | Nilai atau data yang disimpan dalam suatu variabel |
| Variable | Lokasi penyimpanan bernama yang memiliki tipe tertentu |
| Value Ownership | Sistem yang menentukan pihak yang memiliki dan mengelola suatu nilai |
| Unique Ownership | Aturan bahwa setiap nilai hanya mempunyai satu pemilik pada satu waktu |
| Memory Safety | Kondisi ketika penggunaan memori dilakukan sesuai aturan sehingga mengurangi kesalahan akses memori |
| Reference | Akses terhadap nilai yang dimiliki oleh pihak lain |
| Immutable Reference | Reference yang hanya memberikan akses untuk membaca nilai |
| Mutable Reference | Reference yang memungkinkan perubahan terhadap nilai |
| Lifetime | Masa hidup nilai sejak inisialisasi sampai penggunaan terakhirnya |
| ASAP Destruction | Prinsip penghancuran nilai setelah nilai mencapai penggunaan terakhirnya |
| Lifetime Extension | Perpanjangan masa hidup nilai ketika masih terdapat reference yang digunakan |
| Copy Semantics | Mekanisme penyalinan nilai menjadi instance terpisah |
| Transfer | Pemindahan kepemilikan nilai menggunakan simbol ^ |
| Inilization | Proses memberikan nilai pada variabel agar dapat digunakan |
| Unsafe Code | Kode yang menggunakan operasi tingkat rendah sehingga pengembang perlu memastikan keamanan memorinya sendiri |

## Example

### Code Snipet 1
```
def main():
    var first_value = 7
    var second_value = 7 
    
    second_value += 3

    print(first_value)
    print(second_value)
```
### Code Snipet 2
```
def display_inventory(items: List [String]):
    print(items)

def main():
    var inventory: List [String] = ["keyboard", "mouse", "monitor"]

    display_inventory (inventory)

    print(inventory)
```
### Code Snipet 3
```
def update_inventory(mut items: List [String]):
    items.append("printer")

def main():
    var inventory: List [String] ["keyboard", "mouse"]

    update_inventory (inventory)

    print(inventory)
```
### Code Snipet 4
```
def main():
    var temporary_data = [15, 25, 35]

    print(temporary_data)

    var final_result = 100

    print(final_result)
```
### Code Snipet 5
```
def main():
    var original_list: List [String] ["draft", "review"]

    var active_list = original_list^

    original_list = ["new document"]

    print(active_list)
    print(original_list)
```

## Security and Privacy
Dengan aturan kepemilikan tunggal, pengelolaan masa hidup nilai, serta pembatasan akses melalui reference, Mojo membantu mengurangi risiko kesalahan memori seperti penggunaan nilai yang sudah tidak valid. Compiler juga menganalisis apakah suatu variabel masih memiliki nilai sebelum digunakan. Jika variabel sudah memindahkan kepemilikannya dan belum diinisialisasi kembali, penggunaan variabel tersebut dapat menghasilkan kesalahan pada waktu kompilasi. Mekanisme ini membantu mencegah penggunaan nilai yang tidak lagi tersedia.

## Technical Summary
Tidak ada

## Spesifications
Tidak ada

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Rust | Memiliki sistem ownership dan borrowing yang berkaitan dengan pengaturan kepemilikan serta akses terhadap nilai |
| C++ | Memiliki konsep value semantics, reference, dan move semantics yang dapat dibandingkan dengan mekanisme copy dan transfer pada Mojo |
| Python | Menggunakan reference terhadap objek dan garbage collection, sehingga pendekatan pengelolaan memori berbeda dari sistem ownership Mojo |
| Mojo Compiler | Menganalisis tipe, kepemilikan, dan masa hidup nilai untuk mendeteksi sejumlah kesalahan sebelum program dijalankan |
| Mojo Structs | Setiap instance struct dapat memiliki field yang menyimpan nilai lain dan mengikuti aturan ownership |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation
https://mojolang.org/
