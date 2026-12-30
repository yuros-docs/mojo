---
date: 2026-12-24T09:00:00+07:00
title: masa hidup, asal usul, dan referensi
group: value ownership
sorts: 18
terms: programming
owner: nayla dwi maharani 
description: cara Mojo melacak lifetime dan referensi memakai origin.
---

## General
Compiler Mojo menyertakan pemeriksa masa pakai (lifetime checker), yaitu sebuah tahapan compiler yang menganalisis aliran data melalui program anda. Ia mengidentifikasi kapan variabel valid dan menyisipkan panggilan deinitializer ketika masa pakai variabel berakhir.  
Compiler Mojo menggunakan nilai khusus yang disebut origin untuk melacak lifetime variabel dan validitas referensi. Origin menjawab dua pertanyaan : 
    - variabel mana yang "Memiliki" nilai ini ? 
    - Apakah nilai bisa diubah lewat referensi ini ?
  
Perhatikan kode berikut : 
Kodingan code snipet 1 dibagian example.  
Baris var nama: String = "Dewi" mendeklarasikan variabel dengan pengenal nama dan ruang penyimpanan logis untuk sebuah String. Saat nama diteruskan ke cetak_teks(), fungsi menerima referensi immutable ke nilainya. Jadi nama dan teks merujuk ke ruang penyimpanan logis yang sama, dan keduanya memiliki origin yang dipakai compiler untuk menganalisisnya.  
Pelacakan origin dan pemeriksaan lifetime dilakukan saat kompilasi, sehingga origin tidak melacak ruang penyimpanan fisik variabel nama. Origin melacak variabel secara simbolik, berdasarkan nama. Lifetime checker menganalisis setiap badan fungsi secara terpisah. Saat menemui pemanggilan fungsi, ia tidak melihat badan fungsi itu, hanya signature-nya. Signature adalah kontrak yang menunjukkan bagaimana nilai dan referensi mengalir masuk dan keluar. Dengan melacak aliran data yang dimiliki di dalam fungsi, compiler mengetahui lifetime nilai-nilainya.  

Biasanya origin ditangani otomatis oleh compiler. Namun kadang Anda perlu berurusan langsung dengannya:
    - Saat bekerja dengan referensi, terutama argumen ref dan nilai kembalian ref.
    - Saat bekerja dengan tipe seperti Pointer atau Span yang diparameterisasi dengan origin data yang dirujuknya.   
  
**Bekerja dengan origin**  
Nilai origin sebagian besar dibuat oleh compiler, jadi anda tidak bisa membuat origin sendiri. Biasanya anda menurunkan origin dari nilai yang sudah ada.   

**Tipe origin**  
Mojo menyediakan sebuah struct dan sejumlah alias tipe (nilai comptime) untuk menyatakan tipe origin. Sesuai namanya, ImmOrigin dan MutOrigin mewakili origin immutable dan mutable. Kodingan: lihat code snipet 2 di bagian Example. Atau gunakan struct Origin untuk origin dengan mutabilitas parametrik. Kodingan: lihat code snipet 3 di bagian Example.    
Tipe origin membawa mutabilitas referensi sebagai nilai parameter boolean. Mutabilitasnya bisa tetap, atau bergantung pada parameter dari API yang membungkusnya.  
Parameter bisa_ubah di sini adalah parameter infer-only. Nilai origin juga sering diinferensi. Contohnya, kode berikut membuat Pointer ke nilai yang ada tanpa menyebut origin; origin diinferensi dari nilai tersebut.  Kodingan: lihat code snipet 4 di bagian Example.  

**Nilai origin**  
Sebagian besar nilai origin dibuat compiler. Anda bisa menyatakannya dengan beberapa cara:  
    - Origin statis. Nilai ImmStaticOrigin mewakili nilai immutable yang hidup selama program berjalan. Literal string memiliki ImmStaticOrigin.
    - Origin turunan. Fungsi ajaib origin_of() mengembalikan origin dari nilai yang diberikan.
    - Origin hasil inferensi. Parameter inferensi bisa menangkap origin dari nilai yang dikirim ke fungsi.
    - Origin tak terlacak. MutUnsafeUntrackedOrigin dan ImmUnsafeUntrackedOrigin mewakili memori yang tidak dimiliki nilai Mojo mana pun, misalnya memori dari pustaka C. Lifetime checker tidak melacaknya.
    - Origin wildcard. ImmUnsafeAnyOrigin dan MutUnsafeAnyOrigin adalah kasus khusus yang menandakan referensi yang mungkin mengakses nilai hidup mana pun.

**Origin Statis**  
Gunakan ImmStaticOrigin untuk nilai yang ada sepanjang program berjalan. Contohnya, method as_string_slice() milik StringLiteral mengembalikan StringSpan yang menunjuk ke literal aslinya. Literal string bersifat statis: dialokasikan saat kompilasi dan tidak pernah dihancurkan. Karena itu span-nya dibuat dengan origin immutable statis.

**Origin turunan**  
Gunakan operator origin_of(value) untuk mendapatkan origin sebuah nilai. Argumennya boleh ekspresi apa pun yang menghasilkan:

    - Sebuah nilai origin.
    - Sebuah nilai yang memiliki lokasi memori.

Contoh:
Kodingan: lihat code snipet 5 di bagian Example.
origin_of() dianalisis secara statis saat kompilasi. Ekspresi di dalamnya tidak pernah dievaluasi (misalnya, origin_of(fungsi()) tidak menjalankan fungsi()).

