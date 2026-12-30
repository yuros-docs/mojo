---
date: 2026-12-24T09:00:00+07:00
title: siklus hidup nilai 
group: value lifecycle
sorts: 20
terms: programming
owner: Nayla Dwi Maharani 
description: perjalanan nilai Mojo dari pembuatan sampai penghancuran 
--- 

## General
Sebuah nilai di Mojo memiliki awal dan akhir. Mojo membuat dan menginisialisasi nilai sebelum Anda memakainya, lalu menghancurkannya ketika tidak lagi dibutuhkan. Selama itu, nilai bisa disalin, dipindahkan (move), atau dialihkan (transfer) ke pemilik lain.

Lifecycle method memungkinkan Anda mengatur bagaimana tipe buatan Anda membuat nilai, mengelola state, dan melepaskan sumber daya. Mojo menangani sebagian besar hal ini secara otomatis, sambil tetap memberi kendali saat tipe Anda membutuhkannya. Tipe register dan tipe trivial menyederhanakan siklus hidup dengan menghilangkan operasi yang tidak mereka perlukan.

## Attribute
| Istilah | Keterangan |
|:---|:---|
| `Lifecycle method` | Method yang mengatur pembuatan, state, dan pelepasan sumber daya |
| `Copy` | Menyalin nilai |
| `Move` | Memindahkan nilai |
| `Transfer` | Mengalihkan nilai ke pemilik lain |
| `Register dan trivial type` | Tipe dengan siklus hidup yang lebih sederhana | 

## Example
### code snipet 1

**Siklus hidup lengkap: dibuat, dipakai, dihancurkan**

```mojo
struct Lampu:
    var ruang: String

    def __init__(out self, ruang: String):
        self.ruang = ruang
        print("dibuat:", self.ruang)

    def nyalakan(self):
        print("dipakai:", self.ruang)

    def __deinit__(deinit self):
        print("dihancurkan:", self.ruang)

def main():
    var teras = Lampu("teras")
    teras.nyalakan()
```

```output
dibuat: teras
dipakai: teras
dihancurkan: teras
```

### code snipet 2

**Menyalin nilai**

```mojo
@fieldwise_init
struct Nilai(Copyable):
    var skor: Int

def main():
    var asli = Nilai(80)
    var salinan = asli.copy()
    salinan.skor = 95
    print(asli.skor, salinan.skor)
```

```output
80 95
```

### code snipet 3

**Memindahkan nilai ke pemilik baru**

```mojo
@fieldwise_init
struct Paket:
    var isi: String

def main():
    var gudang = Paket("sepatu")
    var kurir = gudang^
    print(kurir.isi)
```

```output
sepatu
```

### code snipet 4

**Menyerahkan kepemilikan ke fungsi**

```mojo
def arsipkan(var surat: String):
    surat += " (diarsipkan)"
    print(surat)

def main():
    var dokumen = String("kontrak")
    arsipkan(dokumen^)
```

```output
kontrak (diarsipkan)
```

### code snipet 5

**Tipe trivial: cukup disalin bit-nya**

```mojo
def main():
    var stok = 10
    var cadangan = stok
    cadangan += 5
    print(stok, cadangan)
```

```output
10 15
```

## Security and Privacy
Tidak ada dampak khusus

## Technical Summary
Nilai dibuat, diinisialisasi, dipakai, lalu dihancurkan. Di antaranya nilai bisa disalin, dipindahkan, atau diahlikan.

## Spesifications
    Bahasa: Mojo
    Cakupan: siklus hidup nilai

## Compability
| Atribut | Keterangan |
|:---|:---|
| Technology / Platform | Linux (Bare Metal / VM) |
| Compatibility & Support Notes | Full support for Mojo debug, crash traces, and error traces from the error site to `main()`. Requires `libncurses6` (`libncurses.so.6`). |

## Reference
    Modular. (n.d.). The value lifecycle. Mojo Documentation. https://mojolang.org/docs/manual/lifecycle/
