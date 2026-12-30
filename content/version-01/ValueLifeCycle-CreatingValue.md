---
date: 2026-12-24T09:00:00+07:00
title: membuat nilai
group: value lifecycle
sorts: 21
terms: programming
owner: Nayla Dwi Maharani
description: cara Mojo membuat nilai lewat initializer, penyalinan, dan pemindahan
---

## General
Kehidupan suatu nilai di Mojo dimulai saat anda membuatnya, secara langsung atau tidak langsung. Tipe tersebut menggunakan inisialisator untuk mempersiapkan nilai agar dapat digunakan.
Setiap tipe yang dapat dibuat menyediakan satu atau lebih kelebihan inisialisasi. Inisialisasi mengatur bidang nilai dan melakukan persiapan lain yang diperlukan.
Anda juga dapat membuat nilai baru dengan menyalin atau memindahkan nilai yang sudah ada, tergantung pada kemampuan tipe datanya. Halaman ini membahas berbagai cara Mojo membuat nilai baru.

**Initializer**  
Untuk tipe sederhana, gunakan @fieldwise_init agar Mojo membuatkan initializer. Kodingan: lihat Kodingan 1 di bagian Contoh.
Untuk tipe yang lebih kompleks, atau jika butuh kendali lebih, tulis initializer sendiri. Kodingan: lihat Kodingan 2 di bagian Contoh.
Initializer harus mengisi setiap field. Jika ada field yang belum terinisialisasi saat initializer selesai, compiler melaporkan error. Semua initializer memakai konvensi argumen out self. Initializer mengonstruksi self, bukan mendeklarasikan atau mengembalikan hasil secara eksplisit. Kodingan: lihat Kodingan 3 di bagian Contoh.
Initializer kustom bisa memberi nilai bawaan, menghitung field, memvalidasi argumen, atau menginisialisasi sumber daya.
Jika memungkinkan, Mojo otomatis menyediakan initializer khusus untuk tipe yang memenuhi Copyable atau Movable.

**Overload initializer**  
Seperti method lain, Anda bisa meng-overload __init__() untuk menyediakan beberapa cara inisialisasi.  Overload initializer bisa saling mendelegasikan dan memakai argumen default. Kodingan: lihat Kodingan 4 di bagian Contoh.
Ini memberi beberapa cara mengonstruksi tipe yang sama. Kodingan: lihat Kodingan 5 di bagian Contoh. 

**Initializer dan konversi implisit**  
Mojo bisa mengonversi nilai secara implisit ketika tipe lain dibutuhkan saat penetapan, atau saat meneruskan maupun mengembalikan nilai. Misalnya, Optional[T] mendukung konversi implisit dari T dan None. Kodingan: lihat Kodingan 6 di bagian Contoh.
Aktifkan konversi implisit dengan menandai initializer dengan @implicit. Kodingan: lihat Kodingan 7 di bagian Contoh. Gunakan konversi implisit secukupnya. Ia paling tepat jika konversinya aman, berwaktu konstan, dan maknanya hanya satu. Kodingan: lihat Kodingan 8 di bagian Contoh.

**Initializer list**  
Tanpa initializer @implicit, Kompleks akan kehilangan konversi implisitnya. Initializer list memberi kemudahan lain: konstruksi dengan kurung kurawal untuk tipe yang sudah diharapkan, tanpa menulis namanya. Sintaks ini berlaku baik tipe menyediakan inisialisasi implisit maupun tidak. Kodingan: lihat Kodingan 9 di bagian Contoh. Ini berguna untuk tipe berparameter yang diinferensi compiler, yang nama lengkapnya bisa panjang.

**Tipe tanpa initializer**    
Mojo memungkinkan Anda menulis tipe yang tidak bisa dikonstruksi. Jika tipe tidak mendeklarasikan initializer, Anda tidak bisa membuat instansnya, sehingga tidak ada siklus hidup yang perlu dikelola. Gunakan untuk menampung konten dan perilaku statis tanpa state. Kodingan: lihat Kodingan 10 di bagian Contoh.
Contoh pemakaian, Kodingan: lihat Kodingan 11 di bagian Contoh.

**Copy initializer dan move initializer**    
Keduanya memakai nilai lain bertipe sama. Copy initializer dipanggil saat nilai disalin secara eksplisit atau implisit. Kodingan: lihat Kodingan 12 di bagian Contoh.
Anda jarang perlu memanggil move initializer secara langsung. Kodingan: lihat Kodingan 13 di bagian Contoh.

**Copy initializer**  
Copyable menandai nilai yang bisa disalin. Trait ini menyediakan method copy() dan, jika memungkinkan, Mojo mensintesis copy initializer yang dibutuhkan. Kodingan: lihat Kodingan 14 di bagian Contoh.
Constraint Copyable memungkinkan kode generik menyalin nilai secara eksplisit. Kodingan: lihat Kodingan 15 di bagian Contoh.
Semua tipe Copyable juga Movable.

**Tipe yang bisa disalin secara implisit**  
ImplicitlyCopyable mengizinkan compiler menyisipkan salinan di tempat yang tadinya membutuhkan salinan eksplisit. Trait ini memperluas Copyable, sehingga tipe yang memenuhinya juga mendukung copy() dan copy initializer. Gunakan ImplicitlyCopyable hanya jika penyalinan implisit dibutuhkan compiler atau kontrak API. Penyalinan implisit bisa menyembunyikan pekerjaan yang mahal. Utamakan pemanggilan copy() eksplisit, terutama jika penyalinan mengalokasikan memori atau berbiaya besar, agar operasinya terlihat di tempat pemanggilan.