Struct berikut menyimpan string menggunakan OwnedPointer, yaitu smart pointer yang memiliki nilainya. Method sebagai_ptr() mengembalikan Pointer ke string tersimpan dengan origin string itu (self.pemilik[]), bukan origin OwnedPointer-nya.

Kodingan: lihat code snipet 6 di bagian Example.

Perhatikan bahwa sebagai_ptr() menerima mut self. Jika memakai konvensi argumen bawaan, self menjadi immutable, sehingga origin turunannya (origin_of(self.pemilik[])) juga immutable.

Anda juga bisa memberi beberapa ekspresi ke origin_of() untuk menyatakan union dua origin atau lebih: origin_of(a, b).

<a id="union-origin"></a>

**Union Origin**  
Jika fungsi mengembalikan referensi atau pointer yang bisa berasal dari salah satu dari beberapa origin, nyatakan origin-nya sebagai union dari semua kemungkinan.

Union dua origin atau lebih menghasilkan origin baru yang merujuk semua origin asal untuk keperluan perpanjangan lifetime (union origin a dan b memperpanjang lifetime keduanya). Union bersifat mutable jika dan hanya jika semua origin penyusunnya mutable.

Sebuah referensi dikonversi secara implisit ke referensi yang origin-nya mencakup origin miliknya, misalnya dari origin_of(a) ke origin_of(a, b). Ini selalu aman karena origin baru menjaga lebih banyak nilai tetap hidup. Konversi sebaliknya membuang sebuah nilai dari origin, sehingga compiler bisa menghancurkan nilai itu saat referensi masih menunjuknya. Mojo tidak pernah melakukan konversi itu secara implisit:

Kodingan: lihat code snipet 7 di bagian Example.
Lihat contohnya di Nilai kembalian dengan union origin.

**Origin hasil inferensi**  
Karena origin adalah parameter, compiler bisa menginferensi nilainya dari argumen fungsi atau method, seperti dijelaskan di inferensi parameter. Ini memungkinkan fungsi mengembalikan nilai dengan origin yang sama dengan argumennya. Lihat bagian argumen ref.

**Origin tak terlacak**  
MutUnsafeUntrackedOrigin dan ImmUnsafeUntrackedOrigin dipakai untuk memori yang tidak dimiliki nilai Mojo mana pun, misalnya memori dari pustaka C, alamat perangkat keras tetap, atau memori heap yang Anda alokasikan dan bebaskan sendiri.

Origin tak terlacak adalah origin kosong, sama dengan origin_of(). Lifetime checker menjaga semua nilai dalam origin suatu referensi tetap hidup, sehingga referensi berorigin kosong tidak menjaga nilai apa pun. Checker juga tidak bisa menegakkan eksklusivitas argumen. Itulah sebabnya namanya diawali Unsafe: Anda, bukan compiler, yang harus memastikan memori hidup lebih lama daripada semua pemakaian referensinya.

Hanya konversi eksplisit yang memberi origin tak terlacak pada referensi ke nilai Mojo, misalnya Pointer.unsafe_origin_cast(), rebind(), atau pointer dari alamat integer. Setelah konversi, referensi tidak menjaga nilai tetap hidup, dan Mojo bisa menghancurkannya setelah pemakaian terakhir walaupun referensi masih dipakai. Kodingan: lihat code snipet 8 di bagian Example.

Sebagian besar kode sebaiknya tidak memakai origin tak terlacak. Untuk memiliki memori heap, gunakan tipe yang melacak origin seperti List atau Allocation. Referensi, pointer, dan span dari tipe ini memiliki origin yang diturunkan dari pemilik memori, sehingga compiler menjaganya tetap hidup dan menegakkan eksklusivitas argumen.

**Origin wildcard**  
ImmUnsafeAnyOrigin dan MutUnsafeAnyOrigin adalah kasus khusus untuk referensi yang mungkin mengakses nilai hidup mana pun. Memakai pointer berorigin wildcard dalam suatu scope praktis mematikan penghancuran ASAP (as soon as possible) untuk semua nilai di scope itu selama pointer hidup. Mojo juga tidak bisa menegakkan eksklusivitas argumen, dan peringatan variabel tak terpakai jadi tersembunyi. Karena itu, hindari origin wildcard dan jadikan pilihan terakhir. 

**Bekerja dengan referensi**
Kata kunci ref pada argumen dan nilai kembalian menyatakan referensi dengan mutabilitas parametrik, artinya bisa mutable atau immutable. Bagi fungsi pemanggil, nilai kembalian ref terlihat seperti nilai kembalian biasa, padahal ia adalah referensi ke nilai yang sudah ada, bukan salinan.

<a id="argumen-ref"></a>

**Argumen ref**
Konvensi argumen ref menyatakan argumen bermutabilitas parametrik: Anda tidak perlu tahu sebelumnya apakah argumen yang dikirim mutable atau immutable. Alasan memakainya:

Ingin menerima argumen dengan mutabilitas parametrik.
Ingin mengikat origin satu argumen ke origin argumen lain.
Ingin argumen dijamin diteruskan di memori, berguna untuk argumen berparameter yang butuh identitas, baik tipe konkretnya register passable maupun tidak.

Sintaksnya:

<code><strong>ref</strong> <var>arg_name</var>: <var>arg_type</var></code>

atau:

<code><strong>ref[</strong><var>origin_specifier(s)</var><strong>]</strong> <var>arg_name</var>: <var>arg_type</var></code>

Pada bentuk pertama, origin dan mutabilitas diinferensi dari nilai yang dikirim. Bentuk kedua memuat satu atau beberapa origin specifier dalam kurung siku, yang bisa berupa, Sebuah nilai origin. Ekspresi apa pun, yang dianggap singkatan dari origin_of(expression). Jadi dua deklarasi ini setara. Kodingan: lihat code snipet 9 di bagian Example.

