---
date: 2026-12-24T09:00:00+07:00
title: parameterisasi
group: metaprogramming
sorts: 32
terms: programming
owner: nayla dwi maharani
description: parameter compile-time pada fungsi, struct, dan nilai comptime di mojo
---

## General
Banyak bahasa pemrograman menyediakan cara menulis kode berparameter atau polimorfik, sehingga Anda menulis kode sekali dan menghasilkan kode khusus yang efisien saat kompilasi. Sistem parameter saat kompilasi di Mojo memungkinkan Anda mendefinisikan kode yang bisa dipakai ulang. *Parameter* adalah masukan compile-time untuk struct atau fungsi, ditulis dalam kurung siku setelah namanya. Parameter bisa menerima nilai biasa, seperti `Int` atau `String`:

> Lihat Example, Kode 1.

Parameter menerima tipe maupun nilai saat kompilasi. Jika menerima tipe, hasilnya kode **type-parameterized**; jika menerima nilai, hasilnya kode **value-parameterized**.

> Lihat Example, Kode 2.

Parameter Mojo mirip parameter template C++ atau parameter generik Rust.

Di Mojo, "parameter" selalu berarti nilai compile-time, dan "argumen" selalu berarti nilai runtime. Di kebanyakan bahasa lain, parameter adalah bagian deklarasi sedangkan argumen adalah nilai yang dikirim saat memanggil; Mojo mengubah arti "parameter" menjadi khusus nilai compile-time. Perbedaan ini terlihat pada sintaks: `[]` untuk parameter dan `()` untuk argumen.

Selain struct dan fungsi, Anda juga bisa membuat nilai `comptime` berparameter.

**Fungsi berparameter**  
Untuk membuat **fungsi berparameter**, tambahkan parameter dalam kurung siku sebelum daftar argumen. Formatnya seperti argumen: nama, titik dua, lalu tipe. Fungsi berikut punya satu parameter `count` bertipe `Int`:

> Lihat Example, Kode 3.

Kata kunci [`comptime`](https://mojolang.org/docs/manual/metaprogramming/comptime-evaluation/#comptime-for) membuat loop `for` di-*unroll* penuh saat kompilasi. Batas loop harus diketahui saat kompilasi, dan karena `count` adalah parameter, `range(count)` bisa dihitung saat itu.

Saat memanggil, berikan nilai parameter seperti argumen:

> Lihat Example, Kode 4.

Compiler membuat versi konkret `repeat[]()` untuk setiap nilai parameter unik. `repeat[3]()` kira-kira setara dengan:

> Lihat Example, Kode 6.

> **Catatan:** Ini bukan kode yang benar-benar dihasilkan compiler. Saat parameter diselesaikan, kode sudah diubah menjadi representasi antara di [MLIR](https://mlir.llvm.org/).

Jika compiler tidak bisa menyelesaikan semua nilai parameter menjadi konstanta, kompilasi gagal.

**Overload berdasarkan parameter**  

Fungsi dan method bisa di-overload berdasarkan signature parameternya. Lihat [fungsi overload](https://mojolang.org/docs/reference/function-overloads/).

**Sekilas tentang parameter**   

Parameter ditulis dalam kurung siku setelah nama fungsi atau struct dan wajib diberi anotasi tipe. Signature bisa memuat karakter khusus seperti `/` dan `*`:

> Lihat Example, Kode 7.

Di sini `compare` adalah parameter bertipe fungsi. Karena pembandingnya nilai fungsi *noncapturing*, tipenya memakai `thin`.

- `//`: parameter sebelum tanda ini adalah [parameter infer-only](#infer-only).
- `/`: parameter sebelumnya hanya posisional. Aturannya sama dengan [argumen posisional-saja dan keyword-saja](https://mojolang.org/docs/reference/function-declarations/#markers).
- Nama berawalan bintang seperti `*Types` adalah [parameter variadik](#variadik); parameter sesudahnya hanya keyword.
- `*` sendirian (tanpa parameter variadik): parameter berikutnya hanya keyword.
- `=`: memberi nilai bawaan untuk [parameter opsional](#opsional).

**Deklarasi berparameter**  

Parameterisasi membuat fungsi bekerja pada banyak tipe dan container menyimpan banyak jenis nilai. Misalnya [`List`](https://mojolang.org/docs/std/collections/list/List/) menerima parameter tipe: `List[Int]` menyimpan integer, `List[String]` menyimpan string.

Fungsi berikut memakai parameter tipe dan parameter nilai sekaligus:

> Lihat Example, Kode 8.

`MsgType` menerima tipe `Writable` apa pun, dan `count` menerima integer compile-time. `//` menandai `MsgType` sebagai infer-only: compiler menginferensinya dari `msg`, sehingga Anda hanya mengirim `count`. Lihat [deklarasi berparameter](https://mojolang.org/docs/manual/generics/).

**Struct berparameter**

Struct juga bisa diberi parameter, misalnya untuk membuat koleksi:

> Lihat Example, Kode 9.

Struct ini punya satu parameter `T`, penampung tipe data yang akan disimpan (disebut *parameter tipe*). `T` memenuhi trait [`Copyable`](https://mojolang.org/docs/std/traits/copyable/Copyable/), sehingga juga [`Movable`](https://mojolang.org/docs/std/traits/movable/Movable/).

Saat memakai struct berparameter, Anda memberi nilai parameternya. Di sini "nilai parameter"-nya adalah sebuah *tipe* seperti `Int` atau `Float64`; tipe Mojo adalah nilai compile-time yang valid. Di dalam struct, `Self.T` dipakai di tempat yang biasanya berisi nama tipe.

> Lihat Example, Kode 10.

Struct berparameter bisa memakai `Self` untuk mewakili instans konkretnya (semua parameter sudah ditentukan). Contohnya static factory method:

> Lihat Example, Kode 12.

`Self` di sini sama dengan `ParameterizedArray[Self.ElementType]`, sehingga `splat()` bisa dipanggil seperti ini:

> Lihat Example, Kode 13.

**Merujuk parameter struc**

Parameter struct dirujuk dengan notasi titik, misalnya `Self.T`. Ini berlaku di mana saja, bukan hanya di method. Lewat tipenya:

> Lihat Example, Kode 14.

Atau lewat *instans*-nya:

> Lihat Example, Kode 15.

**Anggota `comptime`**

Nilai `comptime` bisa menjadi anggota deklarasi `struct` atau `trait`:

> Lihat Example, Kode 16.

Kegunaannya: konstanta khusus tipe, konstanta yang dihitung dari parameter struct, dan *associated type* (tipe terkait). Bedanya dengan parameter: nilai parameter ditentukan pengguna, sedangkan anggota `comptime` berupa konstanta atau turunan dari parameter.

*Required value* adalah anggota `comptime` tanpa initializer; tipe yang memenuhi trait wajib mengisinya. Misalnya trait `Measurable` bisa mewajibkan string `unit` dan boolean `always_positive`. Trait juga umum menyediakan konstanta (seperti *seed*) dan komposisi trait. Anggota `comptime` dirujuk dengan notasi titik, misalnya `Self.IteratorType`.

**Anggota `comptime` sebagai enumerasi**  

> Lihat Example, Kode 17.

Pola ini memberi enumerasi yang aman secara tipe. Struct [`DType`](https://mojolang.org/docs/std/builtin/dtype/DType/) memakai cara ini, sehingga `DType.float32` bisa dipakai di ekspresi parameter maupun runtime.

**Anggota `comptime` sebagai tipe terkai**  

`List[T]` menyimpan nilai bertipe `T`. Method `__iter__()` mengembalikan iterator, dan tipenya didefinisikan lewat anggota `comptime` `IteratorType`. Versi sederhananya:

> Lihat Example, Kode 18.

`IteratorType` diparameterisasi dengan origin, sehingga bisa mewakili iterator mutable maupun immutable.

**Method struc**  

Method bisa punya parameter sendiri, misalnya `SIMD.slice()` menerima parameter `size`:

> Lihat Example, Kode 19.

Pengecualiannya lifecycle method (`__init__()` dan `__deinit__()`), yang tidak boleh berparameter.

**Studi kasus: tipe SIMD**  

[`SIMD`](https://mojolang.org/docs/std/simd/SIMD/) adalah contoh nyata tipe berparameter. [Single instruction, multiple data](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data) adalah teknologi pemrosesan paralel di banyak CPU, GPU, dan akselerator, yang menjalankan satu operasi pada banyak data sekaligus, misalnya menghitung akar kuadrat semua elemen array.

Prosesor mengimplementasikannya dengan register vektor berisi banyak nilai skalar. Data harus dibentuk dengan tipe data dan panjang vektor yang sesuai. Ada prosesor dengan vektor 512-bit atau lebih panjang, dengan tipe data dari integer 8-bit sampai floating point 64-bit, sehingga tidak praktis mendefinisikan semua variasinya. `SIMD` menerima tipe data dan panjang sebagai parameter.

Versi ringkas (tidak berfungsi) definisinya:

> Lihat Example, Kode 20.

Cara memakainya:

> Lihat Example, Kode 21.

Operator `*` pada dua vektor `SIMD` bekerja per elemen. Parameter membuat satu tipe `SIMD` bisa menyatakan semua varian secara statis. Argumen `self` membawa parameter tersebut (nama lengkapnya `SIMD[dtype, length]`); karena panjang, disarankan memakai `Self` (dari [PEP673](https://peps.python.org/pep-0673/)) seperti pada `__add__()`.

**Memakai tipe dan fungsi berparameter**  

Berikan nilai parameter dalam kurung siku. Pada `SIMD`, `dtype` menentukan tipe data dan `length` jumlah elemen (harus pangkat 2):

> Lihat Example, Kode 23.

`cast()` juga butuh parameter tipe tujuan; ia adalah method berparameter. Saat kompilasi, compiler membuat versi konkretnya dengan target `DType.float32`.

Kekuatan utama parameter adalah algoritma dan tipe yang memakai nilai parameternya. Contoh algoritma yang tidak bergantung tipe data:

> Lihat Example, Kode 24.

Saat menulis tipe dengan kurung siku seperti `List[Int]`, semua parameter harus diikat, kecuali Anda sengaja [melepasnya](#terikat-sebagian) atau Mojo bisa menginferensinya.

**Inferensi parameter**

Compiler sering bisa *menginferensi* nilai parameter:

> Lihat Example, Kode 26.

`dt` diinferensi dari `v`, seolah Anda menulis `rsqrt[DType.float16](v)`.

![Inferensi parameter](https://raw.githubusercontent.com/modular/modular/main/Mojo/docs/site/manual/images/parameters/parameter-inference.png)

*Gambar 1. Inferensi parameter*

Sekilas compiler tampak menginferensi parameter compile-time dari nilai runtime, padahal ia menginferensinya dari *tipe* argumen yang diketahui secara statis.

> **Kegagalan inferensi:** Jika gagal, compiler melaporkan error, biasanya "failed to infer parameter". Kadang pesan ini muncul padahal masalahnya ketidakcocokan tipe. Menuliskan parameter secara eksplisit sering memunculkan error yang benar.

Mojo juga bisa menginferensi parameter struct dari argumen initializer atau static method:

> Lihat Example, Kode 27.

Parameter juga bisa diinferensi dari tipe berparameter yang diteruskan:

> Lihat Example, Kode 28.

`Type` tidak perlu ditulis saat membuat `Two`, begitu juga pada `fire()`. Dua instans `One` dengan tipe berbeda tidak bisa dipakai. Di C++ ini dikenal sebagai *Class Template Argument Deduction* (CTAD).

**Deklarasi parameter**

Parameter punya opsi serupa argumen: opsional dengan nilai bawaan, keyword-only, dan variadik. Selain itu ada *parameter infer-only* untuk menyatakan ketergantungan antar tipe berparameter.

<a id="opsional"></a>

**Parameter opsional dan keyword**

Seperti [argumen opsional](https://mojolang.org/docs/reference/function-declarations/#default-values), parameter bisa diberi nilai bawaan, dan bisa dikirim lewat keyword seperti [argumen keyword](https://mojolang.org/docs/manual/tour/functions/#add-argument-defaults-and-pass-values-by-keyword):

> Lihat Example, Kode 29.

Jika fungsi punya nilai bawaan tetapi parameternya juga bisa diinferensi dari argumen, hasil inferensi yang diutamakan:

> Lihat Example, Kode 30.

Hal yang sama berlaku pada struct:

> Lihat Example, Kode 31.

Mojo juga mendukung parameter [posisional-saja dan keyword-saja](https://mojolang.org/docs/reference/function-declarations/#markers).

<a id="variadik"></a>

**Parameter variadik**

Mojo mendukung parameter variadik, mirip [argumen variadik](https://mojolang.org/docs/reference/function-declarations/#variadic-arguments):

> Lihat Example, Kode 32.

Batasannya: nilainya harus homogen (satu tipe), tipenya harus *register-passable*, dan parameter keyword variadik (`**kwparams`) belum didukung.

<a id="infer-only"></a>

**Parameter infer-only**

Signature diproses dari kiri ke kanan, sehingga parameter hanya bisa *bergantung* pada parameter sebelumnya:

> Lihat Example, Kode 33.

Posisi `dtype` dan `value` tidak bisa ditukar. Karena `dtype` wajib, Anda juga tidak bisa melewatinya dan berharap diinferensi:

> Lihat Example, Kode 35.

Parameter infer-only **selalu** diinferensi dari konteks atau ditentukan lewat keyword. Letaknya di **awal** daftar, dipisahkan `//`:

> Lihat Example, Kode 36.

Menjadikan `dtype` infer-only menyelesaikan masalah:

> Lihat Example, Kode 37.

> Lihat Example, Kode 38.

Kadang berguna mengikat parameter infer-only lewat keyword. Misalnya [`Span`](https://mojolang.org/docs/std/collections/span/Span/) diparameterisasi dengan [origin](https://mojolang.org/docs/manual/values/lifetimes/):

> Lihat Example, Kode 40.

`mut` biasanya diinferensi, tetapi mengikatnya lewat keyword memungkinkan Anda mensyaratkan origin mutable:

> Lihat Example, Kode 41.

Jika parameter infer-only tidak bisa diinferensi dan tidak diberikan lewat keyword, kompilasi gagal.

**Ekspresi parameter adalah kode Mojo biasa**

Ekspresi parameter adalah ekspresi kode (misalnya `a+b`) di tempat parameter diharapkan. Ia mendukung operator dan pemanggilan fungsi, dan memakai sistem tipe yang sama dengan program runtime. Karena itu banyak fitur ["dependent type"](https://en.wikipedia.org/wiki/Dependent_type) bisa dipakai, misalnya menggabungkan dua vektor SIMD:

> Lihat Example, Kode 42.

Panjang hasil adalah jumlah panjang masukan, cukup dinyatakan dengan `+`.

**Pemrograman compile-time yang kua**

Anda bisa menulis logika imperatif dengan alur kontrol, bahkan rekursi saat kompilasi. Contoh *tree reduction* yang menjumlahkan semua elemen vektor:

> Lihat Example, Kode 43.

[`comptime if`](https://mojolang.org/docs/manual/metaprogramming/comptime-evaluation/#comptime-if) berjalan saat kompilasi; kondisinya harus ekspresi parameter yang valid, dan hanya cabang aktif yang dikompilasi.

**Nilai `comptime` berparameter**

Ini adalah ekspresi compile-time yang menerima daftar parameter dan mengembalikan konstanta:

> Lihat Example, Kode 45.

Mirip *fungsi khusus compile-time*. Fungsi biasa juga bisa dipanggil saat kompilasi:

> Lihat Example, Kode 46.

Perbedaan utamanya: nilai `comptime` bisa berupa tipe, sedangkan fungsi tidak bisa mengembalikan tipe sebagai nilai.

> Lihat Example, Kode 47.

Karena itu Anda bisa menyatakan tipe baru:

> Lihat Example, Kode 48.

Fiturnya sama dengan struct dan fungsi berparameter: infer-only, keyword-only, opsional, [parameterisasi otomatis](#otomatis), dan lain-lain.

> Lihat Example, Kode 49.

<a id="terikat-sebagian"></a>

**Tipe terikat sebagian dan tak terika**

Tipe yang semua parameternya sudah bernilai disebut *fully-bound* (tipe konkret), dan hanya tipe ini yang bisa diinstansiasi. Namun dalam konteks tertentu tipe bisa *unbound* atau *partially bound*, misalnya untuk membuat alias yang butuh lebih sedikit parameter:

> Lihat Example, Kode 50.

Garis bawah `_` menandakan parameter kedua (`V`) belum terikat dan ditentukan nanti.

Dalam nilai `comptime`, default pada parameter yang belum terikat dipertahankan sampai tipe konkret terbentuk:

> Lihat Example, Kode 51.

> Lihat Example, Kode 52.

Tipe terikat sebagian atau tak terikat juga memungkinkan [parameterisasi otomatis](#otomatis):

> Lihat Example, Kode 53.

Cara menuliskannya:

- Lepas parameter tertentu dengan `_`:

> Lihat Example, Kode 54.

Saat menulis seperti ini, setiap parameter harus diikat atau dilepas secara eksplisit, kecuali bisa diinferensi:

> Lihat Example, Kode 55.

- Lepas sisa parameter di akhir daftar (termasuk keyword) dengan elipsis `...`:

> Lihat Example, Kode 56.

- Gunakan nama polos tanpa kurung siku:

> Lihat Example, Kode 57.

Secara gaya, `SIMD[...]` atau `SIMD[_, _]` lebih disarankan daripada `SIMD` polos karena menunjukkan bahwa itu tipe berparameter.

**Terikat sebagian vs `comptime` berparameter**

> Lihat Example, Kode 58.

Untuk alias sederhana keduanya bisa dipakai. Untuk alias yang rumit, `comptime` berparameter jauh lebih fleksibel.

<a id="otomatis"></a>

**Parameterisasi otomatis**

API dengan banyak parameter menghasilkan signature panjang dan berulang:

> Lihat Example, Kode 59.

Dengan parameterisasi "otomatis", Anda cukup menulis tipe terikat sebagian atau tak terikat:

> Lihat Example, Kode 60.

> Lihat Example, Kode 61.

Mojo memperlakukan parameter yang belum terikat pada `vec` sebagai parameter infer-only milik fungsi, kira-kira setara dengan:

> Lihat Example, Kode 63.

Saat memanggil, Anda harus memberi instans konkret, dan compiler menginferensi nilainya. Tipe terikat sebagian juga bisa dipakai:

> Lihat Example, Kode 64.

Dua perbedaan dengan versi manual:

- Versi manual memberi akses ke parameter lewat nama (`t`, `s`). Pada versi otomatis tidak ada nama, tetapi Anda tetap bisa memakai notasi titik seperti `vec.dtype` dan `vec.length`.
- Versi manual memungkinkan Anda mengirim nilai parameter langsung; pada versi otomatis selalu diinferensi.

Parameterisasi otomatis juga bisa dipakai di daftar parameter fungsi, struct, dan `comptime` berparameter.

**Contoh penggunaan**
**Pada parameter**

> Lihat Example, Kode 65.

> Lihat Example, Kode 66.

**Dengan ekspresi tipe**

Notasi titik (`arg.param`) juga bisa dipakai di dalam signature, misalnya untuk dua vektor SIMD bertipe dan berukuran sama:

> Lihat Example, Kode 67.

> Lihat Example, Kode 68.

`type_of(x)` adalah ekspresi ajaib untuk menyamakan tipe argumen, lebih ringkas daripada menulis `SIMD[v1.dtype, v1.length]`.

**Dengan tipe terikat sebagian**

Misalkan struct `Fudge` dengan tiga parameter:

> Lihat Example, Kode 70.

Fungsi yang hanya mengikat satu parameter:

> Lihat Example, Kode 71.

`sugar` terikat ke 5, sedangkan `cream` dan `chocolate` menjadi parameter implisit fungsi `eat`, kira-kira setara dengan:

> Lihat Example, Kode 72.

> Lihat Example, Kode 73.

Nilai `sugar` selain 5 gagal dikompilasi:

> Lihat Example, Kode 74.

Anda juga bisa melepas parameter satu per satu dengan `_`:

> Lihat Example, Kode 75.

Bisa juga lewat keyword, atau dicampur dengan posisional:

> Lihat Example, Kode 76.

Kedua versi `devour()` bekerja dengan pemanggilan berikut:

> Lihat Example, Kode 77.

**Menegaskan kesamaan tipe berparameter dengan `rebind()`**

Mojo tidak menginstansiasi fungsi di parser seperti C++, sehingga kadang tidak bisa memastikan dua tipe berparameter itu sama. Ini umum pada pola *static dispatch*. Kode berikut tidak bisa dikompilasi:

> Lihat Example, Kode 79.

> Lihat Example, Kode 80.

Parser memeriksa tipe fungsi tanpa instansiasi, sehingga tipe `x` masih `SIMD[f32, nelts]` walaupun ada kondisi statis. Solusinya [`rebind()`](https://mojolang.org/docs/std/builtin/rebind/rebind/), yang menyisipkan assertion compile-time bahwa tipe masukan dan hasil sama setelah elaborasi:

> Lihat Example, Kode 81.

Compiler tetap memeriksa kecocokan tipe, hanya lebih belakangan.

- **Gunakan** `rebind()` jika Anda tahu dua tipe parametrik akan identik setelah elaborasi.
- **Jangan** gunakan untuk mengonversi antar tipe data sembarang.

`rebind()` mengembalikan referensi. Jika perlu mengalihkan nilai atau menyimpannya ke variabel, gunakan [`rebind_var()`](https://mojolang.org/docs/std/builtin/rebind/rebind_var/).

## Attribute
| Atribut | Nilai |
|---|---|
| Sumber asli | [Mojo Manual – Parameterization](https://mojolang.org/docs/manual/parameters/) |
| Penerbit | Modular |
| Lisensi | Apache 2.0 with LLVM Exceptions |
| Bahasa dokumen | Indonesia (terjemahan) |
| Bahasa pemrograman | Mojo |
| Contoh tambahan | Bukan dari dokumentasi asli |

## Example
**Example 1: Parameter nilai**
**Contoh utama (Kode 1)**
```mojo
def multiplier[factor: Int](x: Int) -> Int:
  return x * factor

def main():
  comptime times_ten = multiplier[10]
  var x10 = times_ten(3)
```

**Contoh utama (Kode 2)**
```mojo
struct MyList[T: AnyType]:
  # ... type-parameterized

struct FixedBuffer[size: Int]:
  # ... value-parameterized
```

**code snippet 1**
```mojo
def tambah[n: Int](x: Int) -> Int:
  return x + n

def main():
  print(tambah[5](1))
```

Output:

```output
6
```

**code snippet 2**
```mojo
def pangkat[n: Int](x: Int) -> Int:
  return x ** n

def main():
  print(pangkat[3](2))
```

Output:

```output
8
```

**code snippet 3**
```mojo
def salam[sapa: String](nama: String):
  print(sapa, nama)

def main():
  salam["Halo"]("Ani")
```

Output:

```output
Halo Ani
```

**code snippet 4**
```mojo
def skala[f: Float64](x: Float64) -> Float64:
  return x * f

def main():
  print(skala[1.5](4.0))
```

Output:

```output
6.0
```
**code snippet 5**
```mojo
def pilih[naik: Bool](x: Int) -> Int:
  comptime if naik:
  return x + 1
  else:
  return x - 1

def main():
  print(pilih[False](10))
```

Output:

```output
9
```

**Example 2: Fungsi berparameter**
**Contoh utama (Kode 3)**
```mojo
def repeat[count: Int](msg: String):
  comptime for i in range(count):
  print(msg)
```

**Contoh utama (Kode 4)**
```mojo
repeat[3]("Hello")
```

**Contoh utama (Kode 5)**
```output
Hello
Hello
Hello
```

**Contoh utama (Kode 6)**
```mojo
def repeat_3(msg: String):
  print(msg)
  print(msg)
  print(msg)
```

**code snippet 1**
```mojo
def ulang[n: Int](s: String):
  comptime for _ in range(n):
  print(s)

def main():
  ulang[2]("hai")
```

Output:

```output
hai
hai
```

**code snippet 2**
```mojo
def hitung_mundur[n: Int]():
  comptime for i in range(n, 0, -1):
  print(i)

def main():
  hitung_mundur[3]()
```

Output:

```output
3
2
1
```

**code snippet 3**
```mojo
def kuadrat[n: Int]():
  comptime for i in range(n):
  print(i * i)

def main():
  kuadrat[3]()
```

Output:

```output
0
1
4
```

**code snippet 4**
**Overload berdasarkan parameter**
```mojo
def info[n: Int]():
  print("angka", n)

def info[s: String]():
  print("teks", s)

def main():
  info[7]()
```

Output:

```output
angka 7
```

**code snippet 5**
```mojo
def info[n: Int]():
  print("angka", n)

def info[s: String]():
  print("teks", s)

def main():
  info["tujuh"]()
```

Output:

```output
teks tujuh
```

**Example 3: Penanda parameter**
**Contoh utama (Kode 7)**
```mojo
def my_sort[
  # infer-only parameters
  dtype: DType,
  width: SIMDLength,
  //,
  # positional-only parameter
  values: SIMD[dtype, width],
  /,
  # positional-or-keyword parameter
  compare: def(Scalar[dtype], Scalar[dtype]) thin -> Int,
  *,
  # keyword-only parameter
  reverse: Bool = False,
]() -> SIMD[dtype, width]:
```

**code snippet 1**
**Posisional-saja dengan /**
```mojo
def a[x: Int, /]():
  print(x)

def main():
  a[1]()
```

Output:

```output
1
```

**code snippet 2**
**Keyword-saja dengan ***
```mojo
def b[*, x: Int]():
  print(x)

def main():
  b[x=2]()
```

Output:

```output
2
```

**code snippet 3**
**Nilai bawaan**
```mojo
def c[x: Int, *, balik: Bool = False]():
  print(x, balik)

def main():
  c[3, balik=True]()
```

Output:

```output
3 True
```

**code snippet 4**
**Infer-only dengan //**
```mojo
def d[n: Int, //](v: Array[Int, n]):
  print(n)

def main():
  d(Array[Int, 4](fill=0))
```

Output:

```output
4
```

**code snippet 5**
**Gabungan //, /, dan ***
```mojo
def e[dt: DType, //, v: Scalar[dt], /, ulang: Int = 1, *, label: String = "v"]():
  for _ in range(ulang):
  print(label, v)

def main():
  e[Float32(2.5), 2, label="nilai"]()
```

Output:

```output
nilai 2.5
nilai 2.5
```

**Example 4: Tipe dan nilai**
**Contoh utama (Kode 8)**
```mojo
def repeat[
  MsgType: Writable, // infer-only
  count: Int
](msg: MsgType):
  comptime for _ in range(count):
  print(msg)

def main():
  repeat[2](42) # prints 42 on two lines
```

**code snippet 1**
```mojo
def cetak[T: Writable, //, n: Int](x: T):
  comptime for _ in range(n):
  print(x)

def main():
  cetak[n=2](42)
```

Output:

```output
42
42
```

**code snippet 2**
```mojo
def pasangan[T: Writable, //](a: T, b: T):
  print(a, b)

def main():
  pasangan("a", "b")
```

Output:

```output
a b
```

**code snippet 3**
```mojo
def sama[T: Equatable, //](a: T, b: T) -> Bool:
  return a == b

def main():
  print(sama(1, 1))
```

Output:

```output
True
```

**code snippet 4**
```mojo
def maks[T: Comparable & Copyable, //](a: T, b: T) -> T:
  return a.copy() if a > b else b.copy()

def main():
  print(maks(3, 9))
```

Output:

```output
9
```

**code snippet 5**
```mojo
def isi[T: Copyable & Deinitable, //, n: Int](x: T) -> List[T]:
  var l = List[T]()
  for _ in range(n):
  l.append(x.copy())
  return l^

def main():
  print(len(isi[n=4]("x")))
```

Output:

```output
4
```

**Example 5: Struct berparameter**
**Contoh utama (Kode 9)**
```mojo
from std.memory.alloc import alloc, dealloc, ThinAllocation, Layout

struct ParameterizedArray[T: Copyable & Deinitable](
  Writable where conforms_to(T, Writable)
):
  var _data: ThinAllocation[Self.T]
  var _size: Int

  def __init__(out self, var *elements: Self.T):
  self._size = len(elements)
  self._data = alloc[Self.T]({length = self._size}).into_thin()
  var ptr = self._data.unsafe_ptr()
  for i in range(self._size):
  ptr.unsafe_offset(i).unsafe_write(elements[i].copy())

  def __init__(out self, *, count: Int, value: Self.T):
  self._size = count
  self._data = alloc[Self.T]({length = count}).into_thin()
  var ptr = self._data.unsafe_ptr()
  for i in range(self._size):
  ptr.unsafe_offset(i).unsafe_write(copy=value)

  def __deinit__(deinit self):
  var ptr = self._data.unsafe_ptr()
  for i in range(self._size):
  ptr.unsafe_offset(i).unsafe_deinit_pointee()
  dealloc(self._data^.unsafe_with_layout({length = self._size}))

  def __getitem__(self, i: Int) raises -> ref[self] Self.T:
  if i < self._size:
  return (
  self._data.unsafe_ptr()
  .unsafe_origin_cast[origin_of(self)]()
  .unsafe_offset(i)[]
  )
  else:
  raise Error("Out of bounds")

  def write_to(
  self, mut writer: Some[Writer]
  ) where conforms_to(Self.T, Writable):
  writer.write("[")
  var ptr = self._data.unsafe_ptr()
  for i in range(self._size):
  writer.write(ptr.unsafe_offset(i)[])
  if i < self._size - 1:
  writer.write(", ")
  writer.write("]")
```

**Contoh utama (Kode 10)**
```mojo
var array = ParameterizedArray(1, 2, 3)
print(array)
```

**Contoh utama (Kode 11)**
```output
[1, 2, 3]
```

**Contoh utama (Kode 12)**
```mojo
struct ParameterizedArray[ElementType: Copyable & Deinitable]:
  ...

  @staticmethod
  def splat(count: Int, value: Self.T) -> Self:
  # Create a new array with count instances of the given value
  return Self(count=count, value=value)
```

**Contoh utama (Kode 13)**
```mojo
var float_array = ParameterizedArray[Float64].splat(8, 0)
```

**code snippet 1**
```mojo
@fieldwise_init
struct Kotak[T: Copyable & Deinitable]:
  var isi: Self.T

def main():
  print(Kotak(5).isi)
```

Output:

```output
5
```

**code snippet 2**
```mojo
@fieldwise_init
struct Pasangan[A: Copyable & Deinitable, B: Copyable & Deinitable]:
  var a: Self.A
  var b: Self.B

def main():
  print(Pasangan(1, "dua").b)
```

Output:

```output
dua
```

**code snippet 3**
```mojo
struct Tumpukan[T: Copyable & Deinitable]:
  var data: List[Self.T]

  def __init__(out self):
  self.data = []

  def dorong(mut self, x: Self.T):
  self.data.append(x.copy())

def main():
  var t = Tumpukan[Int]()
  t.dorong(1)
  print(len(t.data))
```

Output:

```output
1
```

**code snippet 4**
```mojo
struct Penghitung[langkah: Int]:
  var n: Int

  def __init__(out self):
  self.n = 0

  def maju(mut self):
  self.n += Self.langkah

def main():
  var p = Penghitung[5]()
  p.maju()
  print(p.n)
```

Output:

```output
5
```

**code snippet 5**
**Static factory memakai Self**

```mojo
@fieldwise_init
struct Nilai[T: Copyable & Deinitable]:
  var v: Self.T

  @staticmethod
  def buat(v: Self.T) -> Self:
  return Self(v.copy())

def main():
  print(Nilai[Float64].buat(8).v)
```

Output:

```output
8.0
```

**Example 6: Anggota `comptime`**
**Contoh utama (Kode 14)**
```mojo
def on_type():
  print(SIMD[DType.float32, 2].length) # prints 2
```

**Contoh utama (Kode 15)**
```mojo
def on_instance():
  var x = SIMD[DType.int32, 2](4, 8)
  print(x.dtype) # prints int32
```

**Contoh utama (Kode 16)**
```mojo
struct Circle[radius: Float64]:
  comptime pi = 3.14159265359
  comptime circumference = 2 * Self.pi * Self.radius
```

**Contoh utama (Kode 17)**
```mojo
@fieldwise_init
struct Sentiment(Equatable, ImplicitlyCopyable):
  var _value: Int

  comptime NEGATIVE = Sentiment(0)
  comptime NEUTRAL = Sentiment(1)
  comptime POSITIVE = Sentiment(2)

  def __eq__(self, other: Self) -> Bool:
  return self._value == other._value

  def __ne__(self, other: Self) -> Bool:
  return not (self == other)

def is_happy(s: Sentiment):
  if s == Sentiment.POSITIVE:
  print("Yes. 😀")
  else:
  print("No. ☹️")
```

**Contoh utama (Kode 18)**
```mojo
@fieldwise_init
struct _ListIter[
  mut: Bool,
  //,
  T: Copyable,
  origin: Origin[mut],
](ImplicitlyCopyable, Iterable, Iterator):

  comptime Element = Self.T # Required by the Iterator trait

  var index: Int
  var src: Pointer[List[Self.Element], Self.origin]

  # ... implementation omitted

struct List[T: Copyable](
  Boolable, Copyable, Defaultable, Iterable, Sized
):
  comptime IteratorType[
  iterable_mut: Bool, //, iterable_origin: Origin[iterable_mut]
  ]: Iterator = _ListIter[Self.T, iterable_origin]

  # ... code omitted

  def __iter__(ref self) -> Self.IteratorType[origin_of(self)]:
  return {0, Pointer(to=self)}

  # ... code omitted
```

**code snippet 1**
**Parameter diakses lewat tipe**

```mojo
struct Grid[w: Int, h: Int]:
  # 2. Nilai turunan sebagai comptime member
  comptime luas = Self.w * Self.h

def main():
  print(Grid[3, 4].w)
```

Output:

```output
3
```

**code snippet 2**
**Nilai turunan sebagai comptime member**

```mojo
struct Grid[w: Int, h: Int]:
  # 2. Nilai turunan sebagai comptime member
  comptime luas = Self.w * Self.h

def main():
  print(Grid[3, 4].luas)
```

Output:

```output
12
```

**code snippet 3**
**Konstanta khusus tipe**
```mojo
struct Batas:
  comptime MAKS = 100

def main():
  print(Batas.MAKS)
```

Output:

```output
100
```

**code snippet 4**
**comptime member sebagai enumerasi**
```mojo
@fieldwise_init
struct Arah(Equatable, ImplicitlyCopyable):
  var v: Int
  comptime UTARA = Arah(0)
  comptime SELATAN = Arah(1)

def main():
  print(Arah.UTARA == Arah.SELATAN)
```

Output:

```output
False
```

**code snippet 5**
**comptime member sebagai tipe terkai**

```mojo
struct Wadah[T: AnyType]:
  comptime Isi = Self.T

def main():
  var x: Wadah[Int].Isi = 5
  print(x)
```

Output:

```output
5
```

**Method berparameter**

**Contoh utama (Kode 19)**
```mojo
var m = SIMD[DType.int32, 4](1, 3, 5, 7)
var n = m.slice[2]()
print(n) # prints [1, 3]
```

**code snippet 1**

```mojo
struct Alat:
  var dasar: Int

  def __init__(out self):
  self.dasar = 10

  # 1
  def tambah[n: Int](self) -> Int:
  return self.dasar + n
  # 2
  def kali[n: Int](self) -> Int:
  return self.dasar * n
  # 3
  def ulang[n: Int](self):
  comptime for _ in range(n):
  print(self.dasar)
  # 4. Static method berparameter
  @staticmethod
  def dua_kali[n: Int]() -> Int:
  return n * 2

def main():
  var a = Alat()
  print(a.tambah[5]())
```

Output:

```output
15
```

**code snippet 2**
```mojo
struct Alat:
  var dasar: Int

  def __init__(out self):
  self.dasar = 10

  # 1
  def tambah[n: Int](self) -> Int:
  return self.dasar + n
  # 2
  def kali[n: Int](self) -> Int:
  return self.dasar * n
  # 3
  def ulang[n: Int](self):
  comptime for _ in range(n):
  print(self.dasar)
  # 4. Static method berparameter
  @staticmethod
  def dua_kali[n: Int]() -> Int:
  return n * 2

def main():
  var a = Alat()
  print(a.kali[3]())
```

Output:

```output
30
```

**code snippet 3**
```mojo
struct Alat:
  var dasar: Int

  def __init__(out self):
  self.dasar = 10

  # 1
  def tambah[n: Int](self) -> Int:
  return self.dasar + n
  # 2
  def kali[n: Int](self) -> Int:
  return self.dasar * n
  # 3
  def ulang[n: Int](self):
  comptime for _ in range(n):
  print(self.dasar)
  # 4. Static method berparameter
  @staticmethod
  def dua_kali[n: Int]() -> Int:
  return n * 2

def main():
  var a = Alat()
  a.ulang[2]()
```

Output:

```output
10
10
```

**code snippet 4**
**Static method berparameter**

```mojo
struct Alat:
  var dasar: Int

  def __init__(out self):
  self.dasar = 10

  # 1
  def tambah[n: Int](self) -> Int:
  return self.dasar + n
  # 2
  def kali[n: Int](self) -> Int:
  return self.dasar * n
  # 3
  def ulang[n: Int](self):
  comptime for _ in range(n):
  print(self.dasar)
  # 4. Static method berparameter
  @staticmethod
  def dua_kali[n: Int]() -> Int:
  return n * 2

def main():
  print(Alat.dua_kali[21]())
```

Output:

```output
42
```

**code snippet 5**
**Method slice milik SIMD**

```mojo
def main():
  var v = SIMD[DType.int32, 4](1, 2, 3, 4)
  print(v.slice[2]())
```

Output:

```output
[1, 2]
```

**Example 7: SIMD**
**Contoh utama (Kode 20)**
```mojo
struct SIMD[dtype: DType, length: Int]:
  var value: … # Some low-level MLIR stuff here

  # Create a new SIMD from a number of scalars
  def __init__(out self, *elems: SIMD[Self.dtype, 1]): ...

  # Fill a SIMD with a duplicated scalar value.
  @staticmethod
  def splat(x: SIMD[Self.dtype, 1]) -> SIMD[Self.dtype, Self.length]: ...

  # Cast the elements of the SIMD to a different elt type.
  def cast[target: DType](self) -> SIMD[target, Self.length]: ...

  # Many standard operators are supported.
  def __add__(self, rhs: Self) -> Self: ...
```

**Contoh utama (Kode 21)**
```mojo
var vector = SIMD[DType.int16, 4](1, 2, 3, 4)
vector = vector * vector
for i in range(4):
  print(vector[i], end=" ")
```

**Contoh utama (Kode 22)**
```output
1 4 9 16
```

**code snippet 1**

**Operasi per elemen**

```mojo
def main():
  var a = SIMD[DType.int32, 4](1, 2, 3, 4)
  print(a * a)
```

Output:

```output
[1, 4, 9, 16]
```

**code snippet 2**

**Menyebar satu nilai**

```mojo
def main():
  print(SIMD[DType.float32, 4](2.5))
```

Output:

```output
[2.5, 2.5, 2.5, 2.5]
```

**code snippet 3**

**Konversi tipe elemen**

```mojo
def main():
  var a = SIMD[DType.int32, 4](1, 2, 3, 4)
  print(a.cast[DType.float64]())
```

Output:

```output
[1.0, 2.0, 3.0, 4.0]
```

**code snippet 4**

**Akar kuadra**

```mojo
from std.math import sqrt

def main():
  print(sqrt(SIMD[DType.float32, 2](9, 16)))
```

Output:

```output
[3.0, 4.0]
```

**code snippet 5**

**Fungsi generik atas dtype dan lebar**

```mojo
def jumlah[dt: DType, n: SIMDLength, //](v: SIMD[dt, n]) -> Scalar[dt]:
  var total = Scalar[dt](0)
  for i in range(n):
  total += v[i]
  return total

def main():
  var a = SIMD[DType.int32, 4](1, 2, 3, 4)
  print(jumlah(a))
```

Output:

```output
10
```

**Example 8: Inferensi parameter**
**Contoh utama (Kode 23)**
```mojo
# Make a vector of 4 floats.
var small_vec = SIMD[DType.float32, 4](1.0, 2.0, 3.0, 4.0)

# Make a big vector containing 1.0 in float16 format.
var big_vec = SIMD[DType.float16, 32](1.0)

# Do some math and convert the elements to float32.
var bigger_vec = (big_vec + big_vec).cast[DType.float32]()
```

**Contoh utama (Kode 24)**
```mojo
from std.math import sqrt

def rsqrt[dt: DType](x: Scalar[dt]) -> Scalar[dt]:
  return 1 / sqrt(x)

def main():
  var v = Scalar[DType.float16](42)
  print(rsqrt(v))
```

**Contoh utama (Kode 25)**
```output
0.154296875
```

**Contoh utama (Kode 26)**
```mojo
var v = Scalar[DType.float16](42)
print(rsqrt(v))
```

**Contoh utama (Kode 27)**
```mojo
struct One[Type: Writable & Copyable & Deinitable]:
  var value: Self.Type

  def __init__(out self, value: Self.Type):
  self.value = value.copy()

def use_one():
  var s1 = One(123) # equivalent to One[Int](123)
  var s2 = One("Hello") # equivalent to One[String]("Hello")
```

**Contoh utama (Kode 28)**
```mojo
struct Two[Type: Writable & Copyable & Deinitable]:
  var val1: Self.Type
  var val2: Self.Type

  def __init__(out self, one: One[Self.Type], another: One[Self.Type]):
  self.val1 = one.value.copy()
  self.val2 = another.value.copy()
  print(String(self.val1), String(self.val2))

  @staticmethod
  def fire(thing1: One[Self.Type], thing2: One[Self.Type]):
  print("🔥", String(thing1.value), String(thing2.value))

def use_two() raises:
  var s3 = Two(One("infer"), One("me")) # prints: infer me
  Two.fire(One(1), One(2)) # prints: 🔥 1 2
  # Two.fire(One("mixed"), One(0))
  # Error: parameter inferred to two different values
```

**code snippet 1**

**Inferensi ukuran**

```mojo
def tampil[n: Int, //](v: Array[Int, n]):
  print("panjang", n)

def main():
  tampil(Array[Int, 3](fill=0))
```

Output:

```output
panjang 3
```

**code snippet 2**

**Inferensi dtype**

```mojo
def lebar[dt: DType, //](x: Scalar[dt]):
  print(dt)

def main():
  lebar(Float32(1))
```

Output:

```output
float32
```

**code snippet 3**

**Inferensi parameter struct dari argumen**

```mojo
@fieldwise_init
struct Satu[T: Writable & Copyable & Deinitable]:
  var v: Self.T

def main():
  var a = Satu(123)
  print(a.v)
```

Output:

```output
123
```

**code snippet 4**

**Dari String**

```mojo
@fieldwise_init
struct Satu[T: Writable & Copyable & Deinitable]:
  var v: Self.T

def main():
  var b = Satu(String("halo"))
  print(b.v)
```

Output:

```output
halo
```

**code snippet 5**

**Dari tipe berparameter yang diteruskan**

```mojo
@fieldwise_init
struct Satu[T: Writable & Copyable & Deinitable]:
  var v: Self.T

def buka[T: Writable & Copyable & Deinitable, //](s: Satu[T]):
  print(s.v)

def main():
  var a = Satu(123)
  buka(a)
```

Output:

```output
123
```

**Parameter opsional**

**Kode dari dokumentasi**

**Contoh utama (Kode 29)**
```mojo
def speak[a: Int = 3, msg: String = "woof"]():
  print(msg, a)

def use_defaults():
  speak() # prints 'woof 3'
  speak[5]() # prints 'woof 5'
  speak[7, "meow"]() # prints 'meow 7'
  speak[msg="baaa"]() # prints 'baaa 3'
```

**Contoh utama (Kode 30)**
```mojo
@fieldwise_init
struct Bar[v: Int]:
  pass

def speak[a: Int = 3, msg: String = "woof"](bar: Bar[a]):
  print(msg, a)

def use_inferred():
  speak(Bar[9]()) # prints 'woof 9'
```

**Contoh utama (Kode 31)**
```mojo
struct KwParamStruct[greeting: String = "Hello", name: String = "🔥mojo🔥"]:
  def __init__(out self):
  print(Self.greeting, Self.name)

def use_kw_params():
  var a = KwParamStruct[]() # prints 'Hello 🔥mojo🔥'
  var b = KwParamStruct[name="World"]() # prints 'Hello World'
  var c = KwParamStruct[greeting="Hola"]() # prints 'Hola 🔥mojo🔥'
```

**code snippet 1**

```mojo
def pesan[n: Int = 1, teks: String = "hai"]():
  print(teks, n)

def main():
  pesan()
```

Output:

```output
hai 1
```

**code snippet 2**

```mojo
def pesan[n: Int = 1, teks: String = "hai"]():
  print(teks, n)

def main():
  pesan[teks="halo"]()
```

Output:

```output
halo 1
```

**code snippet 3**

**Nilai hasil inferensi mengalahkan defaul**

```mojo
@fieldwise_init
struct Tag[v: Int]:
  pass

def baca[v: Int = 5](t: Tag[v]):
  print(v)

def main():
  baca(Tag[9]())
```

Output:

```output
9
```

**code snippet 4**

```mojo
struct Server[port: Int = 80, host: String = "localhost"]:
  def __init__(out self):
  print(Self.host, Self.port)

def main():
  _ = Server[port=8080]()
```

Output:

```output
localhost 8080
```

**code snippet 5**

**Semua defaul**

```mojo
struct Server[port: Int = 80, host: String = "localhost"]:
  def __init__(out self):
  print(Self.host, Self.port)

def main():
  _ = Server[]()
```

Output:

```output
localhost 80
```

**Example 9: Parameter variadik**
**Contoh utama (Kode 32)**
```mojo
struct MyTensor[*dimensions: Int]:
  pass
```

**code snippet 1**

```mojo
def jumlah[*n: Int]() -> Int:
  var t = 0
  comptime for i in range(len(n)):
  t += n[i]
  return t

def main():
  print(jumlah[1, 2, 3]())
```

Output:

```output
6
```

**code snippet 2**

```mojo
def banyak[*n: Int]() -> Int:
  return len(n)

def main():
  print(banyak[4, 5]())
```

Output:

```output
2
```

**code snippet 3**

```mojo
def cetak[*n: Int]():
  comptime for i in range(len(n)):
  print(n[i])

def main():
  cetak[7, 8]()
```

Output:

```output
7
8
```

**code snippet 4**

```mojo
def pertama[*n: Int]() -> Int:
  return n[0]

def main():
  print(pertama[9, 1]())
```

Output:

```output
9
```

**code snippet 5**

**Struct dengan parameter variadik**

```mojo
struct Bentuk[*d: Int]:
  def __init__(out self):
  pass

def main():
  _ = Bentuk[2, 3, 4]()
  print("ok")
```

Output:

```output
ok
```

**Example 10: Parameter infer-only**
**Contoh utama (Kode 33)**
```mojo
def dependent_type[dtype: DType, value: Scalar[dtype]]():
  print("Value: ", value)
  print("Value is floating-point: ", dtype.is_floating_point())

dependent_type[DType.float64, Float64(2.2)]()
```

**Contoh utama (Kode 34)**
```output
Value: 2.2000000000000002
Value is floating-point: True
```

**Contoh utama (Kode 35)**
```mojo
dependent_type[Float64(2.2)]() # Error!
```

**Contoh utama (Kode 36)**
```mojo
def example[T: Copyable, //, list: List[T]]()
```

**Contoh utama (Kode 37)**
```mojo
def dependent_type[dtype: DType, //, value: Scalar[dtype]]():
  print("Value: ", value)
  print("Value is floating-point: ", dtype.is_floating_point())
```

**Contoh utama (Kode 38)**
```mojo
dependent_type[Float64(2.2)]()
```

**Contoh utama (Kode 39)**
```output
Value: 2.2000000000000002
Value is floating-point: True
```

**Contoh utama (Kode 40)**
```mojo
struct Span[mut: Bool, //, T: Copyable, origin: Origin[mut]]:
  # ... implementation omitted
```

**Contoh utama (Kode 41)**
```mojo
def mutate_span(span: Span[mut=True, Byte, _]):
  for i in range(0, len(span), 2):
  if i + 1 < len(span):
  span.swap_elements(i, i + 1)
```

**code snippet 1**
```mojo
def a[dt: DType, //, v: Scalar[dt]]():
  print(dt, v)

def main():
  a[Float64(2.5)]()
```

Output:

```output
float64 2.5
```

**code snippet 2**
```mojo
def b[T: ImplicitlyCopyable & Writable & Deinitable, //, x: T]():
  print(x)

def main():
  b[7]()
```

Output:

```output
7
```

**code snippet 3**
```mojo
def c[n: Int, //, v: Array[Int, n]]():
  print(n)

def main():
  c[Array[Int, 2](fill=0)]()
```

Output:

```output
2
```

**code snippet 4**

```mojo
def d[n: SIMDLength, //](x: SIMD[DType.int32, n]):
  print(len(x))

def main():
  d(SIMD[DType.int32, 2](1, 2))
```

Output:

```output
2
```

**code snippet 5**

**Mengikat infer-only lewat keyword**

```mojo
def e(s: Span[mut=True, Int, _]):
  s[0] = 100

def main():
  var l: List[Int] = [1, 2]
  e(Span(l))
  print(l[0])
```

Output:

```output
100
```

**Example 11: Ekspresi parameter**
**Contoh utama (Kode 42)**
```mojo
def concat[
  dtype: DType, ls_size: Int, rh_size: Int, //
](lhs: SIMD[dtype, ls_size], rhs: SIMD[dtype, rh_size]) -> SIMD[
  dtype, ls_size + rh_size
]:
  var result = SIMD[dtype, ls_size + rh_size]()

  comptime for i in range(ls_size):
  result[i] = lhs[i]

  comptime for j in range(rh_size):
  result[ls_size + j] = rhs[j]
  return result
```

**Contoh utama (Kode 43)**
```mojo
def slice[
  dtype: DType, size: Int, //
](x: SIMD[dtype, size], offset: Int) -> SIMD[dtype, size // 2]:
  comptime new_size = size // 2
  var result = SIMD[dtype, new_size]()
  for i in range(new_size):
  result[i] = Scalar[dtype](x[i + offset])
  return result

def reduce_add(x: SIMD) -> Int:
  comptime if x.length == 1:
  return Int(x[0])
  elif x.length == 2:
  return Int(x[0]) + Int(x[1])

  # Extract the top/bottom halves, add them, sum the elements.
  comptime half_size = x.length // 2
  var lhs = slice(x, 0)
  var rhs = slice(x, half_size)
  return reduce_add(lhs + rhs)

def main():
  var x = SIMD[DType.int, 4](1, 2, 3, 4)
  print(x)
  print("Elements sum:", reduce_add(x))
```

**Contoh utama (Kode 44)**
```output
[1, 2, 3, 4]
Elements sum: 10
```

**code snippet 1**

**Penjumlahan ukuran pada tipe kembalian**

```mojo
def gandakan[n: SIMDLength, //](v: SIMD[DType.int32, n]) -> SIMD[DType.int32, n * 2]:
  var r = SIMD[DType.int32, n * 2]()
  comptime for i in range(n):
  r[i] = v[i]
  r[n + i] = v[i]
  return r

def main():
  print(gandakan(SIMD[DType.int32, 2](1, 2)))
```

Output:

```output
[1, 2, 1, 2]
```

**code snippet 2**

**Pemanggilan fungsi sebagai parameter**

```mojo
def dua_pangkat(n: Int) -> Int:
  return 1 << n

def main():
  print(SIMD[DType.int32, dua_pangkat(2)](5))
```

Output:

```output
[5, 5, 5, 5]
```

**code snippet 3**

**Rekursi saat kompilasi**

```mojo
def faktorial[n: Int]() -> Int:
  comptime if n <= 1:
  return 1
  else:
  return n * faktorial[n - 1]()

def main():
  print(faktorial[5]())
```

Output:

```output
120
```

**code snippet 4**

```mojo
def fibonacci[n: Int]() -> Int:
  comptime if n < 2:
  return n
  else:
  return fibonacci[n - 1]() + fibonacci[n - 2]()

def main():
  print(fibonacci[10]())
```

Output:

```output
55
```

**code snippet 5**

```mojo
def jumlah_sampai[n: Int]() -> Int:
  comptime if n == 0:
  return 0
  else:
  return n + jumlah_sampai[n - 1]()

def main():
  print(jumlah_sampai[4]())
```

Output:

```output
10
```

**Example 12: `comptime` berparameter**
**Contoh utama (Kode 45)**
```mojo
comptime AddOne[a: Int] : Int = a + 1

comptime nine = AddOne[8]
```

**Contoh utama (Kode 46)**
```mojo
def add_one(a: Int) -> Int:
  return a + 1

comptime ten = add_one(9)
```

**Contoh utama (Kode 47)**
```mojo
# Does not work—-dynamic type values not permitted
def int_type() -> AnyType:
  return Int

# Works
comptime IntType = Int
```

**Contoh utama (Kode 48)**
```mojo
comptime TwoOfAKind[dt: DType] = SIMD[dt, 2]
var twoFloats = TwoOfAKind[DType.float32](1.0, 2.0)

comptime StringKeyDict[ValueType: Copyable & Deinitable] = Dict[
  String, ValueType
]
var b: StringKeyDict[UInt8] = {"answer": 42}
```

**Contoh utama (Kode 49)**
```mojo
comptime Floats[size: Int, half_width: Bool = False] = SIMD[
  (DType.float16 if half_width else DType.float32), size
]
var floats = Floats[2](6.0, 8.0)
var half_floats = Floats[2, True](10.0, 12.0)
```

**code snippet 1**
```mojo
comptime Kuadrat[a: Int]: Int = a * a

def main():
  print(Kuadrat[6])
```

Output:

```output
36
```

**code snippet 2**
```mojo
comptime Genap[a: Int]: Bool = a % 2 == 0

def main():
  print(Genap[3])
```

Output:

```output
False
```

**code snippet 3**

```mojo
comptime Empat[dt: DType] = SIMD[dt, 4]

def main():
  print(Empat[DType.int8](1))
```

Output:

```output
[1, 1, 1, 1]
```

**code snippet 4**

```mojo
comptime KamusInt[V: Copyable & Deinitable] = Dict[Int, V]

def main():
  var k: KamusInt[String] = {1: "satu"}
  print(k)
```

Output:

```output
{1: satu}
```

**code snippet 5**

**Dengan parameter opsional**

```mojo
comptime Vektor[n: Int, pendek: Bool = False] = SIMD[
  (DType.int16 if pendek else DType.int32), n
]

def main():
  print(Vektor[2, True](7, 8))
```

Output:

```output
[7, 8]
```

**Example 13: Tipe terikat sebagian**
**Contoh utama (Kode 50)**
```mojo
comptime StringKeyDict = Dict[String, _]
var b: StringKeyDict[UInt8] = {"answer": 42}
```

**Contoh utama (Kode 51)**
```mojo
@fieldwise_init
struct HasDefault[x: Int, y: Int = 0]:
  pass

comptime UseDefault = HasDefault[10]
```

**Contoh utama (Kode 52)**
```mojo
var instance1 = UseDefault() # instance of HasDefault[10, 0]
```

**Contoh utama (Kode 53)**
```mojo
# standard declaration--explicit parameter declarations
def take_simd[dtype: DType, size: Int](value: SIMD[dtype, size]): pass

# automatically parameterized declaration
def take_floats(value: SIMD[_, _]): pass
```

**Contoh utama (Kode 54)**
```mojo
comptime StringKeyDict = Dict[String, _]

def take_floats(floats: SIMD[DType.float32, _]): pass
```

**Contoh utama (Kode 55)**
```mojo
comptime Bad = Dict[String] # error: 'Dict' failed to infer parameter 'V'
```

**Contoh utama (Kode 56)**
```mojo
comptime PartiallyBound = SomeComplicatedType[String, ...]
comptime Unbound = SomeComplicatedType[...]

def take_simd(v: SIMD[...]): pass
```

**Contoh utama (Kode 57)**
```mojo
comptime SomeAlias = SomeComplicatedType

def take_simd2(v: SIMD): pass
```

**Contoh utama (Kode 58)**
```mojo
# partially-bound type
comptime StringKeyDict = Dict[String, _]
# parameterized comptime value
comptime StringKeyDict[V] = Dict[String, V]
```

**code snippet 1**

**Underscore melepas satu parameter**

```mojo
comptime KamusTeks = Dict[String, _]

def main() raises:
  var k: KamusTeks[Int] = {"a": 1}
  print(k["a"])
```

Output:

```output
1
```

**code snippet 2**

**Default dipertahankan**

```mojo
@fieldwise_init
struct P[x: Int, y: Int = 0, z: Int = 1](Writable):
  pass

comptime P5 = P[5]

def main() raises:
  _ = P5()
  print("P5")
```

Output:

```output
P5
```

**code snippet 3**

**Elipsis melepas sisanya**

```mojo
@fieldwise_init
struct P[x: Int, y: Int = 0, z: Int = 1](Writable):
  pass

comptime P7 = P[7, ...]

def main() raises:
  _ = P7[2]()
  print("P7")
```

Output:

```output
P7
```

**code snippet 4**

**Tipe tak terikat dengan nama polos**

```mojo
@fieldwise_init
struct P[x: Int, y: Int = 0, z: Int = 1](Writable):
  pass

comptime Bebas = P

def main() raises:
  _ = Bebas[1, 2, 3]()
  print("Bebas")
```

Output:

```output
Bebas
```

**code snippet 5**
**Terikat sebagian pada argumen**

```mojo
def lebar_int(v: SIMD[DType.int32, _]):
  print(len(v))

def main() raises:
  lebar_int(SIMD[DType.int32, 4](0))
```

Output:

```output
4
```

**Example 14: Parameterisasi otomatis**
**Kode dari dokumentasi**

**Contoh utama (Kode 59)**
```mojo
def take_simd[dtype: DType, size: Int, //](vec: SIMD[dtype, size]):
  pass
```

**Contoh utama (Kode 60)**
```mojo
def take_simd(vec: SIMD[...]):
  print(vec.dtype)
  print(vec.length)
```

**Contoh utama (Kode 61)**
```mojo
var v = SIMD[DType.float64, 4](1.0, 2.0, 3.0, 4.0)
take_simd(v)
```

**Contoh utama (Kode 62)**
```output
float64
4
```

**Contoh utama (Kode 63)**
```mojo
def take_simd[t: DType, s: Int, //](vec: SIMD[t, s]):
  print(t)
  print(s)
```

**Contoh utama (Kode 64)**
```mojo
def take_floats(floats: SIMD[DType.float32, _]): pass
```

**Contoh utama (Kode 65)**
```mojo
def simd_param[value: SIMD[...]]():
  pass

# Equivalent to:
def simd_param[dtype: DType, size: Int, //, value: SIMD[dtype, size]]():
  pass
```

**Contoh utama (Kode 66)**
```mojo
comptime SomeComptime[s: SIMD[...]] = SomeStruct[s]

# Equivalent to:
comptime SomeComptime2[dtype: DType, size: Int, //, S: SIMD[dtype, size]] = SomeStruct[S]
```

**Contoh utama (Kode 67)**
```mojo
def interleave(v1: SIMD[...], v2: type_of(v1)) -> SIMD[v1.dtype, v1.length * 2]:
  var result = SIMD[v1.dtype, v1.length * 2]()

  comptime for i in range(v1.length):
  result[i * 2] = v1[i]
  result[i * 2 + 1] = v2[i]
  return result
```

**Contoh utama (Kode 68)**
```mojo
var a = SIMD[DType.int16, 4](1, 2, 3, 4)
var b = SIMD[DType.int16, 4](0, 0, 0, 0)
var c = interleave(a, b)
print(c)
```

**Contoh utama (Kode 69)**
```output
[1, 0, 2, 0, 3, 0, 4, 0]
```

**code snippet 1**

```mojo
def info(v: SIMD[...]):
  print(v.dtype, len(v))

def main():
  info(SIMD[DType.int8, 2](1, 2))
```

Output:

```output
int8 2
```

**code snippet 2**

```mojo
def float32(v: SIMD[DType.float32, _]):
  print(v)

def main():
  float32(SIMD[DType.float32, 2](1.5, 2.5))
```

Output:

```output
[1.5, 2.5]
```

**code snippet 3**

```mojo
def ukuran(a: Array[Int, _]):
  print(len(a))

def main():
  ukuran(Array[Int, 5](fill=0))
```

Output:

```output
5
```

**code snippet 4**

**Parameter otomatis di daftar parameter**

```mojo
def tetap[v: SIMD[...]]():
  print(v)

def main():
  tetap[SIMD[DType.int32, 2](3, 4)]()
```

Output:

```output
[3, 4]
```

**code snippet 5**

**type_of untuk menyamakan tipe**

```mojo
def tambah(a: SIMD[...], b: type_of(a)) -> type_of(a):
  return a + b

def main():
  print(tambah(SIMD[DType.int32, 2](1, 2), SIMD[DType.int32, 2](3, 4)))
```

Output:

```output
[4, 6]
```

**Example 15: Mengikat sebagian argumen**
**Contoh utama (Kode 70)**
```mojo
@fieldwise_init
struct Fudge[sugar: Int, cream: Int, chocolate: Int = 7](Writable):
  pass
```

**Contoh utama (Kode 71)**
```mojo
def eat(f: Fudge[5, ...]):
  print("Ate", f)
```

**Contoh utama (Kode 72)**
```mojo
def eat[cr: Int, ch: Int, //](f: Fudge[5, cr, ch]):
  print("Ate", String(f))
```

**Contoh utama (Kode 73)**
```mojo
eat(Fudge[5, 5, 7]()) # Ate Fudge (5,5,7)
eat(Fudge[5, 8, 9]()) # Ate Fudge (5,8,9)
```

**Contoh utama (Kode 74)**
```mojo
eat(Fudge[12, 5, 7]())
# This fails because `eat()` expects `Fudge[5, 5, 7]`, but this value is
# `Fudge[12, 5, 7]`.
```

**Contoh utama (Kode 75)**
```mojo
def devour(f: Fudge[_, 6, _]):
  print("Devoured", String(f))
```

**Contoh utama (Kode 76)**
```mojo
def devour(f: Fudge[_, chocolate=_, cream=6]):
  print("Devoured", String(f))
```

**Contoh utama (Kode 77)**
```mojo
devour(Fudge[3, 6, 9]())
devour(Fudge[4, 6, 8]())
```

**Contoh utama (Kode 78)**
```output
Devoured Fudge (3,6,9)
Devoured Fudge (4,6,8)
```

**code snippet 1**

**Parameter pertama terika**

```mojo
@fieldwise_init
struct R[a: Int, b: Int, c: Int = 7]:
  pass

def satu(r: R[5, ...]):
  print(r.b, r.c)

def main():
  satu(R[5, 1]())
```

Output:

```output
1 7
```

**code snippet 2**

**Parameter tengah terika**

```mojo
@fieldwise_init
struct R[a: Int, b: Int, c: Int = 7]:
  pass

def dua(r: R[_, 6, _]):
  print(r.a, r.c)

def main():
  dua(R[3, 6, 9]())
```

Output:

```output
3 9
```

**code snippet 3**

**Dengan keyword**

```mojo
@fieldwise_init
struct R[a: Int, b: Int, c: Int = 7]:
  pass

def tiga(r: R[_, c=_, b=6]):
  print(r.a, r.c)

def main():
  tiga(R[4, 6, 8]())
```

Output:

```output
4 8
```

**code snippet 4**

**Parameter terakhir terika**

```mojo
@fieldwise_init
struct R[a: Int, b: Int, c: Int = 7]:
  pass

def empat(r: R[_, _, 9]):
  print(r.a, r.b)

def main():
  empat(R[1, 2, 9]())
```

Output:

```output
1 2
```

**code snippet 5**

**Semua bebas**

```mojo
@fieldwise_init
struct R[a: Int, b: Int, c: Int = 7]:
  pass

def lima(r: R[...]):
  print(r.a, r.b, r.c)

def main():
  lima(R[1, 2, 3]())
```

Output:

```output
1 2 3
```

**Example 16: `rebind()`**
**Contoh utama (Kode 79)**
```mojo
def take_simd8(x: SIMD[DType.float32, 8]):
  pass

def parameterized_simd[nelts: Int](x: SIMD[DType.float32, nelts]):
  comptime if nelts == 8:
  take_simd8(x)
```

**Contoh utama (Kode 80)**
```plaintext
error: invalid call to 'take_simd8': argument #0 cannot be converted from
'SIMD[f32, nelts]' to 'SIMD[f32, 8]'
  take_simd8(x)
  ~~~~~~~~~~^~~
```

**Contoh utama (Kode 81)**
```mojo
def take_simd8(x: SIMD[DType.float32, 8]):
  pass

def parameterized_simd[nelts: Int](x: SIMD[DType.float32, nelts]):
  comptime if nelts == 8:
  take_simd8(rebind[SIMD[DType.float32, 8]](x))
```

**code snippet 1**

```mojo
def butuh4(x: SIMD[DType.int32, 4]):
  print("4:", x)

def a[n: SIMDLength](x: SIMD[DType.int32, n]):
  comptime if n == 4:
  butuh4(rebind[SIMD[DType.int32, 4]](x))

def main():
  a(SIMD[DType.int32, 4](1))
```

Output:

```output
4: [1, 1, 1, 1]
```

**code snippet 2**

```mojo
def butuh2(x: SIMD[DType.float32, 2]):
  print("2:", x)

def b[n: SIMDLength](x: SIMD[DType.float32, n]):
  comptime if n == 2:
  butuh2(rebind[SIMD[DType.float32, 2]](x))

def main():
  b(SIMD[DType.float32, 2](2))
```

Output:

```output
2: [2.0, 2.0]
```

**code snippet 3**

```mojo
def butuh4(x: SIMD[DType.int32, 4]):
  print("4:", x)

def butuh_array(a: Array[Int, 3]):
  print("array:", a[0])

def a[n: SIMDLength](x: SIMD[DType.int32, n]):
  comptime if n == 4:
  butuh4(rebind[SIMD[DType.int32, 4]](x))

def c[n: Int](x: Array[Int, n]):
  comptime if n == 3:
  butuh_array(rebind[Array[Int, 3]](x))

def main():
  c(Array[Int, 3](fill=3))
```

Output:

```output
array: 3
```

**code snippet 4**

**Berdasarkan dtype**

```mojo
def butuh4(x: SIMD[DType.int32, 4]):
  print("4:", x)

def d[dt: DType](x: SIMD[dt, 4]):
  comptime if dt == DType.int32:
  butuh4(rebind[SIMD[DType.int32, 4]](x))

def main():
  d(SIMD[DType.int32, 4](4))
```

Output:

```output
4: [4, 4, 4, 4]
```

**code snippet 5**

**rebind_var untuk menyimpan ke variabel**

```mojo
def e[n: SIMDLength](x: SIMD[DType.int32, n]):
  comptime if n == 4:
  var y = rebind_var[SIMD[DType.int32, 4]](x)
  print("salinan:", y)

def main():
  e(SIMD[DType.int32, 4](5))
```

Output:

```output
salinan: [5, 5, 5, 5]
```

## Security and Privacy
Tidak ada dampak khusus

## Technical Summary  
| Penanda | Arti |
|---|---|
| `//` | Parameter sebelumnya infer-only |
| `/` | Parameter sebelumnya hanya posisional |
| `*` | Parameter berikutnya hanya keyword |
| `*Nama` | Parameter variadik |
| `=` | Nilai bawaan |

## Spesifications
- Parameter ditulis dalam `[]`, argumen dalam `()`.
- Compiler membuat versi konkret untuk setiap nilai parameter unik.

## Compability
| Atribut | Keterangan |
|:---|:---|
| Technology / Platform | Linux (Bare Metal / VM). |
| Compability & Support Notes | Full support for Mojo debugging, crash traces, and error traces from the error site to `main()`. Requires `libncurses6` (`libncurses.so.6`). |

## Reference
    Modular. (n.d.). Parameterization. Mojo Manual. https://mojolang.org/docs/manual/parameters/  
