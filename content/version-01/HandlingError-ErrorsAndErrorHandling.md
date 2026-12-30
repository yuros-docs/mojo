---
date: 2026-12-24T09:00:00+07:00
title: menggunakan context manager
group: handling errors
sorts: 28
terms: programming
owner: nayla dwi maharani
description: mengelola sumber daya di mojo dengan with, membuat context manager sendiri, dan menangani error di _exit_()
--- 

## General
Context manager adalah objek yang mengelola sumber daya seperti file, koneksi jaringan, dan koneksi basis data. Ia mengalokasikan sumber daya dan melepaskannya otomatis saat tidak dibutuhkan, sehingga pembersihan terjamin dan kebocoran sumber daya tercegah walaupun terjadi error.  
Catatan: Context manager bekerja dengan error bertipe maupun tipe bawaan `Error; with` menangani keduanya secara transparan.  
Contoh paling sederhana adalah membaca data dari file: buka file, baca isinya, proses, lalu tutup.

Memanggil close() melepaskan memori dan sumber daya sistem operasi milik file. Membuka banyak file tanpa menutupnya bisa menghabiskan sumber daya. Saat menulis file, masalahnya lebih besar: output bisa masih di-buffer di memori, dan hilang jika program crash.  Cara sederhana itu mengabaikan kemungkinan read() memunculkan error sehingga close() tidak dijalankan. Anda bisa memakai try dengan finally agar file tetap ditutup.

Namun FileHandle yang dikembalikan open() adalah context manager. Dengan with, sumber dayanya dijamin dilepaskan di akhir blok walaupun ada error. with juga bisa memakai beberapa context manager sekaligus.    
Context manager lain di pustaka standar antara lain NamedTemporaryFile, TemporaryDirectory, BlockingScopedLock, dan assert_raises.

**Menulis context manager sendiri**  
Cukup definisikan struct dengan dua dunder method:  
__enter__() dipanggil with saat masuk konteks. Ia menyiapkan state yang diperlukan dan mengembalikan context manager.
__exit__() dipanggil saat blok with selesai, termasuk lewat continue, break, atau return. Ia melepaskan sumber daya. Setelahnya, context manager dihancurkan.  
Jika blok with memunculkan error, __exit__() berjalan sebelum error diproses. Untuk perilaku khusus saat error, buat overload __exit__() yang menerima argumen error. Jika tidak ada yang perlu dilepaskan, __exit__() tidak wajib.

Contoh Timer di bagian Example mencetak lama eksekusi blok with.

**Mendefinisikan __exit__() bersyarat**    
Selain __exit__(self), Anda bisa membuat overload yang dipanggil ketika terjadi Error, dengan signature __exit__(self, error: Error) raises -> Bool.  
raises hanya perlu jika method itu memunculkan error sendiri. self juga boleh mut. Method ini bisa:

Mengembalikan True untuk menelan error.
Mengembalikan False untuk melempar ulang error.
Memunculkan error baru.  
Contoh ConditionalTimer di bagian Example hanya menelan satu kondisi error.

**Menangani error bertipe di __exit__()**    
Overload __exit__(self, error: Error) menangani Error dan nilai Writable (dikonversi implisit). Untuk error bertipe, buat __exit__() berparameter: __exit__[ErrType: AnyType](self, err: ErrType) -> Bool.

Method ini menerima error bertipe secara langsung. Dengan reflection Anda bisa, misalnya:  
reflect[ErrType].name() untuk nama tipe.
comptime if conforms_to(ErrType, Writable) untuk memeriksa dukungan Writable.
comptime if ErrType == ConnectionError untuk memeriksa tipe.  
  
Method ini hanya menerima satu tipe yang ditentukan saat kompilasi. Jika blok with bisa menghasilkan beberapa tipe, tipenya digabung seperti dijelaskan di tipe error campuran.    Tanpa error, __exit__(self) berjalan. Saat ada error, __exit__[ErrType]() yang berjalan.    
Contoh lengkap: resource_guard.mojo.  

## Attribute
| Atribut | Nilai |
|:---|:---|
| Sumber asli | Mojo Manual – Using context managers |
| Penerbit | Modular |
| Lisensi | Apache 2.0 with LLVM Exceptions |
| Bahasa dokumen | Indonesia (terjemahan) |
| Bahasa pemrograman | Mojo |
| Contoh tambahan | Bukan dari dokumentasi asli | 

## Example
**Example 1: Menutup file**
**Contoh utama**
```mojo
# Obtain a file handle to read from storage
var f = open(input_file, "r")
var content = f.read()
# Process the content as needed
# Close the file handle
f^.close()
```

