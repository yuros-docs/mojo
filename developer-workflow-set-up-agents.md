date: 2026-12-24T09:00:00+07:00
title: "Skills di Mojo"
group: "Developer Workflow"
sorts: 5
terms: "programing"
owner: "Lulu Sholihatul Haya"
description: "Penjelasan mengenai konsep Skills di ekosistem tooling Mojo untuk membantu otomasi dan integrasi AI agent/developer workflow."

## General

Dalam ekosistem dokumentasi dan _tooling_ Mojo modern, **Skills** adalah sekumpulan instruksi, skrip, atau panduan terstruktur yang dirancang agar _developer_ maupun _AI coding assistant_ (seperti agent di IDE) bisa memahami pola kode, konvensi, dan alur kerja spesifik Mojo dengan lebih akurat. Dengan adanya Skills, proses generasi kode, refactoring, atau debugging jadi lebih konsisten dan minim error sintaks.

## Attribute

- **Target Pengguna**: Developer dan AI Coding Agents.
- **Format Umum**: Berbasis file konfigurasi atau Markdown terstruktur.
- **Tujuan Utama**: Mengurangi halusinasi AI terhadap sintaks Mojo yang terus berkembang.

## Example

### code snipet 1

Contoh deklarasi aturan dasar (skill) agar fungsi selalu menggunakan _type safety_:

```markdown
# Rule: Type Safety

Selalu gunakan `fn` dibanding `def` untuk fungsi komputasi berat,
dan tentukan tipe data parameter serta return value secara eksplisit.
code snipet 2
Contoh instruksi skill untuk penggunaan struktur memori UnsafePointer:
```

code snipet 2
Contoh instruksi skill untuk penggunaan struktur memori UnsafePointer:

```
# Pattern: Safe Memory Freeing
var ptr = UnsafePointer[Int].alloc(10)
# ... gunakan pointer ...
ptr.free() # Wajib dibebaskan untuk mencegah memory leak
```

code snipet 3
Contoh instruksi skill untuk konvensi penamaan file dan package:

```
- Nama file modul: snake_case.mojo
- Nama struct: PascalCase
- Nama konstanta/alias: UPPER_SNAKE_CASE
```

code snipet 4
Contoh pemanggilan perintah validasi workflow dalam skrip skill:

```
- Nama file modul: snake_case.mojo
- Nama struct: PascalCase
- Nama konstanta/alias: UPPER_SNAKE_CASE
```

code snipet 5
Contoh pola penanganan error yang direkomendasikan dalam skill:

```
fn bagi(a: Float64, b: Float64) raises -> Float64:
    if b == 0:
        raise Error("Tidak bisa membagi dengan nol")
    return a / b
```

## Security and Privacy

Saat menggunakan file Skills atau prompt rules dari repositori publik untuk dihubungkan ke AI coding assistant, pastikan tidak ada instruksi tersembunyi (prompt injection) yang menyuruh AI membaca file .env, mengirim data ke server luar, atau mengeksekusi perintah shell berbahaya secara otomatis.

## Technical Summary

Skills bekerja sebagai lapisan context injection pada workflow pengembangan modern. Dengan menyediakan spesifikasi sintaks terbaru dan best practices Mojo dalam format yang ringkas dan mudah dibaca mesin, AI agent dapat menghasilkan kode yang langsung lolos proses type-checking oleh compiler Mojo.

## Spesifications

- Format File: Markdown (.md) atau file konfigurasi teks standar.
- Integrasi: Diletakkan pada direktori proyek agar mudah dibaca oleh developer maupun editor/agent.

## Compability

Teknologi/Sistem | Status Kompatibilas | Keterangan
VS Code / Cursor Sangat Kompatibel Mudah dibaca sebagai rules/context proyek.
Git Repositories Kompatibel Cocok disimpan di dalam folder root proyek atau .github/.
LLM / AI Agents Didukung Penuh Dirancang khusus untuk meningkatkan akurasi generasi kode Mojo.

## Reference

- Modular. (2026). Skills. Mojo Documentation. https://mojolang.org/docs/tools/skills/
