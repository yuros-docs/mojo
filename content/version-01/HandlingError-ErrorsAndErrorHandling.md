---
date: 2026-12-27 09:00:00 +0700
title: Error dan Penanganan Error
group: Handling Errors
sorts: 27
terms: programming
owner: Nayla Dwi Maharani 
description: Cara Memunculkan dan menangani error di mojo, termasuk error bertipe, enum, union, never, dan stack trace 
--- 

# General
Mojo merepresentasikan error sebagai nilai, tepatnya sebagai nilai kembalian alternatif dari fungsi. Berbeda dengan exception di C++ atau Java yang melakukan stack unwinding, error Mojo tidak memerlukan penelusuran mundur call stack yang mahal. Biaya runtime-nya serendah mengembalikan dan memeriksa satu Bool tambahan. Desain ini juga memungkinkan penanganan error di konteks tanpa exception tradisional, seperti kernel GPU.

Error menghentikan alur eksekusi normal. Jika ada penanganan error di fungsi saat ini, eksekusi berlanjut di sana. Jika tidak, error merambat ke fungsi pemanggil, dan seterusnya. Jika tidak ada yang menangkapnya, program berhenti dengan kode keluar bukan nol dan mencetak pesan error.

Untuk mengelola sumber daya dengan aman memakai pernyataan with, lihat context manager pada bagian Reference.

Memunculkan error

Tipe bawaan Error adalah tipe error default di Mojo. Ia membawa pesan teks yang menjelaskan masalah dan cocok untuk penanganan error sederhana di tingkat aplikasi.

Error bisa dimunculkan dengan initializer atau singkatan literal string, dan keduanya setara. Compiler otomatis membungkus literal string dalam Error. Nilai apa pun yang memenuhi Writable juga bisa dikonversi implisit menjadi Error.

Deklarasi raises memberi tahu Mojo bahwa fungsi mungkin memunculkan error. Fungsi Mojo tidak dibatasi pada tipe error tertentu; tipe apa pun bisa dikembalikan sebagai error.

Menangani error

Mojo memakai try/except untuk mendeteksi dan menangani error. Wajib menyertakan except, finally, atau keduanya, sedangkan else opsional.

try berisi kode yang mungkin memunculkan error. Jika ada error, eksekusi berhenti di titik raise lalu lanjut ke except atau finally.
except hanya berjalan jika terjadi error. Dengan except as e:, error diikat ke variabel e. Satu try bisa punya beberapa klausa except untuk tipe berbeda.
else hanya berjalan jika tidak ada error. Klausa ini dilewati jika try keluar lewat continue, break, atau return.
finally berjalan apa pun hasilnya, termasuk saat klausa lain keluar lewat continue, break, return, atau memunculkan error baru. Gunakan untuk melepaskan sumber daya.

Error yang ditangkap bisa dilempar ulang dengan raise e, atau diganti dengan error lain. Melempar ulang akan menyalin error, yang murah karena pesan dan stack trace opsionalnya memakai reference counting. Untuk menghindari salinan, gunakan sigil transfer raise e^. Tipe error kustom yang tidak memenuhi ImplicitlyCopyable wajib memakai sigil ini.

Sintaks lama except e: (dengan e bukan nama tipe) masih didukung dan berfungsi seperti except as e:. Ini berbeda dari except TypeName:, yang menangani tipe error tertentu.

Error bertipe

Setiap fungsi hanya boleh mendeklarasikan satu tipe error. Jika butuh lebih dari pesan string, definisikan tipe error sendiri dari struct, enum, union, atau tipe lain. Tidak perlu kelas dasar atau trait khusus, tetapi error sebaiknya mengimplementasikan Writable agar pesannya terbaca.

Decorator @fieldwise_init membuat __init__() dengan argumen untuk tiap field. Error bertipe berfungsi di GPU dan perangkat embedded selama menghindari tipe beralokasi heap seperti String.

Tipe error dideklarasikan dengan raises TipeError. Fungsi Mojo secara bawaan tidak raise. Compiler memastikan setiap error yang bisa muncul bertipe sama dengan deklarasi atau bisa dikonversi implisit ke tipe itu. Fungsi yang tidak raise tetapi memanggil fungsi yang raise harus menangani errornya sendiri.

Compiler menginferensi tipe error dari fungsi yang dipanggil, sehingga except as e: memberi nilai error bertipe penuh tanpa casting. Jika tipenya Writable, e bisa langsung dicetak dengan print().

Menangani beberapa tipe error

Beri satu klausa except untuk tiap tipe, misalnya except ValidationError as e:. as e boleh dihilangkan jika tipenya nama struct polos. Untuk alias tipe, parameter tipe, atau tipe berkualifikasi/berparameter, tetap tulis binding agar tidak dianggap sintaks lama.

