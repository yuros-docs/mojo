date: 2026-12-24T09:00:00+07:00
title: "Feature Toggles di Mojo"
group: "Developer Workflow"
sorts: 2
terms: "programing"
owner: "Lulu Sholihatul Haya"
description: "Cara menggunakan fitur kondisional atau parameter kompilasi di Mojo untuk mengaktifkan/menonaktifkan kode tertentu."

## General
Feature toggles (atau *feature flags*) di Mojo memungkinkan kita untuk menghidupkan atau mematikan blok kode tertentu pada saat *compile-time* menggunakan perintah `define`. Teknik ini sangat berguna buat bikin kode yang spesifik untuk sistem operasi tertentu, mode *debug* vs *release*, atau menguji fitur eksperimental tanpa harus bikin banyak cabang (*branch*) di Git.

## Attribute
- **Mekanisme**: Dievaluasi saat *compile-time* (zero runtime overhead).
- **Flag CLI**: Menggunakan `-D` saat menjalankan atau mem-build kode.
- **Fungsi Bawaan**: Menggunakan modul `sys.param_env` untuk membaca nilai toggle.

## Example

### code snipet 1
Mendefinisikan dan mengecek toggle boolean sederhana di dalam kode:
```mojo
from sys.param_env import is_defined

fn main():
    @parameter
    if is_defined["DEBUG_MODE"]():
        print("Mode Debug Aktif!")
```

### code snipet 2
Menjalankan kode dengan mengaktifkan toggle dari CLI:
```
mojo run -D DEBUG_MODE main.mojo
```

### code snipet 3
Mengambil nilai string dari toggle menggunakan env_get_string:
```
from sys.param_env import env_get_string

fn main():
    alias env = env_get_string["APP_ENV", "development"]()
    print("Berjalan di environment:", env)
```

### code snipet 4
Mengirim nilai angka (integer) ke feature toggle:
```
from sys.param_env import env_get_int

fn main():
    alias max_threads = env_get_int["THREADS", 4]()
    print("Max threads:", max_threads)
```

### code snipet 5
Menggunakan toggle untuk memilih implementasi algoritma secara statis:
```
from sys.param_env import is_defined

fn proses_data():
    @parameter
    if is_defined["USE_FAST_MATH"]():
        print("Menggunakan optimasi Fast Math")
    else:
        print("Menggunakan kalkulasi standar")
```

## Security and Privacy
Jangan pernah menaruh secret key, API token, atau kredensial sensitif lainnya di dalam flag -D saat proses kompilasi. Karena nilai feature toggle dievaluasi saat compile-time, string tersebut akan tertanam (hardcoded) langsung di dalam file binary hasil kompilasi dan sangat mudah diekstrak menggunakan tools reverse engineering seperti strings.

## Technical Summary
Evaluasi @parameter if dengan sys.param_env dilakukan oleh compiler MLIR sebelum kode mesin dihasilkan (dead code elimination). Artinya, jika suatu kondisi toggle bernilai False, blok kode di dalamnya tidak akan pernah masuk ke file executable akhir, sehingga ukuran binary lebih kecil dan tidak ada penurunan performa saat aplikasi berjalan.

## Spesifications
- Modul Terkait: sys.param_env
- Decorator Wajib: @parameter (untuk percabangan compile-time)
- Sintaks CLI: -D <NAMA_FLAG> atau -D <NAMA_FLAG>=<NILAI>

## Compatibility
Teknologi/Sistem | Status Kompatibilas | Keterangan
CI/CD Pipelines   Sangat Kompatibel      Mudah diintegrasikan ke GitHub Actions atau Docker build args.
Binary Output     Kompatibel             Nilai toggle ter-bake langsung ke dalam executable.
Mojo REPL         Terbatas               Biasanya lebih efektif digunakan pada mojo run atau mojo build.

## Reference
- Modular. (2026). Feature toggles. Mojo Documentation. https://mojolang.org/docs/tools/feature-toggles/