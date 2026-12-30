---
date: 2026-12-24T09:00:00+07:00
title: penghapusan nilai otomatis 
group: value lifecycle
sorts: 22
terms: programming
owner: nayla dwi maharani 
description: cara Mojo membuat nilai lewat initializer, penyalinan, dan pemindahan 
--- 

## General
bahkan tidak menunggu akhir ekspresi. Dengan kebijakan penghancuran as-soon-as-possible (ASAP), nilai antara dalam ekspresi seperti a + (b - c) * d bisa dihancurkan begitu pemakaian terakhirnya selesai. Saat kompilasi, Mojo menentukan pemakaian terakhir setiap nilai. Setelah itu, lifetime nilai berakhir dan Mojo memanggil deinitializer __deinit__(). Untuk pembersihan yang harus terjadi di titik tertentu dan diperiksa compiler, Mojo juga mendukung deinitializer eksplisit. Lihat Mewajibkan penghancuran eksplisit.

**Kapan Mojo menghancurkan nilai**  
Untuk melihat kapan setiap instans Angka dihancurkan, beri Angka deinitializer yang mencetak pesan. Kodingan: lihat code snipet 1 di bagian Example. Setiap nilai diinisialisasi sekali dan dideinisialisasi sekali. Ini terjadi mengikuti urutan presedensi evaluasi ekspresi: pengurangan dalam kurung lebih dulu, lalu perkalian, lalu penjumlahan. Nilai dihancurkan begitu pemakaian terakhirnya selesai. Nilai antara yang tidak diikat ke variabel (-1, -4, dan -3 pada contoh ini) juga memiliki siklus hidup dan dihancurkan setelah pemakaian terakhirnya.

**Perilaku deinitializer**  
__deinit__() memakai konvensi argumen deinit untuk self. Nilai beserta field-nya tetap valid selama __deinit__() melakukan pembersihan. Setelah method kembali, instans secara logis sudah terdeinisialisasi. Jika struct tidak mendefinisikan __deinit__() dan tidak menolaknya dengan not Deinitable, Mojo membuatkannya. Syaratnya setiap field bersifat Deinitable. Struct yang memiliki field yang harus dihancurkan eksplisit wajib mendefinisikan __deinit__() yang mengonsumsi field itu, atau ikut menolak Deinitable. Umumnya, jangan memanggil __deinit__() secara langsung. Jika butuh kendali setingkat itu, gunakan penghancuran eksplisit. Pemanggilan langsung mungkin juga diperlukan saat membungkus deinitializer untuk tipe berparameter.

**Memindahkan nilai keluar dari field**  
Deinitializer adalah satu-satunya tempat Anda bisa dengan aman memindahkan nilai keluar dari field instans tanpa harus mengisi ulang field sebelum pemakaian berikutnya. Aturan khusus ini bukan soal letak kode, melainkan soal jaminan. Kodingan: lihat code snipet 2 di bagian Example. Compiler tahu bahwa deinitializer seperti __deinit__() adalah pemakaian terakhir sebuah instans, sehingga mengizinkan Anda memindahkan nilai keluar dari field tanpa mengisinya ulang. Ini memastikan field hanya dipindahkan keluar jika compiler bisa menjamin instans berada di akhir lifetime-nya. Sama seperti instans, field struct juga mengalami penghancuran ASAP di dalam __deinit__(). Kodingan: lihat code snipet 3 di bagian Example.

**Deinitializer kustom**  
Definisikan __deinit__() kustom jika tipe perlu melakukan pembersihan saat dihancurkan, misalnya membebaskan memori yang dialokasikan manual atau menutup sumber daya berumur panjang seperti file. Logger berikut memiliki file sementara, dan deinitializer-nya menutup file tersebut. Kodingan: lihat code snipet 4 di bagian Example.

**Menjaga nilai tetap hidup** 
Biasanya penghancuran ASAP memilih titik yang tepat. Namun kadang ada sesuatu di luar pemakaian biasa yang masih bergantung pada nilai, misalnya pointer ke penyimpanannya atau kunci (lock) yang dipegangnya. Origin menjaga nilai tetap hidup untuk pointer yang bisa dilacak compiler. Selain itu, perpanjang lifetime secara eksplisit.

