---
date: 2026-12-24T09:00:00+07:00
title: "Python interoperability – Calling Python from Mojo"
group: "Mojo"
sorts: 576
terms: "programing"
owner: "Lulu Sholihatul Hayya"
description: "Terjemahan dokumentasi resmi Mojo untuk topik Python interoperability – Calling Python from Mojo beserta contoh implementasi."
---

# TUGAS: Python Interoperability — Calling Python from Mojo

## General

Mojo memungkinkan Anda menggunakan pustaka Python yang sudah ada tanpa perlu menulis ulang. Kode Python tetap dijalankan di interpreter CPython standar sesuai lingkungan Python bawaan Anda (Mojo tidak menyertakan interpreter CPython sendiri). Selain memanggil fungsi, Mojo juga dapat membaca dan memodifikasi array NumPy secara langsung di memori.

---

## Attribute

Beberapa API, modul, dan konsep utama dalam interoperabilitas Python di Mojo:

* **`std.python.Python`**: Antarmuka utama untuk berinteraksi dengan interpreter CPython.
  * `Python.import_module("nama_modul")`: Mengimpor modul Python (termasuk `"builtins"`) dan mengembalikannya sebagai `PythonObject`. Modul yang diimpor disimpan dalam *cache* oleh Python sehingga tidak dijalankan ulang.
  * `Python.add_to_path("path")`: Menambahkan direktori lokal ke jalur pencarian modul Python.
  * `Python.evaluate(source, file=True, name="...")`: Mengeksekusi kode sumber Python dalam bentuk string. Dengan `file=True` dan `name=...`, string diperlakukan sebagai modul.
* **`PythonObject`**: Tipe *wrapper* di Mojo yang merepresentasikan objek Python. Tipe dasar Mojo (`Bool`, angka, string) dikonversi secara implisit ke `PythonObject`. Menyalin `PythonObject` hanya menyalin referensi ke objek yang sama; gunakan `builtins.list(sizes)` untuk salinan list baru (dangkal), bukan `sizes.copy()`.
* **`std.python.numpy.copy_to_numpy_array()`**: Menyalin data `List` Mojo ke array NumPy (`ndarray`) baru yang berdekatan di memori.
* **`std.python.numpy.from_numpy_array()`**: Memberikan Mojo *view* memori (`Span`) ke array NumPy yang sudah ada tanpa menyalin data.

---

## Example

### 1. Memplot dengan Matplotlib

Contoh berikut menghitung 200 sampel gelombang sinus di Mojo, lalu menyalinnya ke array NumPy agar dapat diplot dan disimpan oleh Matplotlib sebagai `sine.png`:

```mojo
from std.math import pi, sin
from std.python import Python
from std.python.numpy import copy_to_numpy_array

def main() raises:
    # Hitung dua siklus gelombang sinus di Mojo
    comptime count = 200
    var samples = List[Float64](capacity=count)
    for i in range(count):
        samples.append(sin(4 * pi * Float64(i) / Float64(count - 1)))

    # Plot menggunakan Matplotlib (Python)
    var plt = Python.import_module("matplotlib.pyplot")
    var y = copy_to_numpy_array(samples)
    plt.plot(y)
    plt.title("Two cycles of a sine wave")
    plt.savefig("sine.png")
    print("Saved sine.png")
```

### 2. Mengimpor Modul Lokal Python

Untuk mengimpor file Python lokal yang berada di folder yang sama atau folder lain (menggunakan `Python.add_to_path()`):

```python
# ratios.py
from fractions import Fraction

def aspect_ratio(width, height):
    return str(Fraction(width, height))
```

```mojo
# display.mojo
from std.python import Python

def main() raises:
    var ratios = Python.import_module("ratios")
    print(ratios.aspect_ratio(1920, 1080))  # 16/9
```

### 3. Mengevaluasi Kode Python dengan `Python.evaluate()`