Sebuah nilai AddressSpace.
Garis bawah (_) untuk menandakan origin unbound. Ini sama dengan tidak menuliskan specifier, jadi keduanya setara. Kodingan: lihat code snipet 10 di bagian Example.Anda juga bisa memberi nama origin secara eksplisit, berguna jika ingin membatasi argumen ke ImmOrigin atau MutOrigin, atau mengikat nilai kembalian ke origin sebuah argumen.

Contohnya, Pointer adalah referensi non-owning ke suatu nilai. Karena tidak memiliki nilai yang ditunjuk, ia diparameterisasi dengan origin yang mewakili lifetime dan kepemilikan nilai tersebut. Pada contoh berikut, tunjuk_ke() menerima List[Byte] dan mengembalikan Pointer dengan origin yang sama. Kodingan: lihat code snipet 11 di bagian Example.

Parameter origin diinferensi dari argumen data, lalu dipakai sebagai origin Pointer yang dikembalikan. Karena itu compiler tahu bahwa yang ditunjuk adalah list tersebut. List tetap hidup selama pointer dipakai, dan pointer bersifat mutable jika daftarnya mutable. Di dalam fungsi, argumen ref yang mutabilitasnya parametrik tidak bisa diubah. Gunakan argumen mut jika fungsi perlu mengubah nilainya.

<a id="ref-return"></a>

**Mengembalikan referensi**  
Seperti argumen ref, nilai kembalian ref memungkinkan fungsi mengembalikan referensi mutable atau immutable. Sintaksnya:

<code><strong>-> ref[</strong><var>origin_specifier(s)</var><strong>]</strong> <var>return_type</var></code>

Anda wajib memberi origin specifier. Nilai yang diperbolehkan sama dengan pada argumen ref. Nilai kembalian ref bisa menjadi cara efisien untuk memperbarui item dalam koleksi. Cara standarnya adalah mengimplementasikan dunder method __getitem__() dan __setitem__(), yang dipanggil untuk membaca dan menulis item berindeks. Kodingan: lihat code snipet 12 di bagian Example.

Dengan kembalian ref, __getitem__() bisa mengembalikan referensi mutable yang langsung diubah. Dibandingkan memakai __setitem__(). Referensi mutable lebih efisien karena satu pembaruan tidak dipecah ke dua method. Namun nilai yang dirujuk harus berada di memori.
Pasangan __getitem__()/__setitem__() memungkinkan kode apa pun dijalankan saat membaca dan menulis, misalnya __setitem__() bisa memvalidasi masukan.

Pada contoh berikut, __getitem__() milik DaftarNama mengembalikan referensi. Kodingan: lihat code snipet 13 di bagian Example. Perhatikan sintaks ref pilihan untuk membuat reference binding. Jika nilai kembalian ref ditetapkan ke var, variabel menerima salinan item. Gunakan reference binding jika perlu menyimpan referensinya. Kodingan: lihat code snipet 14 di bagian Example.

**Mutabilitas parametrik pada nilai kembalian**  
Keunggulan lain kembalian ref adalah dukungan mutabilitas parametrik. Ingat signature __getitem__() di atas. Kodingan: lihat code snipet 15 di bagian Example.

Karena origin nilai kembalian terikat pada origin self, referensinya mutable jika method dipanggil lewat referensi mutable. Jika Anda hanya punya referensi immutable ke DaftarNama, method tetap berfungsi tetapi mengembalikan referensi immutable. Kodingan: lihat code snipet 16 di bagian Example.  Tanpa mutabilitas parametrik, Anda harus menulis dua versi __getitem__(): satu untuk self immutable dan satu untuk self mutable.

<a id="kembalian-union"></a>

**Nilai kembalian dengan union origin**  
Kembalian ref bisa memuat beberapa nilai di origin specifier, menghasilkan union origin. Fungsi pilih_satu() berikut mengembalikan referensi ke salah satu dari dua string. Kodingan: lihat code snipet 17 di bagian Example.

Karena compiler tidak bisa menentukan secara statis cabang mana yang dipilih, fungsi ini harus memakai union origin [x, y]. Ini memastikan compiler memperpanjang lifetime kedua nilai selama referensi yang dikembalikan masih hidup.  Referensi yang dikembalikan bersifat mutable jika x dan y mutable. 

## Attribute
| Istilah | Keterangan |
|:---|:---|
| `Origin` | Nilai yang dipakai compiler untuk melacak lifetime dan validitas referensi |
| `ref` | Referensi dengan mutabilitas parametrik |
| `origin_of()` | Mengambil origin dari sebuah nilai |
| `ImmOrigin`, `MutOrigin` | Origin immutable dan mutable |
| `ImmStaticOrigin` | Origin nilai yang hidup selama program berjalan |
| `MutUnsafeUntrackedOrigin` | Origin untuk memori yang tidak dilacak |
| `MutUnsafeAnyOrigin` | Origin wildcard |

## Example
**Example 1: Argumen referensi immutable**  
**Contoh utama**
```mojo
def cetak_teks(teks: String):
    print(teks)

def main():
    var nama: String = "Dewi"
    cetak_teks(nama)

```

**Output**

Dewi

**code snippet 1**
```mojo
def tampil(teks: String):
    print(teks)

def main():
    var kota: String = "Bogor"
    tampil(kota)

```

**code snippet 2**
```mojo
def sebut(teks: String):
    print(teks)

def main():
    var buah: String = "Mangga"
    sebut(buah)

```

