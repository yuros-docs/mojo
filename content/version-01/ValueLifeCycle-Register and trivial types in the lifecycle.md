---
date: 2026-12-24T09:00:00+07:00
title: registri dan tipe trivial dalam siklus hidup
group: value lifecycle
sorts: 25
terms: programming
owner: nayla dwi maharani
description: siklus hidup tipe register dan tipe register trivial
--- 

## General
Nilai Mojo mengikuti siklus hidup yang sama, tetapi tiap tipe menjalani tahapannya dengan cara berbeda. Initializer membuat nilai. Kode bisa menyalin, memindahkan, atau mengalihkannya ke pemilik baru. Akhirnya Mojo menghancurkannya setelah pemakaian terakhir. Sebagian besar tipe memungkinkan Anda mengatur tahapan ini.  
Sebagian nilai hampir tidak butuh semua itu. Int hanyalah delapan byte bilangan bulat: tanpa memori heap, tanpa file terbuka, tanpa reference count. Salin bit-nya dan Anda punya nilai kedua yang lengkap. Buang bit-nya dan tidak ada yang hilang. Untuk nilai seperti ini, setiap tahap yang bisa dikustomisasi hanyalah tahap yang bisa salah.  
Mojo memungkinkan tipe melepaskan kendali atas tahapan yang tidak dibutuhkannya. Tipe register melepaskan kendali atas pemindahan. Tipe register trivial juga melepaskan kendali atas penyalinan dan penghancuran. Halaman ini menelusuri satu contoh dari masing-masing.

**Nilai yang hanyalah bit-bitnya**
Nilai kecil dan mandiri bisa berada di register dan berpindah antar fungsi tanpa lewat memori.  
Mojo menyebut tipe register-passable jika nilainya bekerja seperti ini. Int, UInt8, Float64, Bool, vektor SIMD, dan Pointer semuanya register-passable. String tidak: bit-nya berisi alamat buffer heap miliknya, sehingga string tidak bisa dianggap sekadar bit.

**Tiga siklus hidup**
Halaman ini memakai dua tipe contoh di samping tipe biasa seperti String: 
Descriptor, tipe register yang menyimpan file descriptor sistem operasi. Nilainya satu integer, tetapi integer itu menunjuk file terbuka yang harus ditutup.
Sample, tipe register trivial yang menyimpan satu sampel audio. Ia tidak memiliki apa pun selain bit-nya.

**Kendali yang tersedia untuk tiap jenis tipe:**
| Tahap | Tipe biasa | Tipe register | Tipe register trivial |
|:---|:---|:---|:---|
| Buat | Initializer Anda | Initializer Anda | Initializer Anda |
| Salin | Opsional; salinan kustom boleh | Opsional; salinan kustom boleh | Implisit; selalu salinan bit |
| Pindah | Move kustom boleh; bisa ditolak | Selalu salinan bit | Selalu salinan bit |
| Transfer | Mengakhiri yang asli | Mengakhiri yang asli | Menyalin; yang asli tetap ada |
| Hancurkan | Kustom, otomatis, atau eksplisit | Kustom, otomatis, atau eksplisit | Tidak melakukan apa pun |   

Sisa halaman ini membahas baris-baris tersebut.

**Pembuatan**  
Ketiga jenis tipe membuat nilai dengan cara yang sama, yaitu lewat initializer. Bedanya pada apa yang boleh disimpan field. Buat struct memenuhi RegisterPassable agar menjadi tipe register: Lihat Example 1 pada bagian Contoh utama.  
Buat struct memenuhi TrivialRegisterPassable agar menjadi tipe register trivial:  
Lihat Example 2 pada bagian Contoh utama. Setiap field tipe register harus register-passable, dan setiap field tipe register trivial harus trivial. Field String tidak bisa dikompilasi pada keduanya. Sample boleh berisi nilai trivial lain, tetapi tidak boleh Descriptor, karena Descriptor punya tugas pembersihan:  
Lihat Example 3 pada bagian Contoh utama.

