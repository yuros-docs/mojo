---
date: 2026-12-24T09:00:00+07:00
title: kapan nilai menjadi terinisialisasi
group: value lifecycle
sorts: 24
terms: programming
owner: nayla dwi maharani
description: inisialisasi fieldwise dan logical pada struct di mojo
---

## General
Mojo melacak dua jenis inisialisasi pada struct: _fieldwise_ (per field) dan _logical_ (logis). Inisialisasi `Fieldwise` berarti setiap field berisi nilai yang valid. Inisialisasi `logical` berarti instans secara keseluruhan valid dan siap digunakan. `Struct` membutuhkan keduanya sebelum dapat digunakan.

**Dasar Dasar**  
Anda membuat instans struct dengan memanggil initializer __init__():  
Kodingan: lihat code snippet 1 di bagian example.  
Saat mengonstruksi Siswa, compiler mengalokasikan penyimpanan yang diperlukan dan __init__() menginisialisasi memori tersebut. 

**Inisialisasi fledwise dan logis**  
Menginisialisasi langsung ke field memang mengisi data, tetapi tidak membuat instans bisa dipakai. Kodingan: lihat code snippet 3 di bagian Example.   
Pada contoh ini semua field berisi nilai valid, tetapi instans tetap dianggap belum terinisialisasi. Mengisi setiap field memenuhi inisialisasi fieldwise, tetapi tanpa menjalankan __init__(), inisialisasi logis belum terpenuhi.   
Konstruksi nilai dengan initializer untuk memenuhi keduanya. Kodingan: lihat code snippet 4 di bagian Example.  Setelah __init__() selesai, instans aman digunakan.

**Di dalam  __init__()**  
Di dalam __init__(), self sudah terinisialisasi secara logis, tetapi field-nya belum. Ini kebalikan dari situasi sebelum memanggil __init__(), ketika field terisi tetapi self belum. Kodingan: lihat code snippet 5 di bagian Example.  
Masuk ke __init__() berarti instans sudah terbentuk. Tanggung jawab Anda untuk mengisi setiap field:  
Kodingan: lihat code snippet 6 di bagian Example.  
Signature __init__() tidak harus mencerminkan field struct. Anda bisa memakai parameter, konstanta, atau nilai eksternal:  
Kodingan: lihat code snippet 7 di bagian Example.

**Memanggil method**  
Anda tidak bisa memanggil method sebelum semua field terinisialisasi:  
Kodingan: lihat code snippet 8 di bagian Example.  Inisialisasi field hanya bisa dilakukan di method __init__().  Salah satu keuntungan argumen out adalah Anda bisa mengonstruksi dan mengubah nilai yang tidak Movable sebelum mengembalikannya.

## Attribute
| Istilah | Keterangan |
|---|---|
| `__init__()`      | Initializer yang menyiapkan instans struct |
| `out self`        | Konvensi argumen untuk nilai yang sedang dikonstruksi |
| `@fieldwise_init` | Decorator yang membuatkan initializer per field |

## Example
**Example 1: Membuat instans lewat initializer**  
**Contoh utama**
```mojo
struct Siswa:
    var nama: String
    var umur: Int

    def __init__(out self, nama: String, umur: Int):
        self.nama = nama
        self.umur = umur

def main ():
    var saya = Siswa ("Dewi", 30)
```

**code snippet 1**
```mojo
struct Buku:
    var judul: String
    var halaman: Int

    def __init__(out self, judul: String, halaman: Int):
        self.judul = judul
        self.halaman = halaman

def main():
    var novel = Buku("Laskar", 300)
    print(novel.judul, novel.halaman)
```

**code snippet 2**
```mojo
struct Mobil:
    var merek: String
    var tahun: Int

    def __init__(out self, merek: String, tahun: Int):
        self.merek = merek
        self.tahun = tahun

def main():
    var sedan = Mobil("Toyota", 2020)
```

