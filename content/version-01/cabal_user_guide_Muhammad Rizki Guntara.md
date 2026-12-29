---
date: 2026-12-29 12:02:14 +0700
title: Cabal User Guide
group: Manuals & Tools
sorts: 6
terms: haskell
owner: Muhammad Rizki Guntara
description: Panduan lengkap penggunaan Cabal untuk mengatur konfigurasi proyek, dependensi, pengujian, dan publikasi paket Haskell.
---

## General

*Cabal User Guide* adalah dokumentasi teknis lengkap yang berisi cara kerja `cabal-install` serta format file konfigurasi `.cabal` dan `cabal.project`. Jika halaman utama Cabal berfungsi sebagai pengantar singkat, panduan ini memuat langkah demi langkah untuk mengelola proyek Haskell dari tahap awal sampai siap dipublikasikan ke Hackage.

Topik di dalamnya mencakup cara menulis komponen *library*, *executable*, *test-suite*, dan *benchmark* dalam satu paket, mengatur batas versi dependensi pada bagian `build-depends`, mengelola proyek multi-paket dengan `cabal.project`, serta menjalankan *nix-style local builds* yang menyimpan cache paket secara terisolasi agar antarproyek tidak saling bentrok. Ada juga penjelasan mengenai *flags* konfigurasi, *freeze files* untuk mengunci versi dependensi, dan cara memeriksa kelayakan paket sebelum diunggah.

pengguna akan paling sering membuka panduan ini saat mulai mengatur file `.cabal` secara manual atau ketika menemui konflik versi antar pustaka. Membaca bagian *Getting Started* dan struktur dasar file `.cabal` sudah cukup sebagai bekal untuk menangani sebagian besar proyek kuliah maupun aplikasi sederhana.

## Attribute

- **Pengelola**: Tim Pengembang Cabal (Haskell.org)
- **Jenis**: Manual pengguna resmi
- **Level**: Pemula menengah sampai lanjut
- **Format**: Online (HTML / Read the Docs)
- **Bahasa**: Inggris

## Example

Lima contoh konfigurasi dan perintah praktis dari alur kerja Cabal.

### code snippet 1: Contoh minimal file proyek .cabal

Mendefinisikan satu executable sederhana dengan dependensi `base`.

```cabal
cabal-version:      3.0
name:               aplikasi-pertama
version:            0.1.0.0

executable aplikasi-pertama
    main-is:          Main.hs
    build-depends:    base ^>=4.18.0.0
    hs-source-dirs:   app
    default-language: Haskell2010
```

### code snippet 2: Menjalankan seluruh suite pengujian

Menjalankan komponen `test-suite` yang terdaftar pada paket proyek.

```bash
cabal test
```

### code snippet 3: Membekukan versi dependensi dengan freeze

Menghasilkan file `cabal.project.freeze` agar hasil build konsisten di perangkat lain.

```bash
cabal freeze
```

### code snippet 4: Membungkus proyek untuk pemeriksaan distribusi

Membuat arsip sumber `.tar.gz` dan mengecek kelengkapan metadata paket.

```bash
cabal sdist
cabal check
```

### code snippet 5: Contoh cabal.project untuk dua paket lokal

Menggabungkan folder library dan aplikasi dalam satu ruang kerja.

```cabal
packages:
    ./paket-inti
    ./aplikasi-web
```

## Security and Privacy

Periksa dependensi yang ditambahkan pada `build-depends` dan gunakan `cabal.project.freeze` saat bekerja dalam tim agar tidak ada versi pustaka tak terduga yang ikut terpasang saat kompilasi.

## Technical Summary

- Menjelaskan sintaks file `.cabal`, `cabal.project`, komponen paket, dan manajemen dependensi.
- Mendukung isolasi build lokal tanpa merusak instalasi GHC global.
- Menyediakan alur lengkap mulai dari inisialisasi, pengujian, dokumentasi, hingga publikasi ke Hackage.

## Specifications

- Format file: `.cabal`, `cabal.project`, `cabal.project.freeze`
- Alat CLI: `cabal-install` (direkomendasikan versi 3.x)

## Compatibility

| Aspek | Keterangan |
| --- | --- |
| GHC | GHC 8.x hingga 9.x |
| Sistem operasi | Windows, macOS, Linux |
| Editor | Mendukung integrasi otomatis dengan Haskell Language Server (HLS) |

## Reference

- https://www.haskell.org/documentation/