```mojo
# Obtain a file handle to read from storage
var f = open(input_file, "r")

try:
    var content = f.read()
    # Process the content as needed
finally:
    # Ensure that the file handle is closed even if read() raises an error
    f^.close()
```

```mojo
with open(input_file, "r") as f:
    var content = f.read()
    # Process the content as needed
```

```mojo
with open(input_file, "r") as f_in, open(output_file, "w") as f_out:
    var input_text = f_in.read()
    var output_text = input_text.upper()
    f_out.write(output_text)
```

**code snippet 1: Menulis lalu menutup manual**

```mojo
def main() raises:
    var f = open("catatan.txt", "w")
    f.write("satu")
    f^.close()
    print("tersimpan")
```

Output:

```output
tersimpan
```

**code snippet 2: Membaca lalu menutup manual**

```mojo
def main() raises:
    with open("catatan.txt", "w") as f:
        f.write("satu")
    var f = open("catatan.txt", "r")
    print(f.read())
    f^.close()
```

Output:

```output
satu
```

**code snippet 3**
`try`/`finally` menjamin `close()`

```mojo
def main() raises:
    with open("catatan.txt", "w") as f:
        f.write("satu")
    var f = open("catatan.txt", "r")
    try:
        print(f.read().upper())
    finally:
        f^.close()
```

Output:

```output
SATU
```

**code snippet 4**
`with` menutup otomatis

```mojo
def main() raises:
    with open("catatan.txt", "w") as f:
        f.write("satu")
    with open("catatan.txt", "r") as f:
        print(f.read().byte_length())
```

Output:

```output
4
```

**code snippet 5**

`with` menutup juga saat ada error

```mojo
def main() raises:
    with open("catatan.txt", "w") as f:
        f.write("satu")
    try:
        with open("catatan.txt", "r") as f:
            _ = f.read()
            raise "batal"
    except e:
        print(e)
```

Output:

```output
batal
```

**Example 2: Beberapa context manager**

**code snippet 1: Ubah ke huruf besar**

```mojo
def main() raises:
    with open("a.txt", "w") as f:
        f.write("halo mojo")
    with open("a.txt", "r") as m, open("b.txt", "w") as k:
        k.write(m.read().upper())
    with open("b.txt", "r") as f:
        print(f.read())
```

Output:

```output
HALO MOJO
```
**code snippet 2**

Salin file

```mojo
def main() raises:
    with open("a.txt", "w") as f:
        f.write("halo mojo")
    with open("a.txt", "r") as m, open("c.txt", "w") as k:
        k.write(m.read())
    with open("c.txt", "r") as f:
        print(f.read())
```

Output:

```output
halo mojo
```

**code snippet 3: Gabungkan dua file**

```mojo
def main() raises:
    with open("a.txt", "w") as f:
        f.write("halo mojo")
    with open("b.txt", "w") as f:
        f.write("HALO MOJO")
    with open("a.txt", "r") as x, open("b.txt", "r") as y:
        print(x.read() + " | " + y.read())
```

Output:

```output
halo mojo | HALO MOJO
```

**code snippet 4: Tulis ke dua file sekaligus**

```mojo
def main() raises:
    with open("d.txt", "w") as x, open("e.txt", "w") as y:
        x.write("satu")
        y.write("dua")
    with open("d.txt", "r") as x, open("e.txt", "r") as y:
        print(x.read(), y.read())
```

Output:

```output
satu dua
```

**code snippet 5: Baca tiga file**

```mojo
def main() raises:
    with open("c.txt", "w") as f:
        f.write("satu")
    with open("d.txt", "w") as f:
        f.write("dua")
    with open("e.txt", "w") as f:
        f.write("tiga")
    with open("c.txt", "r") as x, open("d.txt", "r") as y, open("e.txt", "r") as z:
        print(x.read(), y.read(), z.read())
```

Output:

```output
satu dua tiga
```

**Example 3: Context manager sendiri**  
**Contoh utama**
```mojo
import std.sys
import std.time

struct Timer(ImplicitlyCopyable):
    var start_time: Int

    def __init__(out self):
        self.start_time = 0

    def __enter__(mut self) -> Self:
        self.start_time = std.time.perf_counter_ns()
        return self

    def __exit__(mut self):
        var end_time = std.time.perf_counter_ns()
        var elapsed_time_ms = round(
            Float64(end_time - self.start_time) / 1e6, 3
        )
        print("Elapsed time:", elapsed_time_ms, "milliseconds")

def main() raises:
    with Timer():
        print("Beginning execution")
        std.time.sleep(1.0)
        if len(std.sys.argv()) > 1:
            raise "simulated error"
        std.time.sleep(1.0)
        print("Ending execution")
```