Mojo menjalankan klausa pertama yang cocok. Semua tipe error dari blok try harus ditangani, walaupun fungsi pembungkusnya raises. Untuk meneruskan error ke pemanggil, lempar ulang dengan raise. Klausa except tanpa tipe menangkap sisanya. Urutkan dari yang paling spesifik ke paling umum; klausa yang tidak mungkin tercapai memicu peringatan compiler.

Jika suatu tipe error bisa dikonversi implisit ke tipe pada klausa, Mojo menganggapnya cocok dan mengonversinya.

Beberapa kondisi error

Karena hanya satu tipe per klausa raises, beberapa jenis kegagalan harus diwakili dalam satu tipe:

Enum sederhana dan efisien jika hanya perlu membedakan kondisi. Case-nya tidak membawa data, dan Writable bawaannya menulis nama tipe serta case.
Union dipakai jika tiap kondisi membawa data berbeda. Setiap case membawa payload.

Keduanya ditangani dengan match. Union juga bisa digabung dengan except bertipe: fungsi menangkap error dari API berbeda lalu memunculkannya sebagai case union miliknya.

Tipe Never

Never adalah tipe tanpa initializer sehingga tidak bisa diinstansiasi. raises TipeError -> Never berarti fungsi selalu raise. raises Never -> Tipe berarti fungsi tidak pernah raise, sama dengan tidak menulis raises.

Fungsi ber--> Never tidak boleh berakhir dengan return; ia harus raise di setiap jalur atau berulang tanpa henti. Karena Never bisa menggantikan tipe apa pun, fungsi ini bisa dipakai di tempat nilai kembalian.

Raises parametrik

Fungsi berparameter bisa meneruskan tipe error dari argumen fungsinya ke pemanggil. Tipe fungsinya memakai thin karena argumennya adalah fungsi yang tidak menangkap (noncapturing). Jika argumen tidak raise, compiler menginferensi Never, sehingga tidak perlu try.

Interaksi error bertipe dan Error

Untuk meneruskan error yang tidak bisa dikonversi implisit, tangkap lalu munculkan tipe sendiri (bungkus di batas API).

Hindari raises polos pada fungsi yang memanggil fungsi ber-error bertipe. Akibatnya terjadi type erasure: compiler melupakan tipe spesifiknya, sehingga field tidak bisa diakses, walaupun pesan Writable tetap dipertahankan. Penghapusan tipe hanya memengaruhi error tak tertangkap yang merambat lewat fungsi raises polos.

Saat satu except as e menangani beberapa tipe, Mojo mencari tipe bersama dengan membandingkan secara berpasangan sesuai urutan kode. Jika salah satu bisa dikonversi implisit ke yang lain, hasilnya tipe tujuan. Jika tidak ada tipe bersama, dipakai Error, asalkan semua tipe bisa dikonversi ke Error.

Saran untuk basis kode campuran: gunakan raises TipeError di signature, pakai except bertipe untuk tipe yang field-nya dibutuhkan, lalu akhiri dengan except tanpa tipe.

Stack trace

Stack trace tidak dikumpulkan otomatis karena butuh alokasi heap dan menambah biaya runtime. Trace hanya tersedia untuk tipe Error, sebab dikumpulkan di dalam Error.__init__().

Mojo membuat stack trace saat segmentation fault, tetapi tidak saat error dimunculkan. Aktifkan dengan variabel lingkungan MODULAR_DEBUG=stack-trace-on-error. Karena mojo build secara bawaan membuang simbol, sertakan --debug-level full (atau -g) agar trace berguna. mojo run tidak menyertakan simbol debug di trace.

Dari kode, get_stack_trace() mengembalikan Optional[String], yang bernilai None jika trace nonaktif atau tidak tersedia.

# Atribut
| Atribut | Keterangan |
|:---|:---|
| `raises` | Menandai fungsi dapat memunculkan error |
| `raises TipeError` | Menentukan tipe error fungsi |
| `raise` | Memunculkan atau melempar ulang error |
| `try` / `except` / `else` / `finally` | Klausa penanganan error |
| `Error` | Tipe error bawaan |
| `Never` | Tipe tanpa nilai |
| `Writable` | Membuat error bisa dicetak |
| `@fieldwise_init` | Membuat initializer dari field |
| `@implicit` | Mengizinkan konversi implisit | 

# Example 
Example 1 : Memunculkan error
raise Error("file not found")
raise "file not found"

def read_file_fn(path: String) raises -> String:
    if not path:
        raise "path cannot be empty"
    return "contents of " + path

Contoh 1.1 
def bagi(a: Int, b: Int) raises -> Int:
    if b == 0:
        raise "pembagi nol"
    return a // b

def main():
    try:
        print(bagi(1, 0))
    except e:
        print(e)