**code snippet 3**
```mojo
def umumkan(teks: String):
    print(teks)

def main():
    var hewan: String = "Kucing"
    umumkan(hewan)

```

**code snippet 4**
```mojo
def tulis(teks: String):
    print(teks)

def main():
    var warna: String = "Biru"
    tulis(warna)

```

**code snippet 5**
```mojo
def cetak_info(teks: String):
    print(teks)

def main():
    var klub: String = "Garuda"
    cetak_info(klub)

```

**Example 2: Origin Immutable**  
**Contoh utama**
```mojo
struct RefTetap[asal: ImmOrigin]:
    pass

```

**code snippet 1**
```mojo
struct Kotak[asal: ImmOrigin]:
    pass

def main():
    print("Kotak berhasil dikompilasi")

```

**code snippet 2**
```mojo
struct Lemari[asal: ImmOrigin]:
    pass

def main():
    print("Lemari berhasil dikompilasi") 

```

**code snippet 3**
```mojo
struct Wadah[asal: ImmOrigin]:
    pass

def main():
    print("Wadah berhasil dikompilasi") 

```

**code snippet 4**
```mojo
struct Laci[asal: ImmOrigin]:
    pass

def main():
    print("Laci berhasil dikompilasi")

```

**code snippet 5**
```mojo
struct Peti[asal: ImmOrigin]:
    pass

def main():
    print("Peti berhasil dikompilasi")

```

**Example 3: Origin dengan mutabilitas parametrik**  
**Contoh utama**
```mojo
struct RefLentur[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah]
]:
    pass

```

**code snippet 1**
```mojo
struct Kotak[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah]
]:
    pass

def main():
    print("Kotak berhasil dikompilasi")

```

**code snippet 2**
```mojo
struct Lemari[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah]
]:
    pass

def main():
    print("Lemari berhasil dikompilasi") 

```

**code snippet 3**
```mojo
struct Wadah[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah]
]:
    pass

def main():
    print("Wadah berhasil dikompilasi") 

```

**code snippet 4**
```mojo
struct Laci[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah]
]:
    pass

def main():
    print("Laci berhasil dikompilasi")

```

**code snippet 5**
```mojo
struct Peti[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah]
]:
    pass

def main():
    print("Peti berhasil dikompilasi")

```

**Example 4: Origin yang diinferensi**  
**Contoh utama**
```mojo
from std.memory import Pointer

def pakai_pointer():
    var angka = 10
    var penunjuk = Pointer(to=angka) 

```

**code snippet 1**
```mojo
from std.memory import Pointer

def tampil():
    var kota = 5
    var desa = Pointer(to=kota)
    print(desa[])

def main():
    tampil()

```

**code snippet 2**
```mojo
from std.memory import Pointer

def sebut():
    var buah = 12
    var sayur = Pointer(to=buah)
    print(sayur[])

def main():
    sebut()

```

**code snippet 3**
```mojo
from std.memory import Pointer

def umumkan():
    var hewan = 20
    var burung = Pointer(to=hewan)
    print(burung[])

def main():
    umumkan()

```

**code snippet 4**
```mojo
from std.memory import Pointer

def tulis():
    var warna = 33
    var corak = Pointer(to=warna)
    print(corak[])

def main():
    tulis() 

```

**code snippet 5**
```mojo
from std.memory import Pointer

def cetak_info():
    var klub = 47
    var lawan = Pointer(to=klub)
    print(lawan[])

def main():
    cetak_info()

```

**Example 5: Operator origin_of()**  
**Contoh utama**
```mojo
origin_of(self)
origin_of(a.b)
origin_of(fungsi())

```

**code snippet 1**
```mojo
@fieldwise_init
struct Kotak:
    var isi: Int

def main():
    var kota = Kotak(5)
    var desa: Pointer[Int, origin_of(kota.isi)] = Pointer(to=kota.isi)
    print(desa[]) 

```

**code snippet 2**
```mojo
@fieldwise_init
struct Lemari:
    var muatan: Int

def main():
    var buah = Lemari(12)
    var sayur: Pointer[Int, origin_of(buah.muatan)] = Pointer(to=buah.muatan)
    print(sayur[])

```

**code snippet 3**
```mojo
@fieldwise_init
struct Wadah:
    var konten: Int

def main():
    var hewan = Wadah(20)
    var burung: Pointer[Int, origin_of(hewan.konten)] = Pointer(to=hewan.konten)
    print(burung[])

```

**code snippet 4**
```mojo
@fieldwise_init
struct Laci:
    var barang: Int

def main():
    var warna = Laci(33)
    var corak: Pointer[Int, origin_of(warna.barang)] = Pointer(to=warna.barang)
    print(corak[]) 

```

**code snippet 5**
```mojo
@fieldwise_init
struct Peti:
    var harta: Int

def main():
    var klub = Peti(47)
    var lawan: Pointer[Int, origin_of(klub.harta)] = Pointer(to=klub.harta)
    print(lawan[]) 

```

**Example 6: Pointer ke isi OwnedPointer**   
**Contoh utama**
```mojo
from std.memory import OwnedPointer, Pointer

struct TeksKotak:
    var pemilik: OwnedPointer[String]

    def __init__(out self, isi: String):
        self.pemilik = OwnedPointer(isi)

    def sebagai_ptr(mut self) -> Pointer[String, origin_of(self.pemilik[])]:
        return Pointer(to=self.pemilik[]) 

```

**code snippet 1**
```mojo
from std.memory import OwnedPointer, Pointer

struct Kotak:
    var isi: OwnedPointer[String]

    def __init__(out self, awal: String):
        self.isi = OwnedPointer(awal)

    def tampil(mut self) -> Pointer[String, origin_of(self.isi[])]:
        return Pointer(to=self.isi[])

def main():
    var kota = Kotak("Bogor")
    print(kota.tampil()[]) 

```

