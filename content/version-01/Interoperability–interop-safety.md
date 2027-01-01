---
date: 2026-12-30T14:50:00+07:00
title: Interoperability - Interop Safety
description: Panduan keamanan interoperabilitas di Mojo, mencakup pemeriksaan kompilator vs tanggung jawab pengembang, origin, dan kompatibilitas lintas platform.
group: Interoperability
sorts: 10
terms:
  - where
  - comptime assert
  - constraints
  - elaboration
  - canonicalization
owner: hisyammm-coder
---

# Keamanan Interop (Interop Safety)

## General

Meskipun Mojo mampu memvalidasi tipe data, mutabilitas, serta masa hidup (*lifetime*) di dalam kodenya sendiri, Mojo tidak dapat memantau perilaku di dalam fungsi yang ditulis dengan bahasa lain. Pada antarmuka fungsi asing (*foreign function interface* / FFI), Mojo sepenuhnya mempercayai deklarasi antarmuka yang Anda buat. Akibatnya, deklarasi yang keliru tetap bisa lulus kompilasi namun memicu hasil yang salah atau *crash* saat dijalankan.

Kondisi ini menempatkan Anda sebagai pemeriksa tipe utama dengan menjadikan *header* serta dokumentasi API *library* sebagai kontrak resmi. Ada tiga prinsip utama yang wajib dijaga:
- **Selaraskan tipe *library*:** Gunakan alias `std.ffi` agar cocok dengan ABI C di platform target, karena ketidakcocokan tipe dapat menimbulkan nilai keliru tanpa *error* kompilasi.
- **Bebaskan memori dengan *allocator* asalnya:** Panggil *deallocator* milik *library* yang mengalokasikan memori (seperti `free()`), serta pastikan memori Mojo tetap hidup selama masih dipakai kode asing meski pemanggilan fungsi telah selesai.
- **Jangan mengandalkan *exception*:** Kesalahan deklarasi FFI berpotensi menimbulkan *undefined behavior*, termasuk hasil yang tampak seolah benar. Pengujian yang lulus tidak otomatis menjamin keamanan sebuah deklarasi.

### Interoperabilitas Khusus Python
Berbeda dengan panggilan ABI C mentah, objek Python membawa metadata tipe saat *runtime*. Dengan begitu, interoperabilitas Python menyediakan lapisan pemeriksaan tambahan—misalnya *checked downcast* akan melempar *error* saat tipe tidak cocok, dan *exception* Python diteruskan ke Mojo sebagai `Error` yang bisa ditangkap. Meski demikian, konversi nilai dan penggunaan *pointer* ke data yang dikelola Python tetap menuntut kehati-hatian.

### Pemeriksaan yang Dilakukan Mojo
Mojo tetap menjaga operasi dan *lifetime* yang berada dalam jangkauannya. Fitur yang melewati sebagian jaminan keselamatan selalu ditandai awalan `unsafe_`—seperti `unsafe_ptr()`, `unsafe_bitcast()`, `unsafe_offset()`, dan `String(unsafe_from_utf8_ptr=)`—di mana Anda mengambil alih tanggung jawab keamanannya.

Melalui mekanisme *origin*, Mojo mengikat masa hidup *pointer* ke pemiliknya (contohnya `line.as_c_string_span()` terikat ke `line`) dan menjaga *library* tetap terbuka selama *callable* dari `OwnedDLHandle.get_function()` masih dipakai. Namun, *origin* tidak bisa melarang Anda menetapkan ulang variabel `lib` (yang akan menutup *library* lama) maupun mengawasi *pointer* yang disimpan kode asing untuk digunakan nanti.

---

## Attribute

Tabel berikut merangkum pembagian kesalahan FFI yang **dapat ditangkap kompilator/runtime** versus yang **wajib dicegah sendiri oleh pengembang**:

| Kategori Pemeriksaan | Status | API Terkait | Penjelasan |
| :--- | :--- | :--- | :--- |
| **Tanda tangan ABI C bertentangan** | Ditangkap saat *build* | `external_call()` | Mendeklarasikan simbol yang sama (mis. `strchr`) dua kali dengan ABI C yang tidak kompatibel akan gagal di-*build*. Tidak berlaku bagi `get_function()` karena melakukan *cast* saat *runtime*. |
| **Argumen `String` mentah** | Ditangkap saat *build* | `external_call()` | Mengirim `String` Mojo ditolak; gunakan `as_c_string_span()`. `StaticString`/irisan *string* serta `OwnedDLHandle` tidak memeriksa ini. |
| **Tipe kembalian `RegisterPassable`** | Ditangkap saat *build* | `external_call()` | `return_type` wajib memenuhi *trait* `RegisterPassable`. |
| **`raises` pada `abi(.c)`** | Ditangkap saat *build* | `@export` | Fungsi `abi(.c)` dilarang memakai `raises`; kembalikan kegagalan sebagai nilai. `@export` tanpa `abi(.c)` hanya memberi peringatan. |
| **Library/simbol hilang** | Ditangkap saat *runtime* | `OwnedDLHandle`, `get_function[]()` | Melempar *error* yang dapat ditangkap (berbeda dengan `OwnedDLHandle.call[]()` dan `borrow()` yang langsung *abort*). |
| **Kegagalan modul/tipe Python** | Ditangkap saat *runtime* | `Python.import_module()`, `PythonObject(alloc=...)` | Melempar `Error` jika modul tidak ditemukan atau tipe belum didaftarkan dengan `add_type()`. |
| **Lebar & tipe argumen/kembalian** | Tidak tertangkap | `external_call()`, `OwnedDLHandle` | Tipe kembalian yang lebih sempit akan memotong bit (*truncated*), dan salah tipe argumen pada `get_function()` memicu *undefined behavior*. |
| **Variadic tanpa `num_fixed_args`** | Tidak tertangkap | `external_call()` | Tanpa `num_fixed_args`, ABI *variadic* (seperti `open()`/`snprintf()`) salah di Apple arm64. Gunakan `external_call()` karena `OwnedDLHandle` tidak mendukungnya. |
| **Pencampuran *allocator*** | Tidak tertangkap | `unsafe_free()`, `free()` | Membebaskan memori `malloc()` dengan `unsafe_free()` atau memori Mojo dengan `free()` dapat merusak *heap* atau *crash*. |
| **Buffer tanpa terminator nul** | Tidak tertangkap | `Pointer[c_char]`, `CStringSpan` | *Buffer* tanpa nol penutup membuat C membaca melewati batas memori. |
| **Callback & Export tidak valid** | Tidak tertangkap | `@export`, `abi(.c)` | *Callback* harus *thin lambda* ber-`abi(.c)`. Fungsi `@export` harus memakai tipe C, nama pengenal C valid, dan memanggil `initialize_runtime()` jika memakai *worker thread*. |

---

## Example

Berikut adalah 5 contoh kode pemeriksaan ketersediaan *library*, simbol, *origin* *handle*, serta validasi *string* C pada halaman dokumentasi ini:

### 1. Menangani Library Opsional yang Mungkin Tidak Tersedia (`OwnedDLHandle`)
```mojo
from std.ffi import OwnedDLHandle
from std.sys.info import platform_map

comptime LIBCURL = platform_map[
    "libcurl", linux="libcurl.so.4", macos="libcurl.dylib"
]()

def main():
    try:
        var lib = OwnedDLHandle(LIBCURL)
        # gunakan fitur opsional
    except:
        # fallback
        pass
```

### 2. Menguji Ketersediaan Simbol Khusus Platform dengan `check_symbol()` (`exp10`)
```mojo
from std.ffi import OwnedDLHandle, c_double
from std.sys.info import platform_map

comptime LIBM = platform_map[
    "libm", linux="libm.so.6", macos="libm.dylib"
]()

def main() raises:
    var lib = OwnedDLHandle(LIBM)
    if lib.check_symbol("exp10"):
        var exp10 = lib.get_function[c_double]("exp10")
        print(exp10(c_double(2.0)))  # 100.0 di Linux
    else:
        print("exp10 not found in libm")
```