Contoh 1.2
def umur(n: Int) raises:
    if n < 0:
        raise Error("umur negatif")

def main():
    try:
        umur(-1)
    except e:
        print(e)

Contoh 1.3
def stok(n: Int) raises:
    if n == 0:
        raise "stok habis"

def main():
    try:
        stok(0)
    except e:
        print(e)

Contoh 1.4
def login(sandi: String) raises:
    if sandi != "rahasia":
        raise Error("sandi salah")

def main():
    try:
        login("abc")
    except e:
        print(e)

Contoh 1.5
def ambil(d: List[Int], i: Int) raises -> Int:
    if i < 0 or i >= len(d):
        raise Error(String("indeks ", i, " di luar batas"))
    return d[i]

def main():
    try:
        print(ambil([1], 5))
    except e:
        print(e)

Example 2 : Menangani error
def process_record(id: Int) raises -> String:
    if id < 0:
        raise Error("invalid record ID: must be non-negative")
    if id > 999:
        raise Error("record not found")
    return String("record_", id)

def main():
    try:
        for id in [5, 0, 1001, -3, 42]:
            var result: String
            try:
                print()
                print("try     => id:", id)
                if id == 0:
                    continue
                result = process_record(id)
            except as e:
                if "invalid" in String(e):
                    print("except  => fatal:", e)
                    raise e
                print("except  => handled:", e)
            else:
                print("else    => success:", result)
            finally:
                print("finally => done with id:", id)
    except as e:
        print("\nre-raised error:", e)

output
try     => id: 5
else    => success: record_5
finally => done with id: 5

try     => id: 0
finally => done with id: 0

try     => id: 1001
except  => handled: record not found
finally => done with id: 1001

try     => id: -3
except  => fatal: invalid record ID: must be non-negative
finally => done with id: -3

re-raised error: invalid record ID: must be non-negative

**Fungsi bantu untuk code snipet 2.1–2.5:**
def cek(n: Int) raises -> Int:
    if n < 0:
        raise "negatif"
    return n

Contoh 2.1
def main():
    try:
        _ = cek(-1)
    except e:
        print("1:", e)

Contoh 2.2
def main():
    var h = 0
    try:
        h = cek(2)
    except e:
        print(e)
    else:
        print("2:", h)

Contoh 2.3
def main():
    try:
        _ = cek(-3)
    except e:
        print("3:", e)
    finally:
        print("3: selesai")

Contoh 2.4
def main():
    for i in range(2):
        try:
            if i == 0:
                continue
            print("4: proses", i)
        finally:
            print("4: finally", i)

Contoh 2.5
def main():
    try:
        try:
            _ = cek(-5)
        finally:
            print("5: bersih-bersih")
    except e:
        print("5:", e)

Example 3 : Melempar ulang error
try:
    var result = process_record(-1)
    print(result)
except as e:
    print("Logging error:", e)
    raise e  # re-raise

# sintaks lama
except e:
    print("Other error: ", e)

Fungsi bantu:
def gagal(pesan: String) raises:
    raise Error(pesan)

Contoh 3.1
def satu() raises:
    try:
        gagal("satu")
    except as e:
        print("log:", e)
        raise e

def main():
    try:
        satu()
    except as e:
        print(e)

Contoh 3.2
def dua() raises:
    try:
        gagal("dua")
    except as e:
        raise e^

def main():
    try:
        dua()
    except as e:
        print(e)

Contoh 3.3
def tiga() raises:
    try:
        gagal("tiga")
    except as e:
        raise Error(String("dibungkus: ", e))

def main():
    try:
        tiga()
    except as e:
        print(e)

Contoh 3.4
def empat() raises:
    try:
        gagal("empat")
    except:
        raise

def main():
    try:
        empat()
    except as e:
        print(e)

Contoh 3.5
def lima():
    try:
        gagal("lima")
    except e:
        print("lama:", e)

def main():
    lima()

Example 4 : Tipe error kustom
@fieldwise_init
struct ValidationError(Copyable, Writable):
    var field: String
    var reason: String

    def write_to(self, mut writer: Some[Writer]):
        writer.write("ValidationError(", self.field, "): ", self.reason)

def validate_username(username: String) raises ValidationError -> String:
    """Validates a username."""
    if username.byte_length() == 0:
        raise ValidationError(field="username", reason="cannot be empty")
    if username.count_codepoints() < 3:
        raise ValidationError(
            field="username", reason="must be at least 3 characters"
        )
    return username

# This doesn't compile: validate_username() can raise
def process_name(name: String):
    print(validate_username(name))

# This compiles: the error is handled
def process_name_safe(name: String):
    try:
        print(validate_username(name))
    except as e:
        print("Invalid:", e)