**Penyalinan**  
Tipe register disalin seperti tipe biasa. Ia tidak bisa disalin sampai Anda menambahkan Copyable, dan boleh mendefinisikan copy initializer sendiri jika menyalin berarti lebih dari menduplikasi bit. Untuk Descriptor, menyalin harus membuka descriptor kedua untuk file yang sama.  
Tipe register trivial selalu disalin dengan menduplikasi bit, secara implisit. Setiap penetapan dan setiap argumen mendapat salinan sendiri tanpa memanggil copy(). Anda tidak bisa menulis copy initializer-nya:  
Lihat Example 4 pada bagian Contoh utama.  
Ketiga nilai tidak pernah saling memengaruhi.

**Pemindahan**  
Tipe biasa boleh mendefinisikan move initializer kustom, atau menolak pemindahan dengan not Movable. Tipe register dan register trivial melepaskan kedua pilihan itu. Mojo memindahkan nilainya dengan menyalin bit, sehingga Anda tidak bisa menulis move initializer, dan tipe tidak bisa menolak Movable. Nilai yang tidak punya alamat untuk dilindungi tidak punya alasan untuk diam di satu tempat.

**Transfer**  
Sigil transfer (^) menawarkan kepemilikan nilai kepada pemilik baru. Pada tipe register, cara kerjanya sama seperti tipe biasa. Setelah var keeper = log_fd^, descriptor menjadi milik keeper, dan log_fd selesai. Descriptor memiliki file terbuka, jadi kepemilikan punya arti dan tanggung jawab nyata. Nilai trivial tidak punya apa pun untuk diserahkan: tanpa buffer, file, atau pembersihan. Jadi ^ pada nilai trivial membuat salinan, dan yang asli tetap bisa dipakai:  
Lihat Example 5 pada bagian Contoh utama. Compiler memperingatkan bahwa transfer tidak berefek dan menawarkan untuk menghapus sigil. Terima tawaran itu. ^ memberi tahu pembaca bahwa yang asli sudah selesai, padahal untuk nilai trivial itu tidak benar. Hal yang sama berlaku untuk tipe trivial buatan Anda: amplify(raw^, 2.0) menyalin raw persis seperti amplify(raw, 2.0). Simpan sigil untuk nilai yang memiliki sesuatu.

**Penghancuran**  
Nilai register mati seperti nilai lain: pada pemakaian terakhirnya, lewat deinitializer. Descriptor menutup file di sana. Tipe register juga bisa mewajibkan penghancuran eksplisit, sehingga lupa melepaskannya membuat kompilasi gagal: 
Lihat Example 6 pada bagian Contoh utama. Nilai trivial juga mati pada pemakaian terakhirnya, tetapi tidak ada yang dijalankan dan tidak ada perubahan yang teramati. Tipe register trivial tidak bisa mendefinisikan deinitializer atau mewajibkan penghancuran eksplisit. Nilai tanpa sesuatu untuk dibersihkan tidak punya pembersihan yang bisa terlupa.

**Siklus hidup trivial tanpa trait**  
Struct tidak harus mendeklarasikan TrivialRegisterPassable agar penyalinan dan penghancurannya trivial. Jika Mojo membuatkan copy initializer dan deinitializer, dan setiap field trivial, tahapan itu juga trivial:  
Lihat Example 7 pada bagian Contoh utama. Pixel disalin dan mati sebagai bit biasa, tetapi tidak bisa disalin implisit, sehingga salinan tetap terlihat di kode: var backup = pixel.copy().  
Dua hal membuat suatu tahap menjadi non-trivial. Field yang tidak trivial, seperti String, membuat penyalinan dan penghancuran non-trivial. __deinit__() tulisan tangan hanya membuat penghancuran non-trivial; penyalinan tetap trivial.