**code snippet 2**
```mojo
from std.memory import OwnedPointer, Pointer

struct Lemari:
    var muatan: OwnedPointer[String]

    def __init__(out self, awal: String):
        self.muatan = OwnedPointer(awal)

    def sebut(mut self) -> Pointer[String, origin_of(self.muatan[])]:
        return Pointer(to=self.muatan[])

def main():
    var buah = Lemari("Mangga")
    print(buah.sebut()[]) 

```

**code snippet 3**
```mojo
from std.memory import OwnedPointer, Pointer

struct Wadah:
    var konten: OwnedPointer[String]

    def __init__(out self, awal: String):
        self.konten = OwnedPointer(awal)

    def umumkan(mut self) -> Pointer[String, origin_of(self.konten[])]:
        return Pointer(to=self.konten[])

def main():
    var hewan = Wadah("Kucing")
    print(hewan.umumkan()[])

```

**code snippet 4**
```mojo
from std.memory import OwnedPointer, Pointer

struct Laci:
    var barang: OwnedPointer[String]

    def __init__(out self, awal: String):
        self.barang = OwnedPointer(awal)

    def tulis(mut self) -> Pointer[String, origin_of(self.barang[])]:
        return Pointer(to=self.barang[])

def main():
    var warna = Laci("Biru")
    print(warna.tulis()[]) 

```

**code snippet 5**
```mojo
from std.memory import OwnedPointer, Pointer

struct Peti:
    var harta: OwnedPointer[String]

    def __init__(out self, awal: String):
        self.harta = OwnedPointer(awal)

    def cetak_info(mut self) -> Pointer[String, origin_of(self.harta[])]:
        return Pointer(to=self.harta[])

def main():
    var klub = Peti("Garuda")
    print(klub.cetak_info()[]) 

```

**Example 7: Konversi union origin (sengaja error)**  
**Contoh utama**
```mojo
def main():
    var x = 1
    var y = 2
    var p = Pointer(to=x)
    var p_xy: Pointer[Int, origin_of(x, y)] = p  # OK: menambah `y`
    var p_y: Pointer[Int, origin_of(y)] = p_xy  # Error: membuang `x` 

```

**code snippet 1**
```mojo
def main():
    var kota = 5
    var desa = 2
    var p = Pointer(to=kota)
    var gabungan: Pointer[Int, origin_of(kota, desa)] = p  # OK
    var sempit: Pointer[Int, origin_of(desa)] = gabungan  # Error
    print(sempit[]) 

```

**code snippet 2**
```mojo
def main():
    var buah = 12
    var sayur = 2
    var p = Pointer(to=buah)
    var gabungan: Pointer[Int, origin_of(buah, sayur)] = p  # OK
    var sempit: Pointer[Int, origin_of(sayur)] = gabungan  # Error
    print(sempit[]) 

```

**code snippet 3**
```mojo
def main():
    var hewan = 20
    var burung = 2
    var p = Pointer(to=hewan)
    var gabungan: Pointer[Int, origin_of(hewan, burung)] = p  # OK
    var sempit: Pointer[Int, origin_of(burung)] = gabungan  # Error
    print(sempit[])

```

**code snippet 4**
```mojo
def main():
    var warna = 33
    var corak = 2
    var p = Pointer(to=warna)
    var gabungan: Pointer[Int, origin_of(warna, corak)] = p  # OK
    var sempit: Pointer[Int, origin_of(corak)] = gabungan  # Error
    print(sempit[]) 

```

**code snippet 5**
```mojo
def main():
    var klub = 47
    var lawan = 2
    var p = Pointer(to=klub)
    var gabungan: Pointer[Int, origin_of(klub, lawan)] = p  # OK
    var sempit: Pointer[Int, origin_of(lawan)] = gabungan  # Error
    print(sempit[])

```

**Example 8: Origin tak terlacak**  
**Contoh utama**
```mojo
def main():
    var daftar: List[Int] = [4, 5, 6]
    var p = Pointer(to=daftar).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    print(p[][0])
    # `p` tidak menjaga `daftar` tetap hidup
    _ = daftar^

```

**code snippet 1**
```mojo
def main():
    var kota: List[Int] = [5, 2, 3]
    var desa = Pointer(to=kota).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    print(desa[][0])
    _ = kota^  # menjaga kota tetap hidup 

```

**code snippet 2**
```mojo
def main():
    var buah: List[Int] = [12, 2, 3]
    var sayur = Pointer(to=buah).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    print(sayur[][0])
    _ = buah^  # menjaga buah tetap hidup

```

**code snippet 3**
```mojo
def main():
    var hewan: List[Int] = [20, 2, 3]
    var burung = Pointer(to=hewan).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    print(burung[][0])
    _ = hewan^  # menjaga hewan tetap hidup

```

**code snippet 4**
```mojo
def main():
    var warna: List[Int] = [33, 2, 3]
    var corak = Pointer(to=warna).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    print(corak[][0])
    _ = warna^  # menjaga warna tetap hidup

```

**code snippet 5**
```mojo
def main():
    var klub: List[Int] = [47, 2, 3]
    var lawan = Pointer(to=klub).unsafe_origin_cast[MutUnsafeUntrackedOrigin]()
    print(lawan[][0])
    _ = klub^  # menjaga klub tetap hidup

```

**Example 9: Dua penulisan origin specifier yang setara**  
**Contoh utama**
```mojo
ref[origin_of(self)]
ref[self]

```

