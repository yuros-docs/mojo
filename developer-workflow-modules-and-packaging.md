---
date: 2026-12-24T09:00:00+07:00
title: "Packages di Mojo"
group: "Developer Workflow"
sorts: 1
terms: "programing"
owner: "Lulu Sholihatul Haya"
description: "Penjelasan ringkas mengenai sistem manajemen package dan modul di bahasa pemrograman Mojo."
---

## General
Package di Mojo adalah cara buat ngelompokin beberapa file modul (`.mojo`) ke dalam satu folder biar struktur proyek tetap rapi dan gampang di-maintain. Dengan sistem package, kita bisa melakukan *import* fungsi, struct, atau variabel dari file lain tanpa harus numpuk semua kode dalam satu file besar. Di Mojo, sebuah direktori dianggap sebagai package kalau di dalamnya ada file `__init__.mojo`.

## Attribute
- **Nama File Penanda**: `__init__.mojo` (wajib ada di root folder package).
- **Format Kompilasi**: Bisa di-build menjadi file `.mojopkg` (format package pre-compiled Mojo) untuk distribusi yang lebih cepat.
- **Tool Utama**: Menggunakan perintah `mojo package` lewat CLI.
- **Scope**: Mendukung *relative import* dan *absolute import*.

## Example

### code snipet 1
Membuat struktur folder package sederhana:
```text
my_project/
├── main.mojo
└── my_utils/
    ├── __init__.mojo
    └── math_ops.mojo
```

### code snipet 2
Isi file my_utils/math_ops.mojo untuk mendefinisikan fungsi:
```
fn tambah(a: Int, b: Int) -> Int:
    return a + b
```

### code snipet 3
Mengekspos fungsi di my_utils/__init__.mojo:
```
from .math_ops import tambah
```

### code snipet 4
Meng-import dan memakai package di main.mojo:
```
from my_utils import tambah

fn main():
    print(tambah(5, 3))
```

### code snipet 5
Mem-build folder package menjadi file .mojopkg via terminal:
```
mojo package my_utils -o my_utils.mojopkg
```

## Security and Privacy
Pastikan hanya meng-import atau menginstal file .mojopkg dari sumber yang terpercaya. Karena Mojo bisa berinteraksi langsung dengan memori dan low-level system, package dari pihak ketiga yang tidak jelas bisa saja menyisipkan kode berbahaya (malicious code) saat proses kompilasi atau runtime.

## Technical Summary
Saat Mojo mengompilasi proyek, compiler akan mencari referensi package di direktori aktif atau di include path yang ditentukan lewat flag -I. Format .mojopkg menyimpan kode dalam bentuk intermediate representation (IR) atau representasi AST yang sudah dioptimasi, sehingga waktu kompilasi proyek utama jadi jauh lebih cepat dibandingkan mem-parsing ulang dari file sumber mentah.

## Specifications
- Ekstensi Sumber: .mojo
- Ekstensi Package Terkompilasi: .mojopkg
- Perintah CLI: mojo package <nama_folder> [-o <output.mojopkg>]

## Compatibility
Teknologi/Sistem | Status Kompatibilas | Keterangan
Python Packages   Kompatibel            Bisa di-import berdampingan menggunakan Python.import_module().
Linux / macOS     Didukung Penuh        Standar path direktori menggunakan slash (/).
Windows (WSL)     Didukung Penuh        Berjalan lancar di dalam lingkungan WSL2.
Git / VC          Kompatibel            File .mojopkg sebaiknya dimasukkan ke .gitignore.

### Reference
- Modular. (2026). Packages. Mojo Documentation. https://mojolang.org/docs/tools/packages/