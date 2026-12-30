---
date: "2026-12-28T09:00:00+07:00"
title: "Python Interoperability – Python Types"
group: "Mojo"
sorts: "Interoperabilitas Python"
terms: "python, mojo, interoperability, pythonobject, types"
owner: "Lulu Sholihatul Haya"
description: "Panduan interoperabilitas tipe data Python di Mojo, mencakup konversi implisit/eksplisit, penggunaan PythonObject, koleksi Python, serta perbandingan nilai dan identitas."
---

# Python Interoperability – Python Types (Tipe Data Python di Mojo)

## General
Saat memanggil metode Python dari dalam Mojo, Mojo perlu melakukan konversi data secara bolak-balik antara objek Python asli dan objek Mojo asli. Sebagian besar konversi ini terjadi secara otomatis (implisit), tetapi ada beberapa kasus yang belum ditangani secara otomatis oleh Mojo. Pada kondisi tersebut, pengembang perlu melakukan konversi secara eksplisit atau memanggil metode tambahan.

### Tipe Mojo di Python
Tipe data primitif Mojo secara implisit dikonversi menjadi objek Python ketika dikirim ke fungsi Python. Saat ini, Mojo mendukung konversi otomatis untuk tipe data bilangan bulat (*integer*), bilangan pecahan (*float*), boolean, dan string.

### Tipe Data Python di Mojo (Objek Pembungkus Mojo)
Saat menggunakan objek Python di dalam kode Mojo, Mojo menambahkan pembungkus (*wrapper*) bernama `PythonObject` di sekitar objek Python tersebut. Objek ini mengekspos sejumlah metode garis bawah ganda (*dunder methods*) umum—seperti `__getitem__()` dan `__getattr__()`—lalu meneruskannya ke objek Python aslinya.

Sebagian besar waktu, objek yang dibungkus ini dapat diperlakukan sama seperti di Python:
- Menggunakan notasi titik (`.`) untuk mengakses atribut dan memanggil metode.
- Menggunakan operator `[]` untuk mengakses elemen di dalam urutan (*sequence*).
- Membuat objek Python secara eksplisit dengan menginisialisasi `PythonObject` menggunakan tipe dasar Mojo.
- Membuat koleksi Python langsung di Mojo melalui metode statis `Python.dict()`, `Python.list()`, dan `Python.tuple()`.
- Membuat tipe Python yang tidak memiliki padanan literal di Mojo menggunakan metode `Python.evaluate()`.

---

## Attribute

| Atribut / Metode | Deskripsi |
| :--- | :--- |
| `PythonObject` | Tipe pembungkus (*wrapper*) dinamis di Mojo untuk menampung dan mengoperasikan objek Python. Mengimplementasikan *trait* `Writable` sehingga dapat langsung dicetak menggunakan `print()`. |
| `Python.dict()` | Metode statis untuk membuat kamus (*dictionary*) Python kosong atau berisi pasangan *key-value*. |
| `Python.list()` | Metode statis untuk membuat daftar (*list*) Python dan menginisialisasinya secara opsional. |
| `Python.tuple()` | Metode statis untuk membuat *tuple* Python yang berisi sekumpulan nilai. |
| `Python.evaluate()` | Metode untuk mengevaluasi ekspresi/kode Python secara langsung, berguna untuk membuat modul sementara atau tipe data tanpa literal Mojo (seperti `set`). |
| `Python.type()` | Metode yang setara dengan fungsi bawaan `type()` di Python untuk memeriksa tipe asli dari sebuah `PythonObject`. |
| `is` | Operator identitas di Mojo yang dapat digunakan untuk membandingkan identitas dan tipe dua objek Python. |

---

## Example

### Example 1: Tipe Data Primitif Mojo di Python (`type_printer`)
Contoh ini membuat modul Python sementara di dalam memori bernama `py_utils` dengan fungsi `type_printer()` untuk memperlihatkan bagaimana nilai Mojo otomatis dikonversi menjadi tipe Python yang sesuai.

```mojo
from std.python import Python

def main() raises:
    var py_module = """
def type_printer(value):
    print(type(value))
"""
    var py_utils = Python.evaluate(py_module, file=True, name="py_utils")

    py_utils.type_printer(4)
    py_utils.type_printer(3.14)
    py_utils.type_printer(True)
    py_utils.type_printer("Mojo")
```