**Origin menjaga pemilik tetap hidup**  
Pointer yang origin-nya terikat ke pemilik otomatis menjaga pemilik tetap hidup. Kodingan: lihat code snipet 5 di bagian Example. Hal yang sama berlaku untuk pointer ke salah satu field. Origin-nya menjaga seluruh nilai tetap hidup. Kodingan: lihat code snipet 6 di bagian Example.
Compiler mendorong Anda memakai origin. Ia langsung menolak AnyOrigin pada field struct, dan menolak melebarkan Pointer[Int, origin_of(w.isi)] menjadi Pointer[Int, MutAnyOrigin] secara implisit. Saat bekerja dengan foreign function interface (FFI), utamakan origin yang terikat pada pemilik nilai asal pointer. Contoh C mengisi buffer milik Mojo ada di Meneruskan data ke fungsi C ABI.

**Ketika origin hilang**  
Tanpa origin, ketergantungan tidak terlihat dan pemilik mati setelah pointer dibuat dan origin di-cast. Cast ke MutUnsafeUntrackedOrigin memutus hubungan tersebut. Berikut kode yang sama dengan origin dihapus. Kodingan: lihat code snipet 7 di bagian Example. Origin tidak tersedia atau hilang setelah cast ke origin tak terlacak, pada opaque handle, atau pada alamat mentah yang menyeberang ke C. Semuanya menghasilkan pointer tak terlacak, dan compiler berhenti menghubungkannya dengan pemilik. Di situlah Anda harus memperpanjang lifetime sendiri. Jika sisi C menyimpan pointer setelah pemanggilan selesai, origin tidak bisa menyelamatkan karena penyimpanan itu tidak terlihat. Kasus ini membutuhkan pemilik yang hidup lebih lama daripada lifetime di sisi C, bukan sekadar perpanjangan lifetime.

**Perpanjangan lifetime eksplisit**  
Gunakan perpanjangan lifetime eksplisit jika sesuatu di luar pemakaian biasa masih membutuhkan nilai tetap hidup, dan origin atau referensi tidak bisa dipakai. Tetapkan nilai ke discard pattern _ di titik Anda ingin lifetime-nya berakhir. Ini menandai pemakaian terakhir, sehingga deinitializer berjalan tepat setelah pernyataan tersebut.Kodingan: lihat code snipet 8 di bagian Example.

Dua kasus sangat membutuhkannya: RAII guard seperti lock yang jika tidak akan dilepas terlalu dini, dan pointer yang origin-nya sudah dihapus, yang bisa menyebabkan use-after-free. Keduanya tidak menghasilkan error compiler. _ = value menjaga nilai hidup sampai titik Anda ingin ia dilepas atau pointer masih harus valid. Sigil transfer tidak berpengaruh di sini: _ = teks^ menjaga teks tetap hidup persis seperti _ = teks.

Penetapan ke discard pattern hanya bisa memperpanjang lifetime, tidak pernah memaksa nilai dihancurkan.

## Attribute
| Istilah | Keterangan |
|:---|:---|
| `__deinit__()` | Deinitializer yang dipanggil saat nilai dihancurkan |
| `ASAP` | Nilai dihancurkan segera setelah pemakaian terakhir |
| `deinit self` | Konvensi argumen untuk deinitializer |
| `Origin` | Menjaga pemilik tetap hidup selama pointer dipakai |
| `_` | Discard pattern untuk memperpanjang lifetime | 

## Example 
Example 1: Urutan penghancuran dalam ekspresi  
**Contoh utama**
```mojo
@fieldwise_init
struct Angka(Writable):
    var isi: Int

    # Melacak penghancuran setiap instans Angka
    def __deinit__(deinit self):
        print(t"Menghancurkan Angka(isi={self.isi})")

    # Penjumlahan
    def __add__(self, lain: Angka) -> Angka:
        return Angka(self.isi + lain.isi)

    # Pengurangan
    def __sub__(self, lain: Angka) -> Angka:
        return Angka(self.isi - lain.isi)

    # Perkalian
    def __mul__(self, lain: Angka) -> Angka:
        return Angka(self.isi * lain.isi)

def main():
    var p = Angka(1)
    var q = Angka(2)
    var r = Angka(3)
    var s = Angka(4)

    #     1    2   3    4
    print(p + (q - r) * s) 

```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku(Writable):
    var judul: Int

    def __deinit__(deinit self):
        print(t"hancur {self.judul}")

    def __add__(self, lain: Buku) -> Buku:
        return Buku(self.judul + lain.judul)

    def __mul__(self, lain: Buku) -> Buku:
        return Buku(self.judul * lain.judul)

