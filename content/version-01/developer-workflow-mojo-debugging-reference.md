---
date: 2026-12-24T09:00:00+07:00
title: "Referensi Debugging Mojo"
group: "Developer Workflow"
sorts: 1
terms: "programming"
owner: "Lulu Sholihatul Haya"
description: "Panduan referensi lengkap untuk men-debug program Mojo menggunakan mojo debug, LLDB, stack trace, integrasi VS Code, serta pengaturan khusus tiap platform."
---

## Gambaran Umum

Mojo dilengkapi debugger LLDB dengan plugin khusus Mojo, perintah CLI `mojo debug` untuk memulai sesi debugging, serta dukungan bawaan saat runtime untuk pelacakan stack trace. Dokumen ini merangkum fitur debugging yang tersedia, opsi baris perintah, variabel lingkungan saat runtime, dan batasan yang diketahui di berbagai platform. Jika membutuhkan panduan langkah demi langkah, lihat dokumentasi Debugging resmi (contoh yang menyebut `histogram.mojo` mengacu pada program sampel dari panduan tersebut).

## Atribut dan Opsi

Perintah `mojo debug` dapat dijalankan dalam lima mode utama:

| Mode Perintah | Fungsi |
| :--- | :--- |
| `mojo debug [options] file.mojo [args]` | Mengompilasi file sumber dengan optimasi `-O0` dan informasi debug lengkap, lalu membuka sesi debugging. |
| `mojo debug [options] program [args]` | Men-debug file biner executable yang sudah dikompilasi sebelumnya. |
| `mojo debug [options] --pid PID` | Menempelkan debugger ke proses yang sedang berjalan berdasarkan Process ID. |
| `mojo debug [options] --process-name NAME` | Menempelkan debugger ke proses yang sedang berjalan berdasarkan nama atau path file. |
| `mojo debug` | Membuka prompt LLDB interaktif tanpa menentukan program target. |

**Opsi Utama:**
* `--X ARG`: Meneruskan `ARG` langsung ke LLDB; ulangi flag ini untuk setiap argumen tambahan.
* `--vscode`: Membuka sesi debugging di jendela VS Code yang sedang aktif melalui ekstensi Mojo.
* `--pid PID`: Mengaitkan debugger ke ID proses yang ditentukan.
* `--process-name NAME`: Mengaitkan debugger ke proses yang sesuai dengan nama atau path tertentu.

Letakkan opsi **sebelum** nama file atau program; argumen yang ditulis **setelahnya** akan diteruskan ke program target.

**Level Informasi Debug (`mojo build`, `mojo run`, `mojo debug`):**
* `-g0`, `--debug-level=none` *(bawaan untuk build non-debug)*: Tanpa info debug; hanya menampilkan nama fungsi pada crash trace untuk frame yang dipertahankan optimizer.
* `-g1`, `--debug-level=line-tables`: Menyertakan tabel baris sehingga nama file dan nomor baris muncul di crash trace.
* `-g`, `-g2`, `--debug-level=full` *(bawaan untuk `mojo debug file.mojo`)*: Info debug penuh, mencakup nomor baris, nilai variabel, dan tipe data di dalam debugger.

**Variabel Lingkungan:**
* `MODULAR_DEBUG`: Daftar fitur debugging saat runtime yang dipisahkan koma (`stack-trace-on-error` [nonaktif secara bawaan], `stack-trace-on-crash` [aktif secara bawaan]).
* `MODULAR_CACHE_DIR`: Lokasi direktori cache kompilasi.
* `LLVM_SYMBOLIZER_PATH`: Lokasi `llvm-symbolizer` untuk menerjemahkan nama fungsi dan nomor baris pada stack trace.

## Contoh Penggunaan

Berikut beberapa potongan kode untuk alur kerja debugging Mojo yang paling umum.

### Contoh kode 1

Menjalankan perintah LLDB secara non-interaktif dalam mode batch lewat `--X` bersama flag `-b` dan `-o`:

```bash
mojo debug --X -b --X -o --X "b histogram.mojo:25" --X -o --X run \
  --X -o --X "v pixels" --X -o --X kill histogram.mojo
```