Contoh 4.1
@fieldwise_init
struct SaldoError(Copyable, Writable):
    var kurang: Int

    def write_to(self, mut writer: Some[Writer]):
        writer.write("SaldoError: ", self.kurang)

def tarik(n: Int) raises SaldoError -> Int:
    if n > 100:
        raise SaldoError(n)
    return n

def main():
    try:
        print(tarik(500))
    except e:
        print(e)

Contoh 4.2
@fieldwise_init
struct UmurError(Copyable, Writable):
    var umur: Int

    def write_to(self, mut writer: Some[Writer]):
        writer.write("UmurError: ", self.umur)

def daftar(n: Int) raises UmurError -> Int:
    if n < 17:
        raise UmurError(n)
    return n

def main():
    try:
        print(daftar(10))
    except e:
        print(e)

Contoh 4.3
@fieldwise_init
struct StokError(Copyable, Writable):
    var diminta: Int
 
    def write_to(self, mut writer: Some[Writer]):
        writer.write("StokError: ", self.diminta)

def beli(n: Int) raises StokError -> Int:
    if n > 5:
        raise StokError(n)
    return n

def main():
    try:
        print(beli(9))
    except e:
        print(e)

Contoh 4.4
@fieldwise_init
struct NilaiError(Copyable, Writable):
    var nilai: Int

    def write_to(self, mut writer: Some[Writer]):
        writer.write("NilaiError: ", self.nilai)

def beri_nilai(n: Int) raises NilaiError -> Int:
    if n > 100:
        raise NilaiError(n)
    return n

def main():
    try:
        print(beri_nilai(120))
    except e:
        print(e)

Contoh 4.5
@fieldwise_init
struct PortError(Copyable, Writable):
    var port: Int

    def write_to(self, mut writer: Some[Writer]):
        writer.write("PortError: ", self.port)

def buka(n: Int) raises PortError -> Int:
    if n > 65535:
        raise PortError(n)
    return n

def main():
    try:
        print(buka(70000))
    except e:
        print(e)

Contoh 5 : Menangani error bertipe
try:
    var name = validate_username("")
    print(name)
except as e:
    # e is a ValidationError: access fields directly
    print("Error in field '" + e.field + "': " + e.reason)

except as e:
    print(e)  # calls ValidationError.write_to()
output
Error in field 'username': cannot be empty
ValidationError(username): cannot be empty

Deklarasi bantu:

mojo
@fieldwise_init
struct FormError(Copyable, Writable):
    var field: String
    var kode: Int

def isi(field: String, teks: String) raises FormError:
    if not teks:
        raise FormError(field, 1)

Contoh 5.1
def main():
    try:
        isi("nama", "")
    except as e:
        print(e.field)

Contoh 5.2
def main():
    try:
        isi("email", "")
    except as e:
        print(e.field, e.kode)

Contoh 5.3
def main():
    try:
        isi("sandi", "")
    except as e:
        if e.kode == 1:
            print("wajib diisi:", e.field)

Contoh 5.4
def main():
    try:
        isi("kota", "")
    except as e:
        print(e)

Contoh 5.5
def main():
    var salah = List[String]()
    for f in ["a", "b"]:
        try:
            isi(f, "")
        except as e:
            salah.append(e.field)
    print(len(salah))

Contoh 6 : Beberapa tipe error
from std.io import IOError

def load_profile(username: String, path: String):
    try:
        var name = validate_username(username)
        var file = open(path, "r")
        print("Loading profile for", name)
        file^.close()
    except ValidationError as e:
        print("Invalid", e.field + ":", e.reason)
    except IOError as e:
        print("Can't open profile:", e)
output
Invalid username: cannot be empty

Output di atas untuk load_profile("", "profile.txt"). Jika klausa except IOError dihapus:

output
error: unhandled error types in try body: 'IOError'

Melempar ulang dan menangkap sisanya:

mojo
try:
    # ...
except ValidationError as e:
    print("Invalid", e.field + ":", e.reason)
except IOError:
    raise

try:
    # ...
except ValidationError as e:
    print("Invalid", e.field + ":", e.reason)
except as e:
    print("Other error:", e)

Deklarasi bantu:

mojo
@fieldwise_init
struct A(Copyable, Writable):
    var n: Int

@fieldwise_init
struct B(Copyable, Writable):
    var s: String

def fa() raises A:
    raise A(1)

def fb() raises B:
    raise B("b")

Contoh 6.1
def main():
    try:
        fa()
        fb()
    except A as e:
        print("A", e.n)
    except B as e:
        print("B", e.s)

Contoh 6.2
def main():
    try:
        fb()
        fa()
    except A as e:
        print("A", e.n)
    except B as e:
        print("B", e.s)

Contoh 6.3
def main():
    try:
        fa()
        fb()
    except A:
        print("ada A")
    except B:
        print("ada B")

