---
date: 2026-12-24T09:00:00+07:00
title: deklarasi berparameter
group: metaprogramming
sorts: 34
terms: programming
owner: nayla dwi maharani
description: menulis kode yang dapat dipakai pada banyak tipe dengan deklarasi berparameter
--- 

## General
Tipe berparameter memungkinkan Anda menulis kode sekali lalu memakainya pada banyak tipe tanpa menduplikasi logika. Anda tidak perlu implementasi atau pengecekan tipe terpisah untuk tiap kasus. Mojo menghasilkan versi khusus untuk setiap tipe yang dipakai. Sebagian besar bahasa hanya memparameterisasi tipe. Mojo juga mendukung parameter nilai. Sistem parameternya menerima tipe maupun nilai compile-time dengan sintaks `[]` yang sama.

Mojo membedakan parameter compile-time dan argumen runtime lewat sintaks. Parameter ditulis dalam kurung siku `[]` dan diselesaikan saat kompilasi. Argumen ditulis dalam kurung biasa `()` dan diselesaikan saat runtime. Perbedaan ini terlihat di setiap definisi dan pemanggilan, sehingga Anda selalu tahu apa yang dispesialisasi compiler dan apa yang dikirim saat runtime.

*Kodingan: lihat **Kodingan 1** di bagian Example.*

Banyak deklarasi berparameter memakai trait untuk membatasi tipe yang bisa dipakai. Trait mendefinisikan apa yang harus bisa dilakukan sebuah tipe, dan kode berparameter menyatakan trait yang dibutuhkannya. Compiler menegakkan persyaratan ini dan menghasilkan kode khusus untuk tiap tipe konkret di tempat pemanggilan.

**Parameter tipe**
Parameter tipe memungkinkan kode bekerja pada banyak tipe. Anda mendefinisikan perilaku sekali, dan compiler menspesialisasikannya untuk tiap tipe konkret di tempat pemanggilan.

**Constraint tipe**
*Constraint* mendefinisikan apa yang harus bisa dilakukan sebuah tipe, dinyatakan sebagai trait atau komposisi trait. Nama parameter harus selalu diberi constraint atau tipe eksplisit. Tanpa kumpulan fitur wajib yang pasti, compiler tidak punya jaminan operasi mana yang valid.