**Memeriksa siklus hidup dalam kode generik**  
Kode generik kadang bergantung pada nilai yang hanya berupa bit. Gunakan predikat comptime di std.traits untuk menanyakan tiap tahap:  
Lihat Example 8 pada bagian Contoh utama. is_trivially_copyable[T] bernilai benar jika T Copyable dan menyalin bit-nya tidak punya efek samping.
is_trivially_movable[T] bernilai benar jika T Movable dan memindahkan bit-nya tidak punya efek samping. Ini berlaku untuk sebagian besar tipe, termasuk String, sehingga perbedaan antar tipe biasanya ada pada penyalinan dan penghancuran.
is_trivially_deinitable[T] bernilai benar jika T Deinitable dan deinisialisasinya tidak melakukan apa pun.  Contohnya, fungsi berikut menambahkan byte mentah sebuah nilai ke buffer, seperti penulis file biner. Menyalin nilai sebagai byte hanya benar jika penyalinannya trivial, sehingga fungsi ini memastikannya dengan assert:  
Lihat Example 9 pada bagian Contoh utama. Header berisi dua integer, sehingga lolos. Header dengan field String gagal saat kompilasi dengan pesan assertion, karena byte-nya berisi alamat yang tidak bermakna setelah ditulis ke file.

## Attribute
| Istilah | Keterangan |
|:---|:---|
| `__deinit__()` | Deinitializer yang dipanggil saat nilai dihancurkan |
| `ASAP` | Nilai dihancurkan segera setelah pemakaian terakhir |
| `deinit self` | Konvensi argumen untuk deinitializer |
| `Origin` | Menjaga pemilik tetap hidup selama pointer dipakai |
| `_` | Discard pattern untuk memperpanjang lifetime | 

## Example
**Example 1: Tipe register**  
**Contoh utama**
```mojo
from std.ffi import external_call

struct Berkas(RegisterPassable):
    var fd: Int32

    def __init__(out self, fd: Int32):
        self.fd = fd

    def __deinit__(deinit self):
        # Angkanya kecil; file yang ditunjuknya tidak
        _ = external_call["close", Int32](self.fd)
```

**code snippet 1**
```mojo
from std.ffi import external_call

struct Buku(RegisterPassable):
    var halaman: Int32

    def __init__(out self, halaman: Int32):
        self.halaman = halaman

    def __deinit__(deinit self):
        _ = external_call["close", Int32](self.halaman)

def main():
    var novel = Buku(-1)  # -1 bukan file sungguhan, aman untuk latihan
    print(novel.halaman)
```

**code snippet 2**
```mojo
from std.ffi import external_call

struct Mobil(RegisterPassable):
    var roda: Int32

    def __init__(out self, roda: Int32):
        self.roda = roda

    def __deinit__(deinit self):
        _ = external_call["close", Int32](self.roda)

def main():
    var sedan = Mobil(-1)  # -1 bukan file sungguhan, aman untuk latihan
    print(sedan.roda)
```

**code snippet 3**
```mojo
from std.ffi import external_call

struct Produk(RegisterPassable):
    var harga: Int32

    def __init__(out self, harga: Int32):
        self.harga = harga

    def __deinit__(deinit self):
        _ = external_call["close", Int32](self.harga)

def main():
    var barang = Produk(-1)  # -1 bukan file sungguhan, aman untuk latihan
    print(barang.harga)
```

**code snippet 4**
```mojo
from std.ffi import external_call

struct Pemain(RegisterPassable):
    var skor: Int32

    def __init__(out self, skor: Int32):
        self.skor = skor

    def __deinit__(deinit self):
        _ = external_call["close", Int32](self.skor)

def main():
    var kiper = Pemain(-1)  # -1 bukan file sungguhan, aman untuk latihan
    print(kiper.skor)
```

**code snippet 5**
```mojo
from std.ffi import external_call

struct Kota(RegisterPassable):
    var rw: Int32

    def __init__(out self, rw: Int32):
        self.rw = rw

    def __deinit__(deinit self):
        _ = external_call["close", Int32](self.rw)

def main():
    var ibukota = Kota(-1)  # -1 bukan file sungguhan, aman untuk latihan
    print(ibukota.rw)
```

**Example 2: Tipe register trivial**  
**Contoh utama**
```mojo
@fieldwise_init
struct Cuplikan(TrivialRegisterPassable, Writable):
    var saluran: UInt8
    var nilai: Float32
```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(TrivialRegisterPassable, Writable):
    var halaman: UInt8
    var edisi: Float32

def main():
    var novel = Buku(5, 0.5)
    print(novel)
```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(TrivialRegisterPassable, Writable):
    var roda: UInt8
    var pintu: Float32

def main():
    var sedan = Mobil(12, 0.5)
    print(sedan)
```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(TrivialRegisterPassable, Writable):
    var harga: UInt8
    var stok: Float32