def main():
    var novel = Buku(5)
    var salinan = Buku(2)
    print(novel + salinan * Buku(3))

```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil(Writable):
    var merek: Int

    def __deinit__(deinit self):
        print(t"hancur {self.merek}")

    def __add__(self, lain: Mobil) -> Mobil:
        return Mobil(self.merek + lain.merek)

    def __mul__(self, lain: Mobil) -> Mobil:
        return Mobil(self.merek * lain.merek)

def main():
    var sedan = Mobil(12)
    var kembaran = Mobil(2)
    print(sedan + kembaran * Mobil(3))

```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk(Writable):
    var label: Int

    def __deinit__(deinit self):
        print(t"hancur {self.label}")

    def __add__(self, lain: Produk) -> Produk:
        return Produk(self.label + lain.label)

    def __mul__(self, lain: Produk) -> Produk:
        return Produk(self.label * lain.label)

def main():
    var barang = Produk(20)
    var tiruan = Produk(2)
    print(barang + tiruan * Produk(3))

```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain(Writable):
    var julukan: Int

    def __deinit__(deinit self):
        print(t"hancur {self.julukan}")

    def __add__(self, lain: Pemain) -> Pemain:
        return Pemain(self.julukan + lain.julukan)

    def __mul__(self, lain: Pemain) -> Pemain:
        return Pemain(self.julukan * lain.julukan)

def main():
    var kiper = Pemain(33)
    var cadangan = Pemain(2)
    print(kiper + cadangan * Pemain(3))

```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota(Writable):
    var sebutan: Int

    def __deinit__(deinit self):
        print(t"hancur {self.sebutan}")

    def __add__(self, lain: Kota) -> Kota:
        return Kota(self.sebutan + lain.sebutan)

    def __mul__(self, lain: Kota) -> Kota:
        return Kota(self.sebutan * lain.sebutan)

def main():
    var ibukota = Kota(47)
    var kembar = Kota(2)
    print(ibukota + kembar * Kota(3))

```

**Example 2: Mengambil kepemilikan field**  
**Contoh utama**
```mojo
def __deinit__(deinit self):
    var nama = self.nama^  # OK: field boleh diambil

```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku:
    var judul: String

    def __deinit__(deinit self):
        var novel = self.judul^
        print(novel)

def main():
    _ = Buku("Laskar")

```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil:
    var merek: String

    def __deinit__(deinit self):
        var sedan = self.merek^
        print(sedan)

def main():
    _ = Mobil("Toyota")

```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk:
    var label: String

    def __deinit__(deinit self):
        var barang = self.label^
        print(barang)

def main():
    _ = Produk("Kopi")

```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain:
    var julukan: String

    def __deinit__(deinit self):
        var kiper = self.julukan^
        print(kiper)

def main():
    _ = Pemain("Andi")

```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota:
    var sebutan: String

    def __deinit__(deinit self):
        var ibukota = self.sebutan^
        print(ibukota)

def main():
    _ = Kota("Bogor")

```

**Example 3: Penghancuran field secara ASAP**  
**Contoh utama**
```mojo
struct Wadah:
    var satu: String
    var dua: String

    def __deinit__(deinit self):
        # Mojo memanggil self.satu.__deinit__() di sini
        pakai(self.dua)
        # Mojo memanggil self.dua.__deinit__() di sini

```

**code snippet 1**
```mojo
def baca(teks: String):
    print(teks)

@fieldwise_init
struct Buku:
    var judul: String
    var catatan: String

    def __deinit__(deinit self):
        # self.judul tidak dipakai, jadi dihancurkan lebih dulu
        baca(self.catatan)

def main():
    _ = Buku("tak dipakai", "Laskar")

```

