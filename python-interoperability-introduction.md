---
date: 2026-12-24T09:00:00+07:00
title: "Python interoperability – Introduction"
group: "Mojo"
sorts: 576
terms: "programing"
owner: "Lulu Sholihatul Hayya"
description: "Terjemahan dokumentasi resmi Mojo untuk topik Python interoperability – Introduction beserta 5 contoh implementasi."
---

## General

Selain gaya nulisnya mirip Python, Mojo juga dibuat supaya bisa nyambung penuh dan cocok dengan dunia Python. Ada dua cara pakainya:

* **Pakai Python di dalam Mojo (*Calling Python from Mojo*):** Kamu bisa manggil modul Python yang sudah ada ke dalam program Mojo. Ini aman dan cocok banget karena Mojo pakai mesin Python asli (CPython) apa adanya, jadi kamu bisa bikin objek dan jalanin fungsi Python langsung dari Mojo lewat `libpython.dylib` (ditampilkan pada Gambar 1).
* **Pakai Mojo di dalam Python (*Calling Mojo from Python*):** Kamu bisa nambahin bagian Mojo ke kode Python biar lebih ngebut, atau mindahin kode Python ke Mojo pelan-pelan. Karena Mojo harus di-*compile* dulu, Python tidak bisa langsung baca kodenya—kamu harus daftarin dulu fungsi dan tipe data mana yang boleh dipakai (*bindings*), baru setelah itu bisa di-*import* seperti modul biasa (`mojo_module` pada Gambar 1) tanpa perlu *compile* ulang.

> **Gambar 1.** *Gambaran sederhana alur program Mojo yang memanggil Python dan program Python yang memanggil modul Mojo.*

> **Catatan — Persyaratan Python:** Mojo sendiri tidak wajib pakai Python. Tapi kalau kamu mau pakai fitur nyambung Mojo ↔ Python di atas, kamu butuh **Python 3.10–3.14**.

**Bacaan lanjutan terkait:**
* **Calling Python from Mojo:** Cara meng-*import* dan memakai modul Python di Mojo.
* **Calling Mojo from Python:** Cara meng-*import* dan memakai modul Mojo di Python.
* **Python types:** Cara memakai tipe data Python di Mojo dan sebaliknya.

## Attribute

* **Nama:** Lulu Sholihatul Hayya
* **Nomor Absen:** 42
* **Bahasa Pemrograman:** Mojo
* **Nomor Baris / Topik:** 576 — Python interoperability – Introduction
* **Sumber Utama:** `https://mojolang.org/docs/manual/` (indeks: `https://mojolang.org/llms.txt`)
* **Arah Interoperabilitas:** Dua arah (Mojo → Python dan Python → Mojo)
* **Persyaratan Runtime Python:** 3.10–3.14

## Example

### code snipet 1

Visualisasi gelombang sinus dengan menghitung sampel di Mojo lalu meneruskannya ke `matplotlib.pyplot` menggunakan `copy_to_numpy_array`.

```mojo
from std.math import pi, sin
from std.python import Python
from std.python.numpy import copy_to_numpy_array

def main() raises:
    # Mojo computes two cycles of a sine wave.
    comptime count = 200
    var samples = List[Float64](capacity=count)
    for i in range(count):
        samples.append(sin(4 * pi * Float64(i) / Float64(count - 1)))

    # Python plots it.
    var plt = Python.import_module("matplotlib.pyplot")
    var y = copy_to_numpy_array(samples)
    plt.plot(y)
    plt.title("Two cycles of a sine wave")
    plt.savefig("sine.png")
    print("Saved sine.png")
```

### code snipet 2

Mengekspos fungsi `sub` dari Mojo ke Python melalui `PythonModuleBuilder` dan *entry point* C ABI `PyInit_mymath`.

```mojo
from std.python import PythonObject
from std.python.bindings import PythonModuleBuilder
from std.os import abort

@export
def PyInit_mymath() abi("c") -> PythonObject: # Function name must be PyInit_<module_name>
    try:
        var m = PythonModuleBuilder("mymath") # Create a new Python module named "mymath"
        m.def_function[sub]("sub", docstring="Subtract two numbers") # Add the `sub` function to the module with a docstring
        return m.finalize() # Finalize the module and return it to Python
    except e:
        abort(String("Could not create module:", e)) # Can't proceed if we can't create the module

def sub(a: PythonObject, b: PythonObject) raises -> PythonObject:
    return a - b
```

### code snipet 3

Membuat objek *list* Python di Mojo, menambah elemen dengan `.append()`, lalu mengecek tipe *runtime*-nya.

```mojo
var a_list = Python.list()
a_list.append("First element")
a_list.append("Second element")
print(a_list)
print(Python.type(a_list))
```