### Contoh kode 2

Memasang breakpoint terprogram yang dikunci oleh konstanta kompilasi agar build produksi tidak terdampak:

```mojo
from std.sys import is_defined

def bin_index(value: UInt8, bin_count: Int) -> Int:
    var index = Int(value) * bin_count // 256
    comptime if is_defined["BREAK_ON_BAD_BIN"]():
        if index >= bin_count:
            breakpoint()
    return index
```

```bash
mojo debug -D BREAK_ON_BAD_BIN histogram.mojo
```

### Contoh kode 3

Mengaktifkan stack trace untuk error yang tidak tertangani di `main()` melalui `MODULAR_DEBUG`:

```bash
MODULAR_DEBUG=stack-trace-on-error mojo run histogram.mojo
```

### Contoh kode 4

Mengatur breakpoint dengan batas lewatan (ignore count) serta berhenti saat error dilempar di LLDB:

```lldb
breakpoint set -f histogram.mojo -l 25 -i 4
breakpoint set -E mojo
```

### Contoh kode 5

Menjalankan kontainer Docker dengan hak akses yang diperlukan untuk meluncurkan atau menempelkan LLDB, atau menonaktifkan ASLR dari dalam LLDB:

```bash
docker run --cap-add=SYS_PTRACE --security-opt seccomp=unconfined -it <image_name>
```

```lldb
settings set target.disable-aslr false
run
```

## Keamanan dan Privasi

* **Hak Akses Kontainer & Keamanan Kernel:** Menempelkan LLDB atau menjalankan proses di dalam kontainer Linux Docker umumnya memicu error `personality set failed` atau `ptrace_scope` akibat pembatasan kernel. Pemberian `--cap-add=SYS_PTRACE` dan `--security-opt seccomp=unconfined` menurunkan isolasi kontainer, jadi sebaiknya hanya dipakai di lingkungan pengembangan lokal dan tidak di produksi.
* **Menonaktifkan ASLR:** Menjalankan `settings set target.disable-aslr false` memungkinkan peluncuran di kontainer terbatas tanpa melonggarkan aturan `seccomp` maupun `ptrace`, sambil tetap mempertahankan Address Space Layout Randomization.
* **Breakpoint Terprogram di Produksi:** Memanggil `breakpoint()` tanpa debugger yang terhubung akan membuat program crash. Selalu lindungi breakpoint terprogram dengan `comptime if is_defined["..."]():` agar tidak memicu crash tak terduga atau denial-of-service pada build rilis.

## Ringkasan Teknis

* **Optimasi & Inlining:** Level optimasi `-O1` hingga `-O3` (bawaan `-O3`) melakukan inlining fungsi, sehingga breakpoint pada fungsi yang di-inline (misalnya `b bin_index`) tidak akan pernah aktif. Selalu kompilasi dengan `-O0` saat men-debug biner hasil build.
* **Crash Trace & Error Trace:** Crash trace otomatis muncul saat terjadi `SIGSEGV`, `SIGABRT`, dan `abort()`. Error trace direkam ketika objek `Error` dibuat: string literal (`Error("msg")`) dan pemanggilan multi-argumen (`Error("msg: ", line)`) menyimpan trace, sedangkan penggabungan string (`Error("msg: " + line)`) tidak.
* **Perilaku `MODULAR_DEBUG`:** Hanya mendukung pengaktifan fitur lewat entri berbatas koma. Tidak ada flag untuk mematikan fitur, dan penulisan yang tidak dikenali (seperti varian underscore `stack_trace_on_error`) akan memunculkan peringatan lalu diabaikan.
* **Tampilan Nilai LLDB & Siklus Hidup:** Plugin Mojo memformat `Struct`, `List`, `Dict`, `String`, `SIMD`, serta tipe skalar (`Int`, `Float64`, `Bool`). `Optional`, `Variant`, dan `String` di dalam `Tuple` menampilkan field penyimpanan internalnya. Mojo menghancurkan nilai segera setelah pemakaian terakhir; setelah itu, `v` menampilkan `<variable not available>`.
* **Batasan Evaluator Ekspresi:** Baik `v` (frame variable) maupun `p` (expression) mendukung jalur field (contohnya `hist.bins`), tetapi **tidak** mendukung aritmetika, pemanggilan fungsi, atau pengindeksan/subscript (seperti `pixels[1]`). Kondisi pada breakpoint memakai evaluator yang sama dan akan berhenti di hit pertama jika evaluasinya gagal.
* **Detail Stack Frame:** File `.mojo` yang dikompilasi JIT memiliki awalan `JIT(...)` dan menyertakan argumen buatan compiler (`__error__`, `__result__`). Perintah `bt` terus menelusuri melewati `main()` hingga frame runtime; gunakan `bt N` untuk membatasi jumlah baris. Perintah `finish` tidak menampilkan nilai kembalian.
* **Integrasi VS Code:** Perintah berawalan `:` di Debug Console dieksekusi langsung sebagai perintah LLDB (misalnya `:v`, `:bt`). Dua pesan error awal terkait `lldbDataFormatters.py` dan `mlirDataFormatters.py` tergolong wajar dan tidak mengganggu sesi.
* **Cache Kompilasi:** Cache dapat memakai ulang build lama meski kode hanya berbeda pada baris kosong atau path direktori, sehingga path file dan nomor baris yang dilaporkan bisa usang. Arahkan `MODULAR_CACHE_DIR` ke direktori kosong untuk memaksa build bersih.

