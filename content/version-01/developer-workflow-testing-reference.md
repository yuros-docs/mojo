---
date: 2026-12-24T09:00:00+07:00
title: "Mojo Testing Reference (std.testing)"
group: "Developer Workflow"
sorts: 1
terms: "programing"
owner: "Lulu Sholihatul Haya"
description: "Referensi teknis paket std.testing pada Mojo: test discovery, TestSuite API, CLI flags, format report, fungsi assertion, dan keterbatasannya."
---

## General

Paket `std.testing` adalah modul pengujian bawaan pada bahasa pemrograman Mojo yang mengatur perilaku *test discovery*, eksekusi melalui tipe `TestSuite`, flag *command-line interface* (CLI), format laporan (*report*), serta kumpulan fungsi *assertion*.

Mekanisme utama dalam pengujian Mojo bekerja dengan cara:
1. **Test Discovery:** `TestSuite.discover_tests[__functions_in_module()]()` memindai dan mendaftarkan seluruh fungsi di *module scope* pada file saat ini yang namanya diawali dengan `test_`. Method pada `struct` dan fungsi dari modul impor tidak akan didaftarkan.
2. **Aturan Signature:** Setiap fungsi `test_` wajib memiliki tipe `def() thin raises` (tanpa argumen, tanpa nilai kembalian, memiliki klausa `raises`, dan tanpa *captures*). Fungsi yang tidak diawali `test_` akan diabaikan apa pun tipenya.
3. **Linear Type Lifecycle:** `TestSuite` adalah *linear type* yang menjalankan test sesuai urutan registrasi. Setiap instance wajib diakhiri dengan `run()` atau `abandon()` agar tidak memicu *compile error*.

## Attribute

Berikut adalah atribut, method, argumen, serta CLI flag utama yang terdokumentasi pada `std.testing`:

### `TestSuite` API
| Member / Method | Perilaku |
| :--- | :--- |
| `TestSuite(location=, cli_args=)` | Membuat suite kosong (kedua argumen bersifat opsional). |
| `discover_tests[funcs](location=, cli_args=)` | *Static method* untuk membuat suite dan mendaftarkan setiap fungsi `test_` di dalam `funcs`. Melempar error jika ada *nonconforming signature*. |
| `test[f]()` | Mendaftarkan fungsi `f` sebagai test secara manual. |
| `skip[f]()` | Menandai `f` untuk di-skip (tetap `skip` meski disebut di `--only`). Melempar error saat suite berjalan jika `f` tidak ada di dalam suite. |
| `run(quiet=False, skip_all=False)` | Mengonsumsi suite, menjalankannya, dan mencetak laporan. Melempar error berisi laporan jika ada test gagal. |
| `generate_report(skip_all=False)` | Menjalankan test dan mengembalikan `TestSuiteReport` tanpa mengonsumsi suite dan tanpa melempar error untuk test gagal. |
| `abandon()` | Mengonsumsi suite tanpa menjalankan test. |

### Suite Arguments & Report Fields
- `location`: Lokasi sumber yang ditampilkan laporan sebagai file test (default: baris di `main()` tempat suite dibuat).
- `cli_args`: Daftar argumen untuk membaca flag CLI (default: `sys.argv()`, argumen pertama adalah nama program, flag dimulai dari elemen kedua).
- `quiet=True`: Menyembunyikan output saat tidak ada test gagal; tetap melempar laporan penuh saat terjadi kegagalan.
- `skip_all=True`: Melaporkan seluruh test sebagai `skip` tanpa menjalankannya.
- **Field `TestSuiteReport`:** `passed`, `failures`, `skipped`, `total_duration_ns`, dan `reports` (daftar nilai `TestReport`).

### Command-Line Flags
| Flag | Efek |
| :--- | :--- |
| `--only <names>` | Hanya menjalankan test yang disebutkan; sisanya dilaporkan sebagai `skip`. |
| `--skip <names>` | Menjalankan semua test kecuali yang disebutkan. |
| `--skip-all` | Tidak menjalankan test apa pun dan melaporkan semua sebagai `skip` (tanpa argumen nama). |