def main():
    var barang = Produk(20, 0.5)
    print(barang)
```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(TrivialRegisterPassable, Writable):
    var skor: UInt8
    var nomor: Float32

def main():
    var kiper = Pemain(33, 0.5)
    print(kiper)
```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(TrivialRegisterPassable, Writable):
    var rw: UInt8
    var rt: Float32

def main():
    var ibukota = Kota(47, 0.5)
    print(ibukota)
```

**Example 3: Tipe trivial berisi tipe trivial**   
**Contoh utama**
```mojo
@fieldwise_init
struct BingkaiStereo(TrivialRegisterPassable):
    var kiri: Cuplikan
    var kanan: Cuplikan
```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(TrivialRegisterPassable):
    var halaman: Int

@fieldwise_init
struct PasanganBuku(TrivialRegisterPassable):
    var kiri: Buku
    var kanan: Buku

def main():
    var novel = PasanganBuku(Buku(5), Buku(1))
    print(novel.kiri.halaman, novel.kanan.halaman)
```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(TrivialRegisterPassable):
    var roda: Int

@fieldwise_init
struct PasanganMobil(TrivialRegisterPassable):
    var kiri: Mobil
    var kanan: Mobil

def main():
    var sedan = PasanganMobil(Mobil(12), Mobil(1))
    print(sedan.kiri.roda, sedan.kanan.roda)
```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(TrivialRegisterPassable):
    var harga: Int

@fieldwise_init
struct PasanganProduk(TrivialRegisterPassable):
    var kiri: Produk
    var kanan: Produk

def main():
    var barang = PasanganProduk(Produk(20), Produk(1))
    print(barang.kiri.harga, barang.kanan.harga)
```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(TrivialRegisterPassable):
    var skor: Int

@fieldwise_init
struct PasanganPemain(TrivialRegisterPassable):
    var kiri: Pemain
    var kanan: Pemain

def main():
    var kiper = PasanganPemain(Pemain(33), Pemain(1))
    print(kiper.kiri.skor, kiper.kanan.skor)
```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(TrivialRegisterPassable):
    var rw: Int

@fieldwise_init
struct PasanganKota(TrivialRegisterPassable):
    var kiri: Kota
    var kanan: Kota

def main():
    var ibukota = PasanganKota(Kota(47), Kota(1))
    print(ibukota.kiri.rw, ibukota.kanan.rw)
```

**Example 4: Salinan implisit**  
**Contoh utama**
```mojo
def kuatkan(var cuplikan: Cuplikan, penguat: Float32) -> Cuplikan:
    cuplikan.nilai *= penguat  # hanya mengubah salinan milik fungsi ini
    return cuplikan

def main():
    var mentah = Cuplikan(saluran=2, nilai=0.5)
    var disunting = mentah              # salinan implisit
    disunting.nilai = 0.25              # mentah tetap memegang bitnya sendiri
    var lebih_keras = kuatkan(mentah, 2.0)  # kuatkan() mendapat salinan
    print(mentah)
    print(disunting)
    print(lebih_keras)
```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(TrivialRegisterPassable):
    var halaman: Int

def ubah(var benda: Buku) -> Buku:
    benda.halaman *= 2
    return benda

def main():
    var novel = Buku(5)
    var salinan = novel
    salinan.halaman = 1
    var hasil = ubah(novel)
    print(novel.halaman, salinan.halaman, hasil.halaman)
```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(TrivialRegisterPassable):
    var roda: Int

def naikkan(var benda: Mobil) -> Mobil:
    benda.roda *= 2
    return benda

def main():
    var sedan = Mobil(12)
    var kembaran = sedan
    kembaran.roda = 1
    var hasil = naikkan(sedan)
    print(sedan.roda, kembaran.roda, hasil.roda)
```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(TrivialRegisterPassable):
    var harga: Int

def gandakan(var benda: Produk) -> Produk:
    benda.harga *= 2
    return benda

def main():
    var barang = Produk(20)
    var tiruan = barang
    tiruan.harga = 1
    var hasil = gandakan(barang)
    print(barang.harga, tiruan.harga, hasil.harga)