```sh
mojo context_mgr.mojo
```

Output:

```output
Beginning execution
Ending execution
Elapsed time: 2010.0 milliseconds
```

```sh
mojo context_mgr.mojo fail
```

Output:

```output
Beginning execution
Elapsed time: 1002.0 milliseconds
Unhandled exception caught during execution: simulated error
```

**code snippet 1**

```mojo
struct Basis(ImplicitlyCopyable):
    def __init__(out self):
        pass

    def __enter__(self) -> Self:
        print("masuk Basis")
        return self

    def __exit__(self):
        print("keluar Basis")

def main():
    with Basis():
        print("  kerja")
```

Output:

```output
masuk Basis
  kerja
keluar Basis
```

**code snippet 2**

```mojo
struct Sesi(ImplicitlyCopyable):
    def __init__(out self):
        pass

    def __enter__(self) -> Self:
        print("masuk Sesi")
        return self

    def __exit__(self):
        print("keluar Sesi")

def main():
    with Sesi():
        print("  kerja")
```

Output:

```output
masuk Sesi
  kerja
keluar Sesi
```

**code snippet 3**

```mojo
struct Kunci(ImplicitlyCopyable):
    def __init__(out self):
        pass

    def __enter__(self) -> Self:
        print("masuk Kunci")
        return self

    def __exit__(self):
        print("keluar Kunci")

def main():
    with Kunci():
        print("  kerja")
```

Output:

```output
masuk Kunci
  kerja
keluar Kunci
```

**code snippet 4**

```mojo
struct Transaksi(ImplicitlyCopyable):
    def __init__(out self):
        pass

    def __enter__(self) -> Self:
        print("masuk Transaksi")
        return self

    def __exit__(self):
        print("keluar Transaksi")

def main():
    with Transaksi():
        print("  kerja")
```

Output:

```output
masuk Transaksi
  kerja
keluar Transaksi
```

**code snippet 5**
```mojo
struct Animasi(ImplicitlyCopyable):
    def __init__(out self):
        pass

    def __enter__(self) -> Self:
        print("masuk Animasi")
        return self

    def __exit__(self):
        print("keluar Animasi")

def main():
    with Animasi():
        print("  kerja")
```

Output:

```output
masuk Animasi
  kerja
keluar Animasi
```

**Example 4: `__exit__()` bersyarat**    
**Contoh utama**
```mojo
def __exit__(self, error: Error) raises -> Bool
```

```mojo
import std.time

struct ConditionalTimer(ImplicitlyCopyable):
    var start_time: Int

    def __init__(out self):
        self.start_time = 0

    def __enter__(mut self) -> Self:
        self.start_time = std.time.perf_counter_ns()
        return self

    def __exit__(mut self):
        var end_time = std.time.perf_counter_ns()
        var elapsed_time_ms = round(
            Float64(end_time - self.start_time) / 1e6, 3
        )
        print("Elapsed time:", elapsed_time_ms, "milliseconds")

    def __exit__(mut self, e: Error) -> Bool:
        if String(e) == "just a warning":
            print("Suppressing error:", e)
            self.__exit__()
            return True
        else:
            print("Propagating error")
            self.__exit__()
            return False

def flaky_identity(n: Int) raises -> Int:
    if (n % 4) == 0:
        raise "really bad"
    elif (n % 2) == 0:
        raise "just a warning"
    else:
        return n

def main() raises:
    for i in range(1, 9):
        with ConditionalTimer():
            print("\nBeginning execution")

            print("i =", i)
            std.time.sleep(0.1)

            if i == 3:
                print("continue executed")
                continue

            var j = flaky_identity(i)
            print("j =", j)

            print("Ending execution")
```

Output:

```output

Beginning execution
i = 1
j = 1
Ending execution
Elapsed time: 105.0 milliseconds

Beginning execution
i = 2
Suppressing error: just a warning
Elapsed time: 106.0 milliseconds

Beginning execution
i = 3
continue executed
Elapsed time: 106.0 milliseconds

Beginning execution
i = 4
Propagating error
Elapsed time: 106.0 milliseconds
Unhandled exception caught during execution: really bad
```

**code snippet 1**

```mojo
struct TelanSemua(ImplicitlyCopyable):
    def __init__(out self):
        pass

    def __enter__(self) -> Self:
        return self

    def __exit__(self):
        pass

    def __exit__(self, e: Error) -> Bool:
        return True

def main():
    try:
        with TelanSemua():
            raise Error("x")
        print("TelanSemua: ditelan")
    except e:
        print("TelanSemua: diteruskan", e)
```

