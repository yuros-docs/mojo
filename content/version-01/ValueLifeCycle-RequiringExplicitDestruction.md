---
date: 2026-12-24T09:00:00+07:00
title: membutuhkan penghancuran eksplisit
group: value lifecycle
sorts: 23
terms: programming
owner: nayla dwi maharani 
description: tipe yang nilainya wajib dihancurkan secara sengaja
--- 

## General
Biasanya Mojo otomatis menghancurkan nilai setelah pemakaian terakhirnya. Penghancuran eksplisit memungkinkan sebuah tipe keluar dari perilaku itu dan mewajibkan nilainya dihancurkan secara sengaja. Tipe semacam ini disebut tipe yang dihancurkan secara eksplisit, kadang disebut linear type. Untuk mewajibkannya, keluarkan tipe dari Deinitable dengan menambahkan not Deinitable ke daftar kesesuaian. Kodingan: lihat code snippet 1 di bagian Example.
Sediakan method deinitializer bernama yang memakai konvensi argumen deinit self. Nilai yang wajib dihancurkan eksplisit harus dikonsumsi oleh deinitializer bernama atau dialihkan keluar dari scope. Jika tidak, compiler melaporkan error.

**Kapan memakai penghancuran eksplisit**  
Pilih penghancuran eksplisit jika pembersihan harus dikendalikan dalam kode. Kasus umum:
Pembersihan bisa gagal dan butuh penanganan error. Ada beberapa jalur pembersihan. Urutan operasi pembersihan penting. Pembersihan mahal dan harus disengaja.  
Contoh:
Kodingan: lihat code snippet 2 di bagian Example.

**Deinitializer yang bisa raise**  
__deinit__() tidak boleh raise; compiler menolak kata kunci raises padanya. Deinitializer bernama boleh raise, sehingga kegagalan pembersihan bisa dilaporkan ke pemanggil. Karena deinit self mengonsumsi nilai saat dipanggil, binding-nya sudah terpakai baik pemanggilan berhasil maupun raise. Pemanggil tidak bisa memanggil deinitializer lain pada instans yang sama. Jika tipe memiliki field yang harus dihancurkan eksplisit, deinitializer harus membereskannya sebelum raise. Field yang bisa dihancurkan implisit dibersihkan saat unwinding.

**Pesan error kustom**  
Tambahkan pesan pada penolakan dengan else agar diagnostik compiler lebih jelas. Kodingan: lihat code snippet 3 di bagian Example. Buat pesan yang bisa ditindaklanjuti dan ikuti praktik baik Mojo: call dengan huruf kecil, nama method dan fungsi dalam tanda kutip tunggal, sertakan tanda kurung, dan tanpa titik di akhir.

**Kode berparameter dan penghancuran eksplisit**  
Kode berparameter dengan constraint luas seperti AnyType dan Movable bisa menerima nilai yang dihancurkan implisit maupun eksplisit. Namun kode itu tidak bisa menghancurkan nilai yang butuh penghancuran eksplisit kecuali dalam kondisi tertentu.
Pola-pola utamanya:
Kodingan: lihat code snippet 4 di bagian Example.

**Tipe contoh**  
Contoh berikut memakai dua tipe: Dasar dihancurkan secara implisit, sedangkan Penghitung wajib dihancurkan eksplisit.
Kodingan: lihat code snippet 5 di bagian Example.

**Pass-through parametrik**  
Fungsi pass-through berparameter tidak perlu tahu model penghancuran nilainya. Pemanggil tetap bertanggung jawab mengakhiri lifetime. Kodingan: lihat code snippet 6 di bagian Example.Karena fungsi tidak mempertahankan kepemilikan, ia tidak perlu tahu cara menghancurkannya. Kodingan: lihat code snippet 7 di bagian Example.