**Move Initializer**  
Perhatikan tipe AturanUlang sebelumnya, dan contoh berikut yang mengalihkan kepemilikan sebuah nilai ke variabel baru. Kodingan: lihat Kodingan 16 di bagian Contoh.
Walaupun AturanUlang tidak mendeklarasikan kesesuaian trait apa pun, operator transfer (^) tetap berfungsi karena Mojo mensintesis move initializer untuknya. Definisikan move initializer kustom jika transfer membutuhkan perilaku khusus. Kodingan: lihat Kodingan 17 di bagian Contoh.

**Tipe move-only dan immovable**  
Tipe yang memenuhi Movable tetapi bukan Copyable disebut move-only. Contohnya, OwnedPointer bisa mengalihkan kepemilikan nilainya tetapi tidak bisa menyalinnya. Atomic juga move-only, untuk mencegah salinan yang menduplikasi nilainya. Tipe secara bawaan bisa dipindahkan. Tipe yang menolaknya dengan not Movable tidak bisa berpindah di memori. Pada contoh ini, Terpaku mewakili nilai yang harus tetap berada di satu alamat sepanjang hidupnya. Kodingan: lihat Kodingan 18 di bagian Contoh. Mojo menolak transfer apa pun yang akan merelokasi nilai Terpaku: ke binding baru, ke binding yang sudah ada, atau keluar dari fungsi dengan return p^. Anda tetap bisa meneruskannya ke parameter var dengan p^, merujuknya lewat ref, atau mengisinya ulang dengan nilai yang baru dikonstruksi.      

Tipe immovable berguna jika nilai harus tetap di alamat memori yang stabil, misalnya: Nilai lain menyimpan pointer kepadanya, sehingga alamatnya menjadi bagian dari identitasnya. Memindahkannya membuat pointer tersebut menggantung (dangling). Nilai berisi pointer ke dirinya sendiri. Memindahkan bit-nya membuat pointer internal tetap menunjuk alamat lama yang tidak valid. Sistem eksternal melacak nilai berdasarkan alamat selama suatu operasi berlangsung. Memindahkannya merusak asosiasi itu. Transfer tanpa memindahkan.  

Saat bekerja dengan tipe immovable, Anda mungkin ingin mendeinisialisasi nilai tanpa memindahkannya. Mengalihkan kepemilikan langsung ke argumen var tidak membutuhkan Movable. Berikut cara aman membawa nilai ke konteks deinisialisasi. Kodingan: lihat Kodingan 19 di bagian Contoh.
 
## Attribute
| Istilah | Keterangan |
|:---|:---|
| `__init__()` | Initializer yang menyiapkan nilai |
| `@fieldwise_init` | Membuatkan initializer per field |
| `@implicit` | Mengaktifkan konversi implisit |
| `Copyable`, `ImplicitlyCopyable` | Trait untuk penyalinan eksplisit dan implisit |
| `Movable` | Trait untuk nilai yang bisa dipindahkan |
| `^` | Operator transfer kepemilikan |

## Example
**Kodingan 1: Initializer otomatis dengan @fieldwise_init**
Contoh:
```mojo
@fieldwise_init
struct Siswa:
    var nomor: Int
    var nama: String
```

code snippet 1
```mojo
@fieldwise_init
struct Buku:
    var halaman: Int
    var judul: String
def main():
    var novel = Buku(5, "Laskar")
    print(novel.halaman, novel.judul)
```

code snippet 2
```mojo
@fieldwise_init
struct Mobil:
    var tahun: Int
    var merek: String
def main():
    var sedan = Mobil(12, "Toyota")
    print(sedan.tahun, sedan.merek)
```

code snippet 3
```mojo
@fieldwise_init
struct Produk:
    var harga: Int
    var label: String
def main():
    var barang = Produk(20, "Kopi")
    print(barang.harga, barang.label)
```

code snippet 4
```mojo
@fieldwise_init
struct Pemain:
    var skor: Int
    var julukan: String
def main():
    var kiper = Pemain(33, "Andi")
    print(kiper.skor, kiper.julukan)
```

code snippet 5
```mojo
@fieldwise_init
struct Kota:
    var penduduk: Int
    var sebutan: String
def main():
    var ibukota = Kota(47, "Bogor")
    print(ibukota.penduduk, ibukota.sebutan)
```
**Kodingan 2: Initializer buatan sendiri**
Contoh:
```mojo
struct Siswa:
    var nomor: Int
    var nama: String
    def __init__(out self, nomor: Int, nama: String):
        self.nomor = nomor
        self.nama = nama
```

code snippet 1
```mojo
struct Buku:
    var halaman: Int
    var judul: String
    def __init__(out self, halaman: Int, judul: String):
        self.halaman = halaman
        self.judul = judul
def main():
    var novel = Buku(5, "Laskar")
    print(novel.halaman, novel.judul)
```

code snippet 2
```mojo
struct Mobil:
    var tahun: Int
    var merek: String
    def __init__(out self, tahun: Int, merek: String):
        self.tahun = tahun
        self.merek = merek
def main():
    var sedan = Mobil(12, "Toyota")
    print(sedan.tahun, sedan.merek)
```

code snippet 3
```mojo
struct Produk:
    var harga: Int
    var label: String
    def __init__(out self, harga: Int, label: String):
        self.harga = harga
        self.label = label
def main():
    var barang = Produk(20, "Kopi")
    print(barang.harga, barang.label)
```

code snippet 4
```mojo
struct Pemain:
    var skor: Int
    var julukan: String
    def __init__(out self, skor: Int, julukan: String):
        self.skor = skor
        self.julukan = julukan
def main():
    var kiper = Pemain(33, "Andi")
    print(kiper.skor, kiper.julukan)
```