### code snipet 4

Memanfaatkan modul standar `difflib` untuk membandingkan dua daftar dan menghasilkan keluaran HTML.

```mojo
from std.python import Python
var difflib = Python.import_module("difflib")
var list1 = Python.list("One", "Two", "Three", "Four")
var list2 = Python.list("One", "Two", "Three")
var differ = difflib.HtmlDiff() # Get instance of HtmlDiff class.
var diff = differ.make_file(list1, list2)
print(diff)
```

### code snipet 5

Variasi *bindings* yang menekankan konversi eksplisit `Int(py_obj)` dan perulangan komputasi `factorial` (menggunakan gaya sintaks Mojo versi sebelumnya).

```mojo
# mojo_module.mojo
from python import PythonObject
from python.bindings import PythonModuleBuilder
import math
from os import abort
@export
fn PyInit_mojo_module() -> PythonObject:
    try:
        var m = PythonModuleBuilder("mojo_module")
        m.def_function[factorial]("factorial", docstring="Compute n!")
        return m.finalize()
    except e:
        return abort[PythonObject](String("error creating Python Mojo module:", e))
fn factorial(py_obj: PythonObject) raises -> PythonObject:
    # Raises an exception if `py_obj` is not convertible to a Mojo `Int`.
    var n = Int(py_obj)
    var result = 1
    for i in range(1, n + 1):
        result *= i
    return result
```

## Security and Privacy

* **Eksekusi kode pihak ketiga & *supply chain*:** Mengimpor modul Python (`Python.import_module`) menjalankan kode ekosistem Python di dalam proses yang sama; pastikan paket eksternal berasal dari sumber tepercaya.
* **Batas memori & *type confusion* pada *bindings*:** Saat mengekspos fungsi Mojo ke Python (`PythonObject` dan konversi seperti `Int(py_obj)`), validasi tipe dan batas nilai diperlukan untuk mencegah *error* tak tertangani atau *abort* proses.
* **Kebocoran data lewat keluaran/berkas:** Fungsi seperti `HtmlDiff.make_file` atau penyimpanan plot (`savefig`) dapat menulis konten ke sistem berkas; hindari menyertakan data sensitif pada sampel atau *output* yang dibagikan.
* **Keamanan interpreter CPython:** Pembaruan versi Python (dalam rentang 3.10–3.14) tetap perlu diikuti untuk menambal kerentanan *runtime* yang relevan.

## Technical Summary

Interoperabilitas Mojo–Python bekerja melalui dua jalur: (1) pemanggilan CPython tanpa modifikasi sebagai *library* dinamis (`libpython.dylib`) untuk mengimpor modul dan objek Python dari Mojo, dan (2) eksposur *bindings* terkompilasi (`PythonModuleBuilder` serta fungsi inisialisasi `@export` ber-ABI C `PyInit_<module_name>`) agar modul Mojo dapat diimpor langsung oleh Python. Pertukaran data numerik dapat dioptimalkan dengan penyalinan terarah seperti `copy_to_numpy_array`.

## Spesifications

* **Bahasa target:** Mojo (kombinasi sintaks mutakhir `std.*` / `def` pada contoh 1, 2, dan 4 serta gaya lama `python` / `fn` pada contoh 5).
* **Kesesuaian versi Python:** 3.10–3.14 (untuk fitur interoperabilitas).
* **Mekanisme *bindings*:** `PythonModuleBuilder`, `PythonObject`, dan *entry point* `PyInit_<module_name>`.
* **Pustaka contoh:** `std.math`, `std.python`, `std.python.numpy`, `std.os`, `matplotlib.pyplot`, `difflib`.

## Compability

| Teknologi / Komponen | Status Dukungan | Catatan |
| :--- | :--- | :--- |
| CPython (3.10–3.14) | Didukung | Diperlukan untuk fitur nyambung Mojo ↔ Python; Mojo sendiri tidak mewajibkan Python. |
| Modul Python standar (`difflib`) | Didukung | Diimpor melalui `Python.import_module` menggunakan mesin CPython asli tanpa modifikasi. |
| Paket pihak ketiga (`matplotlib`, NumPy) | Didukung | Dapat dipakai bersama utilitas array seperti `copy_to_numpy_array`. |
| Evaluasi langsung kode Mojo di Python | Tidak langsung | Perlu deklarasi *bindings* dan kompilasi modul terlebih dahulu. |

## Reference

- Modular. (n.d.). *Python interoperability*. Mojo Documentation. https://mojolang.org/docs/manual/
- Modular. (n.d.). *Mojo documentation index (llms.txt)*. https://mojolang.org/llms.txt