**Konsumsi parametrik: Movable**  
Berikan deinitializer ke fungsi berparameter agar ia tahu cara mengonsumsi nilai Movable apa pun. Pemanggil bisa mengalihkan nilai atau salinannya dengan yakin bahwa nilai itu tidak akan ditelantarkan. Kodingan: lihat code snippet 8 di bagian Example.  
Setiap tipe yang dihancurkan eksplisit memiliki kumpulan method deinitializer yang tidak diketahui, sehingga kode parametrik tidak bisa mengantisipasinya. Lambda membantu meneruskan deinitializer khusus tipe ke fungsi konsumen.
Contoh untuk nilai Penghitung:
Kodingan: lihat code snippet 9 di bagian Example.

**Konsumsi parametrik: Deinitable**  
Setiap tipe Deinitable memiliki __deinit__(), baik yang Anda tulis maupun yang disintesis Mojo. Karena namanya selalu sama, satu lambda generik, pemakai_implisit, bisa mengonsumsi semuanya. Kodingan: lihat code snippet 10 di bagian Example.  
Contoh untuk nilai Dasar:
Kodingan: lihat code snippet 11 di bagian Example.

**Terkait**  
Penghancuran nilai otomatis
AnyType: trait dasar semua tipe
Deinitable: trait untuk tipe yang bisa dideinisialisasi otomatis

## Attribute
| Istilah | Keterangan |
|:---|:---|
| `__deinit__()` | Deinitializer yang dipanggil saat nilai dihancurkan |
| `ASAP` | Nilai dihancurkan segera setelah pemakaian terakhir |
| `deinit self` | Konvensi argumen untuk deinitializer |
| `Origin` | Menjaga pemilik tetap hidup selama pointer dipakai |
| `_` | Discard pattern untuk memperpanjang lifetime |

## Example
**Example 1: Tipe dengan deinitializer bernama**  
**Contoh utama**
```mojo
@fieldwise_init
struct Contoh(not Deinitable else "call 'bersihkan()'"):
    def bersihkan(deinit self):
        # lakukan pembersihan
        pass

def main():
    var benda = Contoh()
    # pakai benda
    benda^.bersihkan()

```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(not Deinitable else "call 'kembalikan()'"):
    var judul: Int

    def kembalikan(deinit self):
        print("Buku selesai", self.judul)

def main():
    var novel = Buku(5)
    novel^.kembalikan()

```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(not Deinitable else "call 'parkir()'"):
    var merek: Int

    def parkir(deinit self):
        print("Mobil selesai", self.merek)

def main():
    var sedan = Mobil(12)
    sedan^.parkir()

```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(not Deinitable else "call 'kirim()'"):
    var label: Int

    def kirim(deinit self):
        print("Produk selesai", self.label)

def main():
    var barang = Produk(20)
    barang^.kirim()

```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(not Deinitable else "call 'pulangkan()'"):
    var julukan: Int

    def pulangkan(deinit self):
        print("Pemain selesai", self.julukan)

def main():
    var kiper = Pemain(33)
    kiper^.pulangkan()

```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(not Deinitable else "call 'arsipkan()'"):
    var sebutan: Int

    def arsipkan(deinit self):
        print("Kota selesai", self.sebutan)

def main():
    var ibukota = Kota(47)
    ibukota^.arsipkan()

```

**Example 2: Beberapa jalur dan urutan pembersihan**  
**Contoh utama**
```mojo
# Beberapa jalur pembersihan
@fieldwise_init
struct Transaksi(not Deinitable else "call 'simpan()' or 'batalkan()'"):
    def simpan(deinit self) raises:  # Bisa menangani error
        # ...
        pass

    def batalkan(deinit self):
        # ...
        pass

# Urutan penting
struct PenjagaKunci(not Deinitable else "call 'buka()' to release the lock"):
    # Harus dipanggil untuk melepas kunci sebelum operasi lain
    def buka(deinit self):
        # ...
        pass

