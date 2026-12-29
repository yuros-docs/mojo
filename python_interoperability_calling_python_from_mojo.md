# TUGAS: Python Interoperability — Calling Python from Mojo

---
date: 2026-12-24T09:00:00+07:00
title: "Python interoperability – Calling Python from Mojo"
group: "Mojo"
sorts: 576
terms: "programing"
owner: "Lulu Sholihatul Hayya"
description: "Terjemahan dokumentasi resmi Mojo untuk topik Python interoperability – Calling Python from Mojo beserta 5 contoh implementasi."
---
---

## 1. Pendahuluan

Mojo memungkinkan Anda menggunakan pustaka Python yang sudah ada tanpa perlu menulis ulang. Kode Python tetap dijalankan di interpreter CPython standar sesuai lingkungan Python bawaan Anda (Mojo tidak menyertakan interpreter CPython sendiri). Selain memanggil fungsi, Mojo juga dapat membaca dan memodifikasi array NumPy secara langsung di memori.

---

## 2. Contoh: Memplot dengan Matplotlib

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

* **`copy_to_numpy_array()`**: Menyalin data `List` Mojo ke array NumPy (`ndarray`) baru yang berdekatan di memori.
* **`from_numpy_array()`**: Memberikan Mojo *view* memori (`Span`) ke array NumPy yang sudah ada tanpa menyalin data.

---

## 3. Batas Tanggung Jawab Mojo & Python

| Sisi | Komponen |
| :--- | :--- |
| **Mojo** | Kode Mojo Anda dan paket `std.python` |
| **Python** | Interpreter CPython serta paket impor (NumPy, Matplotlib) dari lingkungan Anda |

> **Peringatan Penting:**
> * Compiler Mojo tidak memeriksa kode Python; salah ketik atribut baru gagal saat *runtime*.
> * `mojo build` tidak membundel Python atau paketnya ke dalam *executable*.

---

## 4. Mengimpor Modul Python & Lokal

* Gunakan `Python.import_module("nama_modul")` untuk mendapatkan `PythonObject`.
* Modul yang diimpor disimpan dalam *cache* oleh Python sehingga tidak dijalankan ulang.
* Fungsi *built-in* diakses melalui `Python.import_module("builtins")`.
* Untuk modul lokal di folder lain, gunakan `Python.add_to_path("tools/python")`.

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

---

## 5. `Python.evaluate()` & `PythonObject`

`Python.evaluate()` mengeksekusi kode sumber Python dalam bentuk string. Dengan `file=True` dan `name=...`, string diperlakukan sebagai modul:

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

* Tipe dasar Mojo (`Bool`, angka, string) dikonversi implisit ke `PythonObject`.
* Menyalin `PythonObject` hanya menyalin referensi ke objek yang sama. Gunakan `builtins.list(sizes)` untuk salinan list baru (dangkal), bukan `sizes.copy()`.

---

## 6. Berbagi Memori dengan NumPy (`from_numpy_array`)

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

* Array NumPy harus 1D, *contiguous*, bertipe numerik lebar tetap, dan `DType` cocok.
* Jaga agar array tetap hidup dan tidak di-*resize* selama `Span` masih digunakan.

---

## 7. Performa & Penanganan Error

* **Overhead:** Setiap operasi pada `PythonObject` memanggil interpreter Python. Pindahkan data secara massal (copy atau share seluruh array), lalu proses di sisi masing-masing.
* **Exception:** Kesalahan Python menjadi objek `Error` di Mojo yang bisa ditangkap dengan `try` / `except`. Pesan error tetap dipertahankan, namun tipe exception aslinya (misalnya `KeyError`) tidak ikut dibawa.

---

## 8. Kesimpulan

[Tuliskan ringkasan atau kesimpulan pribadi Anda di sini berdasarkan hasil percobaan di lingkungan lokal.]