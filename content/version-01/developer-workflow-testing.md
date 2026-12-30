---
date: 2026-12-24T09:00:00+07:00
title: "Developer Workflow – Testing di Mojo"
group: "Developer Workflow"
sorts: 1
terms: "programing"
owner: Lulu Sholihatul Haya
description: "Panduan dan dokumentasi pengujian (testing) pada bahasa pemrograman Mojo menggunakan paket std.testing dan TestSuite."
---

## General

Mojo tidak memiliki *test runner* terpisah. Setiap file pengujian adalah program Mojo biasa: fungsi `main()` di dalamnya mengumpulkan fungsi-fungsi tes ke dalam sebuah `TestSuite`, menjalankannya, lalu melaporkan hasilnya. File tes dijalankan menggunakan perintah `mojo run`, sama seperti program Mojo lainnya, dan *exit status* program menentukan apakah seluruh tes lulus (`0`) atau gagal (`1`).

Paket `std.testing` menyediakan `TestSuite` serta sekumpulan fungsi *assertion* untuk memverifikasi perilaku kode. Untuk keperluan pengujian, sebaiknya pisahkan kode utama dan kode pengujian ke dalam direktori yang berbeda, misalnya:

```text
src/netutil/port.mojo
test/test_port.mojo
```

Pengujian dijalankan dengan menyertakan direktori sumber menggunakan *flag* `-I`:

```bash
mojo run -I src test/test_port.mojo
```

`TestSuite.discover_tests[__functions_in_module()]().run()` akan mendeteksi dan menjalankan seluruh fungsi tes secara berurutan dalam satu proses. Kegagalan satu tes tidak menghentikan eksekusi tes berikutnya. Jika seluruh tes lulus, laporan dicetak ke `stdout` (exit status `0`); jika ada yang gagal, *suite* melempar *error* berisi laporan ke `stderr` (exit status `1`).

## Attribute

Atribut dan aturan utama pengujian di Mojo berdasarkan dokumentasi resmi:

* **Aturan Fungsi Tes (`test_*`):**
  * Nama harus diawali dengan `test_`.
  * Tidak menerima argumen dan tidak mengembalikan nilai.
  * Wajib ditandai dengan `raises`, meskipun isi fungsinya tidak melempar *error*.
  * Wajib didefinisikan pada *module scope* (di luar `struct`). *Method* di dalam `struct` akan diabaikan oleh *discovery*.
  * Jika ada satu fungsi `test_` di *module scope* dengan *signature* yang tidak sesuai (misalnya lupa menulis `raises`), seluruh *suite* akan berhenti dan tidak ada tes yang dijalankan.
* **Fungsi Assertion (`std.testing`):**
  * `assert_equal()`: Membandingkan dua nilai yang memenuhi trait `Equatable` dan `Writable`.
  * `assert_true()` / `assert_false()`: Memeriksa kondisi boolean (berguna untuk tipe yang hanya `Equatable` tanpa `Writable`).
  * `assert_almost_equal()`: Memeriksa angka *floating-point* dan vektor `SIMD` menggunakan toleransi absolut (`atol`) dan relatif (`rtol`).
  * `assert_raises()`: *Context manager* untuk memastikan blok kode melempar *error*. Mendukung pengecekan substring (`contains=`), tipe *error* (`assert_raises[ParseError]()`), nilai *error* (`error=`), dan fungsi pengecek (`check=`).
  * Semua *assertion* (kecuali `assert_raises()`) menerima pesan opsional sebagai argumen tambahan jika pengujian gagal.
* **Flag CLI Pengendalian Eksekusi (satu flag per proses, diletakkan setelah nama file):**
  * `--only <names>`: Hanya menjalankan tes yang disebutkan (dipisah spasi).
  * `--skip <names>`: Menjalankan semua tes kecuali yang disebutkan.
  * `--skip-all`: Tidak menjalankan tes apa pun dan menandai semua sebagai `skip`.
  * *Skip* di dalam kode (`suite.skip[nama_tes]()`) memiliki prioritas lebih tinggi daripada `--only`.

## Example

Berikut adalah lima contoh kode pengujian di Mojo berdasarkan dokumentasi resmi.

### code snipet 1

**Unit Test Dasar (`src/netutil/port.mojo` dan `test/test_port.mojo`)**