```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(not Deinitable else "call 'simpan()' or 'batalkan()'"):
    var judul: Int

    def simpan(deinit self) raises:
        if self.judul < 0:
            raise Error("nilai tidak sah")
        print("Buku disimpan")

    def batalkan(deinit self):
        print("Buku dibatalkan")

def main() raises:
    var novel = Buku(5)
    novel^.simpan()
    var salinan = Buku(0)
    salinan^.batalkan()

```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(not Deinitable else "call 'simpan()' or 'batalkan()'"):
    var merek: Int

    def simpan(deinit self) raises:
        if self.merek < 0:
            raise Error("nilai tidak sah")
        print("Mobil disimpan")

    def batalkan(deinit self):
        print("Mobil dibatalkan")

def main() raises:
    var sedan = Mobil(12)
    sedan^.simpan()
    var kembaran = Mobil(0)
    kembaran^.batalkan()

```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(not Deinitable else "call 'simpan()' or 'batalkan()'"):
    var label: Int

    def simpan(deinit self) raises:
        if self.label < 0:
            raise Error("nilai tidak sah")
        print("Produk disimpan")

    def batalkan(deinit self):
        print("Produk dibatalkan")

def main() raises:
    var barang = Produk(20)
    barang^.simpan()
    var tiruan = Produk(0)
    tiruan^.batalkan()

```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(not Deinitable else "call 'simpan()' or 'batalkan()'"):
    var julukan: Int

    def simpan(deinit self) raises:
        if self.julukan < 0:
            raise Error("nilai tidak sah")
        print("Pemain disimpan")

    def batalkan(deinit self):
        print("Pemain dibatalkan")

def main() raises:
    var kiper = Pemain(33)
    kiper^.simpan()
    var cadangan = Pemain(0)
    cadangan^.batalkan()

```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(not Deinitable else "call 'simpan()' or 'batalkan()'"):
    var sebutan: Int

    def simpan(deinit self) raises:
        if self.sebutan < 0:
            raise Error("nilai tidak sah")
        print("Kota disimpan")

    def batalkan(deinit self):
        print("Kota dibatalkan")

def main() raises:
    var ibukota = Kota(47)
    ibukota^.simpan()
    var kembar = Kota(0)
    kembar^.batalkan()

```

**Example 3: Pesan error kustom**  
**Contoh utama**
```mojo
struct PegangBerkas(
    not Deinitable else "call 'simpan_dan_tutup()' or 'buang()'"
):
    def simpan_dan_tutup(deinit self) raises:
        pass

    def buang(deinit self):
        pass

```

**code snippet 1**
```mojo
struct Buku(
    not Deinitable else "call 'kembalikan()' or 'buang()'"
):
    def __init__(out self):
        pass

    def kembalikan(deinit self):
        print("kembalikan berhasil")

    def buang(deinit self):
        print("dibuang")

def main():
    var novel = Buku()
    novel^.kembalikan()
    var salinan = Buku()
    salinan^.buang()

```

**code snippet 2**
```mojo
struct Mobil(
    not Deinitable else "call 'parkir()' or 'buang()'"
):
    def __init__(out self):
        pass

    def parkir(deinit self):
        print("parkir berhasil")

    def buang(deinit self):
        print("dibuang")

def main():
    var sedan = Mobil()
    sedan^.parkir()
    var kembaran = Mobil()
    kembaran^.buang()

```

**code snippet 3**
```mojo
struct Produk(
    not Deinitable else "call 'kirim()' or 'buang()'"
):
    def __init__(out self):
        pass

    def kirim(deinit self):
        print("kirim berhasil")

    def buang(deinit self):
        print("dibuang")

def main():
    var barang = Produk()
    barang^.kirim()
    var tiruan = Produk()
    tiruan^.buang()

```

**code snippet 4**
```mojo
struct Pemain(
    not Deinitable else "call 'pulangkan()' or 'buang()'"
):
    def __init__(out self):
        pass

    def pulangkan(deinit self):
        print("pulangkan berhasil")

    def buang(deinit self):
        print("dibuang")

def main():
    var kiper = Pemain()
    kiper^.pulangkan()
    var cadangan = Pemain()
    cadangan^.buang()

```

