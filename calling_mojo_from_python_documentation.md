---
date: 2026-12-29T10:36:00+07:00
title: "Python Interoperability – Calling Mojo from Python"
group: "Python Interoperability"
sorts: 1
terms: "programing"
owner: "Lulu Sholihatul Haya"
description: "Panduan teknis memanggil kode dan struct Mojo dari Python menggunakan PythonModuleBuilder, PythonTypeBuilder, dan mojo.importer beserta contoh benchmark."
---

## General

Memanggil **Mojo dari Python** (*calling Mojo from Python*) membuka dua cara utama untuk meningkatkan aplikasi yang sudah ada:

1. **Mempercepat kode kritis performa** dengan memindahkan *hot loop* (perulangan yang sering dieksekusi) ke Mojo sambil tetap memakai Python untuk logika aplikasi lainnya.
2. **Migrasi bertahap** basis kode ke Mojo satu modul per satu tanpa harus melakukan penulisan ulang secara keseluruhan.

Baik Mojo maupun Python memiliki kekuatan yang saling melengkapi. Mojo unggul dalam kode yang membutuhkan banyak komputasi dan operasi intensif pada nilai asli, sedangkan Python tetap menjadi lingkungan yang familiar untuk orkestrasi aplikasi dan ekosistem pustaka. Aturan utama pada batas bahasa (*language boundary*) adalah mengonversi nilai `PythonObject` ke tipe Mojo asli (`Int(py=...)`, `Float64(py=...)`) di pintu masuk modul, lalu menjalankan seluruh komputasi berat di dalam Mojo agar tidak terjadi *overhead* konversi berulang.

## Attribute

Dokumentasi ini mencakup atribut dan komponen utama antarmuka interoperabilitas Mojo ke Python:

- **Titik Masuk Modul (`PyInit_<nama_modul>`)**: Fungsi inisialisasi modul ekstensi CPython yang wajib menggunakan decorator `@export` dan efek `abi(.c)`.
- **Module Builder (`PythonModuleBuilder`)**: API untuk mendefinisikan modul Python, mendaftarkan fungsi (`def_function()`, `def_py_function()`), dan tipe (`add_type()`).
- **Type Builder (`PythonTypeBuilder`)**: API untuk mendaftarkan konstruktor (`def_init_defaultable()`, `def_py_init()`), metode instans (`def_method()`, `def_py_method()`), dan metode statis (`def_staticmethod()`).
- **Import Hook Pengembangan (`mojo.importer`)**: Memungkinkan Python mengimpor file `.mojo` secara langsung dengan mengompilasinya otomatis ke direktori `__mojocache__`.
- **Kompilasi Distribusi (`--emit shared-lib`)**: Menghasilkan file pustaka bersama (`.so` / `.dylib`) yang dapat diimpor Python tanpa bergantung pada `mojo.importer`.
- **Keselarasan Tipe (`Writable`)**: Setiap `struct` Mojo yang diekspos sebagai tipe Python melalui `add_type()` wajib memenuhi *trait* `Writable`.

## Example

Berikut adalah contoh implementasi pemanggilan Mojo dari Python, mulai dari memindahkan *hot loop*, mengekspos `struct` asli Mojo, hingga contoh tambahan integrasi numerik.

### code snipet 1

Pembanding Python murni (`primes.py`) untuk menghitung jumlah bilangan prima di bawah batas tertentu:

```python
# primes.py
def count_primes(limit):
    # Count 2 separately because the loop skips even numbers.
    count = 1 if limit > 2 else 0
    for n in range(3, limit, 2):
        is_prime = True
        for d in range(3, n, 2):
            if d * d > n:
                break
            if n % d == 0:
                is_prime = False
                break
        if is_prime:
            count += 1
    return count
```

### code snipet 2

Implementasi Mojo (`fast_primes.mojo`) beserta *wrapper* `PythonObject` dan titik masuk `PyInit_fast_primes`:

```mojo
# fast_primes.mojo
from std.os import abort
from std.python import PythonObject
from std.python.bindings import PythonModuleBuilder

def count_primes(limit: Int) -> Int:
    # Count 2 separately because the loop skips even numbers.
    var count = 1 if limit > 2 else 0
    for n in range(3, limit, 2):
        var is_prime = True
        for d in range(3, n, 2):
            if d * d > n:
                break
            if n % d == 0:
                is_prime = False
                break
        if is_prime:
            count += 1
    return count

# Python-facing wrapper to call `count_primes()`
def py_count_primes(limit: PythonObject) raises -> PythonObject:
    return count_primes(Int(py=limit))

# Python-facing module
@export
def PyInit_fast_primes() abi(.c) -> PythonObject:
    try:
        var module = PythonModuleBuilder("fast_primes")
        module.def_function[py_count_primes]("count_primes")
        return module.finalize()
    except e:
        abort(t"error creating fast_primes: {e}")
```

### code snipet 3

Skrip benchmark Python (`main.py`) menggunakan `mojo.importer`:

```python
# main.py
import time

import mojo.importer
import fast_primes
import primes

for module in (primes, fast_primes):
    start = time.perf_counter()
    count = module.count_primes(2_000_000)
    elapsed = time.perf_counter() - start
    print(f"{module.__name__}: {count} primes in {elapsed:.2f} s")
```