Contoh 6.4
def main():
    try:
        fb()
        fa()
    except A as e:
        print(e.n)
    except as e:
        print("lainnya:", e)

Contoh 6.5
def main():
    try:
        try:
            fa()
            fb()
        except A:
            raise
        except B as e:
            print(e.s)
    except as e:
        print("diteruskan:", e.n)

Example 7 : Enum
enum FileError(Equatable, ImplicitlyCopyable, Writable):
    case not_found
    case permission_denied
    case already_exists

def open_file(path: String) raises FileError -> String:
    if not path:
        raise .not_found
    if path == "/secret":
        raise .permission_denied
    if path == "/existing":
        raise .already_exists
    return "Contents of " + path

try:
    print(open_file("/secret"))
except as e:
    match e:
        case .not_found:
            print("Not found:", e)
        case .permission_denied:
            print("Permission denied:", e)
        case .already_exists:
            print("Already exists:", e)
output
Permission denied: FileError.permission_denied

Contoh 7.1
enum BayarError(Equatable, ImplicitlyCopyable, Writable):
    case kartu_ditolak
    case saldo_kurang

def bayar(x: Int) raises BayarError:
    if x == 0:
        raise .kartu_ditolak
    raise .saldo_kurang

def main():
    try:
        bayar(0)
    except as e:
        match e:
            case .kartu_ditolak:
                print("kartu_ditolak")
            case .saldo_kurang:
                print("saldo_kurang")

Contoh 7.2
enum NetError(Equatable, ImplicitlyCopyable, Writable):
    case timeout
    case offline

def kirim(x: Int) raises NetError:
    if x == 0:
        raise .timeout
    raise .offline

def main():
    try:
        kirim(1)
    except as e:
        match e:
            case .timeout:
                print("timeout")
            case .offline:
                print("offline")

Contoh 7.3
enum LoginError(Equatable, ImplicitlyCopyable, Writable):
    case user_kosong
    case terkunci

def masuk(x: Int) raises LoginError:
    if x == 0:
        raise .user_kosong
    raise .terkunci

def main():
    try:
        masuk(0)
    except as e:
        match e:
            case .user_kosong:
                print("user_kosong")
            case .terkunci:
                print("terkunci")

Contoh 7.4
enum CetakError(Equatable, ImplicitlyCopyable, Writable):
    case kertas_habis
    case tinta_habis

def cetak(x: Int) raises CetakError:
    if x == 0:
        raise .kertas_habis
    raise .tinta_habis

def main():
    try:
        cetak(1)
    except as e:
        match e:
            case .kertas_habis:
                print("kertas_habis")
            case .tinta_habis:
                print("tinta_habis")

Contoh 7.5
enum LiftError(Equatable, ImplicitlyCopyable, Writable):
    case penuh
    case rusak

def naik(x: Int) raises LiftError:
    if x == 0:
        raise .penuh
    raise .rusak

def main():
    try:
        naik(0)
    except as e:
        match e:
            case .penuh:
                print("penuh")
            case .rusak:
                print("rusak")

Example 8 : Union
@fieldwise_init
struct NotFoundError(Copyable, Writable):
    var path: String

    def write_to(self, mut writer: Some[Writer]):
        writer.write("file not found: ", self.path)

@fieldwise_init
struct PermissionError(Copyable, Writable):
    var path: String
    var required_role: String

    def write_to(self, mut writer: Some[Writer]):
        writer.write(
            "permission denied on ",
            self.path,
            " (requires ",
            self.required_role,
            ")",
        )

union FileError(Copyable, Writable):
    case not_found(NotFoundError)
    case permission_denied(PermissionError)

def open_file(path: String) raises FileError -> String:
    if not path:
        raise .not_found(NotFoundError(""))
    if path == "/secret":
        raise .permission_denied(PermissionError("/secret", "admin"))
    return "Contents of " + path

try:
    print(open_file("/secret"))
except as e:
    match e:
        case .not_found(err):
            print("Not found:", err)
        case .permission_denied(err):
            print("Access denied:", err)
output
Access denied: permission denied on /secret (requires admin)
mojo
from std.io import IOError
from std.simd import TryCastSIMDError

union LoadError(Copyable, Writable):
    case io(IOError)
    case cast(TryCastSIMDError)

def load_setting(path: String, value: Int) raises LoadError -> UInt8:
    try:
        var file = open(path, "r")
        file^.close()
        return Int64(value).try_cast[.uint8]()
    except IOError as e:
        raise .io(e^)
    except TryCastSIMDError as e:
        raise .cast(e)

try:
    print("Setting:", load_setting(path, value))
except as e:
    match e:
        case .io(err):
            print("I/O error:", err)
        case .cast(err):
            print("Bad value:", err)

Dengan value 300, yang tidak muat di UInt8:

output
Bad value: out of range integral type conversion attempted

Contoh 8.1
union BayarError(Copyable, Writable):
    case ditolak(String)
    case kurang(Int)

def bayar(x: Int) raises BayarError:
    if x == 0:
        raise .ditolak("kartu")
    raise .kurang(50)

def main():
    try:
        bayar(0)
    except as e:
        match e:
            case .ditolak(v):
                print("ditolak:", v)
            case .kurang(v):
                print("kurang:", v)

Contoh 8.2
union NetError(Copyable, Writable):
    case timeout(Int)
    case host(String)

def kirim(x: Int) raises NetError:
    if x == 0:
        raise .timeout(30)
    raise .host("a.com")

def main():
    try:
        kirim(1)
    except as e:
        match e:
            case .timeout(v):
                print("timeout:", v)
            case .host(v):
                print("host:", v)

Contoh 8.3
union BacaError(Copyable, Writable):
    case hilang(String)
    case baris(Int)

def baca(x: Int) raises BacaError:
    if x == 0:
        raise .hilang("a.txt")
    raise .baris(7)

def main():
    try:
        baca(0)
    except as e:
        match e:
            case .hilang(v):
                print("hilang:", v)
            case .baris(v):
                print("baris:", v)

Contoh 8.4
union FormError(Copyable, Writable):
    case kosong(String)
    case panjang(Int)

def isi(x: Int) raises FormError:
    if x == 0:
        raise .kosong("nama")
    raise .panjang(99)

def main():
    try:
        isi(1)
    except as e:
        match e:
            case .kosong(v):
                print("kosong:", v)
            case .panjang(v):
                print("panjang:", v)

Contoh 8.5
union LiftError(Copyable, Writable):
    case lantai(Int)
    case pintu(String)

def naik(x: Int) raises LiftError:
    if x == 0:
        raise .lantai(13)
    raise .pintu("macet")

def main():
    try:
        naik(0)
    except as e:
        match e:
            case .lantai(v):
                print("lantai:", v)
            case .pintu(v):
                print("pintu:", v)

Example 9 : Tipe Never
# Always raises, never returns
def panic(msg: String) raises -> Never:
    raise Error(msg)

def get_value_or_panic(maybe: Optional[Int]) raises -> Int:
    if case .some(value) = maybe:
        return value
    # Never substitutes for Int in this branch
    panic("value is missing")

# These two signatures are equivalent:
def safe_add(a: Int, b: Int) raises Never -> Int:
    return a + b

def safe_add(a: Int, b: Int) -> Int:
    return a + b

Contoh 9.1
mojo
def panik(pesan: String) raises -> Never:
    raise Error(pesan)

def main():
    try:
        panik("gawat")
    except e:
        print(e)
code snipet 9.2
mojo
def panik(pesan: String) raises -> Never:
    raise Error(pesan)

def wajib(x: Optional[Int]) raises -> Int:
    if x:
        return x.value()
    panik("kosong")

def main():
    try:
        print(wajib(None))
    except e:
        print(e)
code snipet 9.3
mojo
def kode(n: Int) raises Int -> Never:
    raise n

def main():
    try:
        kode(7)
    except e:
        print(e)

Contoh 9.4
mojo
def tambah(a: Int, b: Int) raises Never -> Int:
    return a + b

def main():
    print(tambah(1, 2))

Contoh 9.5
mojo
def kali(a: Int, b: Int) raises Never -> Int:
    return a * b

def main():
    print(kali(3, 4))

Example 10 : Raises parametrik
def run_action[
    ErrorType: AnyType
](action: def() thin raises ErrorType -> Int) raises ErrorType -> Int:
    return action()

@fieldwise_init
struct NetworkError(Copyable, Writable):
    var code: Int

@fieldwise_init
struct ParseError(Copyable, Writable):
    var position: Int

def fetch_data() raises NetworkError -> Int:
    raise NetworkError(code=404)

def parse_config() raises ParseError -> Int:
    raise ParseError(position=42)

# ErrorType inferred as NetworkError
try:
    _ = run_action(fetch_data)
except as e:
    print("Network failure:", e)

# ErrorType inferred as ParseError
try:
    _ = run_action(parse_config)
except as e:
    print("Parse failure:", e)

def get_value() -> Int:
    return 99

# ErrorType inferred as Never: no try block needed
var result = run_action(get_value)
print("Got value:", result)
output
Got value: 99

Deklarasi bantu:
def jalankan[E: AnyType](aksi: def() thin raises E -> Int) raises E -> Int:
    return aksi()

@fieldwise_init
struct E1(Copyable, Writable):
    var n: Int

@fieldwise_init
struct E2(Copyable, Writable):
    var s: String

Contoh 10.1
def f1() raises E1 -> Int:
    raise E1(1)