```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(TrivialRegisterPassable):
    var skor: Int

def tambahi(var benda: Pemain) -> Pemain:
    benda.skor *= 2
    return benda

def main():
    var kiper = Pemain(33)
    var cadangan = kiper
    cadangan.skor = 1
    var hasil = tambahi(kiper)
    print(kiper.skor, cadangan.skor, hasil.skor)
```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(TrivialRegisterPassable):
    var rw: Int

def perbesar(var benda: Kota) -> Kota:
    benda.rw *= 2
    return benda

def main():
    var ibukota = Kota(47)
    var kembar = ibukota
    kembar.rw = 1
    var hasil = perbesar(ibukota)
    print(ibukota.rw, kembar.rw, hasil.rw)
```

**Example 5: Transfer pada nilai trivial**  
**Contoh utama**
```mojo
def main():
    var hitung = 42
    var total = hitung^   # peringatan: transfer ini tidak berefek
    hitung += 1           # tetap sah; hitung disalin, bukan dialihkan
    print(hitung, total)  # 43 42
```

**code snippet 1**
```mojo
def main():
    var novel = 5
    var salinan = novel^   # peringatan: transfer ini tidak berefek
    novel += 1
    print(novel, salinan)
```

**code snippet 2**
```mojo
def main():
    var sedan = 12
    var kembaran = sedan^   # peringatan: transfer ini tidak berefek
    sedan += 1
    print(sedan, kembaran)
```

**code snippet 3**
```mojo
def main():
    var barang = 20
    var tiruan = barang^   # peringatan: transfer ini tidak berefek
    barang += 1
    print(barang, tiruan)
```

**code snippet 4**
```mojo
def main():
    var kiper = 33
    var cadangan = kiper^   # peringatan: transfer ini tidak berefek
    kiper += 1
    print(kiper, cadangan)
```

**code snippet 5**
```mojo
def main():
    var ibukota = 47
    var kembar = ibukota^   # peringatan: transfer ini tidak berefek
    ibukota += 1
    print(ibukota, kembar)
```

**Example 6: Tipe register dengan penghancuran eksplisit**  
**Contoh utama**
```mojo
struct Sewa(
    RegisterPassable, not Deinitable else "call 'release()' to return the lease"
):
    var id: Int32

    def __init__(out self, id: Int32):
        self.id = id

    def release(deinit self):
        # kembalikan sewa ke pool di sini
        pass
```

**code snippet 1**
```mojo
struct Buku(
    RegisterPassable, not Deinitable else "call 'ubah()'"
):
    var halaman: Int32

    def __init__(out self, halaman: Int32):
        self.halaman = halaman

    def ubah(deinit self):
        print("Buku dikembalikan", self.halaman)

def main():
    var novel = Buku(5)
    novel^.ubah()
```

**code snippet 2**
```mojo
struct Mobil(
    RegisterPassable, not Deinitable else "call 'naikkan()'"
):
    var roda: Int32

    def __init__(out self, roda: Int32):
        self.roda = roda

    def naikkan(deinit self):
        print("Mobil dikembalikan", self.roda)

def main():
    var sedan = Mobil(12)
    sedan^.naikkan()
```

**code snippet 3**
```mojo
struct Produk(
    RegisterPassable, not Deinitable else "call 'gandakan()'"
):
    var harga: Int32

    def __init__(out self, harga: Int32):
        self.harga = harga

    def gandakan(deinit self):
        print("Produk dikembalikan", self.harga)

def main():
    var barang = Produk(20)
    barang^.gandakan()
```

**code snippet 4**
```mojo
struct Pemain(
    RegisterPassable, not Deinitable else "call 'tambahi()'"
):
    var skor: Int32

    def __init__(out self, skor: Int32):
        self.skor = skor

    def tambahi(deinit self):
        print("Pemain dikembalikan", self.skor)

def main():
    var kiper = Pemain(33)
    kiper^.tambahi()
```

**code snippet 5**
```mojo
struct Kota(
    RegisterPassable, not Deinitable else "call 'perbesar()'"
):
    var rw: Int32

    def __init__(out self, rw: Int32):
        self.rw = rw

    def perbesar(deinit self):
        print("Kota dikembalikan", self.rw)