Contoh keluaran (`pixi run python main.py`):

```text
primes: 148933 primes in 2.91 s
fast_primes: 148933 primes in 0.06 s
```

### code snipet 4

Mengekspos `struct RunningStats` asli Mojo ke Python (`fast_stats.mojo`) dan memanggilnya dari `report.py`:

```mojo
# fast_stats.mojo
from std.math import sqrt
from std.os import abort
from std.python import PythonObject
from std.python.bindings import PythonModuleBuilder

struct RunningStats(Defaultable, Movable, Writable):
    var count: Int
    var mean: Float64
    var m2: Float64

    def __init__(out self):
        self.count = 0
        self.mean = 0.0
        self.m2 = 0.0

    def add(mut self, value: Float64):
        self.count += 1
        var delta = value - self.mean
        self.mean += delta / Float64(self.count)
        self.m2 += delta * (value - self.mean)

    def merge(mut self, other: Self):
        if other.count == 0:
            return
        var total = self.count + other.count
        var delta = other.mean - self.mean
        var weight = (
            Float64(self.count) * Float64(other.count) / Float64(total)
        )
        self.mean += delta * Float64(other.count) / Float64(total)
        self.m2 += other.m2 + delta * delta * weight
        self.count = total

    def stddev(self) -> Float64:
        if self.count < 2:
            return 0.0
        return sqrt(self.m2 / Float64(self.count - 1))

def py_add(py_self: PythonObject, args: PythonObject) raises -> PythonObject:
    var stats = py_self.downcast_value_ptr[RunningStats]()
    for value in args:
        stats[].add(Float64(py=value))
    return None

def py_merge(
    self: Pointer[RunningStats, MutUnsafeAnyOrigin], other: PythonObject
) raises:
    self[].merge(other.downcast_value_ptr[RunningStats]()[])

def py_mean(
    self: Pointer[RunningStats, MutUnsafeAnyOrigin]
) raises -> PythonObject:
    return self[].mean

def py_stddev(
    self: Pointer[RunningStats, MutUnsafeAnyOrigin]
) raises -> PythonObject:
    return self[].stddev()

def py_from_values(values: PythonObject) raises -> PythonObject:
    var stats = RunningStats()
    for value in values:
        stats.add(Float64(py=value))
    return PythonObject(alloc=stats^)

@export
def PyInit_fast_stats() abi(.c) -> PythonObject:
    try:
        var module = PythonModuleBuilder("fast_stats")
        _ = (
            module.add_type[RunningStats]("RunningStats")
            .def_init_defaultable[RunningStats]()
            .def_py_method[py_add](
                "add", docstring="Add one or more samples."
            )
            .def_method[py_merge]("merge")
            .def_method[py_mean]("mean")
            .def_method[py_stddev]("stddev")
            .def_staticmethod[py_from_values](
                "from_values", docstring="Build stats from an iterable."
            )
        )
        return module.finalize()
    except e:
        abort(t"error creating fast_stats: {e}")
```

```python
# report.py
import mojo.importer
from fast_stats import RunningStats

latency = RunningStats()
latency.add(12.5, 9.8, 14.1)
latency.add(11.0)

batch = RunningStats.from_values([30.2, 10.7])
latency.merge(batch)

print(f"mean {latency.mean():.2f} ms, stddev {latency.stddev():.2f} ms")
print(latency)
```

### code snipet 5

Contoh tambahan *hot loop* integrasi numerik (aturan trapesium) untuk mengaproksimasi $\int_0^1 \frac{4}{1 + x^2}\,dx \approx \pi$ (`fast_integrate.mojo` dan `bench_integrate.py`):

```mojo
# fast_integrate.mojo
from std.os import abort
from std.python import PythonObject
from std.python.bindings import PythonModuleBuilder

def integrate_pi(steps: Int) -> Float64:
    if steps <= 0:
        return 0.0
    var h = 1.0 / Float64(steps)
    var total: Float64 = 0.5 * (4.0 + 4.0 / (1.0 + 1.0))
    for i in range(1, steps):
        var x = Float64(i) * h
        total += 4.0 / (1.0 + x * x)
    return total * h

def py_integrate_pi(steps: PythonObject) raises -> PythonObject:
    return integrate_pi(Int(py=steps))

@export
def PyInit_fast_integrate() abi(.c) -> PythonObject:
    try:
        var module = PythonModuleBuilder("fast_integrate")
        module.def_function[py_integrate_pi]("integrate_pi")
        return module.finalize()
    except e:
        abort(t"error creating fast_integrate: {e}")
```

```python
# bench_integrate.py
import time

import mojo.importer
import fast_integrate

def py_integrate_pi(steps: int) -> float:
    if steps <= 0:
        return 0.0
    h = 1.0 / steps
    total = 0.5 * (4.0 + 4.0 / (1.0 + 1.0))
    for i in range(1, steps):
        x = i * h
        total += 4.0 / (1.0 + x * x)
    return total * h

steps = 50_000_000

for name, fn in (
    ("python_loop", py_integrate_pi),
    ("fast_integrate", fast_integrate.integrate_pi),
):
    start = time.perf_counter()
    value = fn(steps)
    elapsed = time.perf_counter() - start
    print(f"{name}: {value:.10f} in {elapsed:.3f} s")
```

