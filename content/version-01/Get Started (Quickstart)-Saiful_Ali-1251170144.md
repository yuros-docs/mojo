---
date: 2026-12-27T17:30:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"  
sorts: 1
terms: "Get Started (Quickstart) - Mojo"
owner: Saiful Ali
description: "Penjelasan dasar bahasa pemrograman Mojo melalui pembuatan program Temperature Analyzer"
---

## General
Quickstart adalah tahap awal untuk mengenal bahasa pemrograman mojo. Pada bagian ini, ditampilkan cara untuk membuat program sederhana, menjalankannya melalui terminal, menggunakan variabel, menyimpan data, melakukan perhitungan, dan menampilkan hasil program. Mojo menggubakan fungsi main() sebagai titik awal ketika program dijalankan. Selain itu, pengguna juga nantinya akan mempelajari cara membuat fungsi untuk menghitung rata-rata suhu, menggunakan kondisi untuk mengelompokkan hasil, dan menangani kesalahan apabila data yang diproses kosong.

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| Main Function | Fungsi main() menjadi titik awal ketika program Mojo dijalankan |
| Variable | Variabel dideklarasikan menggunakan kata kunci var |
| Data Types | Mojo menyediakan tipe data seperti int, Float64, dan string |
| List | Digunakan untuk menyimpan kumpulan angka desimal |
| Loop | Perulangan for digunakan untuk memproses setiap elemen dalam koleksi |
| Function | Fungsi dibuat menggunakan def dan dapat menerima parameter serta mengembalikan nilai |
| Conditional | Percabangan if, elif, dan else digunakan untuk menentukan tindakan berdasarkan kondisi |
| Error Handling | Digunakan untuk menangani kesalahan ketika program dijalankan |

## Example

### Code Snipet 1
```
def main():
    print("Hello Ali")
```
### Code Snipet 2
```
def main():
    var temperature: Float64 = 28.5
    print(temperature)
```
### Code Snipet 3
```
def main():
    var temperatures: List[Float64] = [25.5, 27.0, 29.5]

    for temperature in temperatures:
        print(temperature)
```
### Code Snipet 4
```
def calculate_average(data: List[Float64]) -> Float64:
    var total: Float64 = 0.0

    for value in data:
        total += value

    return total / Float64(len(data))

def main():
    var temperature: List[Float64] = [25.0, 27.0, 29.0]

    var average = calculate_average(temperatures)
    print(average)
```
### Code Snipet 5
```
def calculate_average(data: List[Float64]) raises -> Float64:
    if len(data) == 0
        raise Error("Temperature data kosong")
        
    var total: Float64 = 0.0

    for value in data:
        total += value

    return total / Float64(len(data))

def main():
    var temperature: List[Float64] = [25.0, 27.0, 29.0]

    try:
        var average = calculate_average(temperatures)

        if average >= 28.0:
            print("Temperature tinggi")
        elif average >= 25.0:
            print("Temperature normal")
        else:
            print("Temperature rendah")
    except e:
        print("Error:", e)
```

## Security and Privacy
Materi quickstart berfokus pada pengenalan sintaks, pengolahan data, dan penanganan kesalahan. Tidak membahas keamanan atau privasi khusus, namun mekanisme error handling dapat membantu program menghadapi kondisi masukan yang tidak sesuai sehingga kesalahan dapat bisa teratasi.

## Technical Summary
Tidak ada

## Spesifications
Tidak ada

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Phyton | Mojo dapat berinteraksi dengan ekosistem phyton dan menggunakan pustaka yang tersedia di dalamnya |
| NumPy | Dapat digunakan untuk melakukan perhitungan numerik dan statistik, termasuk standar deviasi |
| Pixi | Dapat digunakan untuk mengelola lingkungan dan dependensi proyek |
| uv | Alternatif pengelola paket yang dapat digunakan untuk memasang dependensi phyton |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation
https://mojolang.org/