def main():
    var ibukota = Kota(47)
    ibukota^.perbesar()
```

**Example 7: Tipe trivial tanpa trait**  
**Contoh utama**
```mojo
@fieldwise_init
struct Warna(Copyable):
    var merah: UInt8
    var hijau: UInt8
    var biru: UInt8
```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(Copyable):
    var halaman: UInt8
    var edisi: UInt8

def main():
    var novel = Buku(5, 2)
    var salinan = novel.copy()
    salinan.halaman = 0
    print(novel.halaman, salinan.halaman)
```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(Copyable):
    var roda: UInt8
    var pintu: UInt8

def main():
    var sedan = Mobil(12, 2)
    var kembaran = sedan.copy()
    kembaran.roda = 0
    print(sedan.roda, kembaran.roda)
```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(Copyable):
    var harga: UInt8
    var stok: UInt8

def main():
    var barang = Produk(20, 2)
    var tiruan = barang.copy()
    tiruan.harga = 0
    print(barang.harga, tiruan.harga)
```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(Copyable):
    var skor: UInt8
    var nomor: UInt8

def main():
    var kiper = Pemain(33, 2)
    var cadangan = kiper.copy()
    cadangan.skor = 0
    print(kiper.skor, cadangan.skor)
```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(Copyable):
    var rw: UInt8
    var rt: UInt8

def main():
    var ibukota = Kota(47, 2)
    var kembar = ibukota.copy()
    kembar.rw = 0
    print(ibukota.rw, kembar.rw)
```

**Example 8: Mengimpor predikat trivial**  
**Contoh utama**
```mojo
from std.traits import (
    is_trivially_copyable,
    is_trivially_deinitable,
    is_trivially_movable,
)
```

**code snippet 1**
```mojo
from std.traits import (
    is_trivially_copyable,
    is_trivially_deinitable,
    is_trivially_movable,
)

@fieldwise_init
struct Buku(Copyable):
    var halaman: Int

def main():
    print(is_trivially_copyable[Buku])
    print(is_trivially_deinitable[Buku])
    print(is_trivially_movable[Buku])
```

**code snippet 2**
```mojo
from std.traits import (
    is_trivially_copyable,
    is_trivially_deinitable,
    is_trivially_movable,
)

@fieldwise_init
struct Mobil(Copyable):
    var roda: Int

def main():
    print(is_trivially_copyable[Mobil])
    print(is_trivially_deinitable[Mobil])
    print(is_trivially_movable[Mobil])
```

**code snippet 3**
```mojo
from std.traits import (
    is_trivially_copyable,
    is_trivially_deinitable,
    is_trivially_movable,
)

@fieldwise_init
struct Produk(Copyable):
    var harga: Int

def main():
    print(is_trivially_copyable[Produk])
    print(is_trivially_deinitable[Produk])
    print(is_trivially_movable[Produk])
```

**code snippet 4**
```mojo
from std.traits import (
    is_trivially_copyable,
    is_trivially_deinitable,
    is_trivially_movable,
)

@fieldwise_init
struct Pemain(Copyable):
    var skor: Int

def main():
    print(is_trivially_copyable[Pemain])
    print(is_trivially_deinitable[Pemain])
    print(is_trivially_movable[Pemain])
```

**code snippet 5**
```mojo
from std.traits import (
    is_trivially_copyable,
    is_trivially_deinitable,
    is_trivially_movable,
)

@fieldwise_init
struct Kota(Copyable):
    var rw: Int

def main():
    print(is_trivially_copyable[Kota])
    print(is_trivially_deinitable[Kota])
    print(is_trivially_movable[Kota])
```

**Example 9: Menambahkan byte mentah ke buffer**  
**Contoh utama**
```mojo
from std.sys import size_of
from std.traits import is_trivially_copyable

@fieldwise_init
struct Kepala(Copyable):
    var tanda: UInt32
    var jumlah: UInt32

def tambah_byte[T: Copyable](mut penampung: List[Byte], nilai: T):
    comptime assert is_trivially_copyable[T], "'T' must be trivially copyable"
    var byte_mentah = Pointer(to=nilai).unsafe_bitcast[Byte]()
    for i in range(size_of[T]()):
        penampung.append(byte_mentah.unsafe_offset(i)[])

def main():
    var penampung = List[Byte]()
    tambah_byte(penampung, Kepala(tanda=0x4D4F4A4F, jumlah=3))
    print(len(penampung))  # 8
```