**code snippet 5**
```mojo
struct Kota(
    not Deinitable else "call 'arsipkan()' or 'buang()'"
):
    def __init__(out self):
        pass

    def arsipkan(deinit self):
        print("arsipkan berhasil")

    def buang(deinit self):
        print("dibuang")

def main():
    var ibukota = Kota()
    ibukota^.arsipkan()
    var kembar = Kota()
    kembar^.buang()

```

**Example 4: Pola utama dalam kode berparameter**  
**Contoh utama**
```mojo
# Error jika T wajib dihancurkan eksplisit
def fungsi_pemilik[T: AnyType](var nilai: T):
    pass  # Error: nilai ditelantarkan di sini

# Batasi T ke Deinitable jika penghancuran implisit boleh
def fungsi_deinitable[T: Deinitable](var nilai: T):
    pass  # nilai.__deinit__() dipanggil otomatis

# Kembalikan nilai agar pemanggil tetap bertanggung jawab
def fungsi_terus[T: Movable](var nilai: T) -> T:
    return nilai^

# Terima deinitializer agar fungsi bisa menghancurkan nilai
def fungsi_konsumsi[
    T: Movable, //, Bersih: def(var T)
](var nilai: T, konsumsi: Bersih):
    konsumsi(nilai^)  # deinisialisasi di sini

```

**code snippet 1**
```mojo
# Versi AnyType tanpa konsumsi tidak disertakan karena sengaja error
@fieldwise_init
struct Buku(not Deinitable else "call 'kembalikan()'"):
    var judul: Int

    def kembalikan(deinit self):
        print("Buku selesai", self.judul)

def telan[T: Deinitable](var nilai: T):
    pass

def teruskan[T: Movable](var nilai: T) -> T:
    return nilai^

def habiskan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

def main():
    telan(String("Laskar"))
    var novel = teruskan(Buku(5))
    habiskan(novel^, lambda (var x: Buku): x^.kembalikan())

```

**code snippet 2**
```mojo
# Versi AnyType tanpa konsumsi tidak disertakan karena sengaja error
@fieldwise_init
struct Mobil(not Deinitable else "call 'parkir()'"):
    var merek: Int

    def parkir(deinit self):
        print("Mobil selesai", self.merek)

def telan[T: Deinitable](var nilai: T):
    pass

def teruskan[T: Movable](var nilai: T) -> T:
    return nilai^

def habiskan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

def main():
    telan(String("Toyota"))
    var sedan = teruskan(Mobil(12))
    habiskan(sedan^, lambda (var x: Mobil): x^.parkir())

```

**code snippet 3**
```mojo
# Versi AnyType tanpa konsumsi tidak disertakan karena sengaja error
@fieldwise_init
struct Produk(not Deinitable else "call 'kirim()'"):
    var label: Int

    def kirim(deinit self):
        print("Produk selesai", self.label)

def telan[T: Deinitable](var nilai: T):
    pass

def teruskan[T: Movable](var nilai: T) -> T:
    return nilai^

def habiskan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

def main():
    telan(String("Kopi"))
    var barang = teruskan(Produk(20))
    habiskan(barang^, lambda (var x: Produk): x^.kirim())

```

**code snippet 4**
```mojo
# Versi AnyType tanpa konsumsi tidak disertakan karena sengaja error
@fieldwise_init
struct Pemain(not Deinitable else "call 'pulangkan()'"):
    var julukan: Int

    def pulangkan(deinit self):
        print("Pemain selesai", self.julukan)

def telan[T: Deinitable](var nilai: T):
    pass

def teruskan[T: Movable](var nilai: T) -> T:
    return nilai^

def habiskan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

def main():
    telan(String("Andi"))
    var kiper = teruskan(Pemain(33))
    habiskan(kiper^, lambda (var x: Pemain): x^.pulangkan())

```

