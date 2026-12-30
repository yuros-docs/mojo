---
date: 2026-12-24T09:00:00+07:00
title: "Developer Workflow – Debugging in Mojo"
group: "Developer Workflow"
sorts: 1
terms: "programing"
owner: "Lulu Sholihatul Haya"
description: "Panduan lengkap alur kerja debugging program Mojo menggunakan stderr, crash report, LLDB CLI, dan integrasi VS Code."
---

## General

Ketika program Mojo mengalami *crash*, memunculkan *error* yang tidak terduga, atau menghasilkan keluaran yang salah, langkah terbaik adalah memulai dari alat tercepat untuk menemukan akar masalah. Alur kerja *debugging* di Mojo mencakup tiga pendekatan utama:

1. **Mencetak nilai perantara (*print debugging*)** ke *standard error* (`stderr`) agar terpisah dari keluaran normal program.

2. **Membaca laporan *crash* (*stack trace*)** yang dihasilkan oleh `abort()` atau kesalahan memori (*fault* seperti *segmentation fault*).

3. **Menelusuri eksekusi baris demi baris (*step-through debugging*)** menggunakan *breakpoint* dan *debugger* LLDB, baik melalui *command line* maupun di dalam editor seperti VS Code atau Cursor.

## Attribute

Berikut adalah atribut, fungsi, variabel lingkungan (*environment variables*), serta *flag* kompilasi utama yang digunakan dalam proses *debugging* Mojo:

* `stderr` (dari `std.sys`): Aliran keluaran *standard error* untuk mencetak pesan *debug* tanpa mengotori *standard output*.

* `-D <NAMA_DEFINE>`: *Flag* *compile-time define* untuk mengaktifkan atau menonaktifkan kode *trace* dan *breakpoint* saat kompilasi/eksekusi.

* `abort()` (dari `std.os`): Menghentikan program secara eksplisit sekaligus mencetak pesan dan *stack trace*.

* `-g1`: *Flag* kompilasi `mojo build` untuk menyertakan *line tables* yang cukup untuk menampilkan nomor baris pada *stack trace*.

* `-O0 -g`: *Flag* kompilasi tanpa optimasi dengan informasi *debug* penuh untuk kebutuhan *source-level debugging*.

* `breakpoint()`: Fungsi bawaan untuk menjeda eksekusi program di dalam *debugger* (menyebabkan *crash* jika dijalankan tanpa *debugger*).

* `LLVM_SYMBOLIZER_PATH`: Variabel lingkungan untuk menentukan lokasi biner `llvm-symbolizer` di luar lingkungan `pixi`.

* `MODULAR_DEBUG=stack-trace-on-error`: Variabel lingkungan untuk mengumpulkan *stack trace* pada *error* yang berasal dari *string literal* atau multi-argumen.

* `MODULAR_CACHE_DIR`: Variabel lingkungan untuk mengarahkan direktori *cache* kompilasi (berguna untuk memaksa *rebuild* bersih jika nomor baris meleset).

## Example

Berikut adalah lima contoh penggunaan kode dan perintah *debugging* di Mojo:

### code snipet 1

Mencetak nilai perantara ke `stderr` agar tidak bercampur dengan keluaran utama program:

```
from std.sys import stderr


def main():
    var pixels: List[UInt8] = [12, 200, 37, 255]
    print("pixels read:", len(pixels), file=stderr)
    print(pixels[1])

```

Untuk mengaktifkan kode *trace* berbasis *compile-time define* (misalnya `TRACE_BINS`):

```
mojo run -D TRACE_BINS histogram.mojo

```

### code snipet 2

Memicu laporan *crash* terkontrol dengan `abort()` untuk memeriksa *stack trace*:

```
from std.os import abort


def checked_divide(total: Int, count: Int) -> Int:
    if count == 0:
        abort("average of an empty frame")
    return total // count


def main():
    print(checked_divide(784, 0))

```

Kompilasi dengan tabel baris (`-g1`) dan jalankan dengan `llvm-symbolizer`:

```
mojo build -g1 crash.mojo
pixi run ./crash

```

### code snipet 3

Menjalankan sesi *debugging* berbasis *breakpoint* yang dilindungi oleh *compile-time define* serta melampirkan LLDB ke biner atau proses yang sedang berjalan:

```
# Menjalankan file sumber dengan breakpoint aktif
mojo debug -D BREAK_ON_BAD_BIN histogram.mojo

# Menjalankan sesi debug standar
mojo debug histogram.mojo

# Melakukan debug pada program hasil build atau proses aktif
mojo debug ./histogram
mojo debug --pid 4321
mojo debug --process-name histogram

```

### code snipet 4

Perintah interaktif dasar di dalam prompt `(lldb)` untuk inspeksi *breakpoint*, alur eksekusi, dan variabel:

```
b histogram.mojo:25                        # Berhenti di baris 25
b build_histogram                          # Berhenti saat fungsi dimulai
breakpoint set -f histogram.mojo -l 25 -i 4 # Berhenti setelah 4 hit pertama
run                                        # Mulai program
c                                          # Lanjut ke breakpoint berikutnya
n                                          # Step over
s                                          # Step into
finish                                     # Jalan hingga fungsi saat ini kembali
bt                                         # Tampilkan call stack
up                                         # Pindah ke frame pemanggil
v pixels                                   # Inspeksi nilai variabel (disarankan dibanding p)
quit                                       # Keluar dari sesi debug

```

### code snipet 5

Memulai sesi *debugging* terintegrasi di VS Code / Cursor dan mengatasi masalah *cache* lokasi baris:

```
# Membuka sesi debug di VS Code dari terminal
mojo debug --vscode histogram.mojo

# Memaksa rebuild tanpa cache jika nomor baris/path salah
MODULAR_CACHE_DIR=$(mktemp -d) mojo build -g1 crash.mojo

```

