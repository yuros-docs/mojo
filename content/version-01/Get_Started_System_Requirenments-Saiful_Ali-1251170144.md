---
date: 2026-12-28T16:20:00+07:00
title: "Remedial Algoritma dan Struktur Data"
group: "Mojo"
sorts: 4
terms: "Get Started (System Requirenments) - Mojo"
owner: Saiful Ali
description: "Persyaratan sistem operasi dan lingkungan perangkat untuk menjalankan Mojo"
---

## General
System Requirements menjelaskan persyaratan perangkat keras dan perangkat lunak yang diperlukan agar Mojo dapat dijalankan. Pembahasannya mencakup sistem operasi, prosesor, kapasitas memori, serta perangkat pendukung yang dibutuhkan. Untuk Linux, Mojo membutuhkan glibc versi 2.34 atau lebih baru, sedangkan pada macOS dibutuhkan macOS Sequoia 15 atau versi lebih baru dengan prosesor Apple Silicon. Pengguna Windows dapat menjalankan Mojo melalui Windows Subsystem for Linux (WSL), karena Mojo belum mendukung Windows secara native.

## Attribute
| Attribute | Penjelasan |
|:---|:---:|
| Operating System | Sistem operasi yang digunakan untuk menjalankan Mojo |
| Linux | Platform yang memerlukan glibc versi 2.34 atau lebih baru |
| Ubuntu | Distribusi Linux yang diuji secara resmi, mulai Ubuntu 22.04 LTS |
| macOS | Memerlukan macOS Sequoia 15 atau lebih baru pada Apple silicon |
| Apple Silicon | Arsitektur prosesor yang digunakan pada perangkat Mac yang didukung |
| WSL | Lingkungan Linux yang dapat dijalankan melalui Windows |
| glibc | Pustaka sistem GNU C ;ibrary yang diperlukan pada lingkungan Linux |

## Example

### Code Snipet 1
Untuk memeriksa versi kernel Linux
```
uname -r
```
### Code Snipet 2
Untuk memeriksa distribusi Linux
```
cat /etc/os-release
```
### Code Snipet 3
Untuk memeriksa versi glibc
```
ldd --version
```
### Code Snipet 4
Untuk memeriksa arsitektur Linux
```
uname -m
```
### Code Snipet 5
Untuk memeriksa versi macOS
```
sw_vers
```

## Security and Privacy
Tidak ada

## Technical Summary
Tidak ada

## Spesifications
| Komponen | Persyaratan |
| :--- | :---: |
| Linux glibc | Versi 2.34 atau lebih baru |
| Ubuntu | 22.04 LTS atau lebih baru sebagai target yang diuji |
| macOS | Sequoia 15 atau lebih baru |
| Perangkat macOS | Apple silicon |
| Windows | Melalui Windows Subsystem for Linux (WSL)

## Compatibility
| Teknologi | Kompabilitas dan Kegunaan |
| :--- | :---: |
| Linux | Memerlukan glibc 2.34 atau lebih baru |
| Ubuntu | Ubuntu 22.04 LTS atau lebih baru menjadi distribusi yang diuji secara resmi |
| CPU Linux | Mendukung x86-64-v3 atau ARM64 Neoverse N1 dan lebih baru |
| macOs | Memerlukan macOS Sequoia 15 atau lebih baru|
| Apple silicon | Mendukung prosesor M1 hingga M5 |
| Windows | Dijalankan melalui Windows Subsystem for Linux (WSL), bukan secara native |
| RAM | Minimal 8 GiB untuk pengembangan Mojo |
| GPU | Opsional; pemrograman GPU memerlukan MAX |
| Compiler C | Memerlukan compiler seperti cc, gcc, atau clang pada Linux |
| Xcode | Memerlukan Xcode atau Xcode Command Line Tools versi 16 atau lebih baru pada macOS |

## Reference
Modular Inc. (n.d.). Mojo Manual (Version 1.3.0). Mojo Documentation
https://mojolang.org/