**code snippet 5**
```mojo
# Versi AnyType tanpa konsumsi tidak disertakan karena sengaja error
@fieldwise_init
struct Kota(not Deinitable else "call 'arsipkan()'"):
    var sebutan: Int

    def arsipkan(deinit self):
        print("Kota selesai", self.sebutan)

def telan[T: Deinitable](var nilai: T):
    pass

def teruskan[T: Movable](var nilai: T) -> T:
    return nilai^

def habiskan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

def main():
    telan(String("Bogor"))
    var ibukota = teruskan(Kota(47))
    habiskan(ibukota^, lambda (var x: Kota): x^.arsipkan())

```

**Example 5: Tipe contoh: implisit dan eksplisit**  
**Contoh utama**
```mojo
from std.memory import Allocation, Layout, alloc, dealloc
@fieldwise_init
struct Dasar(Movable):
    var teks: String

    def __deinit__(deinit self):
        print(t"Menghancurkan Dasar: {self.teks}")

struct Penghitung(
    Movable, not Deinitable else "call 'hancurkan()' to free the counters"
):
    var hitungan: Allocation[Int64]

    def __init__(out self, ember: Int):
        self.hitungan = alloc(Layout[Int64](length=ember))
        self.hitungan.unsafe_span().fill(0)

    def catat(mut self, ember: Int):
        self.hitungan.unsafe_span()[ember] += 1

    def hancurkan(deinit self):
        print(t"Menghancurkan Penghitung: {self.hitungan.unsafe_span()}")
        dealloc(self.hitungan^)

```

**code snippet 1**
```mojo
from std.memory import Allocation, Layout, alloc, dealloc

struct Buku(Movable, not Deinitable else "call 'kembalikan()'"):
    var judul: Allocation[Int64]

    def __init__(out self, jumlah: Int):
        self.judul = alloc(Layout[Int64](length=jumlah))
        self.judul.unsafe_span().fill(0)

    def kembalikan(deinit self):
        print(self.judul.unsafe_span())
        dealloc(self.judul^)

def main():
    var novel = Buku(3)
    novel.judul.unsafe_span()[1] = 5
    novel^.kembalikan()

```

**code snippet 2**
```mojo
from std.memory import Allocation, Layout, alloc, dealloc

struct Mobil(Movable, not Deinitable else "call 'parkir()'"):
    var merek: Allocation[Int64]

    def __init__(out self, jumlah: Int):
        self.merek = alloc(Layout[Int64](length=jumlah))
        self.merek.unsafe_span().fill(0)

    def parkir(deinit self):
        print(self.merek.unsafe_span())
        dealloc(self.merek^)

def main():
    var sedan = Mobil(3)
    sedan.merek.unsafe_span()[1] = 12
    sedan^.parkir()

```

**code snippet 3**
```mojo
from std.memory import Allocation, Layout, alloc, dealloc

struct Produk(Movable, not Deinitable else "call 'kirim()'"):
    var label: Allocation[Int64]

    def __init__(out self, jumlah: Int):
        self.label = alloc(Layout[Int64](length=jumlah))
        self.label.unsafe_span().fill(0)

    def kirim(deinit self):
        print(self.label.unsafe_span())
        dealloc(self.label^)

def main():
    var barang = Produk(3)
    barang.label.unsafe_span()[1] = 20
    barang^.kirim()

```

**code snippet 4**
```mojo
from std.memory import Allocation, Layout, alloc, dealloc

struct Pemain(Movable, not Deinitable else "call 'pulangkan()'"):
    var julukan: Allocation[Int64]

    def __init__(out self, jumlah: Int):
        self.julukan = alloc(Layout[Int64](length=jumlah))
        self.julukan.unsafe_span().fill(0)

    def pulangkan(deinit self):
        print(self.julukan.unsafe_span())
        dealloc(self.julukan^)

def main():
    var kiper = Pemain(3)
    kiper.julukan.unsafe_span()[1] = 33
    kiper^.pulangkan()

```