## Spesifikasi

* **Debugger Dasar:** LLDB dengan integrasi plugin Mojo.
* **Kebutuhan Symbolizer:** `llvm-symbolizer` (tersedia di lingkungan Mojo dan terekspos di `PATH` lewat `pixi run`).
* **Mode Build Bawaan `mojo debug file.mojo`:** Optimasi `-O0` dengan informasi debug penuh (`-g2` / `--debug-level=full`).
* **Mode Build Bawaan `mojo build` / `mojo run`:** Optimasi `-O3` tanpa informasi debug (`-g0` / `--debug-level=none`).
* **Kode Keluar Error:** Error yang tidak tertangani di `main()` menghentikan proses dengan status keluar `1`.
* **Dependensi Pustaka Bersama Linux:** `mojo-lldb` membutuhkan `libncurses.so.6` (paket `libncurses6` di Ubuntu).

## Kompatibilitas

| Teknologi / Platform | Catatan Kompatibilitas & Dukungan |
| :--- | :--- |
| **Linux (Bare Metal / VM)** | Dukungan penuh untuk `mojo debug`, crash trace, dan error trace dari titik error hingga `main()`. Membutuhkan `libncurses6` (`libncurses.so.6`). |
| **Linux (Kontainer Docker)** | Membutuhkan `--cap-add=SYS_PTRACE --security-opt seccomp=unconfined` untuk launch/attach LLDB penuh, atau `settings set target.disable-aslr false` sebelum `run`. |
| **macOS** | `mojo build` menyimpan info debug di file sementara yang dihapus setelah build (baris kode sumber tidak muncul); gunakan `mojo debug file.mojo`. Error trace berhenti di pustaka standar sebelum mencapai kode pengguna. |
| **VS Code (Ekstensi Mojo)** | Didukung lewat `mojo debug --vscode`. Memakai Debug Console dengan awalan `:` untuk perintah LLDB. Subscript di dalam ekspresi dapat memunculkan laporan crash tanpa menghentikan sesi. |
| **Mojo `Optional`, `Variant`, `Tuple(String)`** | Dukungan tampilan parsial di LLDB; menampilkan field penyimpanan internal alih-alih nilai terformat. |
| **Mojo `Struct`, `List`, `Dict`, `String`, `SIMD`** | Dukungan tampilan terformat penuh pada output `v` (`frame variable`) di LLDB. |

## Referensi

- Modular. (2026). *Mojo debugging reference*. Modular Docs. https://docs.modular.com/mojo/tools/debugging-reference/
- Modular. (2026). *Debugging with Mojo*. Modular Docs. https://docs.modular.com/mojo/tools/debugging/