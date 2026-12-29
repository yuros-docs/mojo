date: 2026-12-24T09:00:00+07:00
title: "Mojo CLI"
group: "Developer Workflow"
sorts: 4
terms: "programing"
owner: "Lulu Sholihatul Haya"
description: "Ringkasan perintah-perintah utama di Command Line Interface (CLI) Mojo untuk kebutuhan development sehari-hari."

## General
Mojo CLI (`mojo`) adalah *tool* utama di terminal yang dipakai developer buat ngelola seluruh siklus pengembangan aplikasi Mojo. Mulai dari menjalankan kode secara instan (*Just-In-Time*), mem-build binary, mem-format kode biar rapi, nge-cek dokumentasi, sampai masuk ke mode interaktif (REPL).

## Attribute
- **Executable**: `mojo`
- **Sub-perintah Populer**: `run`, `build`, `package`, `format`, `doc`, `repl`, `debug`.
- **Bantuan**: Flag `--help` tersedia di setiap sub-perintah.

## Example

### code snipet 1
Menjalankan file Mojo secara langsung (kompilasi di memori lalu dieksekusi):
```bash
mojo run main.mojo
```

### code snipet 2
Memformat ulang kode di satu file atau folder agar sesuai standar gaya penulisan Mojo:
```
mojo format main.mojo
```

### code snipet 3
Mengekstrak dokumentasi dari komentar kode (docstring) menjadi file JSON atau HTML:
```
mojo doc my_package -o docs.json
```

### code snipet 4
Membuka mode interaktif (REPL) untuk menguji sintaks cepat di terminal:
```
mojo repl
```

### code snipet 5
Mengecek versi compiler Mojo yang sedang terinstal di sistem:
```
mojo --version
```

## Security and Privacy
Hati-hati saat menjalankan perintah mojo run pada skrip yang baru diunduh dari internet karena kode langsung dieksekusi dengan hak akses (user privileges) yang sama dengan terminal kamu. Selain itu, perintah mojo format akan menimpa file asli secara langsung (in-place), jadi pastikan kode sudah di-commit ke Git sebelum memformat massal.

## Technical Summary
CLI mojo bertindak sebagai wrapper sekaligus orchestrator yang memanggil berbagai komponen toolchain Modular di balik layar, termasuk parser, formatter, compiler driver MLIR/LLVM, serta debugger berbasis LLDB.

## Spesifications
- Format Output Bantuan: Plain text standar POSIX.
- Debugger Integrasi: Menggunakan mojo debug (berbasis LLDB).
- Formatter Engine: Built-in AST-based formatter.

## Compability
Teknologi/Sistem | Status Kompatibilas | Keterangan
Bash/Zsh/Fish      Didukung Penuh       Mendukung shell standar di Linux dan macOS.
VSCode Terminal    Didukung Penuh       Terintegrasi langsung dengan ekstensi resmi Mojo di VS Code.
PowerShell         Tidak Langsung       Wajib dijalankan melalui terminal WSL2.

## Reference
- Modular. (2026). Mojo CLI. Mojo Documentation. https://mojolang.org/docs/cli/