**code snippet 3**
```mojo
struct Produk:
    var label: String
    var harga: Int

    def __init__(out self, label: String, harga: Int):
        self.label = label
        self.harga = harga

def main():
    var barang = Produk("Kopi", 15000)
    print(barang.label, barang.harga)
```

**code snippet 4**
```mojo
struct Pemain:
    var julukan: String
    var skor: Int

    def __init__(out self, julukan: String, skor: Int):
        self.julukan = julukan
        self.skor = skor

def main():
    var kiper = Pemain("Andi", 88)
    print(kiper.julukan, kiper.skor)
```

**code snippet 5**
```mojo
struct Kota:
    var sebutan: String
    var penduduk: Int

    def __init__(out self, sebutan: String, penduduk: Int):
        self.sebutan = sebutan
        self.penduduk = penduduk

def main():
    var ibukota = Kota("Bogor", 1000)
    print(ibukota.sebutan, ibukota.penduduk)
```

**Example 2: Memanggil Initializer secara langsung**  
**Contoh utama**
```mojo
var saya: Siswa
saya = Siswa.__init__("Dewi", 30) # Identical
```

**code snippet 1**
```mojo
struct Buku:
    var judul: String
    var halaman: Int

    def __init__(out self, judul: String, halaman: Int):
        self.judul = judul
        self.halaman = halaman

def main():
    var novel: Buku
    novel = Buku.__init__("Laskar", 300)
    print(novel.judul, novel.halaman)
```

**code snippet 2**
```mojo
struct Mobil:
    var merek: String
    var tahun: Int

    def __init__(out self, merek: String, tahun: Int):
        self.merek = merek
        self.tahun = tahun

def main():
    var sedan: Mobil
    sedan = Mobil.__init__("Toyota", 2020)
    print(sedan.merek, sedan.tahun)
```

**code snippet 3**
```mojo
struct Produk:
    var label: String
    var harga: Int

    def __init__(out self, label: String, harga: Int):
        self.label = label
        self.harga = harga

def main():
    var barang: Produk
    barang = Produk.__init__("Kopi", 15000)
    print(barang.label, barang.harga)
```

**code snippet 4**
```mojo
struct Pemain:
    var julukan: String
    var skor: Int

    def __init__(out self, julukan: String, skor: Int):
        self.julukan = julukan
        self.skor = skor

def main():
    var kiper: Pemain
    kiper = Pemain.__init__("Andi", 88)
    print(kiper.julukan, kiper.skor)
```

**code snippet 5**
```mojo
struct Kota:
    var sebutan: String
    var penduduk: Int

    def __init__(out self, sebutan: String, penduduk: Int):
        self.sebutan = sebutan
        self.penduduk = penduduk

def main():
    var ibukota: Kota
    ibukota = Kota.__init__("Bogor", 1000)
    print(ibukota.sebutan, ibukota.penduduk)
```

**Example 3: Mengisi field tanpa initializer (error)**  
**Contoh utama**
```mojo
@fieldwise_init  
struct Siswa(Writable):  
    var nama: String  
    var umur: Int  

def main():  
    var saya: Siswa  
    saya.nama = "Dewi"  
    saya.umur = 25  
    print(saya)  # Error  
    # error: 'saya' used with all fields manually initialized
    # but without calling an '__init__' method
```

**code snippet 1 (sengaja error)**
```mojo
@fieldwise_init
struct Buku(Writable):
    var judul: String
    var halaman: Int

def main():
    var novel: Buku
    novel.judul = "Laskar"
    novel.halaman = 300
    print(novel)  # Error
```

**code snippet 2 (sengaja error)**
```mojo
@fieldwise_init
struct Mobil(Writable):
    var merek: String
    var tahun: Int

def main():
    var sedan: Mobil
    sedan.merek = "Toyota"
    sedan.tahun = 2020
    print(sedan)  # Error
```