**code snippet 2**
```mojo
def periksa(teks: String):
    print(teks)

@fieldwise_init
struct Mobil:
    var merek: String
    var warna: String

    def __deinit__(deinit self):
        # self.merek tidak dipakai, jadi dihancurkan lebih dulu
        periksa(self.warna)

def main():
    _ = Mobil("tak dipakai", "Toyota")

```

**code snippet 3**
```mojo
def pajang(teks: String):
    print(teks)

@fieldwise_init
struct Produk:
    var label: String
    var asal: String

    def __deinit__(deinit self):
        # self.label tidak dipakai, jadi dihancurkan lebih dulu
        pajang(self.asal)

def main():
    _ = Produk("tak dipakai", "Kopi")

```

**code snippet 4**
```mojo
def sambut(teks: String):
    print(teks)

@fieldwise_init
struct Pemain:
    var julukan: String
    var klub: String

    def __deinit__(deinit self):
        # self.julukan tidak dipakai, jadi dihancurkan lebih dulu
        sambut(self.klub)

def main():
    _ = Pemain("tak dipakai", "Andi")

```

**code snippet 5**
```mojo
def umumkan(teks: String):
    print(teks)

@fieldwise_init
struct Kota:
    var sebutan: String
    var provinsi: String

    def __deinit__(deinit self):
        # self.sebutan tidak dipakai, jadi dihancurkan lebih dulu
        umumkan(self.provinsi)

def main():
    _ = Kota("tak dipakai", "Bogor")

```

**Example 4: Deinitializer yang menutup file**  
**Contoh utama**
```mojo

from std.tempfile import NamedTemporaryFile

struct PencatatCepat:
    var berkas: NamedTemporaryFile

    def __init__(out self) raises:
        self.berkas = NamedTemporaryFile(mode="w", delete=False)

    # Mencatat pesan ke file sementara
    def catat(mut self, pesan: String) raises:
        self.berkas.write(pesan + "\n")

    def __deinit__(deinit self):
        try:
            print(t"Menutup: {self.berkas.name}")
            self.berkas^.close()
        except e:
            print(t"Galat: {e}")

def main() raises:
    var pc = PencatatCepat()
    pc.catat("Ini pesan uji.")
    pc.catat("Ini pemakaian terakhir 'pc'")

```

**code snippet 1**
```mojo
from std.tempfile import NamedTemporaryFile

struct Buku:
    var judul: NamedTemporaryFile

    def __init__(out self) raises:
        self.judul = NamedTemporaryFile(mode="w", delete=False)

    def baca(mut self, teks: String) raises:
        self.judul.write(teks)

    def __deinit__(deinit self):
        try:
            self.judul^.close()
            print("Buku ditutup")
        except e:
            print(e)

def main() raises:
    var novel = Buku()
    novel.baca("Laskar")

```

**code snippet 2**
```mojo
from std.tempfile import NamedTemporaryFile

struct Mobil:
    var merek: NamedTemporaryFile

    def __init__(out self) raises:
        self.merek = NamedTemporaryFile(mode="w", delete=False)

    def periksa(mut self, teks: String) raises:
        self.merek.write(teks)

    def __deinit__(deinit self):
        try:
            self.merek^.close()
            print("Mobil ditutup")
        except e:
            print(e)

def main() raises:
    var sedan = Mobil()
    sedan.periksa("Toyota")

```

**code snippet 3**
```mojo
from std.tempfile import NamedTemporaryFile

struct Produk:
    var label: NamedTemporaryFile

    def __init__(out self) raises:
        self.label = NamedTemporaryFile(mode="w", delete=False)

    def pajang(mut self, teks: String) raises:
        self.label.write(teks)

    def __deinit__(deinit self):
        try:
            self.label^.close()
            print("Produk ditutup")
        except e:
            print(e)

def main() raises:
    var barang = Produk()
    barang.pajang("Kopi")

```