**code snippet 1**
```mojo
def tampil(ref kota: Int, ref[origin_of(kota)] desa: Int) -> Int:
    return kota + desa

def lagi(ref kota: Int, ref[kota] desa: Int) -> Int:
    return kota + desa

def main():
    var angka = 5
    print(tampil(angka, angka), lagi(angka, angka))

```

**code snippet 2**
```mojo
def sebut(ref buah: Int, ref[origin_of(buah)] sayur: Int) -> Int:
    return buah + sayur

def lagi(ref buah: Int, ref[buah] sayur: Int) -> Int:
    return buah + sayur

def main():
    var angka = 12
    print(sebut(angka, angka), lagi(angka, angka))

```

**code snippet 3**
```mojo
def umumkan(ref hewan: Int, ref[origin_of(hewan)] burung: Int) -> Int:
    return hewan + burung

def lagi(ref hewan: Int, ref[hewan] burung: Int) -> Int:
    return hewan + burung

def main():
    var angka = 20
    print(umumkan(angka, angka), lagi(angka, angka))

```

**code snippet 4**
```mojo
def tulis(ref warna: Int, ref[origin_of(warna)] corak: Int) -> Int:
    return warna + corak

def lagi(ref warna: Int, ref[warna] corak: Int) -> Int:
    return warna + corak

def main():
    var angka = 33
    print(tulis(angka, angka), lagi(angka, angka))

```

**code snippet 5**
```mojo
def cetak_info(ref klub: Int, ref[origin_of(klub)] lawan: Int) -> Int:
    return klub + lawan

def lagi(ref klub: Int, ref[klub] lawan: Int) -> Int:
    return klub + lawan

def main():
    var angka = 47
    print(cetak_info(angka, angka), lagi(angka, angka))

```

**Example 10: Origin unbound**    
**Contoh utama**
```mojo
ref[_] angka: List[Int]
ref angka: List[Int]

```

**code snippet 1**
```mojo
def tampil(ref[_] kota: List[Int]) -> Int:
    return len(kota)

def lagi(ref kota: List[Int]) -> Int:
    return len(kota)

def main():
    var desa: List[Int] = [5, 2]
    print(tampil(desa), lagi(desa))

```

**code snippet 2**
```mojo
def sebut(ref[_] buah: List[Int]) -> Int:
    return len(buah)

def lagi(ref buah: List[Int]) -> Int:
    return len(buah)

def main():
    var sayur: List[Int] = [12, 2]
    print(sebut(sayur), lagi(sayur))

```

**code snippet 3**
```mojo
def umumkan(ref[_] hewan: List[Int]) -> Int:
    return len(hewan)

def lagi(ref hewan: List[Int]) -> Int:
    return len(hewan)

def main():
    var burung: List[Int] = [20, 2]
    print(umumkan(burung), lagi(burung))

```

**code snippet 4**
```mojo
def tulis(ref[_] warna: List[Int]) -> Int:
    return len(warna)

def lagi(ref warna: List[Int]) -> Int:
    return len(warna)

def main():
    var corak: List[Int] = [33, 2]
    print(tulis(corak), lagi(corak))

```

**code snippet 5**
```mojo
def cetak_info(ref[_] klub: List[Int]) -> Int:
    return len(klub)

def lagi(ref klub: List[Int]) -> Int:
    return len(klub)

def main():
    var lawan: List[Int] = [47, 2]
    print(cetak_info(lawan), lagi(lawan))

```

**Example 11: Pointer dengan origin milik argumen**  
**Contoh utama**
```mojo
from std.memory import Pointer

def tunjuk_ke[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah],
](ref[asal] data: List[Byte]) -> Pointer[List[Byte], asal]:
    return Pointer(to=data)

def main():
    var huruf: List[Byte] = [77, 111, 106, 111]
    _ = tunjuk_ke(huruf)

```

**code snippet 1**
```mojo
from std.memory import Pointer

def tampil[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah],
](ref[asal] kota: List[Byte]) -> Pointer[List[Byte], asal]:
    return Pointer(to=kota)

def main():
    var desa: List[Byte] = [5, 111]
    print(tampil(desa)[][0])

```

**code snippet 2**
```mojo
from std.memory import Pointer

def sebut[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah],
](ref[asal] buah: List[Byte]) -> Pointer[List[Byte], asal]:
    return Pointer(to=buah)

def main():
    var sayur: List[Byte] = [12, 111]
    print(sebut(sayur)[][0])

```

**code snippet 3**
```mojo
from std.memory import Pointer

def umumkan[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah],
](ref[asal] hewan: List[Byte]) -> Pointer[List[Byte], asal]:
    return Pointer(to=hewan)

def main():
    var burung: List[Byte] = [20, 111]
    print(umumkan(burung)[][0])

```

**code snippet 4**
```mojo
from std.memory import Pointer

def tulis[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah],
](ref[asal] warna: List[Byte]) -> Pointer[List[Byte], asal]:
    return Pointer(to=warna)

def main():
    var corak: List[Byte] = [33, 111]
    print(tulis(corak)[][0])

```

**code snippet 5**
```mojo
from std.memory import Pointer

def cetak_info[
    bisa_ubah: Bool,
    //,
    asal: Origin[mut=bisa_ubah],
](ref[asal] klub: List[Byte]) -> Pointer[List[Byte], asal]:
    return Pointer(to=klub)

def main():
    var lawan: List[Byte] = [47, 111]
    print(cetak_info(lawan)[][0])

```

**Example 12: Membaca dan menulis item**  
**Contoh utama**
```mojo
var nilai = daftar[a]
daftar[b] += 10 

```