- Constraint paling longgar adalah [`AnyType`](https://mojolang.org/docs/std/traits/anytype/AnyType/). Ia tidak mensyaratkan perilaku apa pun.
- [`Deinitable`](https://mojolang.org/docs/std/traits/deinitable/Deinitable/) adalah dasar umum untuk tipe yang memiliki lifetime. Kode berparameter yang menyimpan atau memiliki nilai sering membutuhkannya.

Constraint membuat kode Anda *sound*: setiap operasi yang dipakai dijamin ada pada tipe apa pun yang memenuhinya.

**Konvensi penamaan**
Mojo mengikuti konvensi penamaan bahasa seperti Rust dan C++. Nama parameter tipe memakai PascalCase, pendek (`T`, `E`) atau deskriptif (`ErrorType`, `Element`). Biasanya `T`, `U`, `V` untuk tipe umum; `K`/`V` untuk pasangan kunci-nilai; `E` untuk error; `H` untuk hasher. Nama parameter nilai memakai lower_snake_case dan sebaiknya deskriptif (`capacity`, `hasher`, `tile_x`).

**Contoh dasar: membandingkan dua list**
Misalkan Anda membandingkan dua list untuk menguji apakah isinya sama dengan urutan yang sama.

Anda bisa menulis implementasi terpisah untuk tiap tipe elemen, atau satu fungsi berparameter yang bekerja pada list apa pun selama elemennya mendukung operasi yang dibutuhkan.

Versi konkret ini hanya bekerja dengan integer:

*Kodingan: lihat **Kodingan 2** di bagian Example.*

Versi berparameter tidak peduli tipe elemennya. Ia hanya mensyaratkan kemampuan yang dipakai algoritma: elemen harus mendukung perbandingan kesetaraan, bisa disalin, dan bisa dihancurkan implisit (agar tuple hasil `zip()` bisa dibersihkan di akhir tiap iterasi):

*Kodingan: lihat **Kodingan 3** di bagian Example.*

Kedua implementasi memakai logika sama: periksa panjang, kembalikan `False` pada ketidakcocokan pertama, dan kembalikan `True` jika tidak ada perbedaan.

Parameter tipe `T` dideklarasikan dalam kurung siku sebelum argumen fungsi, mewakili tipe elemen kedua list. Saat Anda memanggil `semua_sama()`, compiler menginferensi `T` dari tempat pemanggilan:

*Kodingan: lihat **Kodingan 4** di bagian Example.*

Compiler menghasilkan versi konkret `semua_sama()` untuk tiap tipe yang dipakai: satu untuk `Int` dan satu untuk `String` pada contoh ini.

> **Catatan:** Dalam teori tipe, fungsi parametrik `semua_sama()` disebut *polymorphic*. Versi khusus tipe yang dihasilkan disebut *monomorphic*.

**Memilih constraint**

Jaga persyaratan seminimal mungkin:

*Kodingan: lihat **Kodingan 5** di bagian Example.*


Tanda `&` menggabungkan trait. Pakai constraint sesedikit yang dibutuhkan agar fungsi bisa dipakai pada lebih banyak tipe. Jika `Equatable` dihapus dari `semua_sama()`, kode tidak bisa dikompilasi karena compiler tidak bisa menjamin `!=` ada pada semua `T`. Menghapus `Deinitable` gagal karena alasan yang lebih halus: `zip()` menghasilkan tiap pasangan sebagai tuple, dan loop hanya bisa menghancurkan tuple sementara itu jika `T` bisa dihancurkan implisit.

> **Catatan:** Sebuah tipe mendukung `!=` dengan mengimplementasikan `__ne__()`.

Jika kode memakai operasi yang tidak dicakup constraint, compiler melaporkan error: tipenya *underspecified* (kurang dispesifikasikan). Perbaiki dengan menambahkan trait yang menyediakan perilaku tersebut. Dalam praktik, error parameterisasi berarti constraint Anda belum mencakup perilaku yang dipakai kode.

Menambah constraint membatasi tipe yang diterima, tetapi memperluas apa yang bisa dilakukan kode. Tiap trait menambah operasi terjamin, sehingga compiler bisa memeriksa kebenaran serta menalar lifetime dan efek.

**Tipe berparameter sebagai argumen**
Pada contoh `semua_sama()`, kedua parameter memakai tipe elemen yang sama:

*Kodingan: lihat **Kodingan 6** di bagian Example.*

Memakai `T` untuk keduanya memastikan loop membandingkan hal yang sejenis dan mencegah ketidakcocokan tipe. Anda juga bisa memakai tipe berparameter langsung tanpa memasukkannya ke container:

*Kodingan: lihat **Kodingan 7** di bagian Example.*


Fungsi ini menerima tipe apa pun karena satu-satunya batasnya `AnyType`, akar hierarki trait yang dipenuhi semua tipe. Dengan `AnyType`, nilai tidak dijamin punya deinitializer atau pengelolaan lifetime. Di luar [reflection](https://mojolang.org/docs/manual/metaprogramming/reflection/), fungsi ini tidak bisa berbuat apa-apa yang berarti dengan `value`.

**Mencetak nilai yang kurang dispesifikasikan**
Masalah umum pada `AnyType` adalah compiler tidak bisa mencetak nilai bertipe tak ditentukan. Karena tidak bisa memastikan `T` memenuhi `Writable`, ia tidak bisa menghasilkan kode untuk mencetaknya:

*Kodingan: lihat **Kodingan 8** di bagian Example.*


Atasi dengan memeriksa apakah parameter tipe memenuhi `Writable`, lalu *downcast* agar trait `Writable` terbuka:

*Kodingan: lihat **Kodingan 9** di bagian Example.*


Item `Writable` dicetak seperti dikonversi eksplisit ke `String`. Item non-`Writable` memakai nama tipenya, diawali nama modul (nama file tanpa ekstensi).

Baca lebih lanjut tentang [ketersediaan bersyarat](#downcast) di halaman ini.

**Tipe berparameter**
Deklarasi berparameter tidak terbatas pada fungsi. Anda bisa mendefinisikan tipe berparameter yang memakai parameter compile-time untuk menentukan field sekaligus method-nya.

Tipe berparameter mengemas bentuk yang bisa dipakai ulang: field tersimpan beserta operasi yang didukung. Alih-alih menulis `PairInt`, `PairString`, dan seterusnya, Anda menulis satu `Pasang[T]` dan membiarkan compiler menghasilkan versi khusus untuk tiap `T` yang dipakai.

*Kodingan: lihat **Kodingan 10** di bagian Example.*

Seperti fungsi berparameter, tipe berparameter memakai parameter pengganti, tetapi parameternya dipakai di penyimpanan maupun method. Di sini `Pasang` menyimpan dua nilai bertipe sama dan mengimplementasikan kesetaraan dengan membandingkan field-nya.

`Pasang` perlu membandingkan nilai, sehingga `T` harus bisa diuji kesetaraannya. Ia juga perlu menyalin dan membersihkan nilai pada operasi umum, sehingga memakai komposisi trait pada `T`:
*Kodingan: lihat **Kodingan 11** di bagian Example.*
Definisi `Pasang` menerapkan kesesuaian ini di dua tempat:
*Kodingan: lihat **Kodingan 12** di bagian Example.*

- **Kurung siku**: persyaratan untuk pemanggil. Nilai apa pun yang dipakai dengan `Pasang` harus bertipe `T`, dan `T` harus `NilaiBanding`.
- **Kurung biasa**: janji dari `Pasang` sendiri, yaitu "saya adalah `NilaiBanding`".
Ini membuat `Pasang[T]` bisa dipakai di mana pun `NilaiBanding` dibutuhkan, dan memastikan semua nilai `T` sesuai.

**Menggabungkan parameter tipe dan nilai**
Tipe berparameter juga bisa menerima parameter non-tipe. Tambahkan apa pun yang dibutuhkan untuk mendefinisikan perilaku:
*Kodingan: lihat **Kodingan 13** di bagian Example.*
Sesuai konvensi, Mojo memakai lower_snake_case untuk parameter nilai compile-time, sehingga mudah dibedakan dari parameter tipe.

**Sintaks ringkas dengan `Some`**

Parameter tipe dan kesesuaian eksplisit bisa diganti sintaks ringkas `Some[Trait(s)]` dan `SomeTypeList[Trait(s)]`. Keduanya mendukung satu trait maupun komposisi, dan memungkinkan Anda menyatakan kesesuaian di tempat tipe dipakai, bukan mendeklarasikan parameter di satu tempat lalu memakainya di tempat lain.
Misalnya:
*Kodingan: lihat **Kodingan 14** di bagian Example.*
menjadi:
*Kodingan: lihat **Kodingan 15** di bagian Example.*

`Some` bisa dipakai dengan trait atau komposisi apa pun, dengan konvensi argumen apa pun, di mana pun Anda tadinya memakai parameter tipe. Jika compiler tidak bisa menginferensi tipe konkret, ia melaporkan error dan meminta Anda memakai parameter tipe eksplisit.

**Argumen**
`Some` meletakkan persyaratan trait langsung pada argumen, sehingga parameter tipe eksplisit tidak diperlukan:
*Kodingan: lihat **Kodingan 16** di bagian Example.*

**Tipe fungsi**
`Some` juga bekerja dengan tipe fungsi, memindahkan kesesuaian parameter closure ke argumen:
*Kodingan: lihat **Kodingan 17** di bagian Example.*

**Variadik**
Gunakan `*SomeTypeList` untuk mensyaratkan kesesuaian pada *parameter pack* variadik, bukan satu parameter tipe:

*Kodingan: lihat **Kodingan 18** di bagian Example.*

**Overload operator**
Overload operator cocok memakai `Some`, karena trait yang mengaktifkan operator berada langsung di deklarasi:
*Kodingan: lihat **Kodingan 19** di bagian Example.*


**Saat `Some` tidak bisa dipakai**

`Some` tidak bisa menggantikan parameter tipe di semua kasus. Compiler tidak bisa menginferensi tipe konkret untuk field struct, dan akan melaporkan bahwa tipenya tidak konkret serta meminta Anda memakai `[]` untuk mengikat parameter yang kurang:

*Kodingan: lihat **Kodingan 20** di bagian Example.*


Pindahkan kembali kesesuaian ke parameter tipe untuk memperbaikinya:

*Kodingan: lihat **Kodingan 21** di bagian Example.*


<a id="downcast"></a>

**Ketersediaan bersyarat**
Kadang kesesuaian lebih luas daripada yang dibutuhkan. Misalnya parameter tipe pada struct dibatasi `AnyType`, tetapi Anda ingin memakainya sebagai `Writable` pada method tertentu. Tambahkan klausa `where` yang mensyaratkan `Writable`, sehingga compiler bisa membuktikan kesesuaian sebelum mengizinkan instans konkret memanggil method:
*Kodingan: lihat **Kodingan 22** di bagian Example.*

Panggil `conforms_to(T, Trait)` untuk menguji apakah `T` memenuhi trait. Gabungkan beberapa pemeriksaan dengan `and` atau `or` untuk kondisi yang lebih rumit.
Kondisi tidak terbatas pada pemeriksaan trait. Ia juga bisa membatasi fakta compile-time, misalnya panjang data berupa pangkat dua atau kapasitas positif. Ekspresi compile-time apa pun yang nilainya diketahui boleh muncul di klausa `where`.
Compiler menolak pemanggilan yang tidak memenuhi constraint. Misalnya tipe yang dibangun dengan `T` non-writable tidak bisa memanggil `olah()`:
*Kodingan: lihat **Kodingan 23** di bagian Example.*

Klausa `where` memungkinkan compiler membuktikan kondisi sebelum mengonstruksi tipe, menyelesaikan kesesuaian, mengompilasi method atau fungsi, atau memunculkan deklarasi compile-time.
Selain kesesuaian, klausa where bisa menguji predikat pada parameternya: apakah `DType` bertipe floating point atau numerik (`dtype.is_floating_point()`, `dtype.is_numeric()`), atau apakah parameter integer berupa pangkat dua.

Yang tidak bisa dilakukan adalah mengevaluasi fakta target seperti `is_64bit()` atau `is_nvidia_gpu()`, atau fungsi compile-time sembarang, sebagai constraint. Compiler tidak bisa membawanya sebagai bukti. Untuk kasus itu gunakan `comptime if`, yang mengevaluasi kondisinya secara langsung.

**Parameter nilai**
Parameter nilai memparameterisasi kode dengan konstanta compile-time, bukan tipe. Dideklarasikan dalam `[]` bersama parameter tipe, tetapi terikat pada nilai.

**Kapan memakai parameter nilai**
Gunakan jika sebuah nilai menentukan struktur atau perilaku dan diketahui saat kompilasi. Kasus umum:

- *Ukuran tetap:* panjang buffer, dimensi array, bentuk matriks.
- *Ambang dan batas:* batas kapasitas, jumlah percobaan ulang, tingkat presisi.
- *Pemilihan fitur:* varian algoritma, penanda debug, saklar mode.
- *Konfigurasi numerik:* lebar SIMD, panjang *stride*, faktor *unroll*.

Compiler menspesialisasikan kode untuk tiap nilai berbeda. Ia bisa membuang cabang mati (`comptime if`), meng-unroll loop (`comptime for`), menyisipkan konstanta, dan mengoptimalkan secara agresif tanpa biaya runtime.

**Contoh dasar**
Fungsi ini membuat list berukuran tetap yang diisi nilai awal:

*Kodingan: lihat **Kodingan 24** di bagian Example.*
Parameter `size` diselesaikan saat kompilasi. Tiap pemanggilan dengan nilai berbeda mendapat versi khusus sendiri:
*Kodingan: lihat **Kodingan 25** di bagian Example.*


**Parameter nilai vs argumen runtime**
Letakkan nilai yang diketahui saat kompilasi di `[]`, dan nilai yang baru diketahui saat runtime di `()`.
Tanyakan: apakah pemanggil sudah tahu nilai ini saat menulis kode? Jika ya, pakai parameter. Jika bergantung pada input, file, atau state runtime, pakai argumen.
*Kodingan: lihat **Kodingan 26** di bagian Example.*

**Tipe berparameter dan penghancuran eksplisit**
Tipe yang dihancurkan eksplisit tidak selalu cocok dengan kode berparameter. Masalahnya bukan parameterisasi, melainkan pengelolaan lifetime. Penghancuran eksplisit memberi Anda kendali atas pembongkaran: deinitializer bisa menerima argumen, mengikuti jalur berbeda, atau memunculkan error.
Kode berparameter yang menyalin atau memindahkan nilai tidak bisa melihat atau menghormati logika itu. Setelah nilai disalin atau dialihkan, Anda kehilangan kendali atas bagaimana (atau apakah) ia dibersihkan, dan kode tidak akan terkompilasi.

Waspadai kasus berikut:
- Kode berparameter yang mengelola lifetime.
- Kode berparameter yang menyalin atau mengalihkan nilai.

Ini paling sering muncul pada container, koleksi, dan iterator yang menyalin nilai atau mengambil kepemilikan dan menentukan kapan penghancuran terjadi.
Kasus aman adalah operasi berparameter yang tidak memengaruhi lifetime, seperti perbandingan dan predikat.
Jika kode berparameter perlu memiliki, menyalin, atau mengendalikan kapan nilai mati, hindari tipe yang dihancurkan eksplisit. Tambahkan constraint `Deinitable` agar tetap berfungsi.

**Conditional trait conformance**
> **Perhatian:** Sebagian kemampuan mungkin belum stabil atau belum bisa dipakai selama masa peluncuran. Hati-hati dengan `RegisterPassable` dan `TrivialRegisterPassable`.
*Conditional trait conformance* memeriksa syarat sebelum mengizinkan tipe mengadopsi trait. Jika syarat terpenuhi, tipe tersebut sesuai: ia harus memenuhi persyaratan trait dan mendapat implementasi bawaan dari trait. Jika tidak terpenuhi, Mojo melewati kesesuaian itu.

**Contoh: conformance turunan**
Pada deklarasi berikut, Mojo membuat `Pembungkus` sesuai `Writable` jika parameter `T` juga `Writable`:
*Kodingan: lihat **Kodingan 27** di bagian Example.*

Saat sesuai dengan `Writable`, `Pembungkus` tidak perlu mengimplementasikan method apa pun karena trait menyediakan `write_to()` bawaan.
Sekarang perhatikan tipe yang tidak `Writable`:
*Kodingan: lihat **Kodingan 28** di bagian Example.*

Jika diinstansiasi dengan `Int` atau `String` (keduanya `Writable`), `Pembungkus` mendapat kesesuaian `Writable`. Dengan `TakBisaTulis`, struct bisa dibuat tetapi tidak bisa dicetak:
*Kodingan: lihat **Kodingan 29** di bagian Example.*

Pola ini standar untuk container satu tipe seperti `Optional[T]`, `Box[T]`, `Lazy[T]`, dan `List[T]`. Artinya: "tipe ini bisa melakukan X jika tipe di dalamnya bisa melakukan X".

**Contoh: conformance per bagian**
Untuk tipe dengan beberapa komponen berbeda, polanya meluas secara alami. `Result[T, E]`, `Pair[L, R]`, `Dict[K, V]`, dan sejenisnya menyatakan: "tipe ini bisa melakukan X jika setiap bagiannya bisa melakukan X":
*Kodingan: lihat **Kodingan 30** di bagian Example.*

Jika `L` dan `R` sama-sama `Hashable`, tipe konkret `Pasang` menjadi `Hashable` dan mendapat method `hash()` dari trait:
*Kodingan: lihat **Kodingan 31** di bagian Example.*

**Contoh: akses method bersyarat**
Saat tipe mengadopsi trait, ia harus memenuhi method wajibnya. Implementasi method tersebut dibatasi klausa `where` dengan kondisi yang sama dengan kesesuaiannya.
Anda bisa membuat `Pembungkus` dapat diuji di pernyataan `if` dengan memenuhi `Boolable`, yang mewajibkan `__bool__()`:
*Kodingan: lihat **Kodingan 32** di bagian Example.*

Kondisi pada `__bool__()` sama dengan kondisi kesesuaian `Boolable`. Karena keduanya memakai syarat sama, keduanya tetap selaras: tidak akan ada kesesuaian tanpa method, atau method tanpa kesesuaian.

*Kodingan: lihat **Kodingan 33** di bagian Example.*
Karena `TakBisaTulis` bukan `Boolable`, kondisi `__bool__()` gagal dan method tidak tersedia:
*Kodingan: lihat **Kodingan 34** di bagian Example.*

Klausa `where` pada method juga berguna di luar kesesuaian trait. Anda bisa membatasi method agar hanya bekerja pada list tak kosong, bilangan real, atau nilai dalam batas indeks koleksi.

**Komposisi trait bersyarat**
Mojo mendukung komposisi kondisi yang fleksibel:
- **Tanpa syarat**, tidak ada klausa khusus:
*Kodingan: lihat **Kodingan 35** di bagian Example.*

- **Syarat sederhana**, seperti pada `Pembungkus`:
*Kodingan: lihat **Kodingan 36** di bagian Example.*

- **Hibrida**, mencampur trait tanpa syarat dan bersyarat:
*Kodingan: lihat **Kodingan 37** di bagian Example.*

- **Beberapa syarat selaras**, seperti pada `Pasang`:
*Kodingan: lihat **Kodingan 38** di bagian Example.*

- **Beberapa syarat independen**:
*Kodingan: lihat **Kodingan 39** di bagian Example.*

**Conditional conformance dengan parameter nilai**
Conditional conformance juga bekerja dengan parameter nilai. Kesesuaian maupun method bisa dibatasi kondisi nilai compile-time.
Ini berguna jika kemampuan tipe bergantung pada parameter numerik. Misalnya pembungkus berkapasitas tetap hanya `Writable` jika punya kapasitas dan elemennya writable. Kesesuaian `Sized` tidak bersyarat:
*Kodingan: lihat **Kodingan 40** di bagian Example.*

Method juga bisa dibatasi kondisi nilai:
*Kodingan: lihat **Kodingan 41** di bagian Example.*

Jika `kapasitas` satu atau lebih, tipe sesuai dengan `Writable` dan `pertama()` tersedia. Jika nol atau kurang, keduanya tidak bisa dipakai:
*Kodingan: lihat **Kodingan 42** di bagian Example.*

Kondisi nilai mengikuti aturan yang sama dengan kondisi tipe. Anda bisa menggabungkannya dengan `and` dan mencampurnya dengan pemeriksaan `conforms_to` dalam klausa `where` yang sama.

## Attribute
| Istilah | Keterangan |
|---|---|
| `[]` dan `()` | Parameter compile-time dan argumen runtime |
| `T: Trait` | Constraint pada parameter tipe |
| `Some`, `SomeTypeList` | Sintaks ringkas untuk kesesuaian trait |
| `where`, `conforms_to()` | Ketersediaan dan kesesuaian bersyarat |
| `AnyType`, `Deinitable`, `Writable` | Trait yang sering dipakai sebagai constraint |

## Example  
**Kodingan 1: Parameter tipe dan parameter nilai**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
# T is a type parameter, ambang is a value parameter.
# Both are compile-time. daftar_nilai is a runtime argument.
def hitung_di_atas[
    T: Comparable & ImplicitlyCopyable & Deinitable, ambang: T
](daftar_nilai: List[T]) -> Int:
    var count = 0
    for v in daftar_nilai:
        if v > ambang:
            count += 1
    return count
```

**code snippet 1**

```mojo
def periksa[
    T: Comparable & ImplicitlyCopyable & Deinitable, ambang: T
](daftar: List[T]) -> Int:
    var hasil = 0
    for x in daftar:
        if x > ambang:
            hasil += 1
    return hasil

def main():
    print(periksa[Int, 5]([1, 5, 99]))
```

**code snippet 2**

```mojo
def cek[
    T: Comparable & ImplicitlyCopyable & Deinitable, ambang: T
](daftar: List[T]) -> Int:
    var catatan = 0
    for x in daftar:
        if x > ambang:
            catatan += 1
    return catatan

def main():
    print(cek[Int, 12]([1, 12, 99]))
```

**code snippet 3**

```mojo
def hitung[
    T: Comparable & ImplicitlyCopyable & Deinitable, ambang: T
](daftar: List[T]) -> Int:
    var struk = 0
    for x in daftar:
        if x > ambang:
            struk += 1
    return struk

def main():
    print(hitung[Int, 20]([1, 20, 99]))
```

**code snippet 4**

```mojo
def nilai_dari[
    T: Comparable & ImplicitlyCopyable & Deinitable, ambang: T
](daftar: List[T]) -> Int:
    var laporan = 0
    for x in daftar:
        if x > ambang:
            laporan += 1
    return laporan

def main():
    print(nilai_dari[Int, 33]([1, 33, 99]))
```

**code snippet 5**

```mojo
def lihat[
    T: Comparable & ImplicitlyCopyable & Deinitable, ambang: T
](daftar: List[T]) -> Int:
    var arsip = 0
    for x in daftar:
        if x > ambang:
            arsip += 1
    return arsip

def main():
    print(lihat[Int, 47]([1, 47, 99]))
```

**Kodingan 2: Versi konkret khusus `Int`**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
def semua_sama_int(ref kiri_list: List[Int], ref kanan_list: List[Int]) -> Bool:
    if len(kiri_list) != len(kanan_list): return False

    for left, right in zip(kiri_list, kanan_list):
        if left != right:
            return False
    return True
```

**code snippet 1**

```mojo
def periksa(ref a: List[Int], ref b: List[Int]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print(periksa([5, 2], [5, 2]))
```

**code snippet 2**

```mojo
def cek(ref a: List[Int], ref b: List[Int]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print(cek([12, 2], [12, 2]))
```

**code snippet 3**

```mojo
def hitung(ref a: List[Int], ref b: List[Int]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print(hitung([20, 2], [20, 2]))
```

**code snippet 4**

```mojo
def nilai_dari(ref a: List[Int], ref b: List[Int]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print(nilai_dari([33, 2], [33, 2]))
```

**code snippet 5**

```mojo
def lihat(ref a: List[Int], ref b: List[Int]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print(lihat([47, 2], [47, 2]))
```

**Kodingan 3: Versi berparameter**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
def semua_sama[
    T: Equatable & Copyable & Deinitable
](ref kiri_list: List[T], ref kanan_list: List[T]) -> Bool:
    if len(kiri_list) != len(kanan_list): return False

    for left, right in zip(kiri_list, kanan_list):
        if left != right:
            return False
    return True
```

**code snippet 1**

```mojo
def periksa[
    T: Equatable & Copyable & Deinitable
](ref a: List[T], ref b: List[T]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print(periksa([String("Laskar")], [String("Laskar")]))
```

**code snippet 2**

```mojo
def cek[
    T: Equatable & Copyable & Deinitable
](ref a: List[T], ref b: List[T]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print(cek([String("Toyota")], [String("Toyota")]))
```

**code snippet 3**

```mojo
def hitung[
    T: Equatable & Copyable & Deinitable
](ref a: List[T], ref b: List[T]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print(hitung([String("Kopi")], [String("Kopi")]))
```

**code snippet 4**

```mojo
def nilai_dari[
    T: Equatable & Copyable & Deinitable
](ref a: List[T], ref b: List[T]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print(nilai_dari([String("Andi")], [String("Andi")]))
```

**code snippet 5**

```mojo
def lihat[
    T: Equatable & Copyable & Deinitable
](ref a: List[T], ref b: List[T]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print(lihat([String("Bogor")], [String("Bogor")]))
```

**Kodingan 4: Memanggil dengan tipe yang diinferensi**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
print("Int (Expect True):\t",
    semua_sama([1, 2, 3], [1, 2, 3])) # True
print("Int (Expect False):\t",
    semua_sama([1, 2, 3], [4, 5, 6])) # False
print("String (Expect True):\t",
    semua_sama(["hello", "world"], ["hello", "world"])) # True
print("String (Expect False):\t",
    semua_sama(["hello", "world"], ["goodbye", "world"])) # False
```

**code snippet 1**

```mojo
def periksa[
    T: Equatable & Copyable & Deinitable
](ref a: List[T], ref b: List[T]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print("Int:", periksa([5, 2], [5, 3]))
    print("String:", periksa(["Laskar"], ["Laskar"]))
```

**code snippet 2**

```mojo
def cek[
    T: Equatable & Copyable & Deinitable
](ref a: List[T], ref b: List[T]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print("Int:", cek([12, 2], [12, 3]))
    print("String:", cek(["Toyota"], ["Toyota"]))
```

**code snippet 3**

```mojo
def hitung[
    T: Equatable & Copyable & Deinitable
](ref a: List[T], ref b: List[T]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print("Int:", hitung([20, 2], [20, 3]))
    print("String:", hitung(["Kopi"], ["Kopi"]))
```

**code snippet 4**

```mojo
def nilai_dari[
    T: Equatable & Copyable & Deinitable
](ref a: List[T], ref b: List[T]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print("Int:", nilai_dari([33, 2], [33, 3]))
    print("String:", nilai_dari(["Andi"], ["Andi"]))
```

**code snippet 5**

```mojo
def lihat[
    T: Equatable & Copyable & Deinitable
](ref a: List[T], ref b: List[T]) -> Bool:
    if len(a) != len(b): return False
    for x, y in zip(a, b):
        if x != y:
            return False
    return True

def main():
    print("Int:", lihat([47, 2], [47, 3]))
    print("String:", lihat(["Bogor"], ["Bogor"]))
```

**Kodingan 5: Komposisi trait**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
T: Equatable & Copyable & Deinitable
```

**code snippet 1**

```mojo
def periksa[T: Equatable & Copyable & Deinitable](hasil: T) -> Bool:
    var salinan = hasil.copy()
    return salinan == hasil

def main():
    print(periksa(5))
```

**code snippet 2**

```mojo
def cek[T: Equatable & Copyable & Deinitable](catatan: T) -> Bool:
    var salinan = catatan.copy()
    return salinan == catatan

def main():
    print(cek(12))
```

**code snippet 3**

```mojo
def hitung[T: Equatable & Copyable & Deinitable](struk: T) -> Bool:
    var salinan = struk.copy()
    return salinan == struk

def main():
    print(hitung(20))
```

**code snippet 4**

```mojo
def nilai_dari[T: Equatable & Copyable & Deinitable](laporan: T) -> Bool:
    var salinan = laporan.copy()
    return salinan == laporan

def main():
    print(nilai_dari(33))
```

**code snippet 5**

```mojo
def lihat[T: Equatable & Copyable & Deinitable](arsip: T) -> Bool:
    var salinan = arsip.copy()
    return salinan == arsip

def main():
    print(lihat(47))
```

**Kodingan 6: Tipe berparameter yang sama**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
kiri_list: List[T], kanan_list: List[T]
```

**code snippet 1**

```mojo
def periksa[T: Copyable & Deinitable](a: List[T], b: List[T]) -> Int:
    return len(a) + len(b)

def main():
    print(periksa([5], [1, 2]))
```

**code snippet 2**

```mojo
def cek[T: Copyable & Deinitable](a: List[T], b: List[T]) -> Int:
    return len(a) + len(b)

def main():
    print(cek([12], [1, 2]))
```

**code snippet 3**

```mojo
def hitung[T: Copyable & Deinitable](a: List[T], b: List[T]) -> Int:
    return len(a) + len(b)

def main():
    print(hitung([20], [1, 2]))
```

**code snippet 4**

```mojo
def nilai_dari[T: Copyable & Deinitable](a: List[T], b: List[T]) -> Int:
    return len(a) + len(b)

def main():
    print(nilai_dari([33], [1, 2]))
```

**code snippet 5**

```mojo
def lihat[T: Copyable & Deinitable](a: List[T], b: List[T]) -> Int:
    return len(a) + len(b)

def main():
    print(lihat([47], [1, 2]))
```

**Kodingan 7: Constraint `AnyType`**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
def fungsi_saya[T: AnyType](value: T):
```

**code snippet 1**

```mojo
def periksa[T: AnyType](hasil: T):
    print(reflect[T].base_name())

def main():
    periksa(5)
    periksa(String("Laskar"))
```

**code snippet 2**

```mojo
def cek[T: AnyType](catatan: T):
    print(reflect[T].base_name())

def main():
    cek(12)
    cek(String("Toyota"))
```

**code snippet 3**

```mojo
def hitung[T: AnyType](struk: T):
    print(reflect[T].base_name())

def main():
    hitung(20)
    hitung(String("Kopi"))
```

**code snippet 4**

```mojo
def nilai_dari[T: AnyType](laporan: T):
    print(reflect[T].base_name())

def main():
    nilai_dari(33)
    nilai_dari(String("Andi"))
```

**code snippet 5**

```mojo
def lihat[T: AnyType](arsip: T):
    print(reflect[T].base_name())

def main():
    lihat(47)
    lihat(String("Bogor"))
```

**Kodingan 8: Mencetak nilai tanpa constraint (sengaja error)**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
def fungsi[Ts: AnyType](*args: Ts):
    for arg in args:
        print(arg) # Will error.
        # The compiler can't verify `Writable` conformance


def main():
    fungsi(1, 2, 3)
```

**code snippet 1 (sengaja error)**

```mojo
def periksa[Ts: AnyType](*args: Ts):
    for hasil in args:
        print(hasil)  # Error

def main():
    periksa(5, 2)
```

**code snippet 2 (sengaja error)**

```mojo
def cek[Ts: AnyType](*args: Ts):
    for catatan in args:
        print(catatan)  # Error

def main():
    cek(12, 2)
```

**code snippet 3 (sengaja error)**

```mojo
def hitung[Ts: AnyType](*args: Ts):
    for struk in args:
        print(struk)  # Error

def main():
    hitung(20, 2)
```

**code snippet 4 (sengaja error)**

```mojo
def nilai_dari[Ts: AnyType](*args: Ts):
    for laporan in args:
        print(laporan)  # Error

def main():
    nilai_dari(33, 2)
```

**code snippet 5 (sengaja error)**

```mojo
def lihat[Ts: AnyType](*args: Ts):
    for arsip in args:
        print(arsip)  # Error

def main():
    lihat(47, 2)
```

**Kodingan 9: Memeriksa `Writable` sebelum mencetak**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
def wakili[T: AnyType](v: T) -> String:
    comptime if conforms_to(T, Writable):
        return String(v)
    else:
        return String(t"{reflect[T].name()}")

def fungsi[Ts: AnyType](*args: Ts):
    for arg in args:
        print(wakili(arg))

@fieldwise_init
struct Benda:
    var x: Int

def main():
    fungsi(1, 2, 3) # prints each integer
    fungsi(Benda(2), Benda(3)) # each "(module-name).Benda"
```

**code snippet 1**

```mojo
def simpan[T: AnyType](v: T) -> String:
    comptime if conforms_to(T, Writable):
        return String(v)
    else:
        return String(t"{reflect[T].base_name()}")

def periksa[Ts: AnyType](*args: Ts):
    for hasil in args:
        print(simpan(hasil))

@fieldwise_init
struct Buku:
    var kode: Int

def main():
    periksa(5, 2)
    periksa(Buku(5))
```

**code snippet 2**

```mojo
def parkir[T: AnyType](v: T) -> String:
    comptime if conforms_to(T, Writable):
        return String(v)
    else:
        return String(t"{reflect[T].base_name()}")

def cek[Ts: AnyType](*args: Ts):
    for catatan in args:
        print(parkir(catatan))

@fieldwise_init
struct Mobil:
    var nomor: Int

def main():
    cek(12, 2)
    cek(Mobil(12))
```

**code snippet 3**

```mojo
def jual[T: AnyType](v: T) -> String:
    comptime if conforms_to(T, Writable):
        return String(v)
    else:
        return String(t"{reflect[T].base_name()}")

def hitung[Ts: AnyType](*args: Ts):
    for struk in args:
        print(jual(struk))

@fieldwise_init
struct Produk:
    var sandi: Int

def main():
    hitung(20, 2)
    hitung(Produk(20))
```

**code snippet 4**

```mojo
def daftarkan[T: AnyType](v: T) -> String:
    comptime if conforms_to(T, Writable):
        return String(v)
    else:
        return String(t"{reflect[T].base_name()}")

def nilai_dari[Ts: AnyType](*args: Ts):
    for laporan in args:
        print(daftarkan(laporan))

@fieldwise_init
struct Pemain:
    var urutan: Int

def main():
    nilai_dari(33, 2)
    nilai_dari(Pemain(33))
```

**code snippet 5**

```mojo
def data_ulang[T: AnyType](v: T) -> String:
    comptime if conforms_to(T, Writable):
        return String(v)
    else:
        return String(t"{reflect[T].base_name()}")

def lihat[Ts: AnyType](*args: Ts):
    for arsip in args:
        print(data_ulang(arsip))

@fieldwise_init
struct Kota:
    var wilayah: Int

def main():
    lihat(47, 2)
    lihat(Kota(47))
```

**Kodingan 10: Tipe berparameter**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
comptime NilaiBanding = Equatable & ImplicitlyCopyable & Deinitable

@fieldwise_init
struct Pasang[T: NilaiBanding](NilaiBanding):
    var left: Self.T
    var right: Self.T

    def __eq__(self, other: Pasang[Self.T]) -> Bool:
        return self.left == other.left and self.right == other.right
```

**code snippet 1**

```mojo
comptime Rak = Equatable & ImplicitlyCopyable & Deinitable

@fieldwise_init
struct Buku[T: Rak](Rak):
    var kode: Self.T
    var judul: Self.T

    def __eq__(self, lain: Buku[Self.T]) -> Bool:
        return self.kode == lain.kode and self.judul == lain.judul

def main():
    var hasil = Buku(5, 2)
    print(hasil == Buku(5, 2))
```

**code snippet 2**

```mojo
comptime Garasi = Equatable & ImplicitlyCopyable & Deinitable

@fieldwise_init
struct Mobil[T: Garasi](Garasi):
    var nomor: Self.T
    var merek: Self.T

    def __eq__(self, lain: Mobil[Self.T]) -> Bool:
        return self.nomor == lain.nomor and self.merek == lain.merek

def main():
    var catatan = Mobil(12, 2)
    print(catatan == Mobil(12, 2))
```

**code snippet 3**

```mojo
comptime Gudang = Equatable & ImplicitlyCopyable & Deinitable

@fieldwise_init
struct Produk[T: Gudang](Gudang):
    var sandi: Self.T
    var label: Self.T

    def __eq__(self, lain: Produk[Self.T]) -> Bool:
        return self.sandi == lain.sandi and self.label == lain.label

def main():
    var struk = Produk(20, 2)
    print(struk == Produk(20, 2))
```

**code snippet 4**

```mojo
comptime Klub = Equatable & ImplicitlyCopyable & Deinitable

@fieldwise_init
struct Pemain[T: Klub](Klub):
    var urutan: Self.T
    var julukan: Self.T

    def __eq__(self, lain: Pemain[Self.T]) -> Bool:
        return self.urutan == lain.urutan and self.julukan == lain.julukan

def main():
    var laporan = Pemain(33, 2)
    print(laporan == Pemain(33, 2))
```

**code snippet 5**

```mojo
comptime Desa = Equatable & ImplicitlyCopyable & Deinitable

@fieldwise_init
struct Kota[T: Desa](Desa):
    var wilayah: Self.T
    var sebutan: Self.T

    def __eq__(self, lain: Kota[Self.T]) -> Bool:
        return self.wilayah == lain.wilayah and self.sebutan == lain.sebutan

def main():
    var arsip = Kota(47, 2)
    print(arsip == Kota(47, 2))
```

**Kodingan 11: Alias komposisi trait**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
comptime NilaiBanding = Equatable & ImplicitlyCopyable & Deinitable
```

**code snippet 1**

```mojo
comptime Rak = Equatable & ImplicitlyCopyable & Deinitable

def periksa[T: Rak](x: T, y: T) -> Bool:
    return x == y

def main():
    print(periksa(5, 5))
```

**code snippet 2**

```mojo
comptime Garasi = Equatable & ImplicitlyCopyable & Deinitable

def cek[T: Garasi](x: T, y: T) -> Bool:
    return x == y

def main():
    print(cek(12, 12))
```

**code snippet 3**

```mojo
comptime Gudang = Equatable & ImplicitlyCopyable & Deinitable

def hitung[T: Gudang](x: T, y: T) -> Bool:
    return x == y

def main():
    print(hitung(20, 20))
```

**code snippet 4**

```mojo
comptime Klub = Equatable & ImplicitlyCopyable & Deinitable

def nilai_dari[T: Klub](x: T, y: T) -> Bool:
    return x == y

def main():
    print(nilai_dari(33, 33))
```

**code snippet 5**

```mojo
comptime Desa = Equatable & ImplicitlyCopyable & Deinitable

def lihat[T: Desa](x: T, y: T) -> Bool:
    return x == y

def main():
    print(lihat(47, 47))
```

**Kodingan 12: Kurung siku dan kurung biasa**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
struct Pasang[T: NilaiBanding](NilaiBanding):
```

**code snippet 1**

```mojo
comptime Rak = Equatable & ImplicitlyCopyable & Deinitable

@fieldwise_init
struct Buku[T: Rak](Rak):
    var kode: Self.T
    var judul: Self.T

    def __eq__(self, lain: Buku[Self.T]) -> Bool:
        return self.kode == lain.kode and self.judul == lain.judul

def periksa[T: Rak](x: T, y: T) -> Bool:
    return x == y

def main():
    print(periksa(Buku(5, 1), Buku(5, 1)))
```

**code snippet 2**

```mojo
comptime Garasi = Equatable & ImplicitlyCopyable & Deinitable

@fieldwise_init
struct Mobil[T: Garasi](Garasi):
    var nomor: Self.T
    var merek: Self.T

    def __eq__(self, lain: Mobil[Self.T]) -> Bool:
        return self.nomor == lain.nomor and self.merek == lain.merek

def cek[T: Garasi](x: T, y: T) -> Bool:
    return x == y

def main():
    print(cek(Mobil(12, 1), Mobil(12, 1)))
```

**code snippet 3**

```mojo
comptime Gudang = Equatable & ImplicitlyCopyable & Deinitable

@fieldwise_init
struct Produk[T: Gudang](Gudang):
    var sandi: Self.T
    var label: Self.T

    def __eq__(self, lain: Produk[Self.T]) -> Bool:
        return self.sandi == lain.sandi and self.label == lain.label

def hitung[T: Gudang](x: T, y: T) -> Bool:
    return x == y

def main():
    print(hitung(Produk(20, 1), Produk(20, 1)))
```

**code snippet 4**

```mojo
comptime Klub = Equatable & ImplicitlyCopyable & Deinitable

@fieldwise_init
struct Pemain[T: Klub](Klub):
    var urutan: Self.T
    var julukan: Self.T

    def __eq__(self, lain: Pemain[Self.T]) -> Bool:
        return self.urutan == lain.urutan and self.julukan == lain.julukan

def nilai_dari[T: Klub](x: T, y: T) -> Bool:
    return x == y

def main():
    print(nilai_dari(Pemain(33, 1), Pemain(33, 1)))
```

**code snippet 5**

```mojo
comptime Desa = Equatable & ImplicitlyCopyable & Deinitable

@fieldwise_init
struct Kota[T: Desa](Desa):
    var wilayah: Self.T
    var sebutan: Self.T

    def __eq__(self, lain: Kota[Self.T]) -> Bool:
        return self.wilayah == lain.wilayah and self.sebutan == lain.sebutan

def lihat[T: Desa](x: T, y: T) -> Bool:
    return x == y

def main():
    print(lihat(Kota(47, 1), Kota(47, 1)))
```

**Kodingan 13: Campuran parameter tipe dan nilai**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
struct ContohStruct:
    def contoh[
        T: Writable & Copyable,   # type parameter
        count: Int,               # value parameter
    ](
        self,
        data: String,             # argument
        nilai_awal: T             # parameterized argument
    ) -> String:
```

**code snippet 1**

```mojo
struct Buku:
    def __init__(out self):
        pass

    def periksa[
        T: Writable & Copyable,
        jumlah: Int,
    ](self, teks: String, awal: T) -> String:
        var hasil = teks
        comptime for _ in range(jumlah):
            hasil += " " + String(awal)
        return hasil

def main():
    print(Buku().periksa[Int, 2]("Laskar", 5))
```

**code snippet 2**

```mojo
struct Mobil:
    def __init__(out self):
        pass

    def cek[
        T: Writable & Copyable,
        jumlah: Int,
    ](self, teks: String, awal: T) -> String:
        var catatan = teks
        comptime for _ in range(jumlah):
            catatan += " " + String(awal)
        return catatan

def main():
    print(Mobil().cek[Int, 2]("Toyota", 12))
```

**code snippet 3**

```mojo
struct Produk:
    def __init__(out self):
        pass

    def hitung[
        T: Writable & Copyable,
        jumlah: Int,
    ](self, teks: String, awal: T) -> String:
        var struk = teks
        comptime for _ in range(jumlah):
            struk += " " + String(awal)
        return struk

def main():
    print(Produk().hitung[Int, 2]("Kopi", 20))
```

**code snippet 4**

```mojo
struct Pemain:
    def __init__(out self):
        pass

    def nilai_dari[
        T: Writable & Copyable,
        jumlah: Int,
    ](self, teks: String, awal: T) -> String:
        var laporan = teks
        comptime for _ in range(jumlah):
            laporan += " " + String(awal)
        return laporan

def main():
    print(Pemain().nilai_dari[Int, 2]("Andi", 33))
```

**code snippet 5**

```mojo
struct Kota:
    def __init__(out self):
        pass

    def lihat[
        T: Writable & Copyable,
        jumlah: Int,
    ](self, teks: String, awal: T) -> String:
        var arsip = teks
        comptime for _ in range(jumlah):
            arsip += " " + String(awal)
        return arsip

def main():
    print(Kota().lihat[Int, 2]("Bogor", 47))
```

**Kodingan 14: Parameter tipe eksplisit**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
def fungsi_saya[T: Trait(s)](value: T):
```

**code snippet 1**

```mojo
def periksa[T: Writable](hasil: T):
    print(hasil)

def main():
    periksa(5)
```

**code snippet 2**

```mojo
def cek[T: Writable](catatan: T):
    print(catatan)

def main():
    cek(12)
```

**code snippet 3**

```mojo
def hitung[T: Writable](struk: T):
    print(struk)

def main():
    hitung(20)
```

**code snippet 4**

```mojo
def nilai_dari[T: Writable](laporan: T):
    print(laporan)

def main():
    nilai_dari(33)
```

**code snippet 5**

```mojo
def lihat[T: Writable](arsip: T):
    print(arsip)

def main():
    lihat(47)
```

**Kodingan 15: Sintaks `Some`**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
def fungsi_saya(value: Some[Trait(s)]):
```

**code snippet 1**

```mojo
def periksa(hasil: Some[Writable]):
    print(hasil)

def main():
    periksa("Laskar")
```

**code snippet 2**

```mojo
def cek(catatan: Some[Writable]):
    print(catatan)

def main():
    cek("Toyota")
```

**code snippet 3**

```mojo
def hitung(struk: Some[Writable]):
    print(struk)

def main():
    hitung("Kopi")
```

**code snippet 4**

```mojo
def nilai_dari(laporan: Some[Writable]):
    print(laporan)

def main():
    nilai_dari("Andi")
```

**code snippet 5**

```mojo
def lihat(arsip: Some[Writable]):
    print(arsip)

def main():
    lihat("Bogor")
```

**Kodingan 16: `Some` pada argumen**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
# Before
def ambil_int[T: Intable, //](x: T) -> Int:
    return x.__int__()

# After
def ambil_int(x: Some[Intable]) -> Int:
    return x.__int__()
```

**code snippet 1**

```mojo
# Sebelum
def periksa[T: Intable, //](x: T) -> Int:
    return x.__int__()

# Sesudah
def simpan(x: Some[Intable]) -> Int:
    return x.__int__()

def main():
    print(periksa(5), simpan(2.5))
```

**code snippet 2**

```mojo
# Sebelum
def cek[T: Intable, //](x: T) -> Int:
    return x.__int__()

# Sesudah
def parkir(x: Some[Intable]) -> Int:
    return x.__int__()

def main():
    print(cek(12), parkir(2.5))
```

**code snippet 3**

```mojo
# Sebelum
def hitung[T: Intable, //](x: T) -> Int:
    return x.__int__()

# Sesudah
def jual(x: Some[Intable]) -> Int:
    return x.__int__()

def main():
    print(hitung(20), jual(2.5))
```

**code snippet 4**

```mojo
# Sebelum
def nilai_dari[T: Intable, //](x: T) -> Int:
    return x.__int__()

# Sesudah
def daftarkan(x: Some[Intable]) -> Int:
    return x.__int__()

def main():
    print(nilai_dari(33), daftarkan(2.5))
```

**code snippet 5**

```mojo
# Sebelum
def lihat[T: Intable, //](x: T) -> Int:
    return x.__int__()

# Sesudah
def data_ulang(x: Some[Intable]) -> Int:
    return x.__int__()

def main():
    print(lihat(47), data_ulang(2.5))
```

**Kodingan 17: `Some` pada tipe fungsi**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
# Before
def jalankan_paralel[
    JenisFungsi: def(Int) -> None,
](func: JenisFungsi):
    ...

# After
def jalankan_paralel(func: Some[def(Int) -> None]):
    ...
```

**code snippet 1**

```mojo
def periksa(hasil: Some[def(Int) -> None]):
    for i in range(2):
        hasil(i + 5)

def simpan(x: Int):
    print(x)

def main():
    periksa(simpan)
```

**code snippet 2**

```mojo
def cek(catatan: Some[def(Int) -> None]):
    for i in range(2):
        catatan(i + 12)

def parkir(x: Int):
    print(x)

def main():
    cek(parkir)
```

**code snippet 3**

```mojo
def hitung(struk: Some[def(Int) -> None]):
    for i in range(2):
        struk(i + 20)

def jual(x: Int):
    print(x)

def main():
    hitung(jual)
```

**code snippet 4**

```mojo
def nilai_dari(laporan: Some[def(Int) -> None]):
    for i in range(2):
        laporan(i + 33)

def daftarkan(x: Int):
    print(x)

def main():
    nilai_dari(daftarkan)
```

**code snippet 5**

```mojo
def lihat(arsip: Some[def(Int) -> None]):
    for i in range(2):
        arsip(i + 47)

def data_ulang(x: Int):
    print(x)

def main():
    lihat(data_ulang)
```

**Kodingan 18: `Some` pada variadik**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
# Before
def tampilkan[*Ts: Writable](*pack: *Ts):
    ...

# After
def tampilkan(*pack: *SomeTypeList[Writable]):
    ...
```

**code snippet 1**

```mojo
def periksa(*hasil: *SomeTypeList[Writable]):
    print(len(hasil))

def main():
    periksa(5, "Laskar")
```

**code snippet 2**

```mojo
def cek(*catatan: *SomeTypeList[Writable]):
    print(len(catatan))

def main():
    cek(12, "Toyota")
```

**code snippet 3**

```mojo
def hitung(*struk: *SomeTypeList[Writable]):
    print(len(struk))

def main():
    hitung(20, "Kopi")
```

**code snippet 4**

```mojo
def nilai_dari(*laporan: *SomeTypeList[Writable]):
    print(len(laporan))

def main():
    nilai_dari(33, "Andi")
```

**code snippet 5**

```mojo
def lihat(*arsip: *SomeTypeList[Writable]):
    print(len(arsip))

def main():
    lihat(47, "Bogor")
```

**Kodingan 19: `Some` pada overload operator**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
# Before
def __getitem__[I: Indexer, //](self, idx: I) -> ref[self.x] Self.T:
    ...

# After
def __getitem__(self, idx: Some[Indexer]) -> ref[self.x] Self.T:
    ...
```

**code snippet 1**

```mojo
struct Buku:
    var kode: List[Int]

    def __init__(out self):
        self.kode = [5, 2]

    def __getitem__(self, idx: Some[Indexer]) -> Int:
        return self.kode[idx]

def main():
    print(Buku()[0])
```

**code snippet 2**

```mojo
struct Mobil:
    var nomor: List[Int]

    def __init__(out self):
        self.nomor = [12, 2]

    def __getitem__(self, idx: Some[Indexer]) -> Int:
        return self.nomor[idx]

def main():
    print(Mobil()[0])
```

**code snippet 3**

```mojo
struct Produk:
    var sandi: List[Int]

    def __init__(out self):
        self.sandi = [20, 2]

    def __getitem__(self, idx: Some[Indexer]) -> Int:
        return self.sandi[idx]

def main():
    print(Produk()[0])
```

**code snippet 4**

```mojo
struct Pemain:
    var urutan: List[Int]

    def __init__(out self):
        self.urutan = [33, 2]

    def __getitem__(self, idx: Some[Indexer]) -> Int:
        return self.urutan[idx]

def main():
    print(Pemain()[0])
```

**code snippet 5**

```mojo
struct Kota:
    var wilayah: List[Int]

    def __init__(out self):
        self.wilayah = [47, 2]

    def __getitem__(self, idx: Some[Indexer]) -> Int:
        return self.wilayah[idx]

def main():
    print(Kota()[0])
```

**Kodingan 20: Field struct bertipe `Some` (sengaja error)**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
@fieldwise_init
struct Kotak(Writable):
    # Error: a `Some` struct field has no concrete type to infer
    var x: Some[Copyable & Deinitable & Writable]

def main():
    var s = Kotak(1)
    print(s)
```

**code snippet 1 (sengaja error)**

```mojo
@fieldwise_init
struct Buku(Writable):
    var kode: Some[Copyable & Deinitable & Writable]

def main():
    print(Buku(5))
```

**code snippet 2 (sengaja error)**

```mojo
@fieldwise_init
struct Mobil(Writable):
    var nomor: Some[Copyable & Deinitable & Writable]

def main():
    print(Mobil(12))
```

**code snippet 3 (sengaja error)**

```mojo
@fieldwise_init
struct Produk(Writable):
    var sandi: Some[Copyable & Deinitable & Writable]

def main():
    print(Produk(20))
```

**code snippet 4 (sengaja error)**

```mojo
@fieldwise_init
struct Pemain(Writable):
    var urutan: Some[Copyable & Deinitable & Writable]

def main():
    print(Pemain(33))
```

**code snippet 5 (sengaja error)**

```mojo
@fieldwise_init
struct Kota(Writable):
    var wilayah: Some[Copyable & Deinitable & Writable]

def main():
    print(Kota(47))
```

**Kodingan 21: Memperbaiki dengan parameter tipe**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
@fieldwise_init
struct Kotak[T: Copyable & Deinitable & Writable](Writable):
    var x: Self.T

def main():
    var s = Kotak(1)
    print(s)  # Kotak[Int](x=1)
```

**code snippet 1**

```mojo
@fieldwise_init
struct Buku[T: Copyable & Deinitable & Writable](Writable):
    var kode: Self.T

def main():
    var hasil = Buku(5)
    print(hasil)
```

**code snippet 2**

```mojo
@fieldwise_init
struct Mobil[T: Copyable & Deinitable & Writable](Writable):
    var nomor: Self.T

def main():
    var catatan = Mobil(12)
    print(catatan)
```

**code snippet 3**

```mojo
@fieldwise_init
struct Produk[T: Copyable & Deinitable & Writable](Writable):
    var sandi: Self.T

def main():
    var struk = Produk(20)
    print(struk)
```

**code snippet 4**

```mojo
@fieldwise_init
struct Pemain[T: Copyable & Deinitable & Writable](Writable):
    var urutan: Self.T

def main():
    var laporan = Pemain(33)
    print(laporan)
```

**code snippet 5**

```mojo
@fieldwise_init
struct Kota[T: Copyable & Deinitable & Writable](Writable):
    var wilayah: Self.T

def main():
    var arsip = Kota(47)
    print(arsip)
```

**Kodingan 22: Method dengan klausa `where`**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
def olah(self, value: Self.T) where conforms_to(Self.T, Writable):
    print(value)
```

**code snippet 1**

```mojo
@fieldwise_init
struct Buku[T: AnyType]:
    def periksa(self, x: Self.T) where conforms_to(Self.T, Writable):
        print(x)

def main():
    Buku[Int]().periksa(5)
```

**code snippet 2**

```mojo
@fieldwise_init
struct Mobil[T: AnyType]:
    def cek(self, x: Self.T) where conforms_to(Self.T, Writable):
        print(x)

def main():
    Mobil[Int]().cek(12)
```

**code snippet 3**

```mojo
@fieldwise_init
struct Produk[T: AnyType]:
    def hitung(self, x: Self.T) where conforms_to(Self.T, Writable):
        print(x)

def main():
    Produk[Int]().hitung(20)
```

**code snippet 4**

```mojo
@fieldwise_init
struct Pemain[T: AnyType]:
    def nilai_dari(self, x: Self.T) where conforms_to(Self.T, Writable):
        print(x)

def main():
    Pemain[Int]().nilai_dari(33)
```

**code snippet 5**

```mojo
@fieldwise_init
struct Kota[T: AnyType]:
    def lihat(self, x: Self.T) where conforms_to(Self.T, Writable):
        print(x)

def main():
    Kota[Int]().lihat(47)
```

**Kodingan 23: Constraint yang dilanggar (sengaja error)**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
self.olah(non_writable)   # Compile-time error, constraint violation
```

**code snippet 1 (sengaja error)**

```mojo
@fieldwise_init
struct Buku[T: AnyType]:
    def periksa(self, x: Self.T) where conforms_to(Self.T, Writable):
        print(x)

@fieldwise_init
struct Polos(Copyable):
    var x: Int

def main():
    Buku[Polos]().periksa(Polos(5))  # Error
```

**code snippet 2 (sengaja error)**

```mojo
@fieldwise_init
struct Mobil[T: AnyType]:
    def cek(self, x: Self.T) where conforms_to(Self.T, Writable):
        print(x)

@fieldwise_init
struct Polos(Copyable):
    var x: Int

def main():
    Mobil[Polos]().cek(Polos(12))  # Error
```

**code snippet 3 (sengaja error)**

```mojo
@fieldwise_init
struct Produk[T: AnyType]:
    def hitung(self, x: Self.T) where conforms_to(Self.T, Writable):
        print(x)

@fieldwise_init
struct Polos(Copyable):
    var x: Int

def main():
    Produk[Polos]().hitung(Polos(20))  # Error
```

**code snippet 4 (sengaja error)**

```mojo
@fieldwise_init
struct Pemain[T: AnyType]:
    def nilai_dari(self, x: Self.T) where conforms_to(Self.T, Writable):
        print(x)

@fieldwise_init
struct Polos(Copyable):
    var x: Int

def main():
    Pemain[Polos]().nilai_dari(Polos(33))  # Error
```

**code snippet 5 (sengaja error)**

```mojo
@fieldwise_init
struct Kota[T: AnyType]:
    def lihat(self, x: Self.T) where conforms_to(Self.T, Writable):
        print(x)

@fieldwise_init
struct Polos(Copyable):
    var x: Int

def main():
    Kota[Polos]().lihat(Polos(47))  # Error
```

**Kodingan 24: Nilai parameter sebagai ukuran**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
comptime MyCollectionElement = ImplicitlyCopyable & Deinitable

def buat_isi[T: MyCollectionElement, size: Int](
    nilai_isi: T
) -> List[T]:
    var result = List[T](kapasitas=size)
    for _ in range(size):
        result.append(nilai_isi)
    return result^
```

**code snippet 1**

```mojo
def periksa[T: ImplicitlyCopyable & Deinitable, ukuran: Int](
    awal: T
) -> List[T]:
    var hasil = List[T](capacity=ukuran)
    for _ in range(ukuran):
        hasil.append(awal)
    return hasil^

def main():
    print(len(periksa[Int, 5](0)))
```

**code snippet 2**

```mojo
def cek[T: ImplicitlyCopyable & Deinitable, ukuran: Int](
    awal: T
) -> List[T]:
    var catatan = List[T](capacity=ukuran)
    for _ in range(ukuran):
        catatan.append(awal)
    return catatan^

def main():
    print(len(cek[Int, 12](0)))
```

**code snippet 3**

```mojo
def hitung[T: ImplicitlyCopyable & Deinitable, ukuran: Int](
    awal: T
) -> List[T]:
    var struk = List[T](capacity=ukuran)
    for _ in range(ukuran):
        struk.append(awal)
    return struk^

def main():
    print(len(hitung[Int, 20](0)))
```

**code snippet 4**

```mojo
def nilai_dari[T: ImplicitlyCopyable & Deinitable, ukuran: Int](
    awal: T
) -> List[T]:
    var laporan = List[T](capacity=ukuran)
    for _ in range(ukuran):
        laporan.append(awal)
    return laporan^

def main():
    print(len(nilai_dari[Int, 33](0)))
```

**code snippet 5**

```mojo
def lihat[T: ImplicitlyCopyable & Deinitable, ukuran: Int](
    awal: T
) -> List[T]:
    var arsip = List[T](capacity=ukuran)
    for _ in range(ukuran):
        arsip.append(awal)
    return arsip^

def main():
    print(len(lihat[Int, 47](0)))
```

**Kodingan 25: Memanggil dengan ukuran berbeda**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
var tiga_nol = buat_isi[Int, 3](0)
var lima_halo = buat_isi[String, 5]("hello")
print(tiga_nol)  # [0, 0, 0]
print(lima_halo)  # [hello, hello, hello, hello, hello]
```

**code snippet 1**

```mojo
def periksa[T: ImplicitlyCopyable & Deinitable, ukuran: Int](
    awal: T
) -> List[T]:
    var hasil = List[T](capacity=ukuran)
    for _ in range(ukuran):
        hasil.append(awal)
    return hasil^

def main():
    var hasil = periksa[Int, 3](5)
    var lain = periksa[String, 2]("Laskar")
    print(hasil[0], lain[1])
```

**code snippet 2**

```mojo
def cek[T: ImplicitlyCopyable & Deinitable, ukuran: Int](
    awal: T
) -> List[T]:
    var hasil = List[T](capacity=ukuran)
    for _ in range(ukuran):
        hasil.append(awal)
    return hasil^

def main():
    var catatan = cek[Int, 3](12)
    var lain = cek[String, 2]("Toyota")
    print(catatan[0], lain[1])
```

**code snippet 3**

```mojo
def hitung[T: ImplicitlyCopyable & Deinitable, ukuran: Int](
    awal: T
) -> List[T]:
    var hasil = List[T](capacity=ukuran)
    for _ in range(ukuran):
        hasil.append(awal)
    return hasil^

def main():
    var struk = hitung[Int, 3](20)
    var lain = hitung[String, 2]("Kopi")
    print(struk[0], lain[1])
```

**code snippet 4**

```mojo
def nilai_dari[T: ImplicitlyCopyable & Deinitable, ukuran: Int](
    awal: T
) -> List[T]:
    var hasil = List[T](capacity=ukuran)
    for _ in range(ukuran):
        hasil.append(awal)
    return hasil^

def main():
    var laporan = nilai_dari[Int, 3](33)
    var lain = nilai_dari[String, 2]("Andi")
    print(laporan[0], lain[1])
```

**code snippet 5**

```mojo
def lihat[T: ImplicitlyCopyable & Deinitable, ukuran: Int](
    awal: T
) -> List[T]:
    var hasil = List[T](capacity=ukuran)
    for _ in range(ukuran):
        hasil.append(awal)
    return hasil^

def main():
    var arsip = lihat[Int, 3](47)
    var lain = lihat[String, 2]("Bogor")
    print(arsip[0], lain[1])
```

**Kodingan 26: Parameter nilai dan argumen runtime**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
# size is compile-time: the compiler specializes
def tetap[size: Int]():
    var buf = Array[Int, size](fill=0)

# size is runtime: no specialization
def dinamis(size: Int):
    var buf = List[Int](kapasitas=size)
```

**code snippet 1**

```mojo
def periksa[ukuran: Int]():
    var hasil = Array[Int, ukuran](fill=0)
    print(len(hasil))

def simpan(ukuran: Int):
    var hasil = List[Int](capacity=ukuran)
    print(len(hasil))

def main():
    periksa[5]()
    simpan(5)
```

**code snippet 2**

```mojo
def cek[ukuran: Int]():
    var catatan = Array[Int, ukuran](fill=0)
    print(len(catatan))

def parkir(ukuran: Int):
    var catatan = List[Int](capacity=ukuran)
    print(len(catatan))

def main():
    cek[12]()
    parkir(12)
```

**code snippet 3**

```mojo
def hitung[ukuran: Int]():
    var struk = Array[Int, ukuran](fill=0)
    print(len(struk))

def jual(ukuran: Int):
    var struk = List[Int](capacity=ukuran)
    print(len(struk))

def main():
    hitung[20]()
    jual(20)
```

**code snippet 4**

```mojo
def nilai_dari[ukuran: Int]():
    var laporan = Array[Int, ukuran](fill=0)
    print(len(laporan))

def daftarkan(ukuran: Int):
    var laporan = List[Int](capacity=ukuran)
    print(len(laporan))

def main():
    nilai_dari[33]()
    daftarkan(33)
```

**code snippet 5**

```mojo
def lihat[ukuran: Int]():
    var arsip = Array[Int, ukuran](fill=0)
    print(len(arsip))

def data_ulang(ukuran: Int):
    var arsip = List[Int](capacity=ukuran)
    print(len(arsip))

def main():
    lihat[47]()
    data_ulang(47)
```

**Kodingan 27: Conditional conformance turunan**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
comptime TraitDasar = Copyable & Deinitable & Writable
@fieldwise_init
struct Pembungkus[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var value: Self.T
```

**code snippet 1**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Buku[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var kode: Self.T

def main():
    var hasil = Buku[Int](5)
    print(hasil.kode)
```

**code snippet 2**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Mobil[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var nomor: Self.T

def main():
    var catatan = Mobil[Int](12)
    print(catatan.nomor)
```

**code snippet 3**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Produk[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var sandi: Self.T

def main():
    var struk = Produk[Int](20)
    print(struk.sandi)
```

**code snippet 4**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Pemain[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var urutan: Self.T

def main():
    var laporan = Pemain[Int](33)
    print(laporan.urutan)
```

**code snippet 5**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Kota[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var wilayah: Self.T

def main():
    var arsip = Kota[Int](47)
    print(arsip.wilayah)
```

**Kodingan 28: Tipe yang tidak `Writable`**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
@fieldwise_init
struct TakBisaTulis(TraitDasar):
    var data: Int
```

**code snippet 1**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct PolosBuku(TraitDasar):
    var judul: Int

def main():
    var hasil = PolosBuku(5)
    print(hasil.judul)
```

**code snippet 2**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct PolosMobil(TraitDasar):
    var merek: Int

def main():
    var catatan = PolosMobil(12)
    print(catatan.merek)
```

**code snippet 3**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct PolosProduk(TraitDasar):
    var label: Int

def main():
    var struk = PolosProduk(20)
    print(struk.label)
```

**code snippet 4**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct PolosPemain(TraitDasar):
    var julukan: Int

def main():
    var laporan = PolosPemain(33)
    print(laporan.julukan)
```

**code snippet 5**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct PolosKota(TraitDasar):
    var sebutan: Int

def main():
    var arsip = PolosKota(47)
    print(arsip.sebutan)
```

**Kodingan 29: Memakai conditional conformance**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
var w_int = Pembungkus[Int](42)  # Int is Writable
print(w_int)  # Pembungkus[Int](value=42)

var w_str = Pembungkus[String]("Hello")  # String is Writable
print(w_str)  # Pembungkus[String](value=Hello)

# OK: only `Writable` conformance is unavailable
var w_not_writable = Pembungkus[TakBisaTulis](TakBisaTulis(10))
# print(w_not_writable)  # Compile-time error:
# Pembungkus[TakBisaTulis] doesn't conform to Writable
```

**code snippet 1**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Buku[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var kode: Self.T

@fieldwise_init
struct PolosBuku(TraitDasar):
    var judul: Int

def main():
    print(Buku[Int](5))
    var hasil = Buku[PolosBuku](PolosBuku(1))
    print(hasil.kode.judul)
```

**code snippet 2**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Mobil[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var nomor: Self.T

@fieldwise_init
struct PolosMobil(TraitDasar):
    var merek: Int

def main():
    print(Mobil[Int](12))
    var catatan = Mobil[PolosMobil](PolosMobil(1))
    print(catatan.nomor.merek)
```

**code snippet 3**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Produk[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var sandi: Self.T

@fieldwise_init
struct PolosProduk(TraitDasar):
    var label: Int

def main():
    print(Produk[Int](20))
    var struk = Produk[PolosProduk](PolosProduk(1))
    print(struk.sandi.label)
```

**code snippet 4**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Pemain[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var urutan: Self.T

@fieldwise_init
struct PolosPemain(TraitDasar):
    var julukan: Int

def main():
    print(Pemain[Int](33))
    var laporan = Pemain[PolosPemain](PolosPemain(1))
    print(laporan.urutan.julukan)
```

**code snippet 5**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Kota[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var wilayah: Self.T

@fieldwise_init
struct PolosKota(TraitDasar):
    var sebutan: Int

def main():
    print(Kota[Int](47))
    var arsip = Kota[PolosKota](PolosKota(1))
    print(arsip.wilayah.sebutan)
```

**Kodingan 30: Conformance per bagian**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Pasang[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var left: Self.L
    var right: Self.R


@fieldwise_init
struct TakBisaHash(TraitDasar):
    var data: Int
```

**code snippet 1**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Buku[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var kode: Self.L
    var judul: Self.R

@fieldwise_init
struct PolosBuku(TraitDasar):
    var x: Int

def main():
    var hasil = Buku[Int, String](5, "Laskar")
    print(hasil.kode)
```

**code snippet 2**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Mobil[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var nomor: Self.L
    var merek: Self.R

@fieldwise_init
struct PolosMobil(TraitDasar):
    var x: Int

def main():
    var catatan = Mobil[Int, String](12, "Toyota")
    print(catatan.nomor)
```

**code snippet 3**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Produk[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var sandi: Self.L
    var label: Self.R

@fieldwise_init
struct PolosProduk(TraitDasar):
    var x: Int

def main():
    var struk = Produk[Int, String](20, "Kopi")
    print(struk.sandi)
```

**code snippet 4**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Pemain[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var urutan: Self.L
    var julukan: Self.R

@fieldwise_init
struct PolosPemain(TraitDasar):
    var x: Int

def main():
    var laporan = Pemain[Int, String](33, "Andi")
    print(laporan.urutan)
```

**code snippet 5**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Kota[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var wilayah: Self.L
    var sebutan: Self.R

@fieldwise_init
struct PolosKota(TraitDasar):
    var x: Int

def main():
    var arsip = Kota[Int, String](47, "Bogor")
    print(arsip.wilayah)
```

**Kodingan 31: Memakai hasil `Hashable`**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
var pair = Pasang[Int, String](left=1, right="one")
var hash = hash(pair)
print(hash)  # Prints the hash of the pair

# OK: only hashing is unavailable
var pair2 = Pasang[Int, TakBisaHash](left=1, right=TakBisaHash(10))
# var hash2 = hash(pair2) # Compile-time error
```

**code snippet 1**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Buku[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var kode: Self.L
    var judul: Self.R

def main():
    var hasil = Buku[Int, String](5, "Laskar")
    print(hash(hasil) == hash(hasil))
```

**code snippet 2**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Mobil[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var nomor: Self.L
    var merek: Self.R

def main():
    var catatan = Mobil[Int, String](12, "Toyota")
    print(hash(catatan) == hash(catatan))
```

**code snippet 3**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Produk[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var sandi: Self.L
    var label: Self.R

def main():
    var struk = Produk[Int, String](20, "Kopi")
    print(hash(struk) == hash(struk))
```

**code snippet 4**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Pemain[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var urutan: Self.L
    var julukan: Self.R

def main():
    var laporan = Pemain[Int, String](33, "Andi")
    print(hash(laporan) == hash(laporan))
```

**code snippet 5**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Kota[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var wilayah: Self.L
    var sebutan: Self.R

def main():
    var arsip = Kota[Int, String](47, "Bogor")
    print(hash(arsip) == hash(arsip))
```

**Kodingan 32: Akses method bersyarat**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
@fieldwise_init
struct Pembungkus[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
    ):
    var value: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.value.__bool__()
```

**code snippet 1**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Buku[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var kode: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.kode.__bool__()

def main():
    var hasil = Buku[Int](5)
    if hasil:
        print("benar")
```

**code snippet 2**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Mobil[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var nomor: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.nomor.__bool__()

def main():
    var catatan = Mobil[Int](12)
    if catatan:
        print("benar")
```

**code snippet 3**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Produk[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var sandi: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.sandi.__bool__()

def main():
    var struk = Produk[Int](20)
    if struk:
        print("benar")
```

**code snippet 4**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Pemain[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var urutan: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.urutan.__bool__()

def main():
    var laporan = Pemain[Int](33)
    if laporan:
        print("benar")
```

**code snippet 5**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Kota[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var wilayah: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.wilayah.__bool__()

def main():
    var arsip = Kota[Int](47)
    if arsip:
        print("benar")
```

**Kodingan 33: Menguji cabang benar dan salah**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
var w_str = Pembungkus[String]("Hello")
if w_str:  # Chooses the non-empty branch
    print(t"Non-empty string \"{w_str.value}\" is truthy")
else:
    print(t"Empty string \"{w_str.value}\" is falsy")

var w_empty_str = Pembungkus[String]("")
if w_empty_str:  # Chooses the empty branch
    print(t"Non-empty string \"{w_empty_str.value}\" is truthy")
else:
    print(t"Empty string \"{w_empty_str.value}\" is falsy")
```

**code snippet 1**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Buku[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var kode: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.kode.__bool__()

def main():
    var hasil = Buku[String]("Laskar")
    var kosong = Buku[String]("")
    print(hasil.__bool__(), kosong.__bool__())
```

**code snippet 2**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Mobil[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var nomor: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.nomor.__bool__()

def main():
    var catatan = Mobil[String]("Toyota")
    var kosong = Mobil[String]("")
    print(catatan.__bool__(), kosong.__bool__())
```

**code snippet 3**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Produk[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var sandi: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.sandi.__bool__()

def main():
    var struk = Produk[String]("Kopi")
    var kosong = Produk[String]("")
    print(struk.__bool__(), kosong.__bool__())
```

**code snippet 4**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Pemain[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var urutan: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.urutan.__bool__()

def main():
    var laporan = Pemain[String]("Andi")
    var kosong = Pemain[String]("")
    print(laporan.__bool__(), kosong.__bool__())
```

**code snippet 5**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Kota[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var wilayah: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.wilayah.__bool__()

def main():
    var arsip = Kota[String]("Bogor")
    var kosong = Kota[String]("")
    print(arsip.__bool__(), kosong.__bool__())
```

**Kodingan 34: Method tidak tersedia (sengaja error)**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
@fieldwise_init
struct TakBisaTulis(TraitDasar):
    var data: Int

var w_not_writable = Pembungkus[TakBisaTulis](TakBisaTulis(10))

# Compile-time error: the method condition is false
if w_not_writable:
    print(t"TakBisaTulis with data {w_not_writable.value.data} is truthy")
else:
    print(t"TakBisaTulis with data {w_not_writable.value.data} is falsy")
```

**code snippet 1 (sengaja error)**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Buku[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var kode: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.kode.__bool__()

@fieldwise_init
struct PolosBuku(TraitDasar):
    var judul: Int

def main():
    var hasil = Buku[PolosBuku](PolosBuku(5))
    if hasil:  # Error
        print("benar")
```

**code snippet 2 (sengaja error)**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Mobil[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var nomor: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.nomor.__bool__()

@fieldwise_init
struct PolosMobil(TraitDasar):
    var merek: Int

def main():
    var catatan = Mobil[PolosMobil](PolosMobil(12))
    if catatan:  # Error
        print("benar")
```

**code snippet 3 (sengaja error)**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Produk[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var sandi: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.sandi.__bool__()

@fieldwise_init
struct PolosProduk(TraitDasar):
    var label: Int

def main():
    var struk = Produk[PolosProduk](PolosProduk(20))
    if struk:  # Error
        print("benar")
```

**code snippet 4 (sengaja error)**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Pemain[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var urutan: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.urutan.__bool__()

@fieldwise_init
struct PolosPemain(TraitDasar):
    var julukan: Int

def main():
    var laporan = Pemain[PolosPemain](PolosPemain(33))
    if laporan:  # Error
        print("benar")
```

**code snippet 5 (sengaja error)**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Kota[T: TraitDasar](
    Writable where conforms_to(T, Writable),
    Boolable where conforms_to(T, Boolable),
):
    var wilayah: Self.T

    def __bool__(self) -> Bool where conforms_to(Self.T, Boolable):
        return self.wilayah.__bool__()

@fieldwise_init
struct PolosKota(TraitDasar):
    var sebutan: Int

def main():
    var arsip = Kota[PolosKota](PolosKota(47))
    if arsip:  # Error
        print("benar")
```

**Kodingan 35: Tanpa syarat**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
struct Contoh(Copyable, Deinitable):
```

**code snippet 1**

```mojo
@fieldwise_init
struct Buku(Copyable, Deinitable):
    var kode: Int

def main():
    var hasil = Buku(5)
    print(hasil.copy().kode)
```

**code snippet 2**

```mojo
@fieldwise_init
struct Mobil(Copyable, Deinitable):
    var nomor: Int

def main():
    var catatan = Mobil(12)
    print(catatan.copy().nomor)
```

**code snippet 3**

```mojo
@fieldwise_init
struct Produk(Copyable, Deinitable):
    var sandi: Int

def main():
    var struk = Produk(20)
    print(struk.copy().sandi)
```

**code snippet 4**

```mojo
@fieldwise_init
struct Pemain(Copyable, Deinitable):
    var urutan: Int

def main():
    var laporan = Pemain(33)
    print(laporan.copy().urutan)
```

**code snippet 5**

```mojo
@fieldwise_init
struct Kota(Copyable, Deinitable):
    var wilayah: Int

def main():
    var arsip = Kota(47)
    print(arsip.copy().wilayah)
```

**Kodingan 36: Syarat sederhana**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
struct Pembungkus[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
```

**code snippet 1**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Buku[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var kode: Self.T

def main():
    var hasil = Buku[String]("Laskar")
    print(hasil.kode)
```

**code snippet 2**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Mobil[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var nomor: Self.T

def main():
    var catatan = Mobil[String]("Toyota")
    print(catatan.nomor)
```

**code snippet 3**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Produk[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var sandi: Self.T

def main():
    var struk = Produk[String]("Kopi")
    print(struk.sandi)
```

**code snippet 4**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Pemain[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var urutan: Self.T

def main():
    var laporan = Pemain[String]("Andi")
    print(laporan.urutan)
```

**code snippet 5**

```mojo
comptime TraitDasar = Copyable & Deinitable & Writable

@fieldwise_init
struct Kota[T: TraitDasar](
    Writable where conforms_to(T, Writable)
):
    var wilayah: Self.T

def main():
    var arsip = Kota[String]("Bogor")
    print(arsip.wilayah)
```

**Kodingan 37: Gabungan bersyarat dan tanpa syarat**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
struct Contoh[T: AnyType](
    Copyable, Writable where conforms_to(T, Writable)
)
```

**code snippet 1**

```mojo
@fieldwise_init
struct Buku[T: Copyable & Deinitable](
    Copyable, Writable where conforms_to(T, Writable)
):
    var kode: Self.T

def main():
    var hasil = Buku(5)
    print(hasil.copy().kode)
```

**code snippet 2**

```mojo
@fieldwise_init
struct Mobil[T: Copyable & Deinitable](
    Copyable, Writable where conforms_to(T, Writable)
):
    var nomor: Self.T

def main():
    var catatan = Mobil(12)
    print(catatan.copy().nomor)
```

**code snippet 3**

```mojo
@fieldwise_init
struct Produk[T: Copyable & Deinitable](
    Copyable, Writable where conforms_to(T, Writable)
):
    var sandi: Self.T

def main():
    var struk = Produk(20)
    print(struk.copy().sandi)
```

**code snippet 4**

```mojo
@fieldwise_init
struct Pemain[T: Copyable & Deinitable](
    Copyable, Writable where conforms_to(T, Writable)
):
    var urutan: Self.T

def main():
    var laporan = Pemain(33)
    print(laporan.copy().urutan)
```

**code snippet 5**

```mojo
@fieldwise_init
struct Kota[T: Copyable & Deinitable](
    Copyable, Writable where conforms_to(T, Writable)
):
    var wilayah: Self.T

def main():
    var arsip = Kota(47)
    print(arsip.copy().wilayah)
```

**Kodingan 38: Beberapa syarat selaras**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
struct Pasang[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
```

**code snippet 1**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Buku[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var kode: Self.L
    var judul: Self.R

def main():
    var hasil = Buku[Int, Int](5, 2)
    print(hash(hasil) == hash(hasil))
```

**code snippet 2**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Mobil[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var nomor: Self.L
    var merek: Self.R

def main():
    var catatan = Mobil[Int, Int](12, 2)
    print(hash(catatan) == hash(catatan))
```

**code snippet 3**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Produk[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var sandi: Self.L
    var label: Self.R

def main():
    var struk = Produk[Int, Int](20, 2)
    print(hash(struk) == hash(struk))
```

**code snippet 4**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Pemain[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var urutan: Self.L
    var julukan: Self.R

def main():
    var laporan = Pemain[Int, Int](33, 2)
    print(hash(laporan) == hash(laporan))
```

**code snippet 5**

```mojo
comptime TraitDasar = Copyable & Deinitable

@fieldwise_init
struct Kota[L: TraitDasar, R: TraitDasar](
    Hashable where conforms_to(L, Hashable) and conforms_to(R, Hashable)
):
    var wilayah: Self.L
    var sebutan: Self.R

def main():
    var arsip = Kota[Int, Int](47, 2)
    print(hash(arsip) == hash(arsip))
```

**Kodingan 39: Beberapa syarat independen**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
struct Contoh[T: AnyType](
  Writable where conforms_to(T, Writable),
  Hashable where conforms_to(T, Hashable),
)
```

**code snippet 1**

```mojo
@fieldwise_init
struct Buku[T: Copyable & Deinitable](
    Writable where conforms_to(T, Writable),
    Hashable where conforms_to(T, Hashable),
):
    var kode: Self.T

def main():
    var hasil = Buku(5)
    print(hash(hasil) == hash(hasil))
```

**code snippet 2**

```mojo
@fieldwise_init
struct Mobil[T: Copyable & Deinitable](
    Writable where conforms_to(T, Writable),
    Hashable where conforms_to(T, Hashable),
):
    var nomor: Self.T

def main():
    var catatan = Mobil(12)
    print(hash(catatan) == hash(catatan))
```

**code snippet 3**

```mojo
@fieldwise_init
struct Produk[T: Copyable & Deinitable](
    Writable where conforms_to(T, Writable),
    Hashable where conforms_to(T, Hashable),
):
    var sandi: Self.T

def main():
    var struk = Produk(20)
    print(hash(struk) == hash(struk))
```

**code snippet 4**

```mojo
@fieldwise_init
struct Pemain[T: Copyable & Deinitable](
    Writable where conforms_to(T, Writable),
    Hashable where conforms_to(T, Hashable),
):
    var urutan: Self.T

def main():
    var laporan = Pemain(33)
    print(hash(laporan) == hash(laporan))
```

**code snippet 5**

```mojo
@fieldwise_init
struct Kota[T: Copyable & Deinitable](
    Writable where conforms_to(T, Writable),
    Hashable where conforms_to(T, Hashable),
):
    var wilayah: Self.T

def main():
    var arsip = Kota(47)
    print(hash(arsip) == hash(arsip))
```

**Kodingan 40: Parameter nilai pada conditional conformance**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
comptime TraitElemen = Writable & Copyable & Deinitable
struct DaftarBerukuran[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var data: List[Self.T]

    def __init__(out self, value: Self.T):
        self.data = List[Self.T](kapasitas=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.data.append(value.copy())

    def __len__(self) -> Int:
        return len(self.data)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.data))
```

**code snippet 1**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Buku[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var kode: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.kode = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.kode.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.kode)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.kode))

    def periksa(self) -> Self.T where Self.kapasitas > 0:
        return self.kode[0].copy()

def main():
    var hasil = Buku[3, Int](5)
    print(len(hasil), hasil)
```

**code snippet 2**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Mobil[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var nomor: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.nomor = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.nomor.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.nomor)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.nomor))

    def cek(self) -> Self.T where Self.kapasitas > 0:
        return self.nomor[0].copy()

def main():
    var catatan = Mobil[3, Int](12)
    print(len(catatan), catatan)
```

**code snippet 3**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Produk[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var sandi: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.sandi = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.sandi.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.sandi)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.sandi))

    def hitung(self) -> Self.T where Self.kapasitas > 0:
        return self.sandi[0].copy()

def main():
    var struk = Produk[3, Int](20)
    print(len(struk), struk)
```

**code snippet 4**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Pemain[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var urutan: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.urutan = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.urutan.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.urutan)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.urutan))

    def nilai_dari(self) -> Self.T where Self.kapasitas > 0:
        return self.urutan[0].copy()

def main():
    var laporan = Pemain[3, Int](33)
    print(len(laporan), laporan)
```

**code snippet 5**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Kota[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var wilayah: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.wilayah = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.wilayah.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.wilayah)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.wilayah))

    def lihat(self) -> Self.T where Self.kapasitas > 0:
        return self.wilayah[0].copy()

def main():
    var arsip = Kota[3, Int](47)
    print(len(arsip), arsip)
```

**Kodingan 41: Method dengan syarat nilai**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
def pertama(self) -> Self.T where Self.kapasitas > 0:
    return self.data[0].copy()
```

**code snippet 1**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Buku[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var kode: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.kode = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.kode.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.kode)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.kode))

    def periksa(self) -> Self.T where Self.kapasitas > 0:
        return self.kode[0].copy()

def main():
    var hasil = Buku[2, String]("Laskar")
    print(hasil.periksa())
```

**code snippet 2**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Mobil[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var nomor: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.nomor = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.nomor.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.nomor)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.nomor))

    def cek(self) -> Self.T where Self.kapasitas > 0:
        return self.nomor[0].copy()

def main():
    var catatan = Mobil[2, String]("Toyota")
    print(catatan.cek())
```

**code snippet 3**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Produk[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var sandi: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.sandi = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.sandi.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.sandi)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.sandi))

    def hitung(self) -> Self.T where Self.kapasitas > 0:
        return self.sandi[0].copy()

def main():
    var struk = Produk[2, String]("Kopi")
    print(struk.hitung())
```

**code snippet 4**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Pemain[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var urutan: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.urutan = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.urutan.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.urutan)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.urutan))

    def nilai_dari(self) -> Self.T where Self.kapasitas > 0:
        return self.urutan[0].copy()

def main():
    var laporan = Pemain[2, String]("Andi")
    print(laporan.nilai_dari())
```

**code snippet 5**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Kota[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var wilayah: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.wilayah = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.wilayah.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.wilayah)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.wilayah))

    def lihat(self) -> Self.T where Self.kapasitas > 0:
        return self.wilayah[0].copy()

def main():
    var arsip = Kota[2, String]("Bogor")
    print(arsip.lihat())
```

**Kodingan 42: Memakai syarat nilai**

Kode dari halaman (nama sudah diubah):

**Contoh utama**
```mojo
var s = DaftarBerukuran[5, Int](42)
print(s)          # List of 42s
print(s.pertama())  # 42

# var s = DaftarBerukuran[0, Int](42)
# print(s)          # Error: Writable not satisfied
# print(s.pertama())  # Error: constraint is false
```

**code snippet 1**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Buku[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var kode: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.kode = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.kode.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.kode)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.kode))

    def periksa(self) -> Self.T where Self.kapasitas > 0:
        return self.kode[0].copy()

def main():
    var hasil = Buku[1, Int](5)
    print(hasil.periksa())
```

**code snippet 2**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Mobil[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var nomor: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.nomor = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.nomor.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.nomor)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.nomor))

    def cek(self) -> Self.T where Self.kapasitas > 0:
        return self.nomor[0].copy()

def main():
    var catatan = Mobil[1, Int](12)
    print(catatan.cek())
```

**code snippet 3**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Produk[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var sandi: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.sandi = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.sandi.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.sandi)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.sandi))

    def hitung(self) -> Self.T where Self.kapasitas > 0:
        return self.sandi[0].copy()

def main():
    var struk = Produk[1, Int](20)
    print(struk.hitung())
```

**code snippet 4**

```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Pemain[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var urutan: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.urutan = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.urutan.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.urutan)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.urutan))

    def nilai_dari(self) -> Self.T where Self.kapasitas > 0:
        return self.urutan[0].copy()

def main():
    var laporan = Pemain[1, Int](33)
    print(laporan.nilai_dari())
```

**code snippet 5**
```mojo
comptime TraitElemen = Writable & Copyable & Deinitable

struct Kota[kapasitas: Int, T: TraitElemen](
    Sized, Writable where conforms_to(T, Writable) and kapasitas > 0
):
    var wilayah: List[Self.T]

    def __init__(out self, awal: Self.T):
        self.wilayah = List[Self.T](capacity=Self.kapasitas)
        for _ in range(Self.kapasitas):
            self.wilayah.append(awal.copy())

    def __len__(self) -> Int:
        return len(self.wilayah)

    def write_to(self, mut writer: Some[Writer]):
        writer.write(repr(self.wilayah))

    def lihat(self) -> Self.T where Self.kapasitas > 0:
        return self.wilayah[0].copy()

def main():
    var arsip = Kota[1, Int](47)
    print(arsip.lihat())
```

## Security and Privacy
Tidak ada dampak khusus 

## Technical Summary
Compiler menghasilkan versi khusus untuk tiap tipe dan nilai parameter. Constraint dan klausa `where` diperiksa saat kompilasi.

## Spesifications
- Bahasa: Mojo
- Cakupan: fungsi dan struct berparameter, `Some`, dan conditional conformance

## Compability
| Atribut | Keterangan |
|:---|:---|
| Technology / Platform | Linux (Bare Metal / VM). |
| Compability & Support Notes | Mendukung penuh fitur debugging Mojo, pelacakan crash, dan pelacakan error dari lokasi terjadinya error hingga fungsi `main()`. Membutuhkan library `libncurses6` (`libncurses.so.6`). |

## Reference
    Modular. (n.d.). *Parameterized declarations*. Mojo Manual. [https://mojolang.org/docs/manual/generics/](https://mojolang.org/docs/manual/generics/?utm_source=chatgpt.com)