**Output:**
```text
<class 'int'>
<class 'float'>
<class 'bool'>
<class 'str'>
```

---

### Example 2: Membuat Koleksi Python (`dict`, `list`, `tuple`)
Contoh ini menggabungkan pembuatan dan penggunaan koleksi `Python.dict()`, `Python.list()`, serta `Python.tuple()` langsung di dalam Mojo.

```mojo
from std.python import Python

def main() raises:
    # Dictionary
    var py_dict = Python.dict()
    py_dict["item_name"] = "whizbang"
    py_dict["price"] = 11.75
    py_dict["inventory"] = 100
    print(py_dict)

    # List
    var py_list = Python.list("cat", 2, 3.14159, 4)
    var n_list = py_list[2]
    print("n =", n_list)
    py_list.append(5)
    py_list[0] = "aardvark"
    print(py_list)

    # Tuple
    var py_tuple = Python.tuple("cat", 2, 3.1415, "cat")
    var n_tuple = py_tuple[2]
    print("n =", n_tuple)
    print("Number of cats:", py_tuple.count("cat"))
```

**Output:**
```text
{'item_name': 'whizbang', 'price': 11.75, 'inventory': 100}
n = 3.14159
['aardvark', 2, 3.14159, 4, 5]
n = 3.1415
Number of cats: 2
```

---

### Example 3: Membuat Tipe `set` dengan `Python.evaluate()`
Karena Mojo tidak memiliki penulisan langsung (*literal*) untuk tipe `set` milik Python, contoh ini menggunakan `Python.evaluate()` untuk membuatnya, lalu mengecek jumlah elemen unik dan keanggotaan nilai.

```mojo
from std.python import Python

def main() raises:
    var py_set = Python.evaluate('{2, 3, 2, 7, 11, 3}')
    var num_items = len(py_set)
    print(num_items, "items in the set.")
    var contained = 7 in py_set
    print("Is 7 in the set:", contained)
```

**Output:**
```text
4 items in the set.
Is 7 in the set: True
```

---

### Example 4: Konversi Eksplisit dari `PythonObject` ke Tipe Data Mojo
Sebagian besar API asli Mojo tidak menerima `PythonObject` secara langsung. Contoh ini menunjukkan cara mengonversi nilai Python kembali ke tipe data statis Mojo (`String`, `Bool`, `Int`, dan `Float64`) menggunakan parameter `py=`.

```mojo
from std.python import Python
from std.python import PythonObject


def main() raises:
    var py_string = PythonObject("Hello, Mojo!")
    var py_bool = PythonObject(True)
    var py_int = PythonObject(123)
    var py_float = PythonObject(3.14)

    var mojo_string = String(py=py_string)
    var mojo_bool = Bool(py=py_bool)
    var mojo_int = Int(py=py_int)
    var mojo_float = Float64(py=py_float)
```

---

### Example 5: Membandingkan Nilai, Identitas, dan Tipe Objek Python
Contoh ini mendemonstrasikan cara membandingkan nilai objek Python menggunakan operator perbandingan (`>`), mengecek identitas objek dengan `is`, serta menguji tipe data asli objek Python menggunakan `Python.type()`.

```mojo
from std.python import Python

def main() raises:
    var value1 = PythonObject(3.7)
    var value2 = Python.evaluate("10/3")

    # Compare values
    print("Is value1 greater than 3:", value1 > 3)
    print("Is value1 greater than value2:", value1 > value2)

    # Compare identities
    var value3 = value2
    print("value1 is value2:", value1 is value2)
    print("value2 is value3:", value2 is value3)

    # Compare types
    var py_float_type = Python.evaluate("float")
    print("Python float type:", py_float_type)
    print("value1 type:", Python.type(value1))
    print("Is value1 a Python float:", Python.type(value1) is py_float_type)
```

**Output:**
```text
Is value1 greater than 3: True
Is value1 greater than value2: True
value1 is value2: False
value2 is value3: True
Python float type: <class 'float'>
value1 type: <class 'float'>
Is value1 a Python float: True
```

---

