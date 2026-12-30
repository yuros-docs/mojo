---
date: 2026-12-28T22:50:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"
sorts: 10
terms: "Tour of Mojo (errors) - Mojo"
owner: Saiful Ali
description: "Pembahasan mekanisme penanganan kesalahan dlam Mojo untuk mengelola kondisi yang menyebabkan proses program tidak dapat berjalan sesuai harapan"
---

## General
Errors membahas cara mengenali, menghasilkan, dan menangani kesalahan dalam program Mojo. Dalam Mojo, kesalahan direpresentasikan sebagai nilai yang menjadi bagian dari hasil fungsi, bukan hanya melalui mekanisme penghentian dan pembongkaran tumpukan pemanggilan seperti pada beberapa bahasa lain. Pengguna mempelajari cara memunculkan kesalahan menggunakan raise, menyatakan bahwa suatu fungsi dapat menghasilkan kesalahan melalui raises, serta menangani kesalahan menggunakan try, except, else, dan finally. Selain itu,  membahas pembuatan tipe kesalahan khusus, penggunaan enum atau union untuk mewakili beberapa jenis kesalahan, serta penggunaan tipe Never untuk fungsi yang tidak menghasilkan nilai normal karena selalu mengalami kesalahan atau tidak pernah mengembalikan hasil.

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| Error | Kondisi kesalahn yang terjadi selama program berjalan |
| Error Handling | Proses mengelola kesalahan agar program dapat memberikan respons yang sesuai |
| raise | Pernyataan untuk menghasilkan atau melaporkan error |
| raises | Penanda pada deklarasi fungsi yang menunjukkan bahwa fungsi dapat menghasilkan error |
| Error() | Digunakan untuk membuat error dengan pesan tertentu |
| try | Blok yang berisi instruksi yang berpotensi menghasilkan error |
| except | Blok untuk menangani error yang terjadi di dalam try |
| else | Blok yang dijalankan ketika try berhasil tanpa error |
| finally | Blok yang selalu dijalankan seteah proses tryu, baik berhasil maupun gagal |
| Optional | Tipe yang digunakan untuk merepresentasika nilai yang mungkin teredia atau kosong |

## Example

### Code Snipet 1
```
def check_stock(stock: Int, requested: Int) raises -> Int:
    if requested > stock:
        raise Error("Stock is insufficient")
    return stock - requested

def main() raises:
    print(check_stock(20,25))
```
### Code Snipet 2
```
def divide_number(number: Int, divisor: Int) raises -> Int:
    if divisor == 0:
        raise Error("Divisor by zero is not allowed")

        return number // divisor

def main():
    try:
        var result = divide_number(20, 0)
        print(result)
    except e:
        print(t"Calculation failed: {e}"]
```
### Code Snipet 3
```
def validate_age(age: Int) raises -> Int:
    if age < 0:
        raise Error("Age cannot be negative")

    return age

def main():
    try:
        var valid_age = validate_age(19)
    except e:
        print(t"Invalid input: {e}"]
    else:
        print(t"Valid input: {valid-age}"]
```
### Code Snipet 4
```
def check_balance(balance: Int, withdrawal: Int) raises -> Int:
    if withdrawal > balance:
        raise Error("Insufficient balance")

    return balamce - withdrawal

def main():
    try:
        var remaining = check_balance(100, 40)

        print(t"Remaining balance: {remaining}")
    except e:
        print(t"Transaction failed: {e}")
    finally:
        print(t"Transaction process completed")
```
### Code Snipet 5
```
def get_room_capacity(room_number: Int) -> Opsional[Int]:
    if room_number == 1:
        return 30

    return None

def main():
    var capacity = get_room_capacity(2)

    if capacity is not None:
        print(t"Room capacity: {capacity.value()}")
    else:
        print("Room information is unavailable")
```

## Security and Privacy
Dengan menggunakan try dan except, program dapat menangani kesalahan tanpa harus langsung menghentikan seluruh proses. Hal ini dapat membantu mengurangi risiko proses aplikasi berjalan dalam kondisi yang tidak seuai dan error harus dikelola dengan hati-hati.

## Technical Summary
Mojo merepresentasikan error sebagai nilai alternatif dari hasil fungsi, raise digunakan untuk menghasilkan error, raises menandai fungsi yang dapat menghasilkan error. Penanganan error dilakukan dengan try dan except, else dan finally dapat digunakan untuk mengatur alur setelah blok try. Mojo mendukung tipe error khusus menggunakan tipe data seperti struct, enum, dan union.

## Spesifications
Tidak ada

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Python | Memiliki mekanisme penanganan kesalahan menggunakan raise, try, dan except, dengan aturan serta sintaks yang berbeda pada beberapa bagian |
| C++ | Memiliki konsep exception handling melalui throw, try, dan catch |
| Java | Menggunakan mekanisme exception untuk melaporkan dan menangani kesalahan selama program berjalan |
| Mojo Standard Library | Menyediakan tipe Error dan Optional untuk mendukung pelaporan serta pengelolaan kondisi kegagalan atau nilai yang tidak tersedia |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation
https://mojolang.org/
