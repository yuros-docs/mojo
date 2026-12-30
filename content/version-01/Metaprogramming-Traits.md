---
date: 2026-12-24T09:00:00+07:00
title: traits
group: metaprogramming
sorts: 33
terms: programming
owner: nayla dwi maharani
description: kontrak tipe di mojo, implementasi bawaan, penyempurnaan, dan komposisi trait
---

## General
Trait mendefinisikan kontrak antara tipe dan kode yang menggunakannya. Kontrak tersebut menjelaskan perilaku, misalnya metode yang wajib disediakan suatu tipe, serta tipe terkait (*associated type*) dan konstanta. Ketika sebuah tipe mematuhi (*conform*) suatu trait, kompiler memverifikasi bahwa tipe itu memenuhi semua persyaratan, sehingga kode dapat *mengandalkan* antarmuka trait tersebut.

Trait adalah jalan Mojo menuju polimorfisme. Dengan trait, kamu dapat menulis kode yang bekerja pada banyak tipe tanpa bergantung pada detail implementasi di luar kontrak. Trait sangat penting untuk tipe dan fungsi berparameter. Dengan membatasi tipe berparameter pada satu trait atau lebih, kamu memberi kompiler informasi yang dibutuhkan untuk menalar tipe tersebut dan memastikan kodenya aman dan benar.

Bayangkan kamu menulis kode untuk berbagai merek sensor. Setiap sensor memiliki implementasi sendiri. Semuanya dapat menghasilkan pembacaan, yaitu nilai saat program berjalan (*run-time*) seperti sudut defleksi. Semuanya juga melaporkan rentang galat standar, yaitu konstanta saat kompilasi (*compile-time*) yang khas untuk perangkat tersebut.

Setiap sensor juga mendeklarasikan *tipe* pengukuran yang menentukan cara pembacaan ditafsirkan. Ada sensor yang mengukur sudut, ada pula yang mengukur jarak atau tekanan. Kodemu tidak perlu peduli bagaimana suatu sensor bekerja atau merepresentasikan pengukurannya. Pengukuran sudut, misalnya, bisa memakai derajat, radian, atau gradian. Kode hanya perlu tahu bahwa setiap sensor menyediakan operasi dan informasi yang diperlukan.

Trait menyatakan persyaratan itu sebagai satu kontrak. Kamu tidak perlu menulis fungsi untuk setiap tipe sensor. Cukup tulis satu fungsi terhadap trait, lalu semua tipe yang mematuhinya dapat memakainya. Mojo memverifikasi bahwa setiap metode, tipe terkait, dan nilai compile-time yang diwajibkan tersedia, sehingga kode dapat memakainya tanpa beban runtime atau pemeriksaan kemampuan.

Trait merupakan salah satu fondasi penggunaan ulang kode di Mojo. Kamu menulis kode berdasarkan apa yang diwajibkan trait, bukan dengan menyebutkan tipe konkret satu per satu. Kode menjadi fleksibel sekaligus tetap benar saat kompilasi.

**Mendefinisikan trait**
Trait memungkinkan kompiler menalar bentuk dan kemampuan suatu tipe: metode, tipe terkait, dan nilai compile-time. Deklarasikan trait dengan kata kunci `trait`, diikuti nama dan blok persyaratan:

> Lihat Example, Kode 1.

Tiga titik menandai bahwa `fetch_reading()` wajib diimplementasikan. `DeflectionSensing` tidak mengatur bagaimana tipe menghasilkan nilai, hanya bahwa tipe yang mematuhinya harus mampu melakukannya.

**Perilaku khusus domain**
Trait dapat menyediakan implementasi bawaan (*default*) berdasarkan informasi yang diketahuinya tentang tipe yang mematuhinya. Implementasi bawaan boleh memanggil metode wajib lain, tetapi tidak boleh memanggil metode di luar kontrak trait.

Metode bawaan cocok untuk perilaku khusus domain yang dapat dinyatakan dengan persyaratan trait. Contohnya, `within_tolerance()` memvalidasi pembacaan sensor saat ini:

> Lihat Example, Kode 2.

Tipe yang mematuhi trait mewarisi implementasi bawaan dan boleh menimpanya (*override*).

Mojo tidak menyediakan cara memanggil implementasi bawaan dari metode yang menimpanya.

**Menyempurnakan trait lain**