**code snippet 5**
```mojo
from std.memory import Allocation, Layout, alloc, dealloc

struct Kota(Movable, not Deinitable else "call 'arsipkan()'"):
    var sebutan: Allocation[Int64]

    def __init__(out self, jumlah: Int):
        self.sebutan = alloc(Layout[Int64](length=jumlah))
        self.sebutan.unsafe_span().fill(0)

    def arsipkan(deinit self):
        print(self.sebutan.unsafe_span())
        dealloc(self.sebutan^)

def main():
    var ibukota = Kota(3)
    ibukota.sebutan.unsafe_span()[1] = 47
    ibukota^.arsipkan()

```

**Example 6: Fungsi pass-through**  
**Contoh utama**
```mojo
def lewatkan[T: Movable](var nilai: T) -> T:
    # kerjakan sesuatu dengan nilai
    return nilai^

```

**code snippet 1**
```mojo
def kembalikan[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var novel = String("Laskar")
    novel = kembalikan(novel^)
    print(novel, kembalikan(5))

```

**code snippet 2**
```mojo
def parkir[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var sedan = String("Toyota")
    sedan = parkir(sedan^)
    print(sedan, parkir(12))

```

**code snippet 3**
```mojo
def kirim[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var barang = String("Kopi")
    barang = kirim(barang^)
    print(barang, kirim(20))

```

**code snippet 4**
```mojo
def pulangkan[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var kiper = String("Andi")
    kiper = pulangkan(kiper^)
    print(kiper, pulangkan(33))

```

**code snippet 5**
```mojo
def arsipkan[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var ibukota = String("Bogor")
    ibukota = arsipkan(ibukota^)
    print(ibukota, arsipkan(47))

```

**Example 7: Memakai pass-through**  
**Contoh utama**
```mojo
var hitung = Penghitung(3)
hitung.catat(2)
hitung = lewatkan(hitung^)
hitung^.hancurkan()  # Menghancurkan Penghitung: [0, 0, 1]

var dasar = Dasar("Halo")
_ = lewatkan(dasar^)  # Menghancurkan Dasar: Halo

```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(not Deinitable else "call 'kembalikan()'"):
    var judul: Int

    def kembalikan(deinit self):
        print("Buku selesai", self.judul)
@fieldwise_init
struct IsiBuku(Movable):
    var judul: String

    def __deinit__(deinit self):
        print(t"hapus {self.judul}")