**code snippet 3 (sengaja error)**
```mojo
@fieldwise_init
struct Produk(Writable):
    var label: String
    var harga: Int

def main():
    var barang: Produk
    barang.label = "Kopi"
    barang.harga = 15000
    print(barang)  # Error
```

**code snippet 4 (sengaja error)**
```mojo
@fieldwise_init
struct Pemain(Writable):
    var julukan: String
    var skor: Int

def main():
    var kiper: Pemain
    kiper.julukan = "Andi"
    kiper.skor = 88
    print(kiper)  # Error
```

**code snippet 5 (sengaja error)**
```mojo
@fieldwise_init
struct Kota(Writable):
    var sebutan: String
    var penduduk: Int

def main():
    var ibukota: Kota
    ibukota.sebutan = "Bogor"
    ibukota.penduduk = 1000
    print(ibukota)  # Error
```

**Example 4: Membuat nilai dengan initializer**

**Contoh utama**
```mojo
var saya: Siswa      # Not initialized
saya = Siswa("Dewi", 30)  # Logically and fieldwise initialized after call
print(saya)
```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(Writable):
    var judul: String
    var halaman: Int

def main():
    var novel: Buku      # Belum terinisialisasi
    novel = Buku("Laskar", 300)  # Sudah terinisialisasi
    print(novel)
```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(Writable):
    var merek: String
    var tahun: Int

def main():
    var sedan: Mobil      # Belum terinisialisasi
    sedan = Mobil("Toyota", 2020)  # Sudah terinisialisasi
    print(sedan)
```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(Writable):
    var label: String
    var harga: Int

def main():
    var barang: Produk      # Belum terinisialisasi
    barang = Produk("Kopi", 15000)  # Sudah terinisialisasi
    print(barang)
```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(Writable):
    var julukan: String
    var skor: Int

def main():
    var kiper: Pemain      # Belum terinisialisasi
    kiper = Pemain("Andi", 88)  # Sudah terinisialisasi
    print(kiper)
```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(Writable):
    var sebutan: String
    var penduduk: Int

def main():
    var ibukota: Kota      # Belum terinisialisasi
    ibukota = Kota("Bogor", 1000)  # Sudah terinisialisasi
    print(ibukota)
```

**Example 5: Di dalam __init__()**  
**Contoh utama**
```mojo
def __init__(out self, nama: String, umur: Int):
    # At this point:
    # - Logically initialized (self is valid as an instance)
    # - Fieldwise uninitialized (fields have no values yet)

    self.nama = nama
    self.umur = umur

    # Now both logically and fieldwise initialized
```

**code snippet 1**
```mojo
struct Buku:
    var judul: String
    var halaman: Int

    def __init__(out self, judul: String, halaman: Int):
        # self sudah valid secara logical, field belum berisi
        self.judul = judul
        self.halaman = halaman
        # sekarang logical dan fieldwise terpenuhi

def main():
    print(Buku("Laskar", 300).judul)
```

**code snippet 2**
```mojo
struct Mobil:
    var merek: String
    var tahun: Int

    def __init__(out self, merek: String, tahun: Int):
        # self sudah valid secara logical, field belum berisi
        self.merek = merek
        self.tahun = tahun
        # sekarang logical dan fieldwise terpenuhi

def main():
    print(Mobil("Toyota", 2020).merek)
```

**code snippet 3**
```mojo
struct Produk:
    var label: String
    var harga: Int

    def __init__(out self, label: String, harga: Int):
        # self sudah valid secara logical, field belum berisi
        self.label = label
        self.harga = harga
        # sekarang logical dan fieldwise terpenuhi

def main():
    print(Produk("Kopi", 15000).label)
```

**code snippet 4**
```mojo
struct Pemain:
    var julukan: String
    var skor: Int

    def __init__(out self, julukan: String, skor: Int):
        # self sudah valid secara logical, field belum berisi
        self.julukan = julukan
        self.skor = skor
        # sekarang logical dan fieldwise terpenuhi