## Security and Privacy

- **Aliasing Pointer**: Mojo tidak melacak *aliasing* melalui pointer yang diperoleh dari `downcast_value_ptr()`. Hindari memodifikasi objek Mojo yang sama melalui dua pointer berbeda dalam satu operasi untuk mencegah perilaku tidak terdefinisi (*undefined behavior*).
- **Penanganan Exception di Batas C-ABI**: Fungsi `PyInit_<nama_modul>` bertanda `abi(.c)` tidak dapat melempar *exception* langsung ke luar. Selalu tangkap kesalahan menggunakan `try/except` dan panggil `abort()` jika inisialisasi modul gagal.
- **Tipe Exception Python**: Kesalahan jumlah argumen pada *binding* standar dapat muncul sebagai `Exception` umum berawalan `TypeError:` (sehingga `except TypeError` tidak menangkapnya), sedangkan kesalahan inisialisasi tiba sebagai `ValueError`. Gunakan `raise_python_exception()` bila memerlukan tipe pengecualian Python tertentu.
- **Manajemen Memori & GIL**: Pada build Python yang mendukung GIL (*Global Interpreter Lock*), GIL tetap ditahan selama fungsi Mojo berjalan. Hindari berbagi *state* global yang dapat dimutasi tanpa sinkronisasi.

## Technical Summary

Interoperabilitas Mojo-ke-Python memungkinkan pengembang mempertahankan ekosistem Python sembari mengalihkan beban komputasi berat ke fungsi atau `struct` asli Mojo. Penggunaan `PythonModuleBuilder` dan `PythonTypeBuilder` menyederhanakan pembuatan simbol ekstensi CPython `PyInit_<nama_modul>`. Selama tahap pengembangan, `mojo.importer` mengotomatisasi kompilasi file `.mojo` menjadi pustaka bersama di `__mojocache__` dan melakukan kompilasi ulang setiap kali kode sumber di direktori terkait berubah.

Beberapa catatan teknis penting:
- *Field* `struct` tidak diekspos langsung sebagai atribut Python dan objek tidak memiliki `__dict__`; gunakan metode eksplisit untuk membaca atau mengubah status.
- Fungsi antarmuka yang ditulis di dalam `struct` wajib diberi `@staticmethod`.
- Parameter khusus kata kunci (`*, scale`) dan variadik (`*args`) tidak terikat langsung oleh `def_function()`; gunakan `def_py_function()` / `def_py_method()` atau `var **kwargs: PythonObject`.

## Spesifications

- **Manajer Proyek & Lingkungan**: Pixi (`pixi init primes -c https://conda.modular.com/max-nightly -c conda-forge`)
- **Dependensi Utama**: `mojo`, `python`, dan paket Python `mojo.importer`
- **Perintah Eksekusi Pengembangan**: `pixi run python main.py`
- **Perintah Kompilasi Distribusi**: `mojo build fast_primes.mojo --emit shared-lib -o fast_primes.so`
- **Direktori Cache Impor**: `__mojocache__/*.so` (dapat dihapus kapan saja dan akan dibangun ulang otomatis saat impor berikutnya)

## Compability

| Aspek / Teknologi | Dukungan & Keterangan |
| :--- | :--- |
| **CPython Extension ABI** | Kompatibel penuh melalui simbol C-ABI `PyInit_<modulename>` (`@export`, `abi(.c)`). |
| **Sistem Operasi** | Mendukung Linux (`.so`) dan macOS (`.dylib` / `.so`). |
| **Pixi / Conda-Forge** | Terintegrasi dengan kanal `max-nightly` dari Modular dan `conda-forge`. |
| **NumPy** | Mendukung peminjaman memori buffer array secara langsung (*zero-copy*) untuk menghindari penyalinan elemen satu per satu. |
| **Python GIL** | Menahan GIL selama eksekusi fungsi Mojo pada build Python ber-GIL. |
| **Distribusi Tanpa `mojo.importer`** | Modul hasil kompilasi `--emit shared-lib` dapat diimpor Python layaknya ekstensi CPython biasa. |

## Reference

- Modular. (2026). *Calling Mojo from Python*. Mojo Documentation.
- Towards Data Science. (n.d.). *Python Can Now Call Mojo*. Retrieved December 29, 2026, from https://towardsdatascience.com/python-can-now-call-mojo/
- Modular Forum. (n.d.). *Initial support for calling Mojo from Python*. Retrieved December 29, 2026, from https://forum.modular.com/t/initial-support-for-calling-mojo-from-python/1514
- Ruhati.net. (n.d.). *18. Python interoperability — Mojo By Example*. Retrieved December 29, 2026, from https://ruhati.net/mojo/_python_interoperability.html
- DataBooth. (n.d.). *py-run-mojo* [GitHub repository]. Retrieved December 29, 2026, from https://github.com/DataBooth/py-run-mojo