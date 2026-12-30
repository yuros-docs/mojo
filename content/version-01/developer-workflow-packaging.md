---
date: 2026-12-24T09:00:00+07:00
title: "Developer Workflow – Packaging (Mojo)"
group: "Mojo Developer Workflow"
sorts: 1
terms: "programing"
owner: "Lulu Sholihatul Haya"
description: "Panduan lengkap mengubah proyek Mojo menjadi paket conda (.conda) yang dapat didistribusikan menggunakan rattler-build dan dipublikasikan ke modular-community."
---

## General

**Packaging** di Mojo berfokus pada proses mengubah proyek atau *library* Mojo menjadi paket **conda** (`.conda`) yang dapat didistribusikan menggunakan **`rattler-build`**. Anda dapat mendistribusikan paket ini di *package index* yang kompatibel dengan conda, seperti `prefix.dev`, `anaconda.org`, atau AWS S3 bucket. Untuk visibilitas maksimal, disarankan membagikan paket melalui *channel* `modular-community` di `prefix.dev`.

`rattler-build` bekerja berdasarkan sebuah resep deklaratif bernama `recipe.yaml` yang menentukan:
- Lokasi kode sumber (berupa *commit* Git atau URL tarball).
- Proses *build* (perintah `mojo precompile`).
- Dependensi paket (*build*, *host*, dan *run*).
- Perintah pengujian (*test*) untuk memverifikasi hasil *build*.

Alur kerja *packaging* secara menyeluruh meliputi:
1. Membuat file `recipe.yaml` yang mendefinisikan detail paket.
2. Menjalankan `rattler-build` untuk membangun arsip `.conda`.
3. Membagikan paket ke *package index* publik (atau melakukan *merge* `recipe.yaml` ke repositori `modular-community` agar langkah 2 dan 3 ditangani otomatis).

Setelah dipublikasikan, pengguna lain dapat memasang paket menggunakan `pixi` atau *package manager* conda lainnya dengan menambahkan *channel* yang sesuai pada file `pixi.toml`.

## Attribute

Berikut adalah atribut-atribut utama dalam file konfigurasi `conda.recipe/recipe.yaml` untuk proyek Mojo:

| Bagian / Atribut | Peran Utama | Catatan Penting |
| :--- | :--- | :--- |
| `context` | Menyimpan variabel lokal seperti `version`. | Digunakan ulang melalui sintaks `${{ version }}`. |
| `package` | Mendefinisikan `name` dan `version` paket. | Pastikan nama paket sesuai dengan konvensi direktori di `modular-community`. |
| `source` | Menentukan asal kode sumber (`git` dan `rev`). | Wajib menggunakan **40-karakter commit SHA penuh** agar *build* bersifat *reproducible*. |
| `build.number` | Nomor urut hasil *build* untuk versi yang sama. | Mulai dari `0`. Naikkan angkanya jika melakukan *rebuild* tanpa mengubah versi; kembalikan ke `0` saat versi naik. |
| `build.script` | Perintah kompilasi kode sumber Mojo. | Output `.mojoc` wajib diarahkan ke `${{ PREFIX }}/lib/mojo/` agar terdeteksi otomatis (*auto-discoverable*) oleh kompilator Mojo. |
| `requirements` | Daftar dependensi `build`, `host`, dan `run`. | Gunakan `mojo-compiler` dengan versi spesifik dan `pin_compatible('mojo-compiler')` di bagian `run`. |
| `tests` | Perintah validasi setelah paket selesai dibangun. | Sertakan file pengujian eksternal melalui `files.recipe`. |
| `about` & `extra` | Metadata proyek (`homepage`, `repository`, `license`, `summary`, `maintainers`). | Memudahkan identifikasi lisensi dan pengelola paket. |

## Example

Berikut adalah contoh struktur direktori, perintah instalasi, resep, proses *build*, hingga konfigurasi konsumsi paket.

### code snipet 1

Struktur direktori proyek Mojo yang direkomendasikan dengan lokasi default resep di `conda.recipe/recipe.yaml`:

```text
my-mojo-lib/
├── src/
│   └── my_mojo_lib/
│       ├── __init__.mojo
│       └── utils.mojo
├── test.mojo
├── conda.recipe/
│   └── recipe.yaml
├── LICENSE
└── README.md
```

### code snipet 2

Instalasi `pixi` dan `rattler-build` secara global serta verifikasi versi:

```bash
curl -fsSL https://pixi.sh/install.sh | sh
# Mulai ulang terminal agar perubahan berlaku

pixi global install rattler-build
rattler-build --version
```

### code snipet 3

Contoh template minimal `conda.recipe/recipe.yaml` untuk paket Mojo (dengan indentasi YAML yang telah dirapikan):

```yaml
context:
  version: "0.1.0"

package:
  name: my-mojo-lib
  version: ${{ version }}

source:
  - git: https://github.com/yourname/my-mojo-lib.git
    rev: a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2

build:
  number: 0
  script:
    - mojo precompile src/my_mojo_lib -o ${{ PREFIX }}/lib/mojo/my_mojo_lib.mojoc

requirements:
  build:
    - mojo-compiler =25.5.0
  host:
    - mojo-compiler =25.5.0
  run:
    - ${{ pin_compatible('mojo-compiler') }}

tests:
  - script:
      - if: unix
        then:
          - mojo run test.mojo
    files:
      recipe:
        - test.mojo

about:
  homepage: https://github.com/yourname/my-mojo-lib
  repository: https://github.com/yourname/my-mojo-lib
  license: MIT
  license_file: LICENSE
  summary: A short one-line description of what your library does.

extra:
  maintainers:
    - yourname
```

### code snipet 4

Menjalankan proses *build* lokal dari *root* proyek dan membuka *debug shell* jika *build* gagal:

```bash
# Build paket dengan urutan prioritas channel
rattler-build build \
  --recipe conda.recipe/recipe.yaml \
  -c conda-forge \
  -c https://conda.modular.com/max \
  -c https://repo.prefix.dev/modular-community

# Membuka shell interaktif untuk investigasi jika build gagal
rattler-build debug shell
```

### code snipet 5

Konfigurasi *channel* pada `pixi.toml` agar pengguna dapat memasang paket yang telah dipublikasikan ke `modular-community`:

```toml
[workspace]
channels = [
  "https://conda.modular.com/max-nightly",
  "https://repo.prefix.dev/modular-community",
  "conda-forge",
]
```

## Security and Privacy

- **Pemindaian CodeQL Wajib untuk Kode Non-Mojo**: Apabila paket Anda menyertakan Python atau bahasa pemrograman selain Mojo, Anda **wajib** mengaktifkan pemindaian keamanan **CodeQL** pada repositori kode sumber dan menampilkan *badge* CodeQL di file `README.md`.
- **Reproduksibilitas dan Integritas Sumber**: Penggunaan 40-karakter commit SHA penuh pada `source.rev` (atau URL tarball dengan checksum SHA256) mencegah risiko perubahan diam-diam pada kode sumber (*supply-chain tampering*) yang sering terjadi jika hanya merujuk pada *branch* atau *tag*.
- **Isolasi Lingkungan Build**: `rattler-build` mengeksekusi skrip kompilasi di dalam lingkungan terisolasi menggunakan variabel `$PREFIX` sementara sehingga tidak mencemari atau membocorkan konfigurasi lokal mesin pengembang.
- **Kesesuaian Lisensi**: Menyertakan `license` dan `license_file` secara eksplisit di bagian `about` menjamin kejelasan hukum distribusi paket di ruang publik.

## Technical Summary