## Security and Privacy
- **Eksekusi Kode Dinamis (`Python.evaluate()`):** Penggunaan `Python.evaluate()` menjalankan string sebagai kode Python secara dinamis. Hindari memasukkan input pengguna yang belum divalidasi atau tidak tepercaya ke dalam fungsi ini untuk mencegah risiko injeksi kode (*code injection*).
- **Penanganan Kesalahan (`raises`):** Konversi tipe data eksplisit (seperti `Int(py=...)`) atau pemanggilan metode Python dapat memicu *exception* saat *runtime*. Pastikan blok fungsi menggunakan kata kunci `raises` dan tangani kesalahan dengan baik jika memproses data eksternal.

---

## Technical Summary
Fitur interoperabilitas tipe data Python di Mojo menjembatani tipe data statis Mojo dengan sifat dinamis Python melalui pembungkus `PythonObject`. Tipe primitif Mojo (`Int`, `Float64`, `Bool`, `String`) dikonversi secara otomatis ke Python, sementara koleksi Python (`dict`, `list`, `tuple`) dan tipe khusus lainnya (melalui `Python.evaluate()`) dapat dibuat langsung dari Mojo. Selain mendukung pencetakan via *trait* `Writable`, perbandingan nilai, dan perbandingan identitas (`is`), nilai `PythonObject` tetap dapat dikonversi kembali secara eksplisit ke tipe asli Mojo apabila dibutuhkan oleh API Mojo atau demi performa optimal.

---

## Spesifications
- **Modul Utama:** `std.python` (`Python`, `PythonObject`)
- **Konversi Implisit (Mojo ke Python):** Bilangan bulat (*integer*), bilangan pecahan (*float*), boolean, dan string.
- **Konversi Eksplisit (Python ke Mojo):** Konstruktor `String(py=...)`, `Bool(py=...)`, `Int(py=...)`, `Float64(py=...)`.
- **Trait Pendukung:** `Writable` (mendukung penggunaan langsung pada fungsi `print()`).
- **Evaluasi Logika:** Nilai Python `False` dan `None` dievaluasi sebagai `false` dalam ekspresi boolean Mojo.

---

## Compability

| Fitur / Tipe Data | Status Dukungan di Mojo | Keterangan |
| :--- | :--- | :--- |
| `int`, `float`, `bool`, `str` | Didukung (Otomatis & Eksplisit) | Konversi dua arah antara Mojo dan Python berjalan lancar. |
| `dict`, `list`, `tuple` | Didukung | Tersedia metode statis `Python.dict()`, `Python.list()`, `Python.tuple()`. |
| `set` dan tipe tanpa literal | Didukung (Alternatif) | Dibuat melalui metode `Python.evaluate()`. |
| `print(PythonObject)` | Didukung | Karena `PythonObject` mengimplementasikan *trait* `Writable`. |
| Perbandingan nilai & `is` | Didukung | Mendukung operator perbandingan standar serta cek identitas/tipe via `Python.type()`. |
| API Mojo murni | Konversi Eksplisit Diperlukan | Sebagian besar API Mojo tidak menerima `PythonObject` secara langsung. |

---

## Reference
Kanhua. (2025, September 15). *My experiment on porting Python to Mojo: Supercharging a physics simulation*. Medium. https://medium.com/@kanhua/my-experiment-on-porting-python-to-mojo-supercharging-a-physics-simulation-46d2036efc2d

Modular. (2024, May 8). *Developer voices: Deep dive with Chris Lattner on Mojo*. Modular Blog. https://www.modular.com/blog/developer-voices-deep-dive-with-chris-lattner-on-mojo

Modular. (2026). *Python types – Python interoperability*. Mojo Documentation. https://docs.modular.com/mojo/manual/python/types

Sivanandhan, S. (2023, October 5). *Interoperability of Mojo programming language with Python ecosystem: Programming in Mojo — Part V*. Medium. https://shriramsivanandhan.medium.com/interoperability-of-mojo-programming-language-with-python-ecosystem-programming-in-mojo-part-v-119e6d1de5ae

Towards Data Science. (2025, September 21). *Python can now call Mojo*. Towards Data Science. https://towardsdatascience.com/python-can-now-call-mojo/