### Assertion Functions
| Fungsi | Lulus Ketika | Syarat Nilai |
| :--- | :--- | :--- |
| `assert_true(val, msg=...)` | `val` bernilai benar | `Boolable` |
| `assert_false(val, msg=...)` | `val` bernilai salah | `Boolable` |
| `assert_equal(lhs, rhs, msg="")` | `lhs == rhs` | Tipe sama, `Equatable & Writable` |
| `assert_not_equal(lhs, rhs, msg="")` | `lhs != rhs` | Tipe sama, `Equatable & Writable` |
| `assert_almost_equal(lhs, rhs, msg="", *, atol=1e-08, rtol=1e-05, equal_nan=False)` | Setiap lane berdekatan | Floating-point SIMD atau scalar |
| `assert_is(lhs, rhs, msg="")` | `lhs is rhs` | `Identifiable & Writable` |
| `assert_is_not(lhs, rhs, msg="")` | `lhs is not rhs` | `Identifiable & Writable` |
| `assert_equal_pyobj(lhs, rhs, msg="")` | Dua nilai `PythonObject` setara | `PythonObject` |
| `assert_raises()` | Blok `with` melempar error | `Error` atau *typed error* `Writable` |
| `assert_raises(contains=text)` | Blok melempar error yang teksnya memuat `text` | `Error` atau *typed error* `Writable` |
| `assert_raises[T]()` | Blok melempar error bertipe `T` | `Writable` `T` |
| `assert_raises(error=value)` | Blok melempar error yang sama dengan `value` | `Equatable & Writable` |
| `assert_raises(check=f)` | Blok melempar error `e` di mana `f(e)` benar | `Writable`; `f` bertipe `def(E) -> Bool` |

## Example

Berikut adalah contoh implementasi kode pengujian menggunakan `std.testing` pada Mojo:

### code snipet 1
Menonaktifkan pembacaan CLI flags bawaan ketika file test membutuhkan argumen baris perintahnya sendiri:
```mojo
def main() raises:
    TestSuite.discover_tests[__functions_in_module()](
        cli_args=List[StaticString]()
    ).run()
```

### code snipet 2
Menggunakan `generate_report()` untuk mengakses hasil pengujian di dalam kode sambil memastikan *linear type* `TestSuite` diakhiri pada kedua jalur (`try` dan `except`):
```mojo
from std.testing import TestSuite
from std.testing.suite import TestSuiteReport


def main() raises:
    var suite = TestSuite.discover_tests[__functions_in_module()]()
    var report: TestSuiteReport
    try:
        report = suite.generate_report()
    except e:
        suite^.abandon()
        raise e^
    suite^.abandon()
    print(report.passed, "passed,", report.failures, "failed")
```

### code snipet 3
Membuat fungsi helper pengujian yang meneruskan `location=call_location()` dengan anotasi `@inline(.always)` agar lokasi kegagalan menunjuk ke baris test pemanggil:
```mojo
from std.reflection import call_location
from std.testing import assert_equal


@inline(.always)
def assert_port(text: StringSpan, expected: Int) raises:
    assert_equal(Int(String(text)), expected, location=call_location())
```

### code snipet 4
Contoh penggunaan berbagai fungsi *assertion* dasar dan perbandingan *floating-point* dalam satu fungsi test:
```mojo
from std.testing import assert_true, assert_equal, assert_almost_equal


def test_assertions() raises:
    assert_true(10 > 5, msg="10 harus lebih besar dari 5")
    assert_equal(Optional[Int](42), 42)
    assert_almost_equal(0.1 + 0.2, 0.3, atol=1e-08, rtol=1e-05)
```

### code snipet 5
Contoh menjalankan file test dengan *command-line flags* bawaan:
```bash
mojo run test_file.mojo --only test_assertions
mojo run test_file.mojo --skip test_slow
mojo run test_file.mojo --skip-all
```

## Security and Privacy

- **Isolasi & Keterbatasan Keamanan Eksekusi:** `std.testing` tidak menyediakan fitur *timeout* maupun *output capture*. Test yang mengalami *infinite loop* atau *abort* akan menghentikan seluruh eksekusi tanpa menghasilkan laporan (*crash* di `stderr` dan pesan abort di `stdout`).
- **Validasi Argumen CLI:** Karena default `cli_args` langsung membaca `sys.argv()`, penggunaan argumen tidak dikenal atau lebih dari satu flag akan langsung dihentikan sebelum ada test yang dijalankan (exit status `1`), mencegah perilaku eksekusi yang tidak diharapkan.
- **Privasi Data di Log:** Saat terjadi kegagalan *assertion* seperti `assert_equal()`, nilai kiri dan kanan akan dicetak secara utuh ke `stderr` beserta petunjuk `MODULAR_DEBUG=stack-trace-on-error`. Hindari membandingkan data sensitif (seperti token atau kredensial) secara langsung di dalam pesan `msg` atau nilai assertion tanpa penyamaran.

## Technical Summary