- **Mekanisme `$PREFIX`**: Saat `rattler-build` berjalan, variabel lingkungan `$PREFIX` menunjuk ke *root* direktori instalasi terisolasi. Semua file yang ditempatkan di bawah `$PREFIX` (khususnya `$PREFIX/lib/mojo/*.mojoc`) akan dikemas ke dalam arsip `.conda` dan diekstraksi ke lingkungan pengguna saat menjalankan `pixi add`.
- **Urutan Tahapan Build**:
  1. Membuat lingkungan *build* terisolasi.
  2. Mengunduh kode sumber sesuai `source.rev`.
  3. Menjalankan `build.script` untuk menghasilkan file `.mojoc`.
  4. Mengemas hasil kompilasi menjadi arsip `.conda` di direktori `output/<platform>/` (misalnya `output/linux-64/my-mojo-lib-0.3.0-h1a2b3c4_0.conda`).
  5. Menjalankan perintah pada bagian `tests` untuk memverifikasi paket.
- **Siklus Pembaruan Paket**:
  - **Rilis versi baru**: Perbarui `context.version`, perbarui `source.rev` (atau URL tarball + SHA256), kembalikan `build.number` ke `0`, lalu ajukan Pull Request (PR) baru ke `modular-community`.
  - **Rebuild (versi sama, kompilator baru)**: Biarkan `version` tetap sama dan cukup naikkan `build.number`.
- **Struktur PR `modular-community`**: Tempatkan file resep pada jalur `modular-community/recipes/<nama-paket>/recipe.yaml`.

## Spesifications

- **Alat Build**: `rattler-build` (dapat dipasang secara global via `pixi global install rattler-build`).
- **Format Output**: Arsip paket Conda (`.conda`) dengan *hash* konfigurasi otomatis pada nama file (contoh: `h1a2b3c4`).
- **Lokasi Resep Standar**: `conda.recipe/recipe.yaml` (dikenali otomatis oleh `rattler-build` dan GitHub Action `rattler-build-action`).
- **Format Kompilasi Mojo**: Precompiled Mojo (`.mojoc`) di dalam direktori `${{ PREFIX }}/lib/mojo/`.
- **Channel Dependensi Utama**:
  - `conda-forge` (perkakas umum).
  - `https://conda.modular.com/max` (untuk `mojo-compiler` dan `max`).
  - `https://repo.prefix.dev/modular-community` (untuk dependensi paket Mojo komunitas).

## Compability

Tabel berikut merangkum kompatibilitas proses *packaging* Mojo dengan berbagai teknologi dan platform terkait:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan & Persyaratan |
| :--- | :--- | :--- |
| **Mojo Compiler (`mojo-compiler`)** | Terikat versi spesifik | File `.mojoc` dikompilasi untuk versi kompilator tertentu. Wajib dikunci di `requirements.build` dan menggunakan `pin_compatible('mojo-compiler')` di `requirements.run`. |
| **Pixi** | Didukung penuh | Direkomendasikan untuk memasang `rattler-build` dan mengonsumsi paket melalui `pixi.toml`. |
| **Conda Package Managers** | Kompatibel | Arsip `.conda` dapat dipasang oleh pengelola paket yang kompatibel dengan format conda. |
| **Package Index (prefix.dev, anaconda.org, AWS S3)** | Kompatibel | Paket `.conda` dapat diunggah ke index mana pun yang kompatibel dengan conda. |
| **Modular Community (`modular-community`)** | Didukung resmi | Channel publik di `prefix.dev`; cukup kirim PR berisi `recipe.yaml` untuk *build* dan *hosting* otomatis. |
| **GitHub Actions (`rattler-build-action`)** | Kompatibel | Mengenali lokasi resep standar di `conda.recipe/recipe.yaml`. |
| **Sistem Operasi Unix (Linux/macOS)** | Didukung | Contoh blok pengujian menggunakan kondisi `if: unix` untuk menjalankan `mojo run test.mojo`. |

## Reference

- Modular. (n.d.). *Packaging*. Modular Documentation. Diakses dari dokumentasi developer workflow Mojo.
- Modular. (n.d.). *modular-community repository*. GitHub. https://github.com/modular/modular-community
- Prefix.dev. (n.d.). *rattler-build recipe reference*. Prefix.dev Documentation. https://prefix-dev.github.io/rattler-build/
- Prefix.dev. (n.d.). *Pixi: Package Management Made Easy*. https://pixi.sh/