Output:

```output
TelanSemua: ditelan
```

**code snippet 2**
```mojo
struct TeruskanSemua(ImplicitlyCopyable):
    def __init__(out self):
        pass

    def __enter__(self) -> Self:
        return self

    def __exit__(self):
        pass

    def __exit__(self, e: Error) -> Bool:
        return False

def main():
    try:
        with TeruskanSemua():
            raise Error("y")
        print("TeruskanSemua: ditelan")
    except e:
        print("TeruskanSemua: diteruskan", e)
```

Output:

```output
TeruskanSemua: diteruskan y
```

**code snippet 3**

```mojo
struct TelanPeringatan(ImplicitlyCopyable):
    def __init__(out self):
        pass

    def __enter__(self) -> Self:
        return self

    def __exit__(self):
        pass

    def __exit__(self, e: Error) -> Bool:
        return String(e) == "peringatan"

def main():
    try:
        with TelanPeringatan():
            raise Error("peringatan")
        print("TelanPeringatan: ditelan")
    except e:
        print("TelanPeringatan: diteruskan", e)
```

Output:

```output
TelanPeringatan: ditelan
```

**code snippet 4**

```mojo
struct TelanTimeout(ImplicitlyCopyable):
    def __init__(out self):
        pass

    def __enter__(self) -> Self:
        return self

    def __exit__(self):
        pass

    def __exit__(self, e: Error) -> Bool:
        return String(e) == "timeout"

def main():
    try:
        with TelanTimeout():
            raise Error("lain")
        print("TelanTimeout: ditelan")
    except e:
        print("TelanTimeout: diteruskan", e)
```

Output:

```output
TelanTimeout: diteruskan lain
```

**code snippet 5**

```mojo
struct CatatLaluTelan(ImplicitlyCopyable):
    def __init__(out self):
        pass

    def __enter__(self) -> Self:
        return self

    def __exit__(self):
        pass

    def __exit__(self, e: Error) -> Bool:
        print("catat:", e)
        return True

def main():
    try:
        with CatatLaluTelan():
            raise Error("z")
        print("CatatLaluTelan: ditelan")
    except e:
        print("CatatLaluTelan: diteruskan", e)
```

Output:

```output
catat: z
CatatLaluTelan: ditelan
```

**Example 5: Error bertipe di `__exit__()`**  
**Contoh utama**
```mojo
def __exit__[ErrType: AnyType](self, err: ErrType) -> Bool
```

```mojo
from std.reflection import reflect

@fieldwise_init
struct ConnectionError(Copyable, Writable):
    var message: String

    def write_to(self, mut writer: Some[Writer]):
        writer.write("ConnectionError: ", self.message)

struct ResourceGuard(ImplicitlyCopyable):
    var name: String
    var suppress_errors: Bool

    def __init__(out self, name: String, suppress_errors: Bool = False):
        self.name = name
        self.suppress_errors = suppress_errors

    def __enter__(self) -> Self:
        print("Acquiring:", self.name)
        return self

    def __exit__(self):
        print("Releasing:", self.name, "(no error)")

    def __exit__[ErrType: AnyType](self, err: ErrType) -> Bool:
        comptime type_name = reflect[ErrType].name()
        print("Releasing:", self.name)
        print("  Error type:", type_name)

        comptime if conforms_to(ErrType, Writable):
            comptime if ErrType == ConnectionError:
                print("Handling connection error:", err)
            else:
                print("Handling unknown error:", err)

        return self.suppress_errors
```

```mojo
# No error: calls __exit__(self)
with ResourceGuard("database"):
    print("Working...")

# Typed error, suppressed: __exit__[ErrType] returns True
with ResourceGuard("cache", suppress_errors=True):
    use_connection()  # raises ConnectionError
print("Continued after suppressed error")
```

Output:

```output
Acquiring: database
Working...
Releasing: database (no error)
Acquiring: cache
Releasing: cache
  Error type: resource_guard.ConnectionError
Handling connection error: ConnectionError: connection timed out
Continued after suppressed error
```

**code snippet 1**

Tanpa error

```mojo
struct Penjaga(ImplicitlyCopyable):
    var label: String

    def __init__(out self, label: String):
        self.label = label

    def __enter__(self) -> Self:
        return self

    def __exit__(self):
        print(self.label, "tanpa error")

    def __exit__[E: AnyType](self, err: E) -> Bool:
        print(self.label, reflect[E].base_name())
        comptime if conforms_to(E, Writable):
            print("  ", err)
        return True

def main() raises:
    with Penjaga("1:"):
        print("aman")
```