**code snippet 1**
```mojo
from std.sys import size_of
from std.traits import is_trivially_copyable

@fieldwise_init
struct Buku(Copyable):
    var halaman: UInt32
    var edisi: UInt32

def ubah[T: Copyable](mut novel: List[Byte], nilai: T):
    comptime assert is_trivially_copyable[T], "'T' must be trivially copyable"
    var mentah = Pointer(to=nilai).unsafe_bitcast[Byte]()
    for i in range(size_of[T]()):
        novel.append(mentah.unsafe_offset(i)[])

def main():
    var novel = List[Byte]()
    ubah(novel, Buku(5, 3))
    print(len(novel))
```

**code snippet 2**
```mojo
from std.sys import size_of
from std.traits import is_trivially_copyable

@fieldwise_init
struct Mobil(Copyable):
    var roda: UInt32
    var pintu: UInt32

def naikkan[T: Copyable](mut sedan: List[Byte], nilai: T):
    comptime assert is_trivially_copyable[T], "'T' must be trivially copyable"
    var mentah = Pointer(to=nilai).unsafe_bitcast[Byte]()
    for i in range(size_of[T]()):
        sedan.append(mentah.unsafe_offset(i)[])

def main():
    var sedan = List[Byte]()
    naikkan(sedan, Mobil(12, 3))
    print(len(sedan))
```

**code snippet 3**
```mojo
from std.sys import size_of
from std.traits import is_trivially_copyable

@fieldwise_init
struct Produk(Copyable):
    var harga: UInt32
    var stok: UInt32

def gandakan[T: Copyable](mut barang: List[Byte], nilai: T):
    comptime assert is_trivially_copyable[T], "'T' must be trivially copyable"
    var mentah = Pointer(to=nilai).unsafe_bitcast[Byte]()
    for i in range(size_of[T]()):
        barang.append(mentah.unsafe_offset(i)[])

def main():
    var barang = List[Byte]()
    gandakan(barang, Produk(20, 3))
    print(len(barang))
```

**code snippet 4**
```mojo
from std.sys import size_of
from std.traits import is_trivially_copyable

@fieldwise_init
struct Pemain(Copyable):
    var skor: UInt32
    var nomor: UInt32

def tambahi[T: Copyable](mut kiper: List[Byte], nilai: T):
    comptime assert is_trivially_copyable[T], "'T' must be trivially copyable"
    var mentah = Pointer(to=nilai).unsafe_bitcast[Byte]()
    for i in range(size_of[T]()):
        kiper.append(mentah.unsafe_offset(i)[])

def main():
    var kiper = List[Byte]()
    tambahi(kiper, Pemain(33, 3))
    print(len(kiper))
```

**code snippet 5**
```mojo
from std.sys import size_of
from std.traits import is_trivially_copyable

@fieldwise_init
struct Kota(Copyable):
    var rw: UInt32
    var rt: UInt32

def perbesar[T: Copyable](mut ibukota: List[Byte], nilai: T):
    comptime assert is_trivially_copyable[T], "'T' must be trivially copyable"
    var mentah = Pointer(to=nilai).unsafe_bitcast[Byte]()
    for i in range(size_of[T]()):
        ibukota.append(mentah.unsafe_offset(i)[])

def main():
    var ibukota = List[Byte]()
    perbesar(ibukota, Kota(47, 3))
    print(len(ibukota))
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
| Technology / Platform | Linux (Bare Metal / VM). |
| Compability & Support Notes | Mendukung penuh debugging Mojo, pelacakan crash, dan pelacakan error dari lokasi terjadinya error hingga fungsi main(). Membutuhkan library libncurses6 (libncurses.so.6). |

## Reference
    Modular. (n.d.). Register and trivial types in the lifecycle. Mojo Manual. https://mojolang.org/docs/manual/lifecycle/trivial/