def main():
    try:
        _ = jalankan(f1)
    except e:
        print(e.n)

Contoh 10.2
def f2() raises E2 -> Int:
    raise E2("dua")

def main():
    try:
        _ = jalankan(f2)
    except e:
        print(e.s)

Contoh 10.3
def f3() raises -> Int:
    raise "tiga"

def main():
    try:
        _ = jalankan(f3)
    except e:
        print(e)

Contoh 10.4
def f4() -> Int:
    return 4

def main():
    print(jalankan(f4))

Contoh 10.5
def f5() raises E1 -> Int:
    return 5

def main():
    try:
        print(jalankan(f5))
    except e:
        print(e.n)

Example 10 : Pembungkusan dan penghapusan tipe
def validate_with_error(value: Int) raises -> Int:
    if value < 0:
        raise "value cannot be negative"
    return value

def wrapped_validate(value: Int) raises ValidationError -> Int:
    try:
        return validate_with_error(value)
    except as e:
        raise ValidationError(field="value", reason=String(e))

def validate_typed(value: Int) raises ValidationError -> Int:
    if value < 0:
        raise ValidationError(field="value", reason="cannot be negative")
    return value

# Anti-pattern: bare raises erases type info at compile time
def validate_bare_raises(value: Int) raises -> Int:
    return validate_typed(value)

try:
    _ = validate_bare_raises(-5)
except as e:
    # e is typed as Error: no field access available
    # e.field would not compile here
    print(e)
output
ValidationError(value): cannot be negative

Deklarasi bantu:
@fieldwise_init
struct AppError(Copyable, Writable):
    var pesan: String

def lama(n: Int) raises -> Int:
    if n < 0:
        raise "negatif"
    return n

def baru(n: Int) raises AppError -> Int:
    if n > 9:
        raise AppError("terlalu besar")
    return n

Contoh 11.1
def bungkus(n: Int) raises AppError -> Int:
    try:
        return lama(n)
    except as e:
        raise AppError(String(e))

def main():
    try:
        _ = bungkus(-1)
    except as e:
        print(e.pesan)

Contoh 11.2
def konteks(n: Int) raises AppError -> Int:
    try:
        return lama(n)
    except as e:
        raise AppError(String("saat memuat: ", e))

def main():
    try:
        _ = konteks(-1)
    except as e:
        print(e.pesan)

Contoh 11.3
def terus(n: Int) raises AppError -> Int:
    return baru(n)

def main():
    try:
        _ = terus(10)
    except as e:
        print(e.pesan)

Contoh 11.4
def hapus(n: Int) raises -> Int:
    return baru(n)

def main():
    try:
        _ = hapus(10)
    except as e:
        print(e)

Contoh 11.5
def aman(n: Int) -> Int:
    try:
        return baru(n)
    except as e:
        print(e.pesan)
        return 0

def main():
    print(aman(10))

Example 12 : Tipe error campuran
@fieldwise_init
struct A(Writable):
    var msg: String

@fieldwise_init
struct B(Writable):
    var msg: String

    @implicit
    def __init__(out self, from_a: A):
        self.msg = String(t"converted from A: {from_a.msg}")

    @implicit
    def __init__(out self, from_c: C):
        self.msg = String(t"converted from C: {from_c.msg}")

@fieldwise_init
struct C(Writable):
    var msg: String

def raises_a() raises A:
    pass

def raises_b() raises B:
    pass

def raises_c() raises C:
    raise C("raises_c failed.")

def common_error_type():
    try:
        raises_a()  # can raise A
        raises_b()  # can raise B
        raises_c()  # raises C
    except as e:  # type_of(e) is B
        print(e)  # B(msg=converted from C: raises_c failed.)

def mixed():
    try:
        raises_a()
        raises_c()
    except as e:
        # e is typed as Error: no field access available
        print(e)
output
C(msg=raises_c failed.)

Contoh lengkap dari dokumentasi: error_interaction.mojo (lihat Reference).

Deklarasi bantu:
@fieldwise_init
struct A(Writable):
    var msg: String

@fieldwise_init
struct C(Writable):
    var msg: String

@fieldwise_init
struct B(Writable):
    var msg: String

    @implicit
    def __init__(out self, a: A):
        self.msg = "dari A: " + a.msg

    @implicit
    def __init__(out self, c: C):
        self.msg = "dari C: " + c.msg

def a() raises A:
    raise A("a")

def b() raises B:
    raise B("b")

def c() raises C:
    raise C("c")

Contoh 12.1
def main():
    try:
        a()
        b()
    except as e:
        print(e.msg)

Contoh 12.2
def main():
    try:
        b()
        c()
    except as e:
        print(e.msg)

Contoh 12.3
def main():
    try:
        c()
        b()
    except as e:
        print(e.msg)

