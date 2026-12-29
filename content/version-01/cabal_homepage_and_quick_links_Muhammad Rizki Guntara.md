---
date: 2026-12-28 11:49:43 +0700
title: Cabal Homepage And Quick Links
group: Manuals & Tools
sorts: 5
terms: haskell
owner: Muhammad Rizki Guntara
description: Halaman utama proyek Cabal yang berisi gambaran singkat sistem build Haskell beserta tautan cepat ke dokumentasi, Hackage, dan instalasi.
---

## General

*Cabal Homepage And Quick Links* ialah halaman utama resmi dari **Cabal** (*Common Architecture for Building Applications and Libraries*), yaitu sistem standar untuk membangun dan mengemas paket maupun aplikasi Haskell. Halaman ini dirancang ringkas sebagai pintu masuk supaya pengguna langsung memahami peran Cabal dan segera menemukan tautan penting tanpa harus menelusuri banyak halaman.

Di bagian tautan cepat (*Quick Links*), pengunjung diarahkan ke beberapa kebutuhan utama: panduan instalasi melalui GHCup, *Cabal User Guide* untuk referensi perintah, repositori paket **Hackage** tempat ribuan pustaka Haskell disimpan, serta kanal pelaporan bug dan diskusi pengembang. Halaman ini juga memperjelas perbedaan antara spesifikasi paket `.cabal` dengan alat baris perintah `cabal-install` yang dijalankan pengguna di terminal.

Bagi amatir yang ingin membuat lingkungan Haskell, halaman ini cocok dijadikan rujukan awal sebelum pindah ke panduan pengguna yang lebih rinci. Pastikan selalu menggunakan perintah bergaya baru (seperti `cabal build` dan `cabal run`) karena dokumentasi resmi sudah lama meninggalkan alur *sandbox* lama.

## Attribute

- **Pengelola**: Komunitas Haskell / Tim Cabal
- **Jenis**: Halaman utama proyek dan indeks tautan cepat
- **Level**: Semua level
- **Format**: Online (HTML)
- **Bahasa**: Inggris

## Example

Lima contoh perintah dasar yang sering diakses melalui ekosistem Cabal.

### code snippet 1: Mengecek versi Cabal yang terpasang

Memastikan `cabal` sudah dikenali oleh terminal beserta versinya.

```bash
cabal --version
```

### code snippet 2: Memperbarui daftar indeks paket dari Hackage

Mengambil daftar paket dan versi terbaru sebelum memasang dependensi.

```bash
cabal update
```

### code snippet 3: Membuat kerangka proyek baru secara interaktif

Menyiapkan struktur folder dan file `.cabal` untuk aplikasi baru.

```bash
cabal init --interactive
```

### code snippet 4: Membangun dan menjalankan proyek

Mengompilasi paket lokal lalu menjalankan executable utamanya.

```bash
cabal build
cabal run
```

### code snippet 5: Membuka GHCi dengan dependensi proyek

Memuat modul dan pustaka proyek langsung ke sesi interaktif GHCi.

```bash
cabal repl
```

## Security and Privacy

Saat mengunduh paket lewat `cabal`, dependensi diambil dari repositori Hackage. Pastikan tetap menggunakan koneksi resmi dan hindari menambahkan paket dari sumber tak dikenal ke dalam `build-depends`.

## Technical Summary

- Pintu masuk resmi menuju dokumentasi, instalasi, dan repositori paket Cabal.
- Menghubungkan spesifikasi format `.cabal`, alat `cabal-install`, dan ekosistem Hackage.
- Menyediakan *Quick Links* untuk mempermudah navigasi ke manual teknis dan komunitas.

## Specifications

- Alat utama: `cabal-install`
- Repositori paket: Hackage

## Compatibility

| Aspek | Keterangan |
| --- | --- |
| GHC | Kompatibel dengan rilis GHC 9.x |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup |

## Reference

- https://www.haskell.org/documentation/