```mojo
# src/netutil/port.mojo
def parse_port(text: StringSpan) raises -> Int:
    if text.byte_length() == 0:
        raise Error("empty port")
    var port = 0
    for byte in text.as_bytes():
        if byte < UInt8(ord("0")) or byte > UInt8(ord("9")):
            raise Error(t"not a digit in port: {text}")
        port = port * 10 + Int(byte) - ord("0")
        if port > 65535:
            raise Error(t"port out of range: {text}")
    if port == 0:
        raise Error(t"port out of range: {text}")
    return port
```

```mojo
# test/test_port.mojo
from netutil.port import parse_port
from std.testing import assert_equal, assert_raises, TestSuite


def test_parses_decimal_port() raises:
    assert_equal(parse_port("8080"), 8080)


def test_rejects_port_zero() raises:
    with assert_raises(contains="out of range"):
        _ = parse_port("0")


def test_rejects_non_digits() raises:
    with assert_raises(contains="not a digit"):
        _ = parse_port("80a")


def main() raises:
    TestSuite.discover_tests[__functions_in_module()]().run()
```

### code snipet 2

**Melewati Tes Secara Terprogram (`suite.skip`) dan Menjalankan di CI**

```mojo
# Di dalam test/test_port.mojo
def main() raises:
    var suite = TestSuite.discover_tests[__functions_in_module()]()
    suite.skip[test_rejects_non_digits]()
    suite^.run()
```

```bash
# Menjalankan seluruh file tes di shell script atau CI job
status=0
for file in test/test_*.mojo; do
    mojo run -I src "$file" || status=1
done
exit $status
```

### code snipet 3

**Test Double Berbasis Trait (`test/test_session.mojo`)**

```mojo
from std.testing import assert_false, assert_true, TestSuite
from std.time import perf_counter_ns


trait Clock:
    def now_seconds(self) -> Int:
        ...


struct MonotonicClock(Clock):
    def __init__(out self):
        pass

    def now_seconds(self) -> Int:
        return Int(perf_counter_ns() // 1_000_000_000)


struct FixedClock(Clock):
    var seconds: Int

    def __init__(out self, seconds: Int):
        self.seconds = seconds

    def now_seconds(self) -> Int:
        return self.seconds


def is_expired(clock: Some[Clock], expires_at: Int) -> Bool:
    return clock.now_seconds() >= expires_at


def test_session_expires_at_deadline() raises:
    assert_true(is_expired(FixedClock(1_800), expires_at=1_800))


def test_session_is_live_before_deadline() raises:
    assert_false(is_expired(FixedClock(1_799), expires_at=1_800))


def main() raises:
    TestSuite.discover_tests[__functions_in_module()]().run()
```

### code snipet 4

**Menghitung Copy dan Move (`test/test_queue.mojo`)**

```mojo
from std.testing import assert_equal, TestSuite


struct CopyCounter[origin: MutOrigin](Copyable):
    var copies: Pointer[Int, Self.origin]

    def __init__(out self, copies: Pointer[Int, Self.origin]):
        self.copies = copies

    def __init__(out self, *, copy: Self):
        self.copies = copy.copies
        self.copies[] += 1


def reverse_queue[T: Movable & Deinitable](var queue: List[T]) -> List[T]:
    var reversed = List[T](capacity=len(queue))
    while len(queue) > 0:
        reversed.append(queue.pop())
    return reversed^


def test_reverse_queue_moves_without_copying() raises:
    var copies = 0
    var queue = List[CopyCounter[origin_of(copies)]]()
    queue.append(CopyCounter(Pointer(to=copies)))
    queue.append(CopyCounter(Pointer(to=copies)))
    var reversed = reverse_queue(queue^)
    assert_equal(copies, 0)
    assert_equal(len(reversed), 2)


def main() raises:
    TestSuite.discover_tests[__functions_in_module()]().run()
```

### code snipet 5

**Pengujian dengan Input Acak Terkendali (`test/test_port_random.mojo`)**

```mojo
from netutil.port import parse_port
from std.random import random_si64, seed
from std.testing import assert_equal, TestSuite


def test_round_trips_random_ports() raises:
    seed(20261124)
    for _ in range(1000):
        var port = Int(random_si64(1, 65535))
        assert_equal(parse_port(String(port)), port)


def main() raises:
    TestSuite.discover_tests[__functions_in_module()]().run()
```

## Security and Privacy