def lewatkan[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var novel = Buku(5)
    novel = lewatkan(novel^)
    novel^.kembalikan()
    var salinan = IsiBuku("Laskar")
    _ = lewatkan(salinan^)

```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(not Deinitable else "call 'parkir()'"):
    var merek: Int

    def parkir(deinit self):
        print("Mobil selesai", self.merek)
@fieldwise_init
struct IsiMobil(Movable):
    var merek: String

    def __deinit__(deinit self):
        print(t"hapus {self.merek}")

def lewatkan[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var sedan = Mobil(12)
    sedan = lewatkan(sedan^)
    sedan^.parkir()
    var kembaran = IsiMobil("Toyota")
    _ = lewatkan(kembaran^)

```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(not Deinitable else "call 'kirim()'"):
    var label: Int

    def kirim(deinit self):
        print("Produk selesai", self.label)
@fieldwise_init
struct IsiProduk(Movable):
    var label: String

    def __deinit__(deinit self):
        print(t"hapus {self.label}")

def lewatkan[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var barang = Produk(20)
    barang = lewatkan(barang^)
    barang^.kirim()
    var tiruan = IsiProduk("Kopi")
    _ = lewatkan(tiruan^)

```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(not Deinitable else "call 'pulangkan()'"):
    var julukan: Int

    def pulangkan(deinit self):
        print("Pemain selesai", self.julukan)
@fieldwise_init
struct IsiPemain(Movable):
    var julukan: String

    def __deinit__(deinit self):
        print(t"hapus {self.julukan}")

def lewatkan[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var kiper = Pemain(33)
    kiper = lewatkan(kiper^)
    kiper^.pulangkan()
    var cadangan = IsiPemain("Andi")
    _ = lewatkan(cadangan^)

```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(not Deinitable else "call 'arsipkan()'"):
    var sebutan: Int

    def arsipkan(deinit self):
        print("Kota selesai", self.sebutan)
@fieldwise_init
struct IsiKota(Movable):
    var sebutan: String

    def __deinit__(deinit self):
        print(t"hapus {self.sebutan}")

def lewatkan[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var ibukota = Kota(47)
    ibukota = lewatkan(ibukota^)
    ibukota^.arsipkan()
    var kembar = IsiKota("Bogor")
    _ = lewatkan(kembar^)

```

**Example 8: Fungsi konsumen**  
**Contoh utama**
```mojo
def metode_konsumsi[
    T: Movable, //, Bersih: def(var T)
](var nilai: T, konsumsi: Bersih):
    print(t"Mengonsumsi: {reflect[T].name()}")
    konsumsi(nilai^)

```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(not Deinitable else "call 'kembalikan()'"):
    var judul: Int

    def kembalikan(deinit self):
        print("Buku selesai", self.judul)

def konsumen[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    print(t"Mengonsumsi: {reflect[T].base_name()}")
    c(nilai^)

def main():
    var novel = Buku(5)
    konsumen(novel^, lambda (var x: Buku): x^.kembalikan())

```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(not Deinitable else "call 'parkir()'"):
    var merek: Int

    def parkir(deinit self):
        print("Mobil selesai", self.merek)

def konsumen[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    print(t"Mengonsumsi: {reflect[T].base_name()}")
    c(nilai^)

def main():
    var sedan = Mobil(12)
    konsumen(sedan^, lambda (var x: Mobil): x^.parkir())

```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(not Deinitable else "call 'kirim()'"):
    var label: Int

    def kirim(deinit self):
        print("Produk selesai", self.label)

def konsumen[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    print(t"Mengonsumsi: {reflect[T].base_name()}")
    c(nilai^)

def main():
    var barang = Produk(20)
    konsumen(barang^, lambda (var x: Produk): x^.kirim())

```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(not Deinitable else "call 'pulangkan()'"):
    var julukan: Int

    def pulangkan(deinit self):
        print("Pemain selesai", self.julukan)

def konsumen[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    print(t"Mengonsumsi: {reflect[T].base_name()}")
    c(nilai^)

def main():
    var kiper = Pemain(33)
    konsumen(kiper^, lambda (var x: Pemain): x^.pulangkan())

```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(not Deinitable else "call 'arsipkan()'"):
    var sebutan: Int

    def arsipkan(deinit self):
        print("Kota selesai", self.sebutan)

def konsumen[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    print(t"Mengonsumsi: {reflect[T].base_name()}")
    c(nilai^)

def main():
    var ibukota = Kota(47)
    konsumen(ibukota^, lambda (var x: Kota): x^.arsipkan())

```

**Example 9: Konsumsi tipe eksplisit dengan lambda**  
**Contoh utama**
```mojo
var hitung = Penghitung(2)
hitung.catat(1)

comptime pemakai_hitung = lambda (var t: Penghitung): t^.hancurkan()
metode_konsumsi(hitung^, pemakai_hitung)

```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(not Deinitable else "call 'kembalikan()'"):
    var judul: Int

    def kembalikan(deinit self):
        print("Buku selesai", self.judul)

def konsumen[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

def main():
    var novel = Buku(5)
    comptime pemakai = lambda (var t: Buku): t^.kembalikan()
    konsumen(novel^, pemakai)

```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(not Deinitable else "call 'parkir()'"):
    var merek: Int

    def parkir(deinit self):
        print("Mobil selesai", self.merek)

def konsumen[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

def main():
    var sedan = Mobil(12)
    comptime pemakai = lambda (var t: Mobil): t^.parkir()
    konsumen(sedan^, pemakai)

```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(not Deinitable else "call 'kirim()'"):
    var label: Int

    def kirim(deinit self):
        print("Produk selesai", self.label)

def konsumen[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

def main():
    var barang = Produk(20)
    comptime pemakai = lambda (var t: Produk): t^.kirim()
    konsumen(barang^, pemakai)

```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(not Deinitable else "call 'pulangkan()'"):
    var julukan: Int

    def pulangkan(deinit self):
        print("Pemain selesai", self.julukan)

def konsumen[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

def main():
    var kiper = Pemain(33)
    comptime pemakai = lambda (var t: Pemain): t^.pulangkan()
    konsumen(kiper^, pemakai)

```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(not Deinitable else "call 'arsipkan()'"):
    var sebutan: Int

    def arsipkan(deinit self):
        print("Kota selesai", self.sebutan)

def konsumen[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

def main():
    var ibukota = Kota(47)
    comptime pemakai = lambda (var t: Kota): t^.arsipkan()
    konsumen(ibukota^, pemakai)

```

**Example 10: Lambda generik untuk tipe Deinitable**  
**Contoh utama**
```mojo
# Berlaku untuk semua tipe Deinitable
comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

```

**code snippet 1**
```mojo
def kembalikan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var novel = String("Laskar")
    kembalikan(novel^, pemakai_implisit[String])
    kembalikan(5, pemakai_implisit[Int])

```

**code snippet 2**
```mojo
def parkir[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var sedan = String("Toyota")
    parkir(sedan^, pemakai_implisit[String])
    parkir(12, pemakai_implisit[Int])

```

**code snippet 3**
```mojo
def kirim[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var barang = String("Kopi")
    kirim(barang^, pemakai_implisit[String])
    kirim(20, pemakai_implisit[Int])

```

**code snippet 4**
```mojo
def pulangkan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var kiper = String("Andi")
    pulangkan(kiper^, pemakai_implisit[String])
    pulangkan(33, pemakai_implisit[Int])

```

**code snippet 5**
```mojo
def arsipkan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var ibukota = String("Bogor")
    arsipkan(ibukota^, pemakai_implisit[String])
    arsipkan(47, pemakai_implisit[Int])

```

**Example 11: Konsumsi tipe Dasar**  
**Contoh utama**
```mojo
var dasar = Dasar("Dunia")
metode_konsumsi(dasar^, pemakai_implisit[Dasar])

```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(Movable):
    var judul: String

    def __deinit__(deinit self):
        print(t"hapus {self.judul}")

def kembalikan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var novel = Buku("Laskar")
    kembalikan(novel^, pemakai_implisit[Buku])

```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(Movable):
    var merek: String

    def __deinit__(deinit self):
        print(t"hapus {self.merek}")

def parkir[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var sedan = Mobil("Toyota")
    parkir(sedan^, pemakai_implisit[Mobil])

```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(Movable):
    var label: String

    def __deinit__(deinit self):
        print(t"hapus {self.label}")

def kirim[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var barang = Produk("Kopi")
    kirim(barang^, pemakai_implisit[Produk])

```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(Movable):
    var julukan: String

    def __deinit__(deinit self):
        print(t"hapus {self.julukan}")

def pulangkan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var kiper = Pemain("Andi")
    pulangkan(kiper^, pemakai_implisit[Pemain])

```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(Movable):
    var sebutan: String

    def __deinit__(deinit self):
        print(t"hapus {self.sebutan}")

def arsipkan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var ibukota = Kota("Bogor")
    arsipkan(ibukota^, pemakai_implisit[Kota])

```

## Security and Privacy
Tidak ada dampak khusus 

## Technical Summary
Mojo menentukan pemakaian terakhir setiap nilai saat kompilasi, lalu memanggil __deinit__(). Lifetime bisa diperpanjang lewat origin atau _.

## Spesifications
    Bahasa: Mojo
    Cakupan: penghancuran nilai dan lifetime

## Compability
| Atribut | Keterangan |
|:---|:---|
| **Technology / Platform** | Linux (Bare Metal / VM). |
| **Compatibility & Support Notes** | Full support for Mojo debugging, crash traces, and error traces from the error location to `main()`. Requires `libncurses6` (`libncurses.so.6`). |

## Reference
    Modular. (n.d.). Requiring explicit destruction. Mojo Manual. https://mojolang.org/docs/manual/lifecycle/explicit-destroy/