code snippet 5
```mojo
struct Kota:
    var penduduk: Int
    var sebutan: String
    def __init__(out self, penduduk: Int, sebutan: String):
        self.penduduk = penduduk
        self.sebutan = sebutan
def main():
    var ibukota = Kota(47, "Bogor")
    print(ibukota.penduduk, ibukota.sebutan)
```
## Kodingan 3: Mengonstruksi instans
Contoh:
```mojo
struct Siswa:
    var nomor: Int
    var nama: String

    def __init__(out self, nomor: Int, nama: String):
        self.nomor = nomor
        self.nama = nama

# Berlaku untuk initializer otomatis maupun buatan sendiri
var murid_baru = Siswa(1, "Halo")
```

code snippet 1
```mojo
@fieldwise_init
struct Buku:
    var halaman: Int
    var judul: String
def main():
    var novel = Buku(5, "Laskar")
    print(novel.judul)
```

code snippet 2
```mojo
@fieldwise_init
struct Mobil:
    var tahun: Int
    var merek: String
def main():
    var sedan = Mobil(12, "Toyota")
    print(sedan.merek)
```

code snippet 3
```mojo
@fieldwise_init
struct Produk:
    var harga: Int
    var label: String
def main():
    var barang = Produk(20, "Kopi")
    print(barang.label)
```

code snippet 4
```mojo
@fieldwise_init
struct Pemain:
    var skor: Int
    var julukan: String
def main():
    var kiper = Pemain(33, "Andi")
    print(kiper.julukan)
```

code snippet 5
```mojo
@fieldwise_init
struct Kota:
    var penduduk: Int
    var sebutan: String
def main():
    var ibukota = Kota(47, "Bogor")
    print(ibukota.sebutan)
```
**Kodingan 4: Overload initializer**
Contoh:
```mojo
struct AturanUlang:
    var maks_coba: Int
    var jeda_ms: Int
    # Overload praktis yang mendelegasikan ke initializer inti
    def __init__(out self):
        self = Self(3)  # Bentuk ringkas `Self.__init__(3)`
    # Initializer inti memberi jeda bawaan
    def __init__(out self, maks_coba: Int, jeda_ms: Int = 1000):
        self.maks_coba = maks_coba
        self.jeda_ms = jeda_ms
```

code snippet 1
```mojo
struct Buku:
    var halaman: Int
    var judul: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, halaman: Int, judul: Int = 1000):
        self.halaman = halaman
        self.judul = judul
def main():
    var novel = Buku()
    print(novel.halaman, novel.judul)
```

code snippet 2
```mojo
struct Mobil:
    var tahun: Int
    var merek: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, tahun: Int, merek: Int = 1000):
        self.tahun = tahun
        self.merek = merek
def main():
    var sedan = Mobil()
    print(sedan.tahun, sedan.merek)
```

code snippet 3
```mojo
struct Produk:
    var harga: Int
    var label: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, harga: Int, label: Int = 1000):
        self.harga = harga
        self.label = label
def main():
    var barang = Produk()
    print(barang.harga, barang.label)
```

code snippet 4
```mojo
struct Pemain:
    var skor: Int
    var julukan: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, skor: Int, julukan: Int = 1000):
        self.skor = skor
        self.julukan = julukan
def main():
    var kiper = Pemain()
    print(kiper.skor, kiper.julukan)
```

code snippet 5
```mojo
struct Kota:
    var penduduk: Int
    var sebutan: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, penduduk: Int, sebutan: Int = 1000):
        self.penduduk = penduduk
        self.sebutan = sebutan
def main():
    var ibukota = Kota()
    print(ibukota.penduduk, ibukota.sebutan)
```
**Kodingan 5: Beberapa cara konstruksi**
Contoh:
```mojo
var biasa = AturanUlang()
var gigih = AturanUlang(10)
var agresif = AturanUlang(10, 250)
```

code snippet 1
```mojo
struct Buku:
    var halaman: Int
    var judul: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, halaman: Int, judul: Int = 1000):
        self.halaman = halaman
        self.judul = judul
def main():
    var satu = Buku()
    var dua = Buku(5)
    var tiga = Buku(5, 250)
    print(satu.halaman, dua.halaman, tiga.judul)
```

code snippet 2
```mojo
struct Mobil:
    var tahun: Int
    var merek: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, tahun: Int, merek: Int = 1000):
        self.tahun = tahun
        self.merek = merek
def main():
    var satu = Mobil()
    var dua = Mobil(12)
    var tiga = Mobil(12, 250)
    print(satu.tahun, dua.tahun, tiga.merek)
```

code snippet 3
```mojo
struct Produk:
    var harga: Int
    var label: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, harga: Int, label: Int = 1000):
        self.harga = harga
        self.label = label
def main():
    var satu = Produk()
    var dua = Produk(20)
    var tiga = Produk(20, 250)
    print(satu.harga, dua.harga, tiga.label)
```

code snippet 4
```mojo
struct Pemain:
    var skor: Int
    var julukan: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, skor: Int, julukan: Int = 1000):
        self.skor = skor
        self.julukan = julukan
def main():
    var satu = Pemain()
    var dua = Pemain(33)
    var tiga = Pemain(33, 250)
    print(satu.skor, dua.skor, tiga.julukan)
```