Sebuah trait dapat menyempurnakan (*refine*) trait lain, artinya mewarisi semua persyaratannya sambil menambahkan yang baru. Contohnya, `CalibratableDeflectionSensing` melakukan semua yang dilakukan `DeflectionSensing`, tetapi juga mewajibkan metode `calibrate()`:

> Lihat Example, Kode 3.

`EddyCurrentSensor` harus mengimplementasikan `calibrate()` dan juga memenuhi semua persyaratan `DeflectionSensing`. Ia mewarisi `within_tolerance()`, yang memanggil `fetch_reading()` dan memakai konstanta `absolute_tolerance`.

**Kontrak trait**

Kontrak trait terdiri atas metode dan tiga jenis anggota compile-time: tipe terkait, nilai compile-time wajib, dan konstanta compile-time bersama.

Metode dapat bersifat wajib atau disediakan. Metode wajib harus diimplementasikan oleh setiap tipe yang mematuhi trait. Metode yang disediakan memiliki implementasi bawaan yang boleh ditimpa.

Anggota compile-time bisa mewajibkan setiap tipe menyediakan nilainya sendiri, atau mendefinisikan satu nilai yang dipakai bersama.

- **Metode wajib** memakai elipsis `...` sebagai isinya.

  > Lihat Example, Kode 4.

- **Metode yang disediakan** diimplementasikan di dalam trait. Implementasi kosong (*no-op*) pun sah.

  > Lihat Example, Kode 5.

- **Tipe terkait** mewajibkan tipe mendeklarasikan tipe turunan. Paling sering dipakai pada koleksi, saat koleksi berparameter mendeklarasikan tipe elemennya.

  > Lihat Example, Kode 6.

  > **Catatan penerjemah:** contoh di atas disalin dari halaman asli, tetapi ditolak oleh kompiler Mojo 1.3.0. Penulisan yang diterima adalah `comptime Element: Movable`.

- **Nilai compile-time wajib** harus didefinisikan oleh setiap tipe. Sering dipakai untuk nilai yang berbeda antar-implementasi.

  > Lihat Example, Kode 7.

- **Konstanta compile-time bersama** didefinisikan oleh trait dan dipakai semua tipe.

  > Lihat Example, Kode 8.

Trait yang tidak mendeklarasikan satu pun elemen di atas disebut **trait penanda** (*marker trait*). Ia tidak mewajibkan apa pun, melainkan menandai bahwa suatu tipe memiliki sifat atau kemampuan tertentu.

**Mematuhi trait**

Struct mematuhi trait dengan mencantumkannya dalam tanda kurung setelah nama struct dan mengimplementasikan metode wajibnya:

> Lihat Example, Kode 9.

Jika struct mengaku mematuhi `DeflectionSensing` tetapi tidak mengimplementasikan `fetch_reading()`, kode tidak akan terkompilasi. Saat kompilasi, Mojo memverifikasi bahwa `CapacitiveSensor` memenuhi semua persyaratan, termasuk metode dan elemen comptime.

Trait tidak memakai *duck typing*. Struct yang punya `fetch_reading()` tetapi tidak mendeklarasikan `DeflectionSensing` tidak dianggap mematuhinya.

**Anggota comptime wajib**

Definisikan nilai comptime wajib langsung pada tipe dengan `comptime nama = nilai`. Misalnya, jika `Pausable` mewajibkan `max_pause_seconds`, deklarasinya seperti ini:

> Lihat Example, Kode 10.

**Memberi parameter pada fungsi dan tipe dengan trait**

Dengan trait `DeflectionSensing`, kamu dapat membuat tipe untuk sensor tertentu, seperti `CapacitiveSensor` atau `EddyCurrentSensor`.

Karena mematuhi trait, setiap tipe mengimplementasikan semua metode dan anggota comptime wajib. Kontrak bersama ini memungkinkan satu fungsi bekerja untuk semuanya:

> Lihat Example, Kode 11.

Karena semua sensor mematuhi `DeflectionSensing`, kompiler tahu bahwa `fetch_reading()` tersedia:

> Lihat Example, Kode 12.

Pemanggilan tidak memakai kurung siku karena kompiler menyimpulkan `SensorType` dari argumen.

Gunakan singkatan `Some[]` jika kamu tidak perlu menamai tipenya:

> Lihat Example, Kode 13.

Gunakan bentuk bernama jika tipe itu perlu dirujuk lagi, misalnya untuk mewajibkan dua argumen bertipe *sama*:

> Lihat Example, Kode 14.

**Menggabungkan trait**