**code snippet 4**
```mojo
from std.tempfile import NamedTemporaryFile

struct Pemain:
    var julukan: NamedTemporaryFile

    def __init__(out self) raises:
        self.julukan = NamedTemporaryFile(mode="w", delete=False)

    def sambut(mut self, teks: String) raises:
        self.julukan.write(teks)

    def __deinit__(deinit self):
        try:
            self.julukan^.close()
            print("Pemain ditutup")
        except e:
            print(e)

def main() raises:
    var kiper = Pemain()
    kiper.sambut("Andi")

```

**code snippet 5**
```mojo
from std.tempfile import NamedTemporaryFile

struct Kota:
    var sebutan: NamedTemporaryFile

    def __init__(out self) raises:
        self.sebutan = NamedTemporaryFile(mode="w", delete=False)

    def umumkan(mut self, teks: String) raises:
        self.sebutan.write(teks)

    def __deinit__(deinit self):
        try:
            self.sebutan^.close()
            print("Kota ditutup")
        except e:
            print(e)

def main() raises:
    var ibukota = Kota()
    ibukota.umumkan("Bogor")

```

**Example 5: Pointer menjaga pemilik tetap hidup**  
**Contoh utama**
```mojo
def main():
    var kalimat = String("sebuah teks")
    var penunjuk = kalimat.unsafe_ptr()  # origin berasal dari kalimat

    # kalimat tidak pernah dibaca langsung lagi

    print(penunjuk[])  # memakai penunjuk menjaga kalimat tetap hidup

```

**code snippet 1**
```mojo
def main():
    var novel = String("Laskar")
    var salinan = Pointer(to=novel)  # origin berasal dari novel
    print(salinan[])

```

**code snippet 2**
```mojo
def main():
    var sedan = String("Toyota")
    var kembaran = Pointer(to=sedan)  # origin berasal dari sedan
    print(kembaran[])

```

**code snippet 3**
```mojo
def main():
    var barang = String("Kopi")
    var tiruan = Pointer(to=barang)  # origin berasal dari barang
    print(tiruan[])

```

**code snippet 4**
```mojo
def main():
    var kiper = String("Andi")
    var cadangan = Pointer(to=kiper)  # origin berasal dari kiper
    print(cadangan[])

```

**code snippet 5**
```mojo
def main():
    var ibukota = String("Bogor")
    var kembar = Pointer(to=ibukota)  # origin berasal dari ibukota
    print(kembar[])

```

**Example 6: Pointer ke field menjaga seluruh nilai**  
**Contoh utama**
```mojo
def main():
    var w = Wadah(isi=42)
    var p = Pointer(to=w.isi)  # origin_of(w.isi)
    print("tengah")
    pakai_ptr(p)               # w masih hidup
    # Wadah dihancurkan setelah pemakaian terakhir p

```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku:
    var judul: Int

    def __deinit__(deinit self):
        print("Buku dihancurkan")

def main():
    var novel = Buku(5)
    var salinan = Pointer(to=novel.judul)
    print("tengah")
    print(salinan[])

```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil:
    var merek: Int

    def __deinit__(deinit self):
        print("Mobil dihancurkan")

def main():
    var sedan = Mobil(12)
    var kembaran = Pointer(to=sedan.merek)
    print("tengah")
    print(kembaran[])

```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk:
    var label: Int

    def __deinit__(deinit self):
        print("Produk dihancurkan")

def main():
    var barang = Produk(20)
    var tiruan = Pointer(to=barang.label)
    print("tengah")
    print(tiruan[])

```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain:
    var julukan: Int

    def __deinit__(deinit self):
        print("Pemain dihancurkan")

def main():
    var kiper = Pemain(33)
    var cadangan = Pointer(to=kiper.julukan)
    print("tengah")
    print(cadangan[])

```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota:
    var sebutan: Int

    def __deinit__(deinit self):
        print("Kota dihancurkan")

def main():
    var ibukota = Kota(47)
    var kembar = Pointer(to=ibukota.sebutan)
    print("tengah")
    print(kembar[])

```

**Example 7: Origin dihapus lewat cast**  
**Contoh utama**
```mojo

def main():
    var w = Wadah(isi=42)
    var p = Pointer(to=w.isi).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    # Wadah dihancurkan di sini, sebelum "tengah"
    print("tengah")
    pakai_ptr(p)  # perilaku tak terdefinisi: pemilik sudah tidak ada