code snippet 5
```mojo
struct Kota:
    var penduduk: Int
    var sebutan: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, penduduk: Int, sebutan: Int = 1000):
        self.penduduk = penduduk
        self.sebutan = sebutan
def main():
    var satu = Kota()
    var dua = Kota(47)
    var tiga = Kota(47, 250)
    print(satu.penduduk, dua.penduduk, tiga.sebutan)
```
**Kodingan 6: Konversi implisit ke Optional**
Contoh:
```mojo
var salam: Optional[String] = None
salam = String("Halo!")
```

code snippet 1
```mojo
def main():
    var novel: Optional[String] = None
    novel = String("Laskar")
    print(novel.value())
```

code snippet 2
```mojo
def main():
    var sedan: Optional[String] = None
    sedan = String("Toyota")
    print(sedan.value())
```

code snippet 3
```mojo
def main():
    var barang: Optional[String] = None
    barang = String("Kopi")
    print(barang.value())
```

code snippet 4
```mojo
def main():
    var kiper: Optional[String] = None
    kiper = String("Andi")
    print(kiper.value())
```

code snippet 5
```mojo
def main():
    var ibukota: Optional[String] = None
    ibukota = String("Bogor")
    print(ibukota.value())
```
**Kodingan 7: Initializer bertanda @implicit**
Contoh:
```mojo
struct Tujuan:
    @implicit
    def __init__(out self, asal: Sumber):
        # ...
```

code snippet 1
```mojo
struct Buku:
    var halaman: Int
    @implicit
    def __init__(out self, asal: Int):
        self.halaman = asal
def main():
    var novel: Buku = 5
    print(novel.halaman)
```

code snippet 2
```mojo
struct Mobil:
    var tahun: Int
    @implicit
    def __init__(out self, asal: Int):
        self.tahun = asal
def main():
    var sedan: Mobil = 12
    print(sedan.tahun)
```

code snippet 3
```mojo
struct Produk:
    var harga: Int
    @implicit
    def __init__(out self, asal: Int):
        self.harga = asal
def main():
    var barang: Produk = 20
    print(barang.harga)
```

code snippet 4
```mojo
struct Pemain:
    var skor: Int
    @implicit
    def __init__(out self, asal: Int):
        self.skor = asal
def main():
    var kiper: Pemain = 33
    print(kiper.skor)
```

code snippet 5
```mojo
struct Kota:
    var penduduk: Int
    @implicit
    def __init__(out self, asal: Int):
        self.penduduk = asal
def main():
    var ibukota: Kota = 47
    print(ibukota.penduduk)
```
**Kodingan 8: Konversi implisit pada bilangan kompleks**
Contoh:
```mojo
struct Kompleks:
    var nyata: Float64
    var khayal: Float64
    def __init__(out self, nyata: Float64, khayal: Float64):
        self.nyata = nyata
        self.khayal = khayal
    @implicit
    def __init__(out self, value: Float64):
        self = Kompleks(value, 0.0)
def kuadrat_besar(angka: Kompleks) -> Float64:
    return angka.nyata * angka.nyata + angka.khayal * angka.khayal
def main():
    # 1.6 dikonversi implisit menjadi Kompleks(1.6, 0.0)
    var bilangan: Kompleks = 1.6
    # 3.0 dikonversi implisit saat pemanggilan
    var hasil = kuadrat_besar(3.0)
```

code snippet 1
```mojo
struct Buku:
    var halaman: Float64
    var judul: Float64
    def __init__(out self, halaman: Float64, judul: Float64):
        self.halaman = halaman
        self.judul = judul
    @implicit
    def __init__(out self, value: Float64):
        self = Buku(value, 0.0)
def buka(novel: Buku) -> Float64:
    return novel.halaman * novel.halaman + novel.judul * novel.judul
def main():
    var satu: Buku = 5.0
    print(buka(satu), buka(3.0))
```

code snippet 2
```mojo
struct Mobil:
    var tahun: Float64
    var merek: Float64
    def __init__(out self, tahun: Float64, merek: Float64):
        self.tahun = tahun
        self.merek = merek
    @implicit
    def __init__(out self, value: Float64):
        self = Mobil(value, 0.0)
def nyalakan(sedan: Mobil) -> Float64:
    return sedan.tahun * sedan.tahun + sedan.merek * sedan.merek
def main():
    var satu: Mobil = 12.0
    print(nyalakan(satu), nyalakan(3.0))
```

code snippet 3
```mojo
struct Produk:
    var harga: Float64
    var label: Float64
    def __init__(out self, harga: Float64, label: Float64):
        self.harga = harga
        self.label = label
    @implicit
    def __init__(out self, value: Float64):
        self = Produk(value, 0.0)
def pajang(barang: Produk) -> Float64:
    return barang.harga * barang.harga + barang.label * barang.label
def main():
    var satu: Produk = 20.0
    print(pajang(satu), pajang(3.0))
```

code snippet 4
```mojo
struct Pemain:
    var skor: Float64
    var julukan: Float64
    def __init__(out self, skor: Float64, julukan: Float64):
        self.skor = skor
        self.julukan = julukan
    @implicit
    def __init__(out self, value: Float64):
        self = Pemain(value, 0.0)
def sambut(kiper: Pemain) -> Float64:
    return kiper.skor * kiper.skor + kiper.julukan * kiper.julukan
def main():
    var satu: Pemain = 33.0
    print(sambut(satu), sambut(3.0))
```