- **Test Discovery Runtime:** Proses penemuan test oleh `discover_tests()` berjalan saat `main()` dieksekusi. Pelanggaran signature (`nonconforming signature`) terdeteksi sebagai *runtime error* dan membatalkan seluruh eksekusi test.
- **Aturan Ketat CLI Flags:** Hanya diizinkan **satu flag** tepat setelah nama file, nama test harus dipisah spasi dan cocok persis. Flag kedua akan dianggap sebagai nama test dan memicu kegagalan.
- **Format & Keluaran Report:**
  - *No failures:* Dicetak ke `stdout` (kecuali `quiet=True`), exit status `0`.
  - *Failed test:* Dicetak ke `stderr` sebagai pesan *unhandled error*, exit status `1`.
  - *Invalid flags:* Pesan error flag dicetak ke `stderr` tanpa report, exit status `1`.
  - *Abort:* Tanpa report, pesan abort di `stdout`, *crash report* di `stderr`, exit status *nonzero*.
- **Rumus Perbandingan Floating-Point:** `assert_almost_equal()` lulus jika memenuhi kondisi berikut di setiap lane:
  $$\vert{}\text{lhs} - \text{rhs}\vert{} \le \max(\text{rtol} \cdot \max(\vert{}\text{lhs}\vert{}, \vert{}\text{rhs}\vert{}), \text{atol})$$
  Nilai `NaN` tidak pernah dianggap sama dengan `NaN` kecuali `equal_nan=True`.
- **Static Error Matching:** Bentuk `assert_raises[T]()`, `error=`, dan `check=` mencocokkan tipe error statis blok `with`. Fungsi dengan `raises` biasa menghasilkan tipe `Error`, sehingga tidak cocok dengan `[T]`.

## Spesifications

- **Modul Sumber:** `std.testing` dan `std.testing.suite` (`TestSuiteReport`).
- **Modul Pendukung Lokasi:** `std.reflection` (`call_location()`).
- **Wajib Tipe Signature Test:** `def() thin raises`.
- **Format Presisi Waktu Laporan:** Milidetik dengan 3 angka desimal (test yang lebih cepat dari 1 mikrodetik dilaporkan sebagai `0.001`).
- **Pewarnaan Terminal:** Laporan dan penandaan perbedaan karakter pada `assert_equal()` hanya menggunakan warna jika `stdout` adalah terminal interaktif.
- **Overload Khusus `assert_equal()`:** Mendukung `Optional[T]` (nilai kosong dilaporkan sebagai `None`), dua nilai `Span`, dua nilai `StringSpan`, serta dua list `StringSpan`.
- **Keterbatasan Spesifikasi:**
  - Tidak ada perintah test runner lintas file (wajib dijalankan per file via `mojo run`).
  - Tidak mendukung *setup*, *teardown*, *fixtures*, atau *parameterized tests*.
  - Tidak mendukung *mocking*, *doctests*, pengujian *abort*, dan pengujian *compile-fail*.
  - Tidak mendukung eksekusi paralel, *code coverage*, maupun format laporan *machine-readable*.
  - `assert_raises()` tidak dapat dikompilasi untuk *typed error* yang tidak memenuhi trait `Writable` (harus memakai `try`/`except`).

## Compability

Tabel berikut merangkum kompatibilitas `std.testing` terhadap tipe data, sistem terminal, dan alur kerja eksekusi lain:

| Teknologi / Fitur | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Python (`PythonObject`) | Kompatibel | Didukung secara khusus melalui `assert_equal_pyobj(lhs, rhs, msg="")`. |
| Tipe Integer pada `assert_almost_equal()` | Tidak Kompatibel | Hanya menerima floating-point scalar/SIMD; untuk integer wajib memakai `assert_equal()`. |
| `Span`, `StringSpan`, & `Optional[T]` | Kompatibel | Didukung melalui overload tambahan pada `assert_equal()`, tetapi overload `Span` tidak menerima argumen `location`. |
| Typed Error non-`Writable` pada `assert_raises()` | Tidak Kompatibel | Tidak dapat dikompilasi; gunakan blok `try` dan `except` secara manual. |
| Fungsi dengan `raises` biasa + `assert_raises[T]()` | Tidak Kompatibel | Fungsi `raises` biasa bertipe `Error`, tidak cocok dengan tipe statis `T`. |
| Terminal Non-Interaktif / CI/CD | Kompatibel (Terbatas) | Pewarnaan ANSI dimatikan otomatis, namun belum tersedia format *machine-readable* (misal JSON/JUnit XML). |
| Custom CLI Arguments | Kompatibel (Manual) | Memerlukan pemberian `cli_args` terpisah (misal `List[StaticString]()`) agar tidak bentrok dengan `sys.argv()`. |

## Reference

- Modular. (2026). *Mojo testing reference (std.testing)*. Modular Documentation. https://docs.modular.com/mojo/manual/testing/reference
- Modular. (2026). *Mojo standard library: std.testing & std.reflection*. Modular Documentation. https://docs.modular.com/mojo/stdlib/testing/