```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku:
    var judul: Int

    def __deinit__(deinit self):
        print("Buku dihancurkan")

def main():
    var novel = Buku(5)
    var salinan = Pointer(to=novel.judul).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    print("tengah")
    print(salinan[])
    _ = novel^  # perbaikan: menjaga novel tetap hidup

```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil:
    var merek: Int

    def __deinit__(deinit self):
        print("Mobil dihancurkan")

def main():
    var sedan = Mobil(12)
    var kembaran = Pointer(to=sedan.merek).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    print("tengah")
    print(kembaran[])
    _ = sedan^  # perbaikan: menjaga sedan tetap hidup

```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk:
    var label: Int

    def __deinit__(deinit self):
        print("Produk dihancurkan")

def main():
    var barang = Produk(20)
    var tiruan = Pointer(to=barang.label).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    print("tengah")
    print(tiruan[])
    _ = barang^  # perbaikan: menjaga barang tetap hidup

```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain:
    var julukan: Int

    def __deinit__(deinit self):
        print("Pemain dihancurkan")

def main():
    var kiper = Pemain(33)
    var cadangan = Pointer(to=kiper.julukan).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    print("tengah")
    print(cadangan[])
    _ = kiper^  # perbaikan: menjaga kiper tetap hidup

```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota:
    var sebutan: Int

    def __deinit__(deinit self):
        print("Kota dihancurkan")

def main():
    var ibukota = Kota(47)
    var kembar = Pointer(to=ibukota.sebutan).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    print("tengah")
    print(kembar[])
    _ = ibukota^  # perbaikan: menjaga ibukota tetap hidup

```

**Example 8: Perpanjangan lifetime dengan _**  
**Contoh utama**
```mojo
var kata = "abc"
print(kata)  # kata.__deinit__() berjalan setelah baris ini

# Perpanjang lifetime teks sampai baris discard
var teks = "xyz"
print(teks)

# ... beberapa saat kemudian
_ = teks  # teks.__deinit__() berjalan setelah baris ini

```

**code snippet 1**
```mojo
@fieldwise_init
struct Buku:
    var judul: Int

    def __deinit__(deinit self):
        print("Buku dihancurkan")

def main():
    var novel = Buku(5)
    print("sedang bekerja")
    _ = novel  # novel dihancurkan setelah baris ini
    print("selesai")

```

**code snippet 2**
```mojo
@fieldwise_init
struct Mobil:
    var merek: Int

    def __deinit__(deinit self):
        print("Mobil dihancurkan")

def main():
    var sedan = Mobil(12)
    print("sedang bekerja")
    _ = sedan  # sedan dihancurkan setelah baris ini
    print("selesai")

```

**code snippet 3**
```mojo
@fieldwise_init
struct Produk:
    var label: Int

    def __deinit__(deinit self):
        print("Produk dihancurkan")

def main():
    var barang = Produk(20)
    print("sedang bekerja")
    _ = barang  # barang dihancurkan setelah baris ini
    print("selesai")

```

**code snippet 4**
```mojo
@fieldwise_init
struct Pemain:
    var julukan: Int

    def __deinit__(deinit self):
        print("Pemain dihancurkan")

def main():
    var kiper = Pemain(33)
    print("sedang bekerja")
    _ = kiper  # kiper dihancurkan setelah baris ini
    print("selesai")

```

**code snippet 5**
```mojo
@fieldwise_init
struct Kota:
    var sebutan: Int

    def __deinit__(deinit self):
        print("Kota dihancurkan")

def main():
    var ibukota = Kota(47)
    print("sedang bekerja")
    _ = ibukota  # ibukota dihancurkan setelah baris ini
    print("selesai")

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
| **Compatibility & Support Notes** | Mendukung penuh fitur debugging Mojo, crash traces, serta error traces dari lokasi terjadinya error hingga fungsi `main()`. Membutuhkan library `libncurses6` (`libncurses.so.6`). | 

## Reference 
    Modular. (n.d.). Automatic value destruction. Mojo Manual. https://mojolang.org/docs/manual/lifecycle/death/