code snippet 5
```mojo
struct Kota:
    var penduduk: Float64
    var sebutan: Float64
    def __init__(out self, penduduk: Float64, sebutan: Float64):
        self.penduduk = penduduk
        self.sebutan = sebutan
    @implicit
    def __init__(out self, value: Float64):
        self = Kota(value, 0.0)
def umumkan(ibukota: Kota) -> Float64:
    return ibukota.penduduk * ibukota.penduduk + ibukota.sebutan * ibukota.sebutan
def main():
    var satu: Kota = 47.0
    print(umumkan(satu), umumkan(3.0))
```
**Kodingan 9: Sintaks kurung kurawal**
Contoh:
```mojo  
# Daripada konstruksi tipe lengkap ini:
kuadrat_besar(Kompleks(nyata=3.0, khayal=0.0))
kuadrat_besar(Kompleks(3.0, 0.0))
kuadrat_besar(Kompleks(value=3.0))
kuadrat_besar(Kompleks(3.0))
# Dengan kurung kurawal:
kuadrat_besar({nyata=3.0, khayal=0.0})
kuadrat_besar({3.0, 0.0})
kuadrat_besar({value=3.0})
kuadrat_besar({3.0})

code snippet 1
```mojo
struct Buku:
    var halaman: Float64
    var judul: Float64
    def __init__(out self, halaman: Float64, judul: Float64):
        self.halaman = halaman
        self.judul = judul
    @implicit
    def __init__(out self, value: Float64):
        self = Buku(value, 0.0)
def buka(novel: Buku) -> Float64:
    return novel.halaman * novel.halaman + novel.judul * novel.judul
def main():
    print(buka({halaman=5.0, judul=0.0}))
    print(buka({5.0, 1.0}))
    print(buka({value=2.0}))
    print(buka({4.0}))
```

code snippet 2
```mojo
struct Mobil:
    var tahun: Float64
    var merek: Float64
    def __init__(out self, tahun: Float64, merek: Float64):
        self.tahun = tahun
        self.merek = merek
    @implicit
    def __init__(out self, value: Float64):
        self = Mobil(value, 0.0)
def nyalakan(sedan: Mobil) -> Float64:
    return sedan.tahun * sedan.tahun + sedan.merek * sedan.merek
def main():
    print(nyalakan({tahun=12.0, merek=0.0}))
    print(nyalakan({12.0, 1.0}))
    print(nyalakan({value=2.0}))
    print(nyalakan({4.0}))
```

code snippet 3
```mojo
struct Produk:
    var harga: Float64
    var label: Float64
    def __init__(out self, harga: Float64, label: Float64):
        self.harga = harga
        self.label = label
    @implicit
    def __init__(out self, value: Float64):
        self = Produk(value, 0.0)
def pajang(barang: Produk) -> Float64:
    return barang.harga * barang.harga + barang.label * barang.label
def main():
    print(pajang({harga=20.0, label=0.0}))
    print(pajang({20.0, 1.0}))
    print(pajang({value=2.0}))
    print(pajang({4.0}))
```

code snippet 4
```mojo
struct Pemain:
    var skor: Float64
    var julukan: Float64
    def __init__(out self, skor: Float64, julukan: Float64):
        self.skor = skor
        self.julukan = julukan
    @implicit
    def __init__(out self, value: Float64):
        self = Pemain(value, 0.0)
def sambut(kiper: Pemain) -> Float64:
    return kiper.skor * kiper.skor + kiper.julukan * kiper.julukan
def main():
    print(sambut({skor=33.0, julukan=0.0}))
    print(sambut({33.0, 1.0}))
    print(sambut({value=2.0}))
    print(sambut({4.0}))
```

code snippet 5
```mojo
struct Kota:
    var penduduk: Float64
    var sebutan: Float64
    def __init__(out self, penduduk: Float64, sebutan: Float64):
        self.penduduk = penduduk
        self.sebutan = sebutan
    @implicit
    def __init__(out self, value: Float64):
        self = Kota(value, 0.0)
def umumkan(ibukota: Kota) -> Float64:
    return ibukota.penduduk * ibukota.penduduk + ibukota.sebutan * ibukota.sebutan
def main():
    print(umumkan({penduduk=47.0, sebutan=0.0}))
    print(umumkan({47.0, 1.0}))
    print(umumkan({value=2.0}))
    print(umumkan({4.0}))
```
**Kodingan 10: Tipe tanpa initializer**
Contoh:
```mojo
struct KodeHTTP:
    comptime OK = 200
    comptime TIDAK_DITEMUKAN = 404
    comptime GALAT_SERVER = 500
    @staticmethod
    def sukses(kode: Int) -> Bool:
        # 2xx adalah kelas status sukses HTTP
        return 200 <= kode < 300
```

code snippet 1
```mojo
struct Buku:
    comptime BAWAH = 5
    comptime ATAS = 5 + 100
    @staticmethod
    def buka(angka: Int) -> Bool:
        return Buku.BAWAH <= angka < Buku.ATAS
def main():
    print(Buku.BAWAH, Buku.buka(5 + 1))
```

code snippet 2
```mojo
struct Mobil:
    comptime BAWAH = 12
    comptime ATAS = 12 + 100
    @staticmethod
    def nyalakan(angka: Int) -> Bool:
        return Mobil.BAWAH <= angka < Mobil.ATAS
def main():
    print(Mobil.BAWAH, Mobil.nyalakan(12 + 1))
```

code snippet 3
```mojo
struct Produk:
    comptime BAWAH = 20
    comptime ATAS = 20 + 100
    @staticmethod
    def pajang(angka: Int) -> Bool:
        return Produk.BAWAH <= angka < Produk.ATAS
def main():
    print(Produk.BAWAH, Produk.pajang(20 + 1))
```

code snippet 4
```mojo
struct Pemain:
    comptime BAWAH = 33
    comptime ATAS = 33 + 100
    @staticmethod
    def sambut(angka: Int) -> Bool:
        return Pemain.BAWAH <= angka < Pemain.ATAS