Contoh 12.4
def main():
    try:
        a()
        c()
    except as e:
        print(e)

Contoh 12.5
def main():
    try:
        c()
        a()
    except A as e:
        print(e.msg)
    except C as e:
        print(e.msg)

Example 13 : Stack trace
def func2() raises -> None:
    raise Error("Intentional error")

def func1() raises -> None:
    func2()

def main() raises:
    func1()
sh
mojo build stacktrace_error.mojo
MODULAR_DEBUG=stack-trace-on-error ./stacktrace_error
output
#0 0x... llvm::sys::PrintStackTrace(llvm::raw_ostream&, int)
#1 0x... KGEN_CompilerRT_GetStackTrace
#2 0x... main (./stacktrace_error+...)

Unhandled exception caught during execution: Intentional error
sh
mojo build --debug-level full stacktrace_error.mojo
MODULAR_DEBUG=stack-trace-on-error ./stacktrace_error
output
#0 0x... llvm::sys::PrintStackTrace(llvm::raw_ostream&, int)
#1 0x... KGEN_CompilerRT_GetStackTrace
#2 0x... Error.__init__[...](...) .../builtin/error.mojo:159:38
#3 0x... stacktrace_error::func2() stacktrace_error.mojo:14:16
#4 0x... stacktrace_error::func1() stacktrace_error.mojo:18:10
#5 0x... stacktrace_error::main() stacktrace_error.mojo:22:10
#6 0x... __wrap_and_execute_raising_main[...](...) .../builtin/_startup.mojo:88:18
#7 0x... main .../builtin/_startup.mojo:103:4

Unhandled exception caught during execution: Intentional error

Trace dengan simbol debug menunjukkan rantai main() → func1() → func2() → Error.__init__().

Mengambil trace dari kode:

mojo
def main():
    try:
        func1()
    except as e:
        print(e)
        print("-" * 20)
        var stack_trace = e.get_stack_trace()
        if case .some(trace) = stack_trace:
            print(trace)
        else:
            print("No stack trace available")
sh
mojo build --debug-level full stacktrace_error_capture.mojo
MODULAR_DEBUG=stack-trace-on-error ./stacktrace_error_capture
output
Intentional error
--------------------
#0 0x... llvm::sys::PrintStackTrace(llvm::raw_ostream&, int)
#1 0x... KGEN_CompilerRT_GetStackTrace
#2 0x... Error.__init__[...](...) .../builtin/error.mojo:159:38
#3 0x... stacktrace_error_capture::func2() stacktrace_error_capture.mojo:14:16
#4 0x... stacktrace_error_capture::func1() stacktrace_error_capture.mojo:18:10
#5 0x... stacktrace_error_capture::main() stacktrace_error_capture.mojo:23:14
#6 0x... __wrap_and_execute_raising_main[...](...) .../builtin/_startup.mojo:88:18
#7 0x... main .../builtin/_startup.mojo:103:4

Tanpa mengaktifkan stack trace:

output
Intentional error
--------------------
No stack trace available

Fungsi bantu:
def laporkan(e: Error):
    print(e)
    var jejak = e.get_stack_trace()
    if jejak:
        print(jejak.value())
    else:
        print("tanpa stack trace")

Contoh 13.1
def muat() raises:
    raise Error("gagal muat")

def main():
    try:
        muat()
    except as e:
        laporkan(e)

Contoh 13.2
def simpan() raises:
    raise Error("gagal simpan")

def main():
    try:
        simpan()
    except as e:
        laporkan(e)

Contoh 13.3
def hapus() raises:
    raise Error("gagal hapus")

def main():
    try:
        hapus()
    except as e:
        laporkan(e)

Contoh 13.4
def kirim() raises:
    raise Error("gagal kirim")

def main():
    try:
        kirim()
    except as e:
        laporkan(e)

Contoh 13.5
def sinkron() raises:
    raise Error("gagal sinkron")

def main():
    try:
        sinkron()
    except as e:
        laporkan(e)

# Security and privacy
Tidak dibahas dalam materi 

# Technical Summary 
- Error Mojo adaelanlah nilai kembalian alternatif, tanpa stack unwinding.
- Satu fungsi hanya punya satu tipe error.
- Banyak kondisi kegagalan diwakili dengan enum atau union.
- raises polos menghapus informasi tipe pada saat kompilasi.
- Stack trace hanya tersedia untuk Error. 

# Spesifications
- Satu fungsi hanya boleh mendeklarasikan satu tipe error.
- Biaya runtime setara mengembalikan dan memeriksa satu Bool tambahan.
- Stack trace dimatikan secara bawaan; diaktifkan dengan MODULAR_DEBUG=stack-trace-on-error.

# Compability 

# Reference 
Mojo Manual – Errors and error handling (https://mojolang.org/docs/manual/errors/)