**code snippet 1**
```mojo
var nilai = daftar[a]
daftar[b] += 10 

```

**code snippet 2**
```mojo
def main():
    var buah: List[Int] = [12, 2]
    var sayur = buah[0]
    buah[1] += 10
    print(sayur, buah[1]) 

```

**code snippet 3**
```mojo
def main():
    var hewan: List[Int] = [20, 2]
    var burung = hewan[0]
    hewan[1] += 10
    print(burung, hewan[1])

```

**code snippet 4**
```mojo
def main():
    var warna: List[Int] = [33, 2]
    var corak = warna[0]
    warna[1] += 10
    print(corak, warna[1])

```

**code snippet 5**
```mojo
def main():
    var klub: List[Int] = [47, 2]
    var lawan = klub[0]
    klub[1] += 10
    print(lawan, klub[1])

```

**Example 13: __getitem__() yang mengembalikan referensi**  
**Contoh utama**
```mojo
struct DaftarNama:
    var isi: List[String]

    def __init__(out self, *nama: String):
        self.isi = []
        for satu in nama:
            self.isi.append(satu)

    def __getitem__(ref self, indeks: Int) raises -> ref[self.isi[0]] String:
        if 0 <= indeks < len(self.isi):
            return self.isi[indeks]
        else:
            raise Error("indeks di luar batas")

def main() raises:
    var daftar = DaftarNama("Andi", "Sari", "Bayu", "Tono")
    ref pilihan = daftar[2]
    print(pilihan)
    pilihan += "?"
    print(daftar[2]) 

```

**Output**

Bayu
Bayu? 

**code snippet 1**
```mojo
struct Kotak:
    var isi: List[String]

    def __init__(out self):
        self.isi = ["Bogor", "Depok"]

    def __getitem__(ref self, i: Int) -> ref[self.isi[0]] String:
        return self.isi[i]

def main():
    var kota = Kotak()
    ref desa = kota[1]
    desa += "?"
    print(kota[1]) 

```

**code snippet 2**
```mojo
struct Lemari:
    var muatan: List[String]

    def __init__(out self):
        self.muatan = ["Mangga", "Bayam"]

    def __getitem__(ref self, i: Int) -> ref[self.muatan[0]] String:
        return self.muatan[i]

def main():
    var buah = Lemari()
    ref sayur = buah[1]
    sayur += "?"
    print(buah[1]) 

```

**code snippet 3**
```mojo
struct Wadah:
    var konten: List[String]

    def __init__(out self):
        self.konten = ["Kucing", "Merpati"]

    def __getitem__(ref self, i: Int) -> ref[self.konten[0]] String:
        return self.konten[i]

def main():
    var hewan = Wadah()
    ref burung = hewan[1]
    burung += "?"
    print(hewan[1]) 

```

**code snippet 4**
```mojo
struct Laci:
    var barang: List[String]

    def __init__(out self):
        self.barang = ["Biru", "Garis"]

    def __getitem__(ref self, i: Int) -> ref[self.barang[0]] String:
        return self.barang[i]

def main():
    var warna = Laci()
    ref corak = warna[1]
    corak += "?"
    print(warna[1]) 

```

**code snippet 5**
```mojo
struct Peti:
    var harta: List[String]

    def __init__(out self):
        self.harta = ["Garuda", "Elang"]

    def __getitem__(ref self, i: Int) -> ref[self.harta[0]] String:
        return self.harta[i]

def main():
    var klub = Peti()
    ref lawan = klub[1]
    lawan += "?"
    print(klub[1]) 

```

**Example 14: Salinan dibandingkan referensi**  
**Contoh utama**
```mojo
var salinan_nama = daftar[2]  # salinan milik sendiri
ref rujukan_nama = daftar[2]  # referensi 

```

**code snippet 1**
```mojo
def main():
    var kota: List[String] = ["Bogor", "Depok"]
    var salinan = kota[1]  # salinan
    ref desa = kota[1]  # referensi
    desa += "!"
    print(salinan, kota[1])

```

**code snippet 2**
```mojo
def main():
    var buah: List[String] = ["Mangga", "Bayam"]
    var salinan = buah[1]  # salinan
    ref sayur = buah[1]  # referensi
    sayur += "!"
    print(salinan, buah[1])
    
```

**code snippet 3**
```mojo
def main():
    var hewan: List[String] = ["Kucing", "Merpati"]
    var salinan = hewan[1]  # salinan
    ref burung = hewan[1]  # referensi
    burung += "!"
    print(salinan, hewan[1])

```

**code snippet 4**
```mojo
def main():
    var warna: List[String] = ["Biru", "Garis"]
    var salinan = warna[1]  # salinan
    ref corak = warna[1]  # referensi
    corak += "!"
    print(salinan, warna[1]) 

```

**code snippet 5**
```mojo
def main():
    var klub: List[String] = ["Garuda", "Elang"]
    var salinan = klub[1]  # salinan
    ref lawan = klub[1]  # referensi
    lawan += "!"
    print(salinan, klub[1])

```

**Example 15: Signature dengan mutabilitas parametrik**  
**Contoh utama**
```mojo
def __getitem__(ref self, indeks: Int) raises -> ref[self.isi[0]] String: 

```

**code snippet 1**
```mojo
struct Kotak:
    var isi: List[Int]

    def __init__(out self):
        self.isi = [5, 2]

    def __getitem__(ref self, i: Int) raises -> ref[self.isi[0]] Int:
        return self.isi[i]

def main() raises:
    var kota = Kotak()
    kota[0] += 1
    print(kota[0]) 

```