def main():
    print(Pemain.BAWAH, Pemain.sambut(33 + 1))
```

code snippet 5
```mojo
struct Kota:
    comptime BAWAH = 47
    comptime ATAS = 47 + 100
    @staticmethod
    def umumkan(angka: Int) -> Bool:
        return Kota.BAWAH <= angka < Kota.ATAS
def main():
    print(Kota.BAWAH, Kota.umumkan(47 + 1))
```
**Kodingan 11: Memakai tipe tanpa initializer**
Contoh:
```mojo
def tangani(kode_status: Int) -> String:
    if KodeHTTP.sukses(kode_status):
        return "ok"
    return "gagal"
```

code snippet 1
```mojo
struct Buku:
    comptime BAWAH = 5
    comptime ATAS = 5 + 100
    @staticmethod
    def buka(angka: Int) -> Bool:
        return Buku.BAWAH <= angka < Buku.ATAS
def tangani(angka: Int) -> String:
    if Buku.buka(angka):
        return "Laskar"
    return "gagal"
def main():
    print(tangani(5 + 1), tangani(0))
```

code snippet 2
```mojo
struct Mobil:
    comptime BAWAH = 12
    comptime ATAS = 12 + 100
    @staticmethod
    def nyalakan(angka: Int) -> Bool:
        return Mobil.BAWAH <= angka < Mobil.ATAS
def tangani(angka: Int) -> String:
    if Mobil.nyalakan(angka):
        return "Toyota"
    return "gagal"
def main():
    print(tangani(12 + 1), tangani(0))
```

code snippet 3
```mojo
struct Produk:
    comptime BAWAH = 20
    comptime ATAS = 20 + 100
    @staticmethod
    def pajang(angka: Int) -> Bool:
        return Produk.BAWAH <= angka < Produk.ATAS
def tangani(angka: Int) -> String:
    if Produk.pajang(angka):
        return "Kopi"
    return "gagal"
def main():
    print(tangani(20 + 1), tangani(0))
```

code snippet 4
```mojo
struct Pemain:
    comptime BAWAH = 33
    comptime ATAS = 33 + 100
    @staticmethod
    def sambut(angka: Int) -> Bool:
        return Pemain.BAWAH <= angka < Pemain.ATAS
def tangani(angka: Int) -> String:
    if Pemain.sambut(angka):
        return "Andi"
    return "gagal"
def main():
    print(tangani(33 + 1), tangani(0))
```

code snippet 5
```mojo
struct Kota:
    comptime BAWAH = 47
    comptime ATAS = 47 + 100
    @staticmethod
    def umumkan(angka: Int) -> Bool:
        return Kota.BAWAH <= angka < Kota.ATAS
def tangani(angka: Int) -> String:
    if Kota.umumkan(angka):
        return "Bogor"
    return "gagal"
def main():
    print(tangani(47 + 1), tangani(0))
```
**Kodingan 12: Menyalin secara eksplisit**
Contoh:
```mojo
var salinannya = nilai.copy()  # sama dengan TipeNilai(copy=nilai)
```

code snippet 1
```mojo
@fieldwise_init
struct Buku(Copyable):
    var halaman: Int
def main():
    var novel = Buku(5)
    var salinan = novel.copy()
    salinan.halaman += 1
    print(novel.halaman, salinan.halaman)
```

code snippet 2
```mojo
@fieldwise_init
struct Mobil(Copyable):
    var tahun: Int
def main():
    var sedan = Mobil(12)
    var kembaran = sedan.copy()
    kembaran.tahun += 1
    print(sedan.tahun, kembaran.tahun)
```

code snippet 3
```mojo
@fieldwise_init
struct Produk(Copyable):
    var harga: Int
def main():
    var barang = Produk(20)
    var tiruan = barang.copy()
    tiruan.harga += 1
    print(barang.harga, tiruan.harga)
```

code snippet 4
```mojo
@fieldwise_init
struct Pemain(Copyable):
    var skor: Int
def main():
    var kiper = Pemain(33)
    var cadangan = kiper.copy()
    cadangan.skor += 1
    print(kiper.skor, cadangan.skor)
```

code snippet 5
```mojo
@fieldwise_init
struct Kota(Copyable):
    var penduduk: Int
def main():
    var ibukota = Kota(47)
    var kembar = ibukota.copy()
    kembar.penduduk += 1
    print(ibukota.penduduk, kembar.penduduk)
```
**Kodingan 13: Memanggil move initializer**
Contoh:
```mojo
TipeNilai(move=nilai^)
```

code snippet 1
```mojo
@fieldwise_init
struct Buku(Copyable):
    var halaman: Int
def main():
    var novel = Buku(5)
    var salinan = Buku(move=novel^)
    print(salinan.halaman)
```

code snippet 2
```mojo
@fieldwise_init
struct Mobil(Copyable):
    var tahun: Int
def main():
    var sedan = Mobil(12)
    var kembaran = Mobil(move=sedan^)
    print(kembaran.tahun)
```

code snippet 3
```mojo
@fieldwise_init
struct Produk(Copyable):
    var harga: Int
def main():
    var barang = Produk(20)
    var tiruan = Produk(move=barang^)
    print(tiruan.harga)
```

code snippet 4
```mojo
@fieldwise_init
struct Pemain(Copyable):
    var skor: Int
def main():
    var kiper = Pemain(33)
    var cadangan = Pemain(move=kiper^)
    print(cadangan.skor)
```

code snippet 5
```mojo
@fieldwise_init
struct Kota(Copyable):
    var penduduk: Int
def main():
    var ibukota = Kota(47)
    var kembar = Kota(move=ibukota^)
    print(kembar.penduduk)