Sebuah parameter dapat mewajibkan lebih dari satu trait. Gunakan ampersand (`&`) untuk menggabungkannya. Tipe yang diberikan harus mematuhi semua trait dalam gabungan tersebut.

Misalnya, definisikan trait `Loggable` lalu wajibkan sensor mematuhi `DeflectionSensing` dan `Loggable`:

> Lihat Example, Kode 15.

Penyempurnaan dan komposisi menyelesaikan masalah yang berbeda. Gunakan penyempurnaan ketika satu trait secara alami memperluas trait lain dan hubungan itu selalu berlaku. Gunakan komposisi ketika fungsi atau tipe memerlukan beberapa kemampuan yang berdiri sendiri.

**Menggunakan ulang komposisi trait**

Jika kombinasi yang sama dipakai di beberapa tempat, beri nama dengan deklarasi `comptime`:

> Lihat Example, Kode 16.

`SensorLike` bukan trait baru, melainkan singkatan dari `DeflectionSensing & Loggable`. Tipe yang mematuhi keduanya otomatis memenuhi `SensorLike` tanpa deklarasi tambahan.

**Implementasi bawaan**

Trait dapat menyediakan implementasi yang langsung berfungsi, bukan hanya mewajibkannya:

> Lihat Example, Kode 17.

`BasicSensor` mematuhi trait tanpa mengimplementasikan `log()`. Ia mewarisi implementasi dari trait, tetapi tipe mana pun boleh menimpanya dengan `log()` sendiri.

Implementasi bawaan dapat berkonflik. Jika sebuah tipe mematuhi dua trait yang menyediakan metode yang sama, Mojo tidak akan memilih salah satunya:

> Lihat Example, Kode 18.

Selesaikan konflik dengan mengimplementasikan `restart()` pada `Gateway`. Implementasimu menimpa kedua bawaan.

**Hal yang perlu diketahui**

**Trait tidak bisa ditambahkan ke tipe yang sudah ada.** Kepatuhan dideklarasikan di tempat tipe didefinisikan. Kamu tidak bisa membuat `Float64`, `Int`, atau tipe lain yang bukan milikmu mematuhi trait baru belakangan.

**Kepatuhan bersifat eksplisit.** Struct yang kebetulan mengimplementasikan `fetch_reading()` tidak mematuhi `DeflectionSensing` kecuali mendeklarasikannya. Mojo memeriksa deklarasi, bukan hanya kecocokan nama metode.

**Trait bersifat semua atau tidak sama sekali.** Tipe harus memenuhi setiap persyaratan, baik dengan mengimplementasikannya langsung maupun mewarisi implementasi bawaan. Tidak ada kepatuhan sebagian.

## Attribute