**code snippet 2**
```mojo
struct Lemari:
    var muatan: List[Int]

    def __init__(out self):
        self.muatan = [12, 2]

    def __getitem__(ref self, i: Int) raises -> ref[self.muatan[0]] Int:
        return self.muatan[i]

def main() raises:
    var buah = Lemari()
    buah[0] += 1
    print(buah[0]) 

```

**code snippet 3**
```mojo
struct Wadah:
    var konten: List[Int]

    def __init__(out self):
        self.konten = [20, 2]

    def __getitem__(ref self, i: Int) raises -> ref[self.konten[0]] Int:
        return self.konten[i]

def main() raises:
    var hewan = Wadah()
    hewan[0] += 1
    print(hewan[0]) 

```

**code snippet 4**
```mojo
struct Laci:
    var barang: List[Int]

    def __init__(out self):
        self.barang = [33, 2]

    def __getitem__(ref self, i: Int) raises -> ref[self.barang[0]] Int:
        return self.barang[i]

def main() raises:
    var warna = Laci()
    warna[0] += 1
    print(warna[0]) 

```

**code snippet 5**
```mojo
struct Peti:
    var harta: List[Int]

    def __init__(out self):
        self.harta = [47, 2]

    def __getitem__(ref self, i: Int) raises -> ref[self.harta[0]] Int:
        return self.harta[i]

def main() raises:
    var klub = Peti()
    klub[0] += 1
    print(klub[0])

```

**Example 16: Referensi immutable**  
**Contoh utama**
```mojo
def terima_tetap(daftar: DaftarNama) raises:
    print(daftar[2])
    # daftar[2] += "?" # Error, daftar ini immutable

def main() raises:
    var daftar = DaftarNama("Lina", "Joko", "Maya")
    terima_tetap(daftar) 

```

**Output**

Maya 

**code snippet 1**
```mojo
def tampil(kota: List[String]):
    print(kota[1])
    # kota[1] += "?"  # Error: immutable

def main():
    var desa: List[String] = ["Bogor", "Depok"]
    tampil(desa)

```

**code snippet 2**
```mojo
def sebut(buah: List[String]):
    print(buah[1])
    # buah[1] += "?"  # Error: immutable

def main():
    var sayur: List[String] = ["Mangga", "Bayam"]
    sebut(sayur)

```

**code snippet 3**
```mojo
def umumkan(hewan: List[String]):
    print(hewan[1])
    # hewan[1] += "?"  # Error: immutable

def main():
    var burung: List[String] = ["Kucing", "Merpati"]
    umumkan(burung)

```

**code snippet 4**
```mojo
def tulis(warna: List[String]):
    print(warna[1])
    # warna[1] += "?"  # Error: immutable

def main():
    var corak: List[String] = ["Biru", "Garis"]
    tulis(corak) 

```

**code snippet 5**
```mojo
def cetak_info(klub: List[String]):
    print(klub[1])
    # klub[1] += "?"  # Error: immutable

def main():
    var lawan: List[String] = ["Garuda", "Elang"]
    cetak_info(lawan) 

```

**Example 17: Kembalian dengan union origin**  
**Contoh utama**
```mojo
def pilih_satu(syarat: Bool, ref x: String, ref y: String) -> ref[x, y] String:
    return x if syarat else y 

```

**code snippet 1**
```mojo
def tampil(syarat: Bool, ref x: String, ref y: String) -> ref[x, y] String:
    return x if syarat else y

def main():
    var kota = String("Bogor")
    var desa = String("Depok")
    print(tampil(False, kota, desa)) 

```

**code snippet 2**
```mojo
def sebut(syarat: Bool, ref x: String, ref y: String) -> ref[x, y] String:
    return x if syarat else y

def main():
    var buah = String("Mangga")
    var sayur = String("Bayam")
    print(sebut(False, buah, sayur)) 

```

**code snippet 3**
```mojo
def umumkan(syarat: Bool, ref x: String, ref y: String) -> ref[x, y] String:
    return x if syarat else y

def main():
    var hewan = String("Kucing")
    var burung = String("Merpati")
    print(umumkan(False, hewan, burung)) 

```

**code snippet 4**
```mojo
def tulis(syarat: Bool, ref x: String, ref y: String) -> ref[x, y] String:
    return x if syarat else y

def main():
    var warna = String("Biru")
    var corak = String("Garis")
    print(tulis(False, warna, corak)) 

```

**code snippet 5**
```mojo
def cetak_info(syarat: Bool, ref x: String, ref y: String) -> ref[x, y] String:
    return x if syarat else y

def main():
    var klub = String("Garuda")
    var lawan = String("Elang")
    print(cetak_info(False, klub, lawan)) 

```

## Security and Privacy
Tidak ada dampak khusus

## Technical Summary
Origin dilacak saat kompilasi. Union origin memperpanjang lifetime semua nilai asalnya, dan nilai kembalian ref merujuk nilai yang sudah ada tanpa menyalin. 

## Spesifications
Bahasa: Mojo
Berlaku pada: argumen ref, nilai kembalian ref, Pointer, dan Span
Pemeriksaan lifetime: saat kompilasi 

## Compability
| Atribut | Keterangan |
|:---|:---|
| **Technology / Platform** | Linux (Bare Metal / VM). |
| **Compatibility & Support Notes** | Mendukung sepenuhnya fitur debugging Mojo, crash traces, dan error traces mulai dari lokasi terjadinya error hingga fungsi `main()`. Fitur ini memerlukan library `libncurses6` (`libncurses.so.6`). |

## Reference
    Modular. (n.d.). *Lifetimes, origins, and references*. Mojo Manual. https://mojolang.org/docs/manual/values/lifetimes/