Output:

```output
aman
1: tanpa error
```

**code snippet 2**

DbError

```mojo
@fieldwise_init
struct DbError(Copyable, Writable):
    var kode: Int

struct Penjaga(ImplicitlyCopyable):
    var label: String

    def __init__(out self, label: String):
        self.label = label

    def __enter__(self) -> Self:
        return self

    def __exit__(self):
        print(self.label, "tanpa error")

    def __exit__[E: AnyType](self, err: E) -> Bool:
        print(self.label, reflect[E].base_name())
        comptime if conforms_to(E, Writable):
            print("  ", err)
        return True

def db() raises DbError:
    raise DbError(5)

def main() raises:
    with Penjaga("2:"):
        db()
```

Output:

```output
2: DbError
   DbError(kode=5)
```

**code snippet 3**
IoError

```mojo
@fieldwise_init
struct IoError(Copyable, Writable):
    var path: String

struct Penjaga(ImplicitlyCopyable):
    var label: String

    def __init__(out self, label: String):
        self.label = label

    def __enter__(self) -> Self:
        return self

    def __exit__(self):
        print(self.label, "tanpa error")

    def __exit__[E: AnyType](self, err: E) -> Bool:
        print(self.label, reflect[E].base_name())
        comptime if conforms_to(E, Writable):
            print("  ", err)
        return True

def io() raises IoError:
    raise IoError("x")

def main() raises:
    with Penjaga("3:"):
        io()
```

Output:

```output
3: IoError
   IoError(path=x)
```

**code snippet 4**

Error bawaan

```mojo
struct Penjaga(ImplicitlyCopyable):
    var label: String

    def __init__(out self, label: String):
        self.label = label

    def __enter__(self) -> Self:
        return self

    def __exit__(self):
        print(self.label, "tanpa error")

    def __exit__[E: AnyType](self, err: E) -> Bool:
        print(self.label, reflect[E].base_name())
        comptime if conforms_to(E, Writable):
            print("  ", err)
        return True

def umum() raises:
    raise "umum"

def main() raises:
    with Penjaga("4:"):
        umum()
```

Output:

```output
4: Error
   umum
```

**code snippet 5**
Int sebagai error

```mojo
struct Penjaga(ImplicitlyCopyable):
    var label: String

    def __init__(out self, label: String):
        self.label = label

    def __enter__(self) -> Self:
        return self

    def __exit__(self):
        print(self.label, "tanpa error")

    def __exit__[E: AnyType](self, err: E) -> Bool:
        print(self.label, reflect[E].base_name())
        comptime if conforms_to(E, Writable):
            print("  ", err)
        return True

def angka() raises Int:
    raise 7

def main() raises:
    with Penjaga("5:"):
        angka()
```

Output:

```output
5: SIMD
   7
```

## Security and Privacy
- Pakai `with` agar file, koneksi, dan kunci tetap dilepas saat terjadi error.
- Jangan menelan semua error di `__exit__()`, karena kegagalan yang penting bisa tersembunyi.
- Jangan mencetak data sensitif dari pesan error saat mencatatnya di `__exit__()`.

## Technical Summary
Context manager dipakai melalui pernyataan with untuk memastikan sumber daya dilepaskan. Method _enter() dipanggil saat masuk blok, dan __exit_(self) dipanggil saat blok selesai tanpa error. Saat terjadi error, overload _exit(self, error: Error) -> Bool dapat menentukan nasib error tersebut: True menelannya, sedangkan False melemparnya ulang. Untuk error bertipe, gunakan __exit_[ErrType](self, err: ErrType) -> Bool agar nilai error diterima dengan tipe aslinya

## Spesifications
Satu pernyataan with bisa memakai beberapa context manager.
_exit_() tidak wajib jika tidak ada sumber daya yang perlu dilepaskan.
_exit_[ErrType] hanya menerima satu tipe yang ditentukan saat kompilasi. 

## Compability
| Atribut | Keterangan |
|:---|:---|
| Technology / Platform | Linux (Bare Metal / VM). |
| Compability & Support Notes | Mendukung penuh debugging Mojo, crash traces, dan error traces dari lokasi terjadinya error hingga fungsi `main()`. Memerlukan `libncurses6` (`libncurses.so.6`). |

## Reference
    Modular. (n.d.). Using context managers. Mojo Manual. https://mojolang.org/docs/manual/errors/context-managers/