| Atribut | Nilai |
|---|---|
| Sumber asli | [Mojo Manual – Traits](https://mojolang.org/docs/manual/traits/) |
| Penerbit | Modular |
| Lisensi | Apache 2.0 with LLVM Exceptions |
| Bahasa dokumen | Indonesia (terjemahan) |
| Bahasa pemrograman | Mojo |
| Contoh tambahan | Bukan dari dokumentasi asli |

## Example
**Example 1: Mendefinisikan trait**
**Contoh utama (Kode 1)**
```mojo
trait DeflectionSensing:
    def fetch_reading(self) -> Float64:
        ...
```

**code snippet 1**

```mojo
trait Greeting:
    def greet(self) -> String:
        ...

@fieldwise_init
struct Friend(Greeting):
    def greet(self) -> String:
        return "Halo!"

def main():
    print(Friend().greet())  # Halo!
```

Output:

```output
Halo!
```

**code snippet 2**

```mojo
trait Shape:
    def area(self) -> Float64:
        ...

@fieldwise_init
struct Square(Shape):
    var side: Float64

    def area(self) -> Float64:
        return self.side * self.side

def main():
    print(Square(4.0).area())  # 16.0
```

Output:

```output
16.0
```

**code snippet 3**

```mojo
trait Animal:
    def sound(self) -> String:
        ...

@fieldwise_init
struct Cat(Animal):
    def sound(self) -> String:
        return "Meong"

def main():
    print(Cat().sound())  # Meong
```

Output:

```output
Meong
```

**code snippet 4**

```mojo
trait Borrowable:
    def is_available(self) -> Bool:
        ...

@fieldwise_init
struct Book(Borrowable):
    var copies: Int

    def is_available(self) -> Bool:
        return self.copies > 0

def main():
    print(Book(3).is_available())  # True
```

Output:

```output
True
```

**code snippet 5**

```mojo
trait Counter:
    def increment(mut self):
        ...

@fieldwise_init
struct Visitor(Counter):
    var total: Int

    def increment(mut self):
        self.total += 1

def main():
    var v = Visitor(0)
    v.increment()
    print(v.total)  # 1
```

Output:

```output
1
```

**Example 2: Perilaku khusus domain**
**Contoh utama (Kode 2)**
```mojo
trait DeflectionSensing:
    def fetch_reading(self) -> Float64:
        ...

    comptime absolute_tolerance: Float64 = 0.05  # Angka rekaan untuk contoh ini

    def within_tolerance(self) -> Bool:
        return abs(self.fetch_reading()) <= Self.absolute_tolerance
```

**code snippet 1**
```mojo
trait Scored:
    def score(self) -> Int:
        ...

    def passed(self) -> Bool:
        return self.score() >= 70

@fieldwise_init
struct Student(Scored):
    var value: Int

    def score(self) -> Int:
        return self.value

def main():
    print(Student(85).passed())  # True
```

Output:

```output
True
```

**code snippet 2**

```mojo
trait Stocked:
    def stock(self) -> Int:
        ...

    def is_empty(self) -> Bool:
        return self.stock() == 0

@fieldwise_init
struct Shelf(Stocked):
    var books: Int

    def stock(self) -> Int:
        return self.books

def main():
    print(Shelf(0).is_empty())  # True
```

Output:

```output
True
```

**code snippet 3**
```mojo
trait Thermometer:
    comptime limit: Float64 = 37.5

    def read(self) -> Float64:
        ...

    def has_fever(self) -> Bool:
        return self.read() > Self.limit

@fieldwise_init
struct EarThermometer(Thermometer):
    def read(self) -> Float64:
        return 38.2

def main():
    print(EarThermometer().has_fever())  # True
```

Output:

```output
True
```

**code snippet 4**

```mojo
trait Priced:
    def price(self) -> Int:
        ...

    def total(self, quantity: Int) -> Int:
        return self.price() * quantity

@fieldwise_init
struct Pencil(Priced):
    def price(self) -> Int:
        return 2000

def main():
    print(Pencil().total(3))  # 6000
```

Output:

```output
6000
```

**code snippet 5**

```mojo
trait Titled:
    def title(self) -> String:
        ...

    def label(self) -> String:
        return "Judul: " + self.title()

@fieldwise_init
struct Journal(Titled):
    def title(self) -> String:
        return "Ilmu Informasi"

def main():
    print(Journal().label())  # Judul: Ilmu Informasi
```

Output:

```output
Judul: Ilmu Informasi
```

**Example 3: Menyempurnakan trait lain**

**Contoh utama (Kode 3)**
```mojo
trait CalibratableDeflectionSensing(DeflectionSensing):
    def calibrate(mut self):
        ...

struct EddyCurrentSensor(CalibratableDeflectionSensing):
    def fetch_reading(self) -> Float64:
        # implementasinya

    def calibrate(mut self):
        # implementasinya
```

**code snippet 1**

```mojo
trait Readable:
    def read(self):
        ...

trait Writeable2(Readable):
    def write(self):
        ...

@fieldwise_init
struct Notebook(Writeable2):
    def read(self):
        print("Membaca")

    def write(self):
        print("Menulis")

def main():
    var n = Notebook()
    n.read()
    n.write()
```

Output:

```output
Membaca
Menulis
```

**code snippet 2**

```mojo
trait Vehicle:
    def move(self):
        print("Bergerak")

trait Car(Vehicle):
    def honk(self):
        ...

@fieldwise_init
struct Sedan(Car):
    def honk(self):
        print("Tin tin!")

def main():
    Sedan().move()
    Sedan().honk()
```

Output:

```output
Bergerak
Tin tin!
```

**code snippet 3**

```mojo
trait Named:
    def name(self) -> String:
        ...

trait Member(Named):
    def member_id(self) -> Int:
        ...

@fieldwise_init
struct LibraryMember(Member):
    def name(self) -> String:
        return "Sari"

    def member_id(self) -> Int:
        return 101

def main():
    var m = LibraryMember()
    print(m.name(), m.member_id())  # Sari 101
```

Output:

```output
Sari 101
```

**code snippet 4**

```mojo
trait Device:
    def power_on(self):
        ...

trait Printer(Device):
    def print_page(self):
        ...

@fieldwise_init
struct LaserPrinter(Printer):
    def power_on(self):
        print("Menyala")

    def print_page(self):
        print("Mencetak")

def main():
    var p = LaserPrinter()
    p.power_on()
    p.print_page()
```

Output:

```output
Menyala
Mencetak
```

**code snippet 5**

```mojo
trait Area:
    def area(self) -> Int:
        ...

trait Volume(Area):
    def height(self) -> Int:
        ...

    def volume(self) -> Int:
        return self.area() * self.height()

@fieldwise_init
struct Box(Volume):
    def area(self) -> Int:
        return 12

    def height(self) -> Int:
        return 5

def main():
    print(Box().volume())  # 60
```

Output:

```output
60
```

**Example 4: Kontrak trait**
**Contoh utama (Kode 4)**
```mojo
trait Loggable:
    def log(self, message: String):
        ...
```

**Contoh utama (Kode 5)**
```mojo
trait Pausable:
    def pause(self):
        pass
```

**Contoh utama (Kode 6)**
```mojo
trait Container:
    associatedtype Element: Movable
```

**Contoh utama (Kode 7)**
```mojo
trait Pausable:
    comptime max_pause_seconds: Float64
```

**Contoh utama (Kode 8)**
```mojo
trait DeflectionSensing:
    comptime absolute_tolerance: Float64 = 0.05
```

**code snippet 1**
```mojo
# Metode wajib
trait Payable:
    def pay(self, amount: Int):
        ...

@fieldwise_init
struct Cash(Payable):
    def pay(self, amount: Int):
        print("Bayar tunai:", amount)

def main():
    Cash().pay(5000)
```

Output:

```output
Bayar tunai: 5000
```

**code snippet 2**

```mojo
# Metode yang disediakan (boleh ditimpa)
trait Welcoming:
    def welcome(self):
        print("Selamat datang")

@fieldwise_init
struct Library(Welcoming):
    def welcome(self):
        print("Selamat datang di perpustakaan")

def main():
    Library().welcome()
```

Output:

```output
Selamat datang di perpustakaan
```

**code snippet 3**

```mojo
# Tipe terkait, dideklarasikan dengan comptime
trait Holder:
    comptime Element: Copyable & Deinitable

@fieldwise_init
struct IntHolder(Holder):
    comptime Element = Int

def main():
    var x: IntHolder.Element = 7
    print(x)  # 7
```

Output:

```output
7
```

**code snippet 4**

```mojo
# Nilai compile-time wajib
trait Limited:
    comptime max_loans: Int

@fieldwise_init
struct StudentCard(Limited):
    comptime max_loans: Int = 3

def main():
    print(StudentCard.max_loans)  # 3
```

Output:

```output
3
```

**code snippet 5**

```mojo
# Konstanta bersama
trait Fined:
    comptime daily_fine: Int = 1000

    def fine(self, days: Int) -> Int:
        return days * Self.daily_fine

@fieldwise_init
struct Loan(Fined):
    pass

def main():
    print(Loan().fine(4))  # 4000
```

Output:

```output
4000
```

**Example 5: Mematuhi trait**

**Kode dari dokumentasi**

**Contoh utama (Kode 9)**
```mojo
@fieldwise_init
struct CapacitiveSensor(Copyable, DeflectionSensing):
    def fetch_reading(self) -> Float64:
        # Bukan sensor yang bagus, tetapi contoh yang sederhana.
        return Float64(21.5)
```

**code snippet 1**

```mojo
trait Speaker:
    def speak(self):
        ...

@fieldwise_init
struct Teacher(Copyable, Speaker):
    def speak(self):
        print("Mari belajar")

def main():
    Teacher().speak()
```

Output:

```output
Mari belajar
```

**code snippet 2**

```mojo
trait Measurable:
    def length(self) -> Int:
        ...

@fieldwise_init
struct Ruler(Copyable, Measurable):
    def length(self) -> Int:
        return 30

def main():
    print(Ruler().length())  # 30
```

Output:

```output
30
```

**code snippet 3**

```mojo
trait Identified:
    def code(self) -> String:
        ...

@fieldwise_init
struct Archive(Copyable, Identified):
    var number: Int

    def code(self) -> String:
        return "ARS-" + String(self.number)

def main():
    print(Archive(12).code())  # ARS-12
```

Output:

```output
ARS-12
```

**code snippet 4**

```mojo
trait Openable:
    def open(mut self):
        ...

@fieldwise_init
struct Door(Copyable, Openable):
    var is_open: Bool

    def open(mut self):
        self.is_open = True

def main():
    var d = Door(False)
    d.open()
    print(d.is_open)  # True
```

Output:

```output
True
```

**code snippet 5**

```mojo
trait Doubler:
    def double(self) -> Int:
        ...

@fieldwise_init
struct Number(Copyable, Doubler):
    var value: Int

    def double(self) -> Int:
        return self.value * 2

def main():
    print(Number(21).double())  # 42
```

Output:

```output
42
```

**Example 6: Anggota comptime wajib**
**Contoh utama (Kode 10)**
```mojo
@fieldwise_init
struct Timer(Copyable, Pausable):
    comptime max_pause_seconds: Float64 = 30.0

    def pause(self):
        print("Paused")
```

**code snippet 1**

```mojo
trait Seated:
    comptime seats: Int

@fieldwise_init
struct Motorbike(Copyable, Seated):
    comptime seats: Int = 2

def main():
    print(Motorbike.seats)  # 2
```

Output:

```output
2
```

**code snippet 2**

```mojo
trait Coded:
    comptime prefix: String

@fieldwise_init
struct Thesis(Copyable, Coded):
    comptime prefix: String = "SKR"

def main():
    print(Thesis.prefix)  # SKR
```

Output:

```output
SKR
```

**code snippet 3**

```mojo
trait Rated:
    comptime rate: Float64

@fieldwise_init
struct Tax(Copyable, Rated):
    comptime rate: Float64 = 0.11

    def calculate(self, price: Float64) -> Float64:
        return price * Self.rate

def main():
    print(Tax().calculate(100.0))  # 11.0
```

Output:

```output
11.0
```

**code snippet 4**

```mojo
trait Shelved:
    comptime capacity: Int

    def is_full(self, count: Int) -> Bool:
        return count >= Self.capacity

@fieldwise_init
struct SmallShelf(Copyable, Shelved):
    comptime capacity: Int = 20

def main():
    print(SmallShelf().is_full(25))  # True
```

Output:

```output
True
```

**code snippet 5**

```mojo
trait Toggle:
    comptime enabled: Bool

@fieldwise_init
struct NightMode(Copyable, Toggle):
    comptime enabled: Bool = True

def main():
    print(NightMode.enabled)  # True
```

Output:

```output
True
```

**Example 7: Memberi parameter pada fungsi dan tipe dengan trait**
**Contoh utama (Kode 11)**
```mojo
def averaged_poll[
    SensorType: DeflectionSensing, //  # hanya disimpulkan
](sensor: SensorType, samples: Int) -> Float64:
    var total: Float64 = 0.0
    for _ in range(samples):
        total += sensor.fetch_reading()
    return total / Float64(samples)
```

**Contoh utama (Kode 12)**
```mojo
var sensor = CapacitiveSensor()
var average_reading = averaged_poll(sensor, 10)
print("Average reading:", average_reading)  # Selalu 21.5 pada contoh ini
```

**Contoh utama (Kode 13)**
```mojo
def averaged_poll_2(sensor: Some[DeflectionSensing], samples: Int) -> Float64:
    var total: Float64 = 0.0
    for _ in range(samples):
        total += sensor.fetch_reading()
    return total / Float64(samples)
```

**Contoh utama (Kode 14)**
```mojo
def compare_readings[
    SensorType: DeflectionSensing
](a: SensorType, b: SensorType) -> Float64:
    return a.fetch_reading() - b.fetch_reading()
```

**code snippet 1**

```mojo
trait Named:
    def name(self) -> String:
        ...

@fieldwise_init
struct City(Named):
    def name(self) -> String:
        return "Bogor"

def show[T: Named](item: T):
    print(item.name())

def main():
    show(City())  # Bogor
```

Output:

```output
Bogor
```

**code snippet 2**

```mojo
trait Valued:
    def value(self) -> Int:
        ...

@fieldwise_init
struct Coin(Valued):
    var amount: Int

    def value(self) -> Int:
        return self.amount

def add[T: Valued](a: T, b: T) -> Int:
    return a.value() + b.value()

def main():
    print(add(Coin(500), Coin(1000)))  # 1500
```

Output:

```output
1500
```

**code snippet 3**

```mojo
trait Ringer:
    def ring(self):
        ...

@fieldwise_init
struct Bell(Ringer):
    def ring(self):
        print("Kring")

def ring_many[T: Ringer, //](item: T, times: Int):
    for _ in range(times):
        item.ring()

def main():
    ring_many(Bell(), 3)
```

Output:

```output
Kring
Kring
Kring
```

**code snippet 4**

```mojo
trait Describable:
    def describe(self) -> String:
        ...

@fieldwise_init
struct Map(Describable):
    def describe(self) -> String:
        return "Peta Jawa"

def show(item: Some[Describable]):
    print(item.describe())

def main():
    show(Map())  # Peta Jawa
```

Output:

```output
Peta Jawa
```

**code snippet 5**

```mojo
trait Weighted:
    def weight(self) -> Int:
        ...

@fieldwise_init
struct Parcel(Weighted):
    var grams: Int

    def weight(self) -> Int:
        return self.grams

def heavier[T: Weighted](a: T, b: T) -> Int:
    return max(a.weight(), b.weight())

def main():
    print(heavier(Parcel(200), Parcel(350)))  # 350
```

Output:

```output
350
```

**Example 8: Menggabungkan trait**
**Contoh utama (Kode 15)**
```mojo
trait Loggable:
    def log(self, message: String):
        ...

def poll_and_log[T: DeflectionSensing & Loggable](sensor: T):
    print(sensor.fetch_reading())
    sensor.log("Polling sensor")
```

**code snippet 1**

```mojo
trait Flyable:
    def fly(self):
        ...

trait Swimmable:
    def swim(self):
        ...

@fieldwise_init
struct Duck(Flyable, Swimmable):
    def fly(self):
        print("Terbang")

    def swim(self):
        print("Berenang")

def act[T: Flyable & Swimmable](animal: T):
    animal.fly()
    animal.swim()

def main():
    act(Duck())
```

Output:

```output
Terbang
Berenang
```

**code snippet 2**

```mojo
trait Titled:
    def title(self) -> String:
        ...

trait Dated:
    def year(self) -> Int:
        ...

@fieldwise_init
struct Report(Titled, Dated):
    def title(self) -> String:
        return "Laporan Arsip"

    def year(self) -> Int:
        return 2026

def cite[T: Titled & Dated](doc: T):
    print(doc.title(), doc.year())

def main():
    cite(Report())
```

Output:

```output
Laporan Arsip 2026
```

**code snippet 3**

```mojo
trait Opens:
    def open(self):
        ...

trait Closes:
    def close(self):
        ...

@fieldwise_init
struct Window(Opens, Closes):
    def open(self):
        print("Dibuka")

    def close(self):
        print("Ditutup")

def cycle(item: Some[Opens & Closes]):
    item.open()
    item.close()

def main():
    cycle(Window())
```

Output:

```output
Dibuka
Ditutup
```

**code snippet 4**

```mojo
trait Priced:
    def price(self) -> Int:
        ...

trait Discounted:
    def discount(self) -> Int:
        ...

@fieldwise_init
struct Novel(Priced, Discounted):
    def price(self) -> Int:
        return 80000

    def discount(self) -> Int:
        return 5000

def final_price[T: Priced & Discounted](item: T) -> Int:
    return item.price() - item.discount()

def main():
    print(final_price(Novel()))  # 75000
```

Output:

```output
75000
```

**code snippet 5**

```mojo
trait Scannable:
    def scan(self):
        ...

@fieldwise_init
struct Manuscript(Copyable, Scannable):
    def scan(self):
        print("Memindai naskah")

def scan_copy[T: Scannable & Copyable & Deinitable](item: T):
    var duplicate = item.copy()
    duplicate.scan()

def main():
    scan_copy(Manuscript())
```

Output:

```output
Memindai naskah
```
**Example 9: Menggunakan ulang komposisi trait**
**Contoh utama (Kode 16)**
```mojo
comptime SensorLike = DeflectionSensing & Loggable

struct SmartSensor(Copyable, SensorLike):
    def fetch_reading(self) -> Float64:
        return 18.2

    def log(self, message: String):
        print("reading logged")
```

**code snippet 1**

```mojo
trait Walks:
    def walk(self):
        ...

trait Talks:
    def talk(self):
        ...

comptime HumanLike = Walks & Talks

@fieldwise_init
struct Robot(HumanLike):
    def walk(self):
        print("Berjalan")

    def talk(self):
        print("Bip")

def main():
    Robot().walk()
    Robot().talk()
```

Output:

```output
Berjalan
Bip
```

**code snippet 2**

```mojo
trait Saves:
    def save(self):
        ...

trait Loads:
    def load(self):
        ...

comptime Storage = Saves & Loads

@fieldwise_init
struct Disk(Storage):
    def save(self):
        print("Simpan")

    def load(self):
        print("Muat")

def backup[T: Storage](s: T):
    s.load()
    s.save()

def main():
    backup(Disk())
```

Output:

```output
Muat
Simpan
```

**code snippet 3**

```mojo
trait Lends:
    def lend(self):
        ...

trait Returns:
    def give_back(self):
        ...

comptime Circulating = Lends & Returns

@fieldwise_init
struct DVD(Circulating):
    def lend(self):
        print("Dipinjam")

    def give_back(self):
        print("Dikembalikan")

def process(item: Some[Circulating]):
    item.lend()
    item.give_back()

def main():
    process(DVD())
```

Output:

```output
Dipinjam
Dikembalikan
```

**code snippet 4**

```mojo
comptime Basic = Copyable & Deinitable

def duplicate[T: Basic](value: T) -> T:
    return value.copy()

def main():
    print(duplicate(10))  # 10
```

Output:

```output
10
```

**code snippet 5**

```mojo
comptime Element = Writable & Copyable & Deinitable

def show_all[T: Element](items: List[T]):
    for item in items:
        print(item)

def main():
    show_all([1, 2, 3])
```

Output:

```output
1
2
3
```

**Example 10: Implementasi bawaan**
**Contoh utama (Kode 17)**
```mojo
trait DefaultLoggable:
    def log(self, message: String):
        print("reading logged")

@fieldwise_init
struct BasicSensor(Copyable, DefaultLoggable):
    pass
```

**Contoh utama (Kode 18)**
```mojo
trait PowerCycle:
    def restart(self):
        print("Restarting via power cycle")

trait Rebootable:
    def restart(self):
        print("Restarting via soft reboot")

struct Gateway(PowerCycle, Rebootable):
    pass
    # Error: implementasi bawaan restart() berkonflik.
```

**code snippet 1**

```mojo
trait Greets:
    def greet(self):
        print("Halo")

@fieldwise_init
struct Guest(Greets):
    pass

def main():
    Guest().greet()  # Halo
```

Output:

```output
Halo
```

**code snippet 2**

```mojo
trait Greets:
    def greet(self):
        print("Halo")

@fieldwise_init
struct Host(Greets):
    def greet(self):
        print("Assalamualaikum")

def main():
    Host().greet()
```

Output:

```output
Assalamualaikum
```

**code snippet 3**

```mojo
trait Loud:
    def volume(self) -> Int:
        return 10

@fieldwise_init
struct Speaker(Loud):
    pass

def main():
    print(Speaker().volume())  # 10
```

Output:

```output
10
```

**code snippet 4**

```mojo
trait Morning:
    def message(self):
        print("Selamat pagi")

trait Night:
    def message(self):
        print("Selamat malam")

@fieldwise_init
struct Radio(Morning, Night):
    def message(self):  # menyelesaikan konflik
        print("Selamat mendengarkan")

def main():
    Radio().message()
```

Output:

```output
Selamat mendengarkan
```

**code snippet 5**

```mojo
trait Resettable:
    def reset(mut self):
        pass

@fieldwise_init
struct Score(Resettable):
    var points: Int

def main():
    var s = Score(90)
    s.reset()  # tidak melakukan apa-apa
    print(s.points)  # 90
```

Output:

```output
90
```

## Security and Privacy
Tidak ada dampak khusus

## Technical Summary
| Konsep | Ringkasan |
|---|---|
| `trait` | Mendefinisikan kontrak |
| `...` | Metode wajib |
| `trait B(A)` | Penyempurnaan |
| `A & B` | Komposisi |

## Spesifications
- Kepatuhan harus eksplisit dan lengkap.
- Trait tidak bisa ditambahkan ke tipe yang sudah ada.

## Compability  
| Atribut | Keterangan |
|:---|:---|
| Technology / Platform | Linux (Bare Metal / VM). |
| Compability & Support Notes | Mendukung penuh debugging Mojo, crash traces, dan error traces dari lokasi terjadinya error hingga fungsi `main()`. Membutuhkan library `libncurses6` (`libncurses.so.6`). |

## Reference
    Modular. (n.d.). Traits. Mojo Manual. https://mojolang.org/docs/manual/traits/