```
**Kodingan 14: Signature copy initializer**
Contoh:
```mojo
def __init__(out self, *, copy: Self):
    # ...
```

code snippet 1
```mojo
struct Buku(Copyable):
    var halaman: Int
    def __init__(out self, halaman: Int):
        self.halaman = halaman
    def __init__(out self, *, copy: Self):
        print("menyalin Buku")
        self.halaman = copy.halaman
def main():
    var novel = Buku(5)
    var salinan = novel.copy()
    print(salinan.halaman)
```

code snippet 2
```mojo
struct Mobil(Copyable):
    var tahun: Int
    def __init__(out self, tahun: Int):
        self.tahun = tahun
    def __init__(out self, *, copy: Self):
        print("menyalin Mobil")
        self.tahun = copy.tahun
def main():
    var sedan = Mobil(12)
    var kembaran = sedan.copy()
    print(kembaran.tahun)
```

code snippet 3
```mojo
struct Produk(Copyable):
    var harga: Int
    def __init__(out self, harga: Int):
        self.harga = harga
    def __init__(out self, *, copy: Self):
        print("menyalin Produk")
        self.harga = copy.harga
def main():
    var barang = Produk(20)
    var tiruan = barang.copy()
    print(tiruan.harga)
```

code snippet 4
```mojo
struct Pemain(Copyable):
    var skor: Int
    def __init__(out self, skor: Int):
        self.skor = skor
    def __init__(out self, *, copy: Self):
        print("menyalin Pemain")
        self.skor = copy.skor
def main():
    var kiper = Pemain(33)
    var cadangan = kiper.copy()
    print(cadangan.skor)
```

code snippet 5
```mojo
struct Kota(Copyable):
    var penduduk: Int
    def __init__(out self, penduduk: Int):
        self.penduduk = penduduk
    def __init__(out self, *, copy: Self):
        print("menyalin Kota")
        self.penduduk = copy.penduduk
def main():
    var ibukota = Kota(47)
    var kembar = ibukota.copy()
    print(kembar.penduduk)
```
**Kodingan 15: Menyalin dalam kode generik**
Contoh:
```mojo
def salin_kembali[T: Copyable](asal: T) -> T:
    var tiruan = asal.copy()
    return tiruan^
```

code snippet 1
```mojo
def buka[T: Copyable](asal: T) -> T:
    var tiruan = asal.copy()
    return tiruan^
def main():
    var novel = String("Laskar")
    print(buka(novel), buka(5))
```

code snippet 2
```mojo
def nyalakan[T: Copyable](asal: T) -> T:
    var tiruan = asal.copy()
    return tiruan^
def main():
    var sedan = String("Toyota")
    print(nyalakan(sedan), nyalakan(12))
```

code snippet 3
```mojo
def pajang[T: Copyable](asal: T) -> T:
    var tiruan = asal.copy()
    return tiruan^
def main():
    var barang = String("Kopi")
    print(pajang(barang), pajang(20))
```

code snippet 4
```mojo
def sambut[T: Copyable](asal: T) -> T:
    var tiruan = asal.copy()
    return tiruan^
def main():
    var kiper = String("Andi")
    print(sambut(kiper), sambut(33))
```

code snippet 5
```mojo
def umumkan[T: Copyable](asal: T) -> T:
    var tiruan = asal.copy()
    return tiruan^
def main():
    var ibukota = String("Bogor")
    print(umumkan(ibukota), umumkan(47))
```
**Kodingan 16: Mengalihkan kepemilikan**
Contoh:
```mojo
var aturan = AturanUlang(3, 1000)
var penerima = aturan^
```

code snippet 1
```mojo
struct Buku:
    var halaman: Int
    var judul: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, halaman: Int, judul: Int = 1000):
        self.halaman = halaman
        self.judul = judul
def main():
    var novel = Buku(5, 1000)
    var salinan = novel^
    print(salinan.halaman)
```

code snippet 2
```mojo
struct Mobil:
    var tahun: Int
    var merek: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, tahun: Int, merek: Int = 1000):
        self.tahun = tahun
        self.merek = merek
def main():
    var sedan = Mobil(12, 1000)
    var kembaran = sedan^
    print(kembaran.tahun)
```

code snippet 3
```mojo
struct Produk:
    var harga: Int
    var label: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, harga: Int, label: Int = 1000):
        self.harga = harga
        self.label = label
def main():
    var barang = Produk(20, 1000)
    var tiruan = barang^
    print(tiruan.harga)
```

code snippet 4
```mojo
struct Pemain:
    var skor: Int
    var julukan: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, skor: Int, julukan: Int = 1000):
        self.skor = skor
        self.julukan = julukan
def main():
    var kiper = Pemain(33, 1000)
    var cadangan = kiper^
    print(cadangan.skor)
```

code snippet 5
```mojo
struct Kota:
    var penduduk: Int
    var sebutan: Int
    def __init__(out self):
        self = Self(3)
    def __init__(out self, penduduk: Int, sebutan: Int = 1000):
        self.penduduk = penduduk
        self.sebutan = sebutan
def main():
    var ibukota = Kota(47, 1000)
    var kembar = ibukota^
    print(kembar.penduduk)
```
**Kodingan 17: Signature move initializer**
Contoh:
```mojo
def __init__(out self, *, deinit move: Self):
    # ...
```

code snippet 1
```mojo
struct Buku(Movable):
    var halaman: String
    def __init__(out self, halaman: String):
        self.halaman = halaman
    def __init__(out self, *, deinit move: Self):
        print("memindahkan Buku")
        self.halaman = move.halaman^
