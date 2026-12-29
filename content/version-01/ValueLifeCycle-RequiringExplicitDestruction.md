---
date: 2026-12-27 09:00:00 +0700
title: Membutuhkan penghancuran eksplisit
group: Value lifecycle
sorts: 23
terms: programming
owner: Nayla Dwi Maharani 
description: Tipe yang nilainya wajib dihancurkan secara sengaja
--- 

# General 
Biasanya Mojo otomatis menghancurkan nilai setelah pemakaian terakhirnya. Penghancuran eksplisit memungkinkan sebuah tipe keluar dari perilaku itu dan mewajibkan nilainya dihancurkan secara sengaja. Tipe semacam ini disebut tipe yang dihancurkan secara eksplisit, kadang disebut linear type.
Untuk mewajibkannya, keluarkan tipe dari Deinitable dengan menambahkan not Deinitable ke daftar kesesuaian:
Kodingan: lihat code snipet 1 di bagian Example.
Sediakan method deinitializer bernama yang memakai konvensi argumen deinit self.
Nilai yang wajib dihancurkan eksplisit harus dikonsumsi oleh deinitializer bernama atau dialihkan keluar dari scope. Jika tidak, compiler melaporkan error.

## Kapan memakai penghancuran eksplisit
Pilih penghancuran eksplisit jika pembersihan harus dikendalikan dalam kode. Kasus umum:
Pembersihan bisa gagal dan butuh penanganan error.
Ada beberapa jalur pembersihan.
Urutan operasi pembersihan penting.
Pembersihan mahal dan harus disengaja.

Contoh:
Kodingan: lihat code snipet 2 di bagian Example.

## Deinitializer yang bisa raise
__deinit__() tidak boleh raise; compiler menolak kata kunci raises padanya. Deinitializer bernama boleh raise, sehingga kegagalan pembersihan bisa dilaporkan ke pemanggil.
Karena deinit self mengonsumsi nilai saat dipanggil, binding-nya sudah terpakai baik pemanggilan berhasil maupun raise. Pemanggil tidak bisa memanggil deinitializer lain pada instans yang sama.
Jika tipe memiliki field yang harus dihancurkan eksplisit, deinitializer harus membereskannya sebelum raise. Field yang bisa dihancurkan implisit dibersihkan saat unwinding.

## Pesan error kustom
Tambahkan pesan pada penolakan dengan else agar diagnostik compiler lebih jelas:
Kodingan: lihat code snipet 3 di bagian Example.

Buat pesan yang bisa ditindaklanjuti dan ikuti praktik baik Mojo: call dengan huruf kecil, nama method dan fungsi dalam tanda kutip tunggal, sertakan tanda kurung, dan tanpa titik di akhir.

## Kode berparameter dan penghancuran eksplisit
Kode berparameter dengan constraint luas seperti AnyType dan Movable bisa menerima nilai yang dihancurkan implisit maupun eksplisit. Namun kode itu tidak bisa menghancurkan nilai yang butuh penghancuran eksplisit kecuali dalam kondisi tertentu.
Pola-pola utamanya:
Kodingan: lihat code snipet 4 di bagian Example.

## Tipe contoh
Contoh berikut memakai dua tipe: Dasar dihancurkan secara implisit, sedangkan Penghitung wajib dihancurkan eksplisit.
Kodingan: lihat code snipet 5 di bagian Example.

## Pass-through parametrik
Fungsi pass-through berparameter tidak perlu tahu model penghancuran nilainya. Pemanggil tetap bertanggung jawab mengakhiri lifetime:
Kodingan: lihat code snipet 6 di bagian Example.

Karena fungsi tidak mempertahankan kepemilikan, ia tidak perlu tahu cara menghancurkannya:
Kodingan: lihat code snipet 7 di bagian Example.

## Konsumsi parametrik: Movable
Berikan deinitializer ke fungsi berparameter agar ia tahu cara mengonsumsi nilai Movable apa pun. Pemanggil bisa mengalihkan nilai atau salinannya dengan yakin bahwa nilai itu tidak akan ditelantarkan.
Kodingan: lihat code snipet 8 di bagian Example.