* **Isolasi Eksekusi & Data Tes:** Pengujian disarankan menggunakan *test double* (seperti `FixedClock`) atau input acak deterministik (`seed()`) alih-alih bergantung pada layanan jaringan nyata, jam sistem acak, atau data sensitif produksi.
* **Keterbatasan `abort()`:** Pemanggilan `abort()` akan langsung menghentikan proses pengujian tanpa mencetak laporan hasil tes sebelumnya, sehingga berpotensi menyembunyikan informasi kegagalan. Pastikan jalur *error* yang diuji menggunakan mekanisme `raises`, bukan `abort()`.
* **Akses Helper Internal:** Awalan garis bawah (`_helper()`) di Mojo hanyalah konvensi penamaan, bukan pembatasan akses keamanan. File tes tetap dapat mengimpor dan menguji fungsi internal tersebut secara langsung.

## Technical Summary

* **Model Eksekusi:** Berjalan berurutan dalam satu proses melalui `mojo run`. Laporan memuat status (`pass`, `fail`, atau `skip`), waktu eksekusi dalam milidetik, serta lokasi baris dan kolom jika terjadi kegagalan *assertion*.
* **Kompatibilitas Tipe Statis pada Error:** `assert_raises()` mencocokkan tipe *error* statis bloknya. Fungsi dengan deklarasi `raises` biasa menghasilkan tipe `Error`, sehingga untuk menguji tipe kustom seperti `ParseError`, fungsi tersebut harus dideklarasikan `raises ParseError`. Selain itu, tipe *error* wajib memenuhi trait `Writable`.
* **Pengujian Manajemen Memori:** Dengan menggunakan `Pointer` dan parameter `origin` (seperti `CopyCounter`), pengembang dapat memverifikasi secara langsung bahwa struktur data atau algoritma generik melakukan *move* tanpa *copy* yang tidak perlu, maupun menghitung pemanggilan `__deinit__()`.
* **Determinisme RNG:** Seluruh tes dalam satu file berbagi satu *random number generator* (RNG). Memanggil `seed()` di awal setiap tes acak mencegah ketergantungan urutan eksekusi, terutama saat menjalankan satu tes spesifik dengan `--only`.
* **Tanpa Mocking Library & Fitur Runner Berat:** Resolusi panggilan di Mojo dilakukan saat *compile time*, sehingga *mocking* runtime tidak tersedia dan digantikan oleh `trait`. Fitur seperti *coverage*, *parallel execution*, *timeout*, *doctest*, dan laporan mesin (seperti JUnit XML) belum tersedia secara bawaan.

## Spesifications

* **Bahasa Pemrograman:** Mojo
* **Paket Standar Utama:** `std.testing` (`TestSuite`, `assert_equal`, `assert_true`, `assert_false`, `assert_almost_equal`, `assert_raises`)
* **Paket Pendukung pada Contoh:** `std.time` (`perf_counter_ns`), `std.random` (`random_si64`, `seed`)
* **Perintah Eksekusi:** `mojo run -I src <path/to/test_file.mojo> [flag]`
* **Exit Status:** `0` (seluruh tes lulus, laporan di `stdout`), `1` (ada tes gagal, laporan di `stderr`)
* **Format Warna Output:** Otomatis aktif hanya saat `stdout` terhubung ke terminal (teks polos pada log CI)

## Compability

| Fitur / Konsep Pengujian | Framework Umum (mis. pytest/JUnit) | Mojo (`std.testing`) |
| :--- | :--- | :--- |
| **Test Runner Terpisah** | Tersedia (`pytest`, `mvn test`) | Tidak ada; jalankan tiap file via `mojo run` |
| **Setup / Teardown / Fixtures** | Tersedia | Tidak ada; gunakan fungsi *helper* dan destruktor |
| **Parameterized Tests** | Tersedia (`@parametrize`) | Tidak ada; gunakan *loop* dalam tes atau fungsi *helper* |
| **Mocks & Monkeypatching** | Tersedia secara *runtime* | Tidak ada; gunakan `trait` dan *test double* (untuk Python: `unittest.mock`) |
| **Doctests** | Tersedia | Tidak ada; salin contoh ke file tes untuk diverifikasi |
| **Expect Exception** | Tersedia | Tersedia via `assert_raises()` (cek teks, tipe, nilai, atau *field*) |
| **Expected-Failure / Crash (`abort`)** | Sebagian tersedia | Tidak ada; `abort()` menghentikan seluruh proses |
| **Output Capture, Timeout, Parallel** | Tersedia | Tidak ada |
| **Code Coverage & JUnit XML** | Tersedia | Tidak ada; CI mengandalkan *exit status* |
| **Akses Fungsi Private (`_helper`)** | Dibatasi/bergantung bahasa | Dapat diimpor langsung (hanya konvensi penamaan) |

## Reference

- Modular. (2026). *Testing – Mojo Documentation*. Modular Docs.
- Modular. (2026). *std.testing API Reference*. Modular Docs.