### 3. Mengikat Origin Pointer ke Handle Library (`ImmOrigin`)
```mojo
from std.ffi import OwnedDLHandle, c_char
from std.memory import ImmOrigin, Pointer

def main() raises:
    var lib = OwnedDLHandle("libexample.so")
    comptime lib_origin = ImmOrigin(origin_of(lib))
    var get_version = lib.get_function[Pointer[c_char, lib_origin]]("version")
    var version_ptr = get_version()
    _ = version_ptr
```

### 4. Konversi Aman ke `CStringSpan` dari `String`
```mojo
from std.ffi import CStringSpan

def main() raises:
    var line = String("hello ffi")
    var c_span: CStringSpan = line.as_c_string_span()
    _ = c_span
```

### 5. Inisialisasi Runtime Mojo pada Fungsi `@export` Ber-Worker Thread
```mojo
from std.ffi import c_int
from std.runtime import initialize_runtime

@export("run_worker")
def run_worker(n: c_int) abi(.c) -> c_int:
    initialize_runtime()
    return n
```

---

## Security and Privacy

- **Bahaya Memori & Undefined Behavior:** Salah mencocokkan lebar tipe kembalian (seperti menaruh `char*` ke `c_int`), mencampur `unsafe_free()` dengan `free()`, atau memakai *pointer* tanpa terminator nul dapat memicu pemotongan alamat (*truncation*), kerusakan *heap*, *out-of-bounds read*, hingga *crash*.
- **Pengelolaan Umur Pointer dari Library:** Jika fungsi C mengembalikan *pointer* ke dalam *library* miliknya, ikat masa hidupnya ke *handle* dengan `comptime lib_origin = ImmOrigin(origin_of(lib))`. Memakai `ImmStaticOrigin` akan menyebabkan pembacaan memori yang telah dibebaskan begitu *handle* menutup *library*.
- **Keamanan Penetapan Ulang Handle:** Jangan menetapkan ulang variabel `lib` selama *callable* atau *pointer* yang meminjam darinya masih aktif, karena hal itu langsung menutup *library* lama.

---

## Technical Summary

- Baik `external_call()` maupun `OwnedDLHandle` tidak memverifikasi *signature* fungsi C terhadap definisi aslinya.
- Fungsi `abi(.c)` yang diekspor dengan `@export` harus menginisialisasi *runtime* melalui `initialize_runtime()` bila memanfaatkan *worker thread* Mojo (seperti eksekusi paralel atau `parallelism_level()`), karena *host* asing tidak menjalankan *startup* Mojo.
- Membuat `CStringSpan` dari `Span[Byte]` atau `StringSpan` memeriksa keberadaan terminator nul dan melempar *error* jika tidak ditemukan, berbeda dengan `CStringSpan(unsafe_from_ptr=)` yang langsung mempercayai *pointer*.

---

## Spesifications

- **Awalan Operasi Tidak Aman:** Seluruh operasi yang melewati sebagian verifikasi kompilator diberi prefiks `unsafe_` (seperti `unsafe_ptr()`, `unsafe_bitcast()`, `unsafe_offset()`).
- **Syarat Export C ABI:** Fungsi `@export` wajib mencantumkan `abi(.c)`, tidak boleh memakai `raises`, hanya memakai tipe kompatibel C, serta memakai *identifier* C yang valid (bukan nama seperti `not-a-c-name`).
- **Larangan Closure Callback:** *Callback* ke kode asing wajib berupa *thin lambda* dengan `abi(.c)`, bukan *capturing lambda*.

---

## Compability

| Aspek Kompatibilitas | Status / Dukungan | Catatan |
| :--- | :--- | :--- |
| **Perbedaan Antar-Platform (Linux vs macOS / ARM64 vs x86-64)** | Bervariasi per ABI | `c_char` *signed* di x86-64/macOS & *unsigned* di Linux arm64; LP64 untuk `c_long`/`c_ulong`; `num_fixed_args` wajib di Apple arm64; ketersediaan simbol (mis. `exp10`) berbeda. |
| **Ekosistem Host Asing** | Didukung (dengan inisialisasi) | Fungsi `@export` untuk C, C++, Rust, dll. wajib memanggil `initialize_runtime()` jika memakai *worker thread*. |

---

## Reference

Modular. (n.d.). *Interop safety*. Mojo Documentation. https://mojolang.org/docs/manual/interop/safety/
````[cite: 6]