Setiap tipe yang dihancurkan eksplisit memiliki kumpulan method deinitializer yang tidak diketahui, sehingga kode parametrik tidak bisa mengantisipasinya. Lambda membantu meneruskan deinitializer khusus tipe ke fungsi konsumen.
Contoh untuk nilai Penghitung:
Kodingan: lihat code snipet 9 di bagian Example.

## Konsumsi parametrik: Deinitable
Setiap tipe Deinitable memiliki __deinit__(), baik yang Anda tulis maupun yang disintesis Mojo. Karena namanya selalu sama, satu lambda generik, pemakai_implisit, bisa mengonsumsi semuanya:
Kodingan: lihat code snipet 10 di bagian Example.

Contoh untuk nilai Dasar:
Kodingan: lihat code snipet 11 di bagian Example.

## Terkait
Penghancuran nilai otomatis
AnyType: trait dasar semua tipe
Deinitable: trait untuk tipe yang bisa dideinisialisasi otomatis

# Atribut
| Istilah | Keterangan |
|:---|:---|
| `__deinit__()` | Deinitializer yang dipanggil saat nilai dihancurkan |
| `ASAP` | Nilai dihancurkan segera setelah pemakaian terakhir |
| `deinit self` | Konvensi argumen untuk deinitializer |
| `Origin` | Menjaga pemilik tetap hidup selama pointer dipakai |
| `_` | Discard pattern untuk memperpanjang lifetime |

# Example
Example 1 : Tipe dengan deinitializer bernama
@fieldwise_init
struct Contoh(not Deinitable else "call 'bersihkan()'"):
    def bersihkan(deinit self):
        # lakukan pembersihan
        pass

def main():
    var benda = Contoh()
    # pakai benda
    benda^.bersihkan()

Contoh 1.1
@fieldwise_init
struct Buku(not Deinitable else "call 'kembalikan()'"):
    var judul: Int

    def kembalikan(deinit self):
        print("Buku selesai", self.judul)

def main():
    var novel = Buku(5)
    novel^.kembalikan()

Contoh 1.2
@fieldwise_init
struct Mobil(not Deinitable else "call 'parkir()'"):
    var merek: Int

    def parkir(deinit self):
        print("Mobil selesai", self.merek)

def main():
    var sedan = Mobil(12)
    sedan^.parkir()

Contoh 1.3
@fieldwise_init
struct Produk(not Deinitable else "call 'kirim()'"):
    var label: Int

    def kirim(deinit self):
        print("Produk selesai", self.label)

def main():
    var barang = Produk(20)
    barang^.kirim()

Contoh 1.4
@fieldwise_init
struct Pemain(not Deinitable else "call 'pulangkan()'"):
    var julukan: Int

    def pulangkan(deinit self):
        print("Pemain selesai", self.julukan)

def main():
    var kiper = Pemain(33)
    kiper^.pulangkan()

Contoh 1.5
@fieldwise_init
struct Kota(not Deinitable else "call 'arsipkan()'"):
    var sebutan: Int

    def arsipkan(deinit self):
        print("Kota selesai", self.sebutan)

def main():
    var ibukota = Kota(47)
    ibukota^.arsipkan()

Example 2 : Beberapa jalur dan urutan pembersihan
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

Contoh 2.1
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

Contoh 2.2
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

Contoh 2.3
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

Contoh 2.4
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

Contoh 2.5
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

Example 3 : Pesan error kustom
struct PegangBerkas(
    not Deinitable else "call 'simpan_dan_tutup()' or 'buang()'"
):
    def simpan_dan_tutup(deinit self) raises:
        pass

    def buang(deinit self):
        pass

Contoh 3.1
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

Contoh 3.2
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

Contoh 3.3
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

Contoh 3.4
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

Contoh 3.5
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

Example 4 : Pola utama dalam kode berparameter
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

Contoh 4.1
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

Contoh 4.2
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

Contoh 4.3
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

Contoh 4.4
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

Contoh 4.5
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

Example 5 : Tipe contoh: implisit dan eksplisit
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

Contoh 5.1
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

Contoh 5.2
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

Contoh 5.3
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

Contoh 5.4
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

Contoh 5.5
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

Example 6 : Fungsi pass-through
def lewatkan[T: Movable](var nilai: T) -> T:
    # kerjakan sesuatu dengan nilai
    return nilai^

Contoh 6.1
def kembalikan[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var novel = String("Laskar")
    novel = kembalikan(novel^)
    print(novel, kembalikan(5))

Contoh 6.2
def parkir[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var sedan = String("Toyota")
    sedan = parkir(sedan^)
    print(sedan, parkir(12))

Contoh 6.3
def kirim[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var barang = String("Kopi")
    barang = kirim(barang^)
    print(barang, kirim(20))

Contoh 6.4
def pulangkan[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var kiper = String("Andi")
    kiper = pulangkan(kiper^)
    print(kiper, pulangkan(33))

Contoh 6.5
def arsipkan[T: Movable](var nilai: T) -> T:
    return nilai^

def main():
    var ibukota = String("Bogor")
    ibukota = arsipkan(ibukota^)
    print(ibukota, arsipkan(47))

Example 7 : Memakai pass-through
var hitung = Penghitung(3)
hitung.catat(2)
hitung = lewatkan(hitung^)
hitung^.hancurkan()  # Menghancurkan Penghitung: [0, 0, 1]

var dasar = Dasar("Halo")
_ = lewatkan(dasar^)  # Menghancurkan Dasar: Halo

Contoh 7.1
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

Contoh 7.2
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

Contoh 7.3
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

Contoh 7.4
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

Contoh 7.5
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


Example 8 : Fungsi konsumen
def metode_konsumsi[
    T: Movable, //, Bersih: def(var T)
](var nilai: T, konsumsi: Bersih):
    print(t"Mengonsumsi: {reflect[T].name()}")
    konsumsi(nilai^)

Contoh 8.1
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

Contoh 8.2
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

Contoh 8.3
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

Contoh 8.4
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

Contoh 8.5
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

Example 9 : Konsumsi tipe eksplisit dengan lambda
var hitung = Penghitung(2)
hitung.catat(1)

comptime pemakai_hitung = lambda (var t: Penghitung): t^.hancurkan()
metode_konsumsi(hitung^, pemakai_hitung)

Contoh 9.1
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

Contoh 9.2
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

Contoh 9.3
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

Contoh 9.4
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

Contoh 9.5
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

Example 10 : Lambda generik untuk tipe Deinitable
# Berlaku untuk semua tipe Deinitable
comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

Contoh 10.1
def kembalikan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var novel = String("Laskar")
    kembalikan(novel^, pemakai_implisit[String])
    kembalikan(5, pemakai_implisit[Int])

Contoh 10.2
def parkir[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var sedan = String("Toyota")
    parkir(sedan^, pemakai_implisit[String])
    parkir(12, pemakai_implisit[Int])

Contoh 10.3
def kirim[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var barang = String("Kopi")
    kirim(barang^, pemakai_implisit[String])
    kirim(20, pemakai_implisit[Int])

Contoh 10.4
def pulangkan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var kiper = String("Andi")
    pulangkan(kiper^, pemakai_implisit[String])
    pulangkan(33, pemakai_implisit[Int])

Contoh 10.5
def arsipkan[T: Movable, //, C: def(var T)](var nilai: T, c: C):
    c(nilai^)

comptime pemakai_implisit = lambda [T: Deinitable](
    var nilai: T
): T.__deinit__(nilai^)

def main():
    var ibukota = String("Bogor")
    arsipkan(ibukota^, pemakai_implisit[String])
    arsipkan(47, pemakai_implisit[Int])

Example 11 : Konsumsi tipe Dasar
var dasar = Dasar("Dunia")
metode_konsumsi(dasar^, pemakai_implisit[Dasar])

Contoh 11.1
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

Contoh 11.2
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

Contoh 11.3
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

Contoh 11.4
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

Contoh 11.5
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

# Security and privacy 
Tidak membahas privasi 

# Technical Summary
Mojo menentukan pemakaian terakhir setiap nilai saat kompilasi, lalu memanggil __deinit__(). Lifetime bisa diperpanjang lewat origin atau _.

# Spesifications 
    Bahasa: Mojo
    Cakupan: penghancuran nilai dan lifetime

# Compability 

# Reference 
Mojo Manual: Automatic value destruction (https://mojolang.org/docs/manual/lifecycle/explicit-destroy/)