Di dalam **Debug Console** VS Code, gunakan awalan titik dua untuk perintah LLDB (misalnya `:v` atau `:bt`).

## Security and Privacy

* **Pencegahan `breakpoint()` di produksi:** Fungsi `breakpoint()` akan menghentikan paksa (*crash*) aplikasi jika tidak ada *debugger* yang terhubung. Selalu bungkus pemanggilan `breakpoint()` dengan *compile-time define* (seperti `BREAK_ON_BAD_BIN`) agar tidak terbawa ke *build* rilis.

* **Kebocoran data melalui log dan *cache*:** Pastikan pesan *trace* yang dikirim ke `stderr` tidak mengekspos informasi sensitif. Selain itu, penggunaan ulang *cache* kompilasi dapat menyimpan referensi *path* direktori asli dari mesin pengembang di dalam pesan `abort()` dan *stack trace*.

* **Izin *container* (Docker):** Menjalankan *debugger* di dalam Docker membutuhkan kapabilitas tambahan (`--cap-add=SYS_PTRACE --security-opt seccomp=unconfined`). Opsi ini menurunkan isolasi keamanan *container*, sehingga hanya boleh diaktifkan pada lingkungan pengembangan lokal, bukan di *production*.

## Technical Summary

* **Arsitektur Debugger:** Paket `mojo` menyertakan LLDB beserta *plugin* Mojo LLDB sebagai antarmuka *debugging* tingkat rendah, baik untuk penggunaan CLI (`mojo debug`) maupun ekstensi VS Code/Cursor.

* **Manajemen *Lifetime* Nilai:** Mojo menghancurkan variabel segera setelah penggunaan terakhirnya. Setelah titik tersebut, inspeksi variabel (misalnya `v pixels`) akan menampilkan `<variable not available>`.

* **Keterbatasan Evaluasi Ekspresi:** Perintah `v` dan `p` tidak mendukung ekspresi *subscript* (seperti `pixels[1]`), aritmetika, maupun pemanggilan fungsi. Di Debug Console VS Code, penggunaan *subscript* dapat mencetak *crash report*, meskipun sesi tetap berjalan.

* **Keterbatasan Breakpoint & Raise:** Kondisi pada *breakpoint* dapat gagal dievaluasi sehingga berhenti pada *hit* pertama (gunakan *hit count* `-i` sebagai alternatif). Selain itu, `breakpoint set -E mojo` akan berhenti di semua `raise` termasuk `StopIteration` pada akhir *loop* `for`.

* **Representasi Internal:** Perintah `finish` tidak menampilkan *return value* fungsi, beberapa tipe skalar tampil dengan nama internal MLIR (contoh: `Int` menjadi `__mlir_type.\`!kgen.scalar\``), dan *stack frame* menampilkan argumen bawaan *compiler* seperti `**error**` dan `**result**`.

* **Pesan Error Formatters:** Di VS Code, setiap sesi memunculkan dua pesan *error* impor terkait `lldbDataFormatters.py` dan `mlirDataFormatters.py`, namun hal tersebut tidak mengganggu fungsi *debugger*.

## Spesifications

* **Alat Bawaan:** Compiler Mojo (`mojo build`, `mojo run`, `mojo debug`), LLDB, Mojo LLDB Plugin, dan `llvm-symbolizer`.

* **Dukungan IDE:** Visual Studio Code dan editor turunannya (seperti Cursor) melalui ekstensi resmi Mojo dari Marketplace / Open VSX.

* **Dukungan Hardware GPU:** Tersedia untuk *debugging* program Mojo di GPU dengan konfigurasi tambahan (saat ini terbatas pada GPU NVIDIA).

* **Kebutuhan Library (Linux):** Membutuhkan pustaka sistem `ncurses` (contoh: `libncurses6` pada Ubuntu untuk mengatasi galat `libncurses.so.6`).

## Compability

| Teknologi / Platform | Status Dukungan | Catatan Kompatibilitas | 
| ----- | ----- | ----- | 
| **Linux** | Didukung Penuh | Memerlukan `libncurses.so.6` (`libncurses6` di Ubuntu) untuk menjalankan `mojo-lldb`. | 
| **macOS** | Didukung Sebagian | `mojo debug ./binary` tidak menampilkan *source lines* karena info *debug* sementara dihapus setelah `mojo build`. Gunakan `mojo debug file.mojo`. *Stack trace* `MODULAR_DEBUG` berhenti di *standard library*. | 
| **Docker** | Didukung dengan Syarat | Memerlukan *flag* `--cap-add=SYS_PTRACE --security-opt seccomp=unconfined` untuk menghindari galat `personality set failed` atau `ptrace_scope`. | 
| **VS Code & Cursor** | Didukung Penuh | Menggunakan ekstensi Mojo + `mojo` / `MAX` package. Sesi dijalankan via `mojo debug --vscode`. | 
| **NVIDIA GPU** | Didukung dengan Syarat | Membutuhkan perangkat lunak dan konfigurasi tambahan khusus GPU NVIDIA. | 
| **Pixi Environment** | Didukung Penuh | `pixi run` otomatis menambahkan `llvm-symbolizer` ke dalam `PATH`. Di luar `pixi`, wajib mengatur `LLVM_SYMBOLIZER_PATH`. | 

## Reference

* Modular Inc. (2026). *Debugging — Developer workflow*. Mojo Documentation. Diakses dari dokumentasi resmi Mojo.

* Visual Studio Code. (2026). *Debugging in Visual Studio Code*. Microsoft Documentation. Diakses dari https://code.visualstudio.com/docs/editor/debugging