def main():
    print(Pemain("Andi", 88).julukan)
```

**code snippet 5**
```mojo
struct Kota:
    var sebutan: String
    var penduduk: Int

    def __init__(out self, sebutan: String, penduduk: Int):
        # self sudah valid secara logical, field belum berisi
        self.sebutan = sebutan
        self.penduduk = penduduk
        # sekarang logical dan fieldwise terpenuhi

def main():
    print(Kota("Bogor", 1000).sebutan)
```

**Example 6: Field belum terisi (error)**  
**Contoh utama**
```mojo
def __init__(out self, nama: String, umur: Int):
    self.nama = nama
    # Error: field 'umur' not initialized in __init__
```

**code snippet 1 (sengaja error)**
```mojo
struct Buku:
    var judul: String
    var halaman: Int

    def __init__(out self, judul: String, halaman: Int):
        self.judul = judul
        # Error: field 'halaman' belum diisi

def main():
    _ = Buku("Laskar", 300)
```

**code snippet 2 (sengaja error)**
```mojo
struct Mobil:
    var merek: String
    var tahun: Int

    def __init__(out self, merek: String, tahun: Int):
        self.merek = merek
        # Error: field 'tahun' belum diisi

def main():
    _ = Mobil("Toyota", 2020)
```

**code snippet 3 (sengaja error)**
```mojo
struct Produk:
    var label: String
    var harga: Int

    def __init__(out self, label: String, harga: Int):
        self.label = label
        # Error: field 'harga' belum diisi

def main():
    _ = Produk("Kopi", 15000)
```

**code snippet 4 (sengaja error)**
```mojo
struct Pemain:
    var julukan: String
    var skor: Int

    def __init__(out self, julukan: String, skor: Int):
        self.julukan = julukan
        # Error: field 'skor' belum diisi

def main():
    _ = Pemain("Andi", 88)
```

**code snippet 5 (sengaja error)**
```mojo
struct Kota:
    var sebutan: String
    var penduduk: Int

    def __init__(out self, sebutan: String, penduduk: Int):
        self.sebutan = sebutan
        # Error: field 'penduduk' belum diisi

def main():
    _ = Kota("Bogor", 1000)
```

**Example 7: Sumber nilai untuk field**  
**Contoh utama**
```mojo
# Parameters can be used to initialize fields
self._gudang = List[T](capacity=Jumlah)

# Constants can be used to initialize fields
self.teks = ""

# External values can be used to initialize fields
from std.math import pi
self.sudut_awal = pi / 2.0
self.id_unik = MyUUIDImplementation.uuid()
```

**code snippet 1**
```mojo
from std.math import pi
struct Antrean:
    var _antrean: List[Int]
    var pesan: String
    var sudut_putar: Float64

    def __init__(out self):
        self._antrean = List[Int](capacity=8)  # dari parameter
        self.pesan = ""  # dari konstanta
        self.sudut_putar = pi / 2.0  # dari nilai eksternal

def main():
    print(Antrean().sudut_putar)
```

**code snippet 2**
```mojo
from std.math import pi
struct Rak:
    var _rak: List[Int]
    var catatan: String
    var sudut_buka: Float64

    def __init__(out self):
        self._rak = List[Int](capacity=12)  # dari parameter
        self.catatan = ""  # dari konstanta
        self.sudut_buka = pi / 4.0  # dari nilai eksternal

def main():
    print(Rak().sudut_buka)
```

**code snippet 3**
```mojo
from std.math import pi
struct Gudang:
    var _stok: List[Int]
    var nama_gudang: String
    var arah: Float64

    def __init__(out self):
        self._stok = List[Int](capacity=20)  # dari parameter
        self.nama_gudang = ""  # dari konstanta
        self.arah = pi  # dari nilai eksternal

def main():
    print(Gudang().arah)
```

**code snippet 4**
```mojo
from std.math import pi
struct Daftar:
    var _isi: List[Int]
    var judul_daftar: String
    var kemiringan: Float64

    def __init__(out self):
        self._isi = List[Int](capacity=5)  # dari parameter
        self.judul_daftar = ""  # dari konstanta
        self.kemiringan = pi / 6.0  # dari nilai eksternal

def main():
    print(Daftar().kemiringan)
```

**code snippet 5**
```mojo
from std.math import pi
struct Loker:
    var _kotak: List[Int]
    var kode: String
    var rotasi: Float64

    def __init__(out self):
        self._kotak = List[Int](capacity=30)  # dari parameter
        self.kode = ""  # dari konstanta
        self.rotasi = pi * 2.0  # dari nilai eksternal

def main():
    print(Loker().rotasi)
```

**Example 8: Memanggil method di __init__() (error)**  
**Contoh utama**
```mojo
def __init__(out self, nama: String):
    self.sapa()      # Error: self not fully initialized
    self.nama = nama
    self.sapa()      # OK: all fields initialized
```

**code snippet 1 (sengaja error)**
```mojo
struct Buku:
    var judul: String
    var halaman: Int

    def __init__(out self, judul: String):
        self.cetak()      # Error: self belum lengkap
        self.judul = judul
        self.halaman = 300
        self.cetak()      # OK

    def cetak(self):
        print(self.judul)

def main():
    _ = Buku("Laskar")
```

**code snippet 2 (sengaja error)**
```mojo
struct Mobil:
    var merek: String
    var tahun: Int

    def __init__(out self, merek: String):
        self.nyalakan()      # Error: self belum lengkap
        self.merek = merek
        self.tahun = 2020
        self.nyalakan()      # OK

    def nyalakan(self):
        print(self.merek)

def main():
    _ = Mobil("Toyota")
```

**code snippet 3 (sengaja error)**
```mojo
struct Produk:
    var label: String
    var harga: Int

    def __init__(out self, label: String):
        self.pajang()      # Error: self belum lengkap
        self.label = label
        self.harga = 15000
        self.pajang()      # OK

    def pajang(self):
        print(self.label)

def main():
    _ = Produk("Kopi")
```

**code snippet 4 (sengaja error)**
```mojo
struct Pemain:
    var julukan: String
    var skor: Int

    def __init__(out self, julukan: String):
        self.sorak()      # Error: self belum lengkap
        self.julukan = julukan
        self.skor = 88
        self.sorak()      # OK

    def sorak(self):
        print(self.julukan)

def main():
    _ = Pemain("Andi")
```

**code snippet 5 (sengaja error)**
```mojo
struct Kota:
    var sebutan: String
    var penduduk: Int

    def __init__(out self, sebutan: String):
        self.umumkan()      # Error: self belum lengkap
        self.sebutan = sebutan
        self.penduduk = 1000
        self.umumkan()      # OK

    def umumkan(self):
        print(self.sebutan)

def main():
    _ = Kota("Bogor")
```

## Security and Privacy
Tidak ada dampak khusus

## Technical Summary
Memanggil Siswa("Dewi", 30) adalah bentuk ringkas dari pemanggilan initializer. Mengisi field satu per satu tanpa menjalankan __init__() tidak membuat instans dianggap terinisialisasi. 

## Spesifications
Bahasa: Mojo
Berlaku pada: inisialisasi struct
Semua field wajib diisi oleh initializer

## Compability
| Atribut | Keterangan |
|:---|:---|
| **Technology / Platform** | Linux (Bare Metal / VM). |
| **Compability & Support Notes** | Mendukung penuh debugging Mojo, crash traces, dan error traces dari lokasi terjadinya error hingga fungsi `main()`. Memerlukan library `libncurses6` (`libncurses.so.6`). |

## Reference
    Modular. (n.d.). When values become initialized. Mojo Manual. https://mojolang.org/docs/manual/lifecycle/initialization/
