---
date: 2026-12-28T19:15:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"
sorts: 7
terms: "Tour of Mojo (Strings) - Mojo"
owner: Saiful Ali
description: "Pembahasan penggunaan string untuk menyimpan, mengolah, menggabungkan, dan menampilkan teks dalam Mojo"
---

## General
Strings membahas cara menyimpan dan mengolah data berupa teks dalam Mojo. Tipe string di Mojo merupakan bagian dari standard library yang dibangun menggunakan konsep struct. Mojo menggunakan format UTF-8 untuk menyimpan teks, sehingga pengukuran dan pengaksesan karakter dapat dilakukan berdasarkan byte maupun Unicode codepoint. Materi ini mencakup penggunaan string literal, karakter khusus atau escape sequences, serta template string yang memungkinkan pengguna memasukkan ekspresi langsung ke dalam teks. Selain itu, pengguna mempelajari cara mencari teks, mengambil bagian tertentu melalui slicing, memisahkan teks menggunakan split(), menghapus spasi menggunakan strip(), menggabungkan teks menggunakan join(), dan mengubah angka menjadi bentuk teks. Subbab ini juga memperkenalkan StringSpan, yaitu tampilan teks yang tidak membuat salinan dari teks aslinya.

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| String | Tipe data untuk merepresentasikan teks |
| StringLiteral | Nilai teks yang ditulis langsung dalam kode |
| Concatenation | Proses menggabungkan beberapa teks |
| Template String  | String yang dapat menyisipkan nilai atau ekspresi |
| Indexing | Teknik mengambil karakter berdasarkan posisi |
| Length | Jumlah elemen atau panjang string |
| Unicode | Standar representasi karakter dari berbagai bahasa |
| UTF-8 | Sistem pengkodean karakter Unicode yang menggunakan satu hingga empat byte |

## Example

### Code Snipet 1
```
def main():
    var message: String = "Welcome to Mojo"
    print(message)
```
### Code Snipet 2
```
def main():
    var first = "Hello"
    var second = "Mojo"

    var hasil = first + " " + second
    
    print(hasil)
```
### Code Snipet 3
```
def main():
    var name = "Ali"
    var semester = 3
    
    print(t"Student: {name}")
    print(t"Semeter: {semester}")
```
### Code Snipet 4
```
def main():
    var text = "Programming"
    var length = len(text)
    
    print(length)
```
### Code Snipet 5
```
def main():
    var language = "Mojo"
    
    print(language[0])
    print(language[1])
    print(language[2])
    print(language[3])
```

## Security and Privacy
String dapat digunakan untuk menyimpan informasi yang bersifat pribadi, seperti nama, alamat, dan informasi akun. Oleh karena itu, pengembang perlu memperhatikan jenis data teks yang diproses dan tidak menampilkan informasi sensitif secara sembarangan.

## Technical Summary
Tidak ada

## Spesifications
Tidak ada

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Python | Memiliki tipe str untuk mengelola teks dan dapat beriteraksi dengan Mojo |
| Unicode | Menjadi standar representasi karakter yang digunakan dalam pengolahan teks |
| UTF-8 | Digunakan untuk merepresentasikan karakter Unicode dalam bentuk byte |
| C/C++ | Memiliki konsep pengolahan string, meskipun representasi dan pengolahannya berbeda |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation
https://mojolang.org/