```mojo
from std.python import Python

comptime py_spell = (
    "import difflib\n"
    "\n"
    "def suggest(word, choices):\n"
    "    matches = difflib.get_close_matches(word, choices, n=1)\n"
    "    return matches[0] if matches else None\n"
)

def main() raises:
    var spelling = Python.evaluate(py_spell, file=True, name="spelling")
    print(spelling.suggest("optimze", ["optimal", "optimize", "optimization", "optimum"]))  # optimize
```

### 4. Berbagi Memori dengan NumPy (`from_numpy_array`)

```mojo
from std.python import Python
from std.python.numpy import from_numpy_array

def double(start: Int64) -> Int64:
    return start * 2

def main() raises:
    var np = Python.import_module("numpy")
    var values = np.arange(1, 11, dtype="int64")

    var view = from_numpy_array[.int64](values)
    for ref value in view:
        value = double(value)

    print(values)  # [ 2  4  6  8 10 12 14 16 18 20]
```

---

## Security and Privacy

* **Eksekusi Dinamis**: Penggunaan `Python.evaluate()` mengeksekusi kode sumber Python dalam bentuk string secara langsung di interpreter CPython. Pastikan input yang dieksekusi berasal dari sumber yang tepercaya untuk menghindari risiko injeksi kode.
* **Keamanan Memori**: Saat menggunakan `from_numpy_array()`, pastikan array NumPy tetap hidup dan tidak di-*resize* selama `Span` masih digunakan di Mojo agar tidak terjadi akses memori yang tidak valid.
* **Pemeriksaan Runtime**: Karena compiler Mojo tidak memeriksa kode Python secara statis, validasi tipe dan atribut baru terjadi saat *runtime*, sehingga penanganan error (`try` / `except`) perlu diterapkan dengan baik.

---

## Technical Summary

### Batas Tanggung Jawab Mojo & Python

| Sisi | Komponen |
| :--- | :--- |
| **Mojo** | Kode Mojo Anda dan paket `std.python` |
| **Python** | Interpreter CPython serta paket impor (NumPy, Matplotlib) dari lingkungan Anda |

### Performa & Penanganan Error

* **Overhead:** Setiap operasi pada `PythonObject` memanggil interpreter Python. Untuk performa optimal, pindahkan data secara massal (copy atau share seluruh array), lalu proses di sisi masing-masing.
* **Exception:** Kesalahan Python menjadi objek `Error` di Mojo yang bisa ditangkap dengan `try` / `except`. Pesan error tetap dipertahankan, namun tipe exception aslinya (misalnya `KeyError`) tidak ikut dibawa.

---

## Spesifications

* **Compiler**: Mojo compiler (paket bawaan `std.python` dan `std.python.numpy`).
* **Runtime**: Interpreter CPython standar dari lingkungan Python lokal pengguna.
* **Syarat Array NumPy (`from_numpy_array`)**:
  * Berdimensi 1 (1D).
  * Berdekatan di memori (*contiguous*).
  * Bertipe numerik dengan lebar tetap (*fixed-width numeric type*).
  * `DType` antara NumPy dan Mojo harus cocok.
* **Kompilasi Executable**: Perintah `mojo build` tidak membundel interpreter Python maupun paket-paketnya ke dalam file *executable* hasil kompilasi.

---

## Compability

* Membutuhkan lingkungan Python (CPython) yang sudah terpasang di sistem serta pustaka pihak ketiga terkait (seperti `numpy` dan `matplotlib`) jika digunakan dalam kode.
* Compiler Mojo tidak memeriksa kode Python; kesalahan penulisan nama atribut atau fungsi baru akan terdeteksi saat *runtime*.
* Berbagi memori langsung menggunakan `from_numpy_array()` hanya kompatibel dengan array NumPy 1D *contiguous* dengan tipe data numerik yang sesuai.

---

## Reference

* Dokumentasi Resmi Modular Mojo — *Python interoperability: Calling Python from Mojo*.
* Pustaka Standar Mojo: `std.python` dan `std.python.numpy`.