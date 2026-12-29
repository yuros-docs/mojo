---
date: 2026-12-27 09:00:00 +0700
title: Evaluasi saat Kompilasi 
group: Metaprogramming 
sorts: 31
terms: programming
owner: Nayla Dwi Maharani 
description: Cara Mojo menjalankan kode saat kompilasi dengan comption 
--- 

# General
Untuk memahami metaprogramming di Mojo, Anda perlu memahami cara Mojo menjalankan kode saat kompilasi. Beberapa hal memicunya:

- Menetapkan ekspresi ke nilai `comptime`. Contohnya, pada `comptime SIZE = 1024 // 32`, method `IntLiteral.__floordiv__()` harus dijalankan saat kompilasi.
- Mengevaluasi percabangan atau loop `comptime`. Contohnya, pada `comptime for i in range(4)`, `range(4)` harus dijalankan untuk menghasilkan iterator.
- Memberikan ekspresi ke parameter saat kompilasi. Contohnya, pada `Array[Int, get_array_size()]`, fungsi tersebut dijalankan untuk menentukan parameter `length` yang menjadi bagian dari tipe. Jika hasilnya 32, tipenya `Array[Int, 32]`.
- Beberapa kasus lain yang jarang, semuanya ditandai `comptime`.

Saat compiler menemui pemanggilan fungsi dalam konteks compile-time, ia menjalankan fungsi itu secara terpisah, seolah-olah program kecil tersendiri. Konsepnya mirip evaluasi `constexpr` di C++.

Sebagian besar kode bisa dijalankan saat kompilasi, tetapi Mojo tidak menjalankan kode yang bergantung pada lingkungan eksekusi, misalnya:

- Input/output file.
- Pemanggilan fungsi asing (misalnya ke pustaka eksternal).
- Fungsi yang bisa [memunculkan error](https://mojolang.org/docs/manual/errors/).

Compiler juga tidak bisa menjalankan fungsi di GPU; fungsi compile-time dalam kode GPU dijalankan di CPU.

Saat menjalankan kode, compiler bisa mengalokasikan memori dan membuat tipe yang mengalokasikan memori, seperti string dan koleksi. Dengan beberapa batasan, nilai compile-time bisa diteruskan ke kode runtime, yang disebut [*materialisasi*](https://mojolang.org/docs/manual/metaprogramming/materialization/).

## Nilai `comptime`
Kita sering ingin memberi nama pada nilai compile-time. Jika `var` mendefinisikan nilai runtime, deklarasi `comptime` mendefinisikan konstanta compile-time bernama, misalnya `comptime rows = 512`.

Nilai `comptime` selalu dievaluasi saat kompilasi, sehingga bisa dipakai untuk memaksa fungsi berjalan saat kompilasi, misalnya menghitung konstanta berdasarkan parameter perangkat keras.

Tipe juga sering dijadikan nilai `comptime`. Karena tipe adalah ekspresi compile-time, nilai `comptime` bisa menjadi singkatan (alias tipe atau "typedef") untuk tipe berparameter, misalnya `Float16` untuk `SIMD[DType.float16, 1]`. Alias seperti ini sudah tersedia di [modul `simd`](https://mojolang.org/docs/std/simd/#comptime-values).

Nilai `comptime` juga bisa diparameterisasi untuk menyatakan hubungan yang lebih rumit. Lihat [nilai `comptime` berparameter](https://mojolang.org/docs/manual/parameters/#parameterized-comptime-values).

## Scope saat kompilasi
Seperti variabel `var`, nilai `comptime` mengikuti aturan scope dan bisa dipakai secara lokal di dalam fungsi. Bedanya, nilai `comptime` bisa didefinisikan di tingkat modul, di luar fungsi.

Konstruksi yang membuat scope compile-time baru:

- Fungsi. Badan fungsi membuat scope baru.
- Alur kontrol compile-time. Setiap cabang percabangan punya scope sendiri, begitu juga badan loop `comptime for`.

Sebuah pengenal hanya boleh diberi nilai `comptime` sekali dalam satu scope.

## Alur kontrol saat kompilasi
Alur kontrol compile-time dipakai untuk mengondisikan atau mengulang kode, misalnya:

- Kode khusus platform (CPU vs GPU, Linux vs macOS) tanpa biaya runtime.
- *Unrolling* loop untuk menghilangkan percabangan runtime.
- Menangani tipe data berbeda dalam kode berparameter.

Berbeda dengan alur kontrol runtime, ia dievaluasi sekali saat kompilasi dan menentukan kode apa yang benar-benar dikompilasi.

## Percabangan saat kompilasi (`comptime if`)
Tambahkan `comptime` pada `if` yang kondisinya ekspresi compile-time. Hanya cabang yang aktif yang dikompilasi, sehingga ukuran biner bisa lebih kecil. Contohnya, pada percabangan dengan `has_accelerator()`, jika tidak ada akselerator, kode untuk GPU tidak pernah dipanggil, bahkan tidak dikompilasi.

`comptime if` bisa memiliki cabang `elif` dan `else` seperti `if` biasa.

## *Unrolling* loop saat kompilasi (`comptime for`)
Tambahkan `comptime` pada loop `for` untuk membuat loop yang sepenuhnya di-*unroll* saat kompilasi. Umumnya gunakan hanya untuk badan loop kecil dan jumlah iterasi sedikit.

Urutan loop harus ekspresi compile-time yang valid. Misalnya `range(LIMIT)` valid jika `LIMIT` berupa parameter, nilai `comptime`, atau literal integer.

Compiler mengganti loop dengan salinan badan loop, satu untuk tiap iterasi, dan variabel induksi diganti konstanta. Contohnya, `b[i-1] = a[i] + a[i-1]` dalam `range(1, 5)` menjadi empat penetapan terpisah, dari `b[0]` sampai `b[3]`.

Hasilnya adalah kode mesin tanpa percabangan, tidak seperti `for` biasa yang memeriksa batas di setiap iterasi. Ini penting terutama di GPU untuk menghindari [*thread divergence*](https://max.modular.com/gpu/block-and-warp/#warp-level-synchronization).

`comptime for` di-*unroll* di awal kompilasi, sehingga bisa sangat memperbesar ukuran kode dan waktu kompilasi.

## Cara compiler menjalankan kode
Tiga komponen compiler terlibat:

- **Parser.** Mengurai kode menjadi *intermediate representation* (IR) dan memeriksa tipe.
- **Interpreter.** Menjalankan kode saat kompilasi.
- **Elaborator.** Mengganti parameter compile-time dengan nilai konkret dan menghasilkan versi konkret fungsi dan struct berparameter.

Saat membuat IR, parser juga mengganti ekspresi `comptime` yang sangat sederhana dengan nilainya, disebut *constant folding*; contohnya `2 + 3` menjadi `5`. Fungsi pustaka standar bertanda `@always_inline("builtin")` bisa dilipat. Ekspresi yang tidak bisa dilipat dievaluasi di elaborator.

Ketika elaborator menemui pemanggilan fungsi dalam konteks compile-time, ia memanggil interpreter. Interpreter memeriksa apakah fungsi itu sudah *dielaborasi* menjadi fungsi konkret. Jika belum, fungsi dimasukkan ke antrean kerja elaborator dan interpreter menunggu. Setelah itu interpreter menjalankan fungsi konkret, hampir seperti program kecil tersendiri, lalu mengembalikan hasilnya ke elaborator untuk digabungkan ke IR.

Perlu diingat, saat fungsi diinterpretasi, ia sudah dikonkretkan: percabangan compile-time sudah diproses, serta constraint dan assertion sudah diuji. Ini kadang *tampak* bertentangan dengan urutan kode. Misalnya, jika assertion compile-time gagal, kompilasi gagal sebelum interpreter masuk ke fungsi, sehingga tidak ada bagian fungsi yang dievaluasi, termasuk kode *sebelum* assertion.

# Attribute
| Atribut | Keterangan |
| --- | --- |
| Bahasa | Mojo |
| Topik | Evaluasi saat kompilasi |
| Kata kunci utama | `comptime`, `comptime if`, `comptime for` |
| Tingkat | Menengah |

## Example
### code snipet 1

```mojo
def ukuran() -> Int:
    return 4


def main():
    # 1. Ekspresi pada comptime
    comptime SETENGAH_KB = 1024 // 2
    print(SETENGAH_KB)
    # 2. comptime for
    comptime for i in range(3):
        print(i)
    # 3. Fungsi sebagai parameter tipe
    var a = Array[Int, ukuran()](fill=0)
    print(len(a))
    # 4. comptime if
    comptime if ukuran() > 2:
        print("besar")
    # 5. Sub-ekspresi comptime
    print(comptime (ukuran() * 10))
```

### code snipet 2

```mojo
def hitung_blok() -> Int:
    var total = 0
    for i in range(1, 5):
        total += i
    return total


# 1. Konstanta angka
comptime BARIS = 512
# 2. Hasil fungsi saat kompilasi
comptime BLOK = hitung_blok()
# 3. Alias tipe
comptime Angka = Int
# 4. Alias tipe koleksi
comptime DaftarNama = List[String]
# 5. Alias tipe SIMD
comptime Vektor4 = SIMD[DType.int32, 4]


def main():
    print(BARIS)
    print(BLOK)
    var n: Angka = 7
    print(n)
    var d: DaftarNama = ["Ani"]
    print(d[0])
    print(Vektor4(1, 2, 3, 4))
```

### code snipet 3

```mojo
comptime LEVEL = 1
comptime NAMA = "modul"


# 1. Membaca nilai tingkat modul
def satu():
    print(LEVEL)


# 2. Menimpa di dalam fungsi
def dua():
    comptime LEVEL = 2
    print(LEVEL)


# 3. Cabang comptime if punya scope sendiri
def tiga():
    comptime LEVEL = 3
    comptime if True:
        comptime LEVEL = 30
        print(LEVEL)
    print(LEVEL)


# 4. Badan comptime for punya scope sendiri
def empat():
    comptime for i in range(2):
        comptime KUADRAT = i * i
        print(KUADRAT)


# 5. Nama sama di dua cabang
def lima[flag: Bool]():
    comptime if flag:
        comptime PESAN = "ya"
        print(PESAN)
    else:
        comptime PESAN = "tidak"
        print(PESAN)


def main():
    satu()
    dua()
    tiga()
    empat()
    lima[False]()
    print(NAMA)
```

### code snipet 4

```mojo
from std.sys import has_accelerator
from std.sys.info import CompilationTarget, size_of


comptime DEBUG = False


def cek[n: Int]():
    # 3. elif saat kompilasi
    comptime if n > 0:
        print("positif")
    elif n < 0:
        print("negatif")
    else:
        print("nol")


def tipe[T: AnyType]():
    # 5. Cabang berdasarkan tipe
    comptime if conforms_to(T, Writable):
        print("bisa dicetak")
    else:
        print("tidak bisa dicetak")


def main():
    # 1. Perangkat keras
    comptime if has_accelerator():
        print("ada akselerator")
    else:
        print("CPU saja")
    # 2. Sistem operasi
    comptime if CompilationTarget.is_linux():
        print("Linux")
    else:
        print("bukan Linux")
    cek[-3]()
    # 4. Saklar debug
    comptime if DEBUG:
        print("mode debug")
    else:
        print("mode rilis")
    tipe[Int]()
```

### code snipet 5

```mojo
def main():
    # 1. Menjumlahkan
    var total = 0
    comptime for i in range(4):
        total += i
    print(total)
    # 2. Indeks sebagai parameter
    comptime for i in range(3):
        var a = Array[Int, i + 1](fill=0)
        print(len(a))
    # 3. Langkah 2
    comptime for i in range(0, 6, 2):
        print(i)
    # 4. Batas dari nilai comptime
    comptime N = 3
    var data: List[Int] = [5, 6, 7]
    comptime for i in range(N):
        data[i] *= 2
    print(data[0], data[2])
    # 5. Loop bersarang
    comptime for i in range(2):
        comptime for j in range(2):
            print(i, j)
```

## Security and Privacy
- Kode yang dijalankan saat kompilasi tidak bergantung pada lingkungan eksekusi, sehingga file I/O dan fungsi asing tidak dijalankan.
- Jangan menaruh kata sandi atau API key di nilai `comptime`, karena nilainya dapat ikut tertanam dalam hasil kompilasi.

## Technical Summary
| Fitur | Kegunaan |
| --- | --- |
| `comptime` | Konstanta dan alias tipe |
| `comptime if` | Memilih cabang yang dikompilasi |
| `comptime for` | Membentangkan loop |

## Spesifications

- Fungsi yang bisa memunculkan error tidak dijalankan saat kompilasi.
- Satu pengenal hanya boleh diberi nilai `comptime` sekali dalam satu scope.
- Urutan `comptime for` harus diketahui saat kompilasi.

## Compability

| Teknologi | Kaitan |
| --- | --- |
| C++ | `constexpr` mirip dengan evaluasi compile-time Mojo |
| CPU | Fungsi compile-time dijalankan di sini, termasuk yang ada dalam kode GPU |
| GPU | Tidak bisa menjalankan fungsi compile-time |

## Reference
- [Mojo Manual: Compile-time evaluation](https://mojolang.org/docs/manual/metaprogramming/comptime-evaluation/).