def main():
    var novel = Buku("Laskar")
    var salinan = novel^
    print(salinan.halaman)
```

code snippet 2
```mojo
struct Mobil(Movable):
    var tahun: String
    def __init__(out self, tahun: String):
        self.tahun = tahun
    def __init__(out self, *, deinit move: Self):
        print("memindahkan Mobil")
        self.tahun = move.tahun^
def main():
    var sedan = Mobil("Toyota")
    var kembaran = sedan^
    print(kembaran.tahun)
```

code snippet 3
```mojo
struct Produk(Movable):
    var harga: String
    def __init__(out self, harga: String):
        self.harga = harga
    def __init__(out self, *, deinit move: Self):
        print("memindahkan Produk")
        self.harga = move.harga^
def main():
    var barang = Produk("Kopi")
    var tiruan = barang^
    print(tiruan.harga)
```

code snippet 4
```mojo
struct Pemain(Movable):
    var skor: String
    def __init__(out self, skor: String):
        self.skor = skor
    def __init__(out self, *, deinit move: Self):
        print("memindahkan Pemain")
        self.skor = move.skor^
def main():
    var kiper = Pemain("Andi")
    var cadangan = kiper^
    print(cadangan.skor)
```

code snippet 5
```mojo
struct Kota(Movable):
    var penduduk: String
    def __init__(out self, penduduk: String):
        self.penduduk = penduduk
    def __init__(out self, *, deinit move: Self):
        print("memindahkan Kota")
        self.penduduk = move.penduduk^
def main():
    var ibukota = Kota("Bogor")
    var kembar = ibukota^
    print(kembar.penduduk)
```
**Kodingan 18: Tipe immovable**
Contoh:
```mojo
struct Terpaku(not Movable):
    var angka: Int
    def __init__(out self, angka: Int):
        self.angka = angka
```

code snippet 1
```mojo
struct Buku(not Movable):
    var halaman: Int
    def __init__(out self, halaman: Int):
        self.halaman = halaman
def main():
    var novel = Buku(5)
    ref salinan = novel
    salinan.halaman += 1
    print(novel.halaman)
```

code snippet 2
```mojo
struct Mobil(not Movable):
    var tahun: Int
    def __init__(out self, tahun: Int):
        self.tahun = tahun
def main():
    var sedan = Mobil(12)
    ref kembaran = sedan
    kembaran.tahun += 1
    print(sedan.tahun)
```

code snippet 3
```mojo
struct Produk(not Movable):
    var harga: Int
    def __init__(out self, harga: Int):
        self.harga = harga
def main():
    var barang = Produk(20)
    ref tiruan = barang
    tiruan.harga += 1
    print(barang.harga)
```

code snippet 4
```mojo
struct Pemain(not Movable):
    var skor: Int
    def __init__(out self, skor: Int):
        self.skor = skor
def main():
    var kiper = Pemain(33)
    ref cadangan = kiper
    cadangan.skor += 1
    print(kiper.skor)
```

code snippet 5
```mojo
struct Kota(not Movable):
    var penduduk: Int
    def __init__(out self, penduduk: Int):
        self.penduduk = penduduk
def main():
    var ibukota = Kota(47)
    ref kembar = ibukota
    kembar.penduduk += 1
    print(ibukota.penduduk)
```
**Kodingan 19: Transfer tanpa memindahkan**
Contoh:
```mojo
@fieldwise_init
struct Diam(Movable where False):
    pass
def pakai_diam(var arg: Diam):
    pass
def main():
    var benda = Diam()
    pakai_diam(benda^)   # ini berjalan
```

code snippet 1
```mojo
@fieldwise_init
struct Buku(Movable where False):
    var halaman: Int
def buka(var arg: Buku):
    print(arg.halaman)
def main():
    var novel = Buku(5)
    buka(novel^)
```

code snippet 2
```mojo
@fieldwise_init
struct Mobil(Movable where False):
    var tahun: Int
def nyalakan(var arg: Mobil):
    print(arg.tahun)
def main():
    var sedan = Mobil(12)
    nyalakan(sedan^)
```

code snippet 3
```mojo
@fieldwise_init
struct Produk(Movable where False):
    var harga: Int
def pajang(var arg: Produk):
    print(arg.harga)
def main():
    var barang = Produk(20)
    pajang(barang^)
```

code snippet 4
```mojo
@fieldwise_init
struct Pemain(Movable where False):
    var skor: Int
def sambut(var arg: Pemain):
    print(arg.skor)
def main():
    var kiper = Pemain(33)
    sambut(kiper^)
```

code snippet 5
```mojo
@fieldwise_init
struct Kota(Movable where False):
    var penduduk: Int
def umumkan(var arg: Kota):
    print(arg.penduduk)
def main():
    var ibukota = Kota(47)
    umumkan(ibukota^)
```

## Security and Privacy
Tidak ada dampak khusus

## Technical Summary
Nilai dibuat lewat initializer, disalin lewat copy initializer, atau dipindahkan lewat move initializer. Mojo bisa mensintesis sebagian initializer tersebut.

## Spesifications
    Bahasa: Mojo
    Cakupan: pembuatan, penyalinan, dan pemindahan nilai

## Compability
| Atribut | Keterangan |
|:---|:---|
| **Technology / Platform** | Linux (Bare Metal / VM). |
| **Compatibility & Support Notes** | Full support for Mojo debug, crash traces, and error traces from the error site to `main()`. Requires `libncurses6` (`libncurses.so.6`). |

## Reference
    Modular. (n.d.). Creating values. Mojo Manual. https://mojolang.org/docs/manual/lifecycle/life/
