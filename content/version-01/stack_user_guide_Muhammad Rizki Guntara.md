---
date: 2026-12-29 12:44:59 +0700
title: Stack User Guide
group: Manuals & Tools
sorts: 8
terms: haskell
owner: Muhammad Rizki Guntara
description: Panduan penggunaan Stack untuk mengelola build yang dapat direproduksi menggunakan snapshot Stackage dan konfigurasi stack.yaml.
---

## General

*Stack User Guide* adalah dokumentasi resmi untuk **Stack**, salah satu alat *build* populer di ekosistem Haskell selain Cabal. Keunggulan utama Stack terdapat pada pendekatannya yang mengutamakan *reproducible builds*: setiap proyek dikunci pada satu *snapshot* **Stackage** (LTS atau Nightly), yaitu sekumpulan paket beserta versi GHC yang sudah diuji bersama sehingga dipastikan saling cocok dan bebas konflik versi.

Panduan ini membahas alur kerja mulai dari membuat proyek baru dengan `stack new`, memahami isi file konfigurasi `stack.yaml` dan `package.yaml` (yang memakai format Hpack untuk menghasilkan file `.cabal` secara otomatis), hingga menjalankan perintah seperti `stack build`, `stack test`, `stack exec`, dan `stack ghci`. Stack juga dapat mengunduh versi GHC yang dibutuhkan proyek secara otomatis tanpa mengganggu instalasi GHC sistem lain di komputer.

Bagi pemula yang sering kewalahan mengatasi error konflik versi dependensi saat pertama kali memasang pustaka, Stack menawarkan pengalaman yang lebih tenang karena kombinasi paket di dalam satu *snapshot* LTS sudah terjamin harmonis.

## Attribute

- **Pengelola**: Komunitas Haskell / Commercial Haskell
- **Jenis**: Manual pengguna resmi
- **Level**: Pemula sampai lanjut
- **Format**: Online (HTML)
- **Bahasa**: Inggris

## Example

Lima contoh perintah dan konfigurasi yang lazim dipakai dalam alur kerja Stack.

### code snippet 1: Membuat proyek baru dengan templat bawaan

Menghasilkan struktur direktori proyek Haskell siap pakai.

```bash
stack new proyek-ku
cd proyek-ku
```

### code snippet 2: Membangun dan menjalankan proyek

Mengunduh dependensi sesuai *snapshot*, mengompilasi, lalu menjalankan aplikasi.

```bash
stack build
stack run
```

### code snippet 3: Membuka GHCi di dalam konteks proyek

Memuat seluruh modul dan pustaka proyek ke sesi interaktif.

```bash
stack ghci
```

### code snippet 4: Contoh sederhana isi stack.yaml

Menentukan resolver Stackage LTS yang dipakai oleh proyek (sesuaikan tag dengan rilis LTS terbaru).

```yaml
resolver: lts-22.44
packages:
  - .
```

### code snippet 5: Menjalankan unit test

Mengeksekusi seluruh pengujian otomatis yang didefinisikan pada proyek.

```bash
stack test
```

## Security and Privacy

Stack mengunduh paket dan kompiler dari sumber resmi seperti Stackage dan Hackage. Simpan file `stack.yaml.lock` di repositori proyek agar seluruh anggota tim membangun paket dengan dependensi yang persis sama.

## Technical Summary

- Menjamin hasil build yang konsisten melalui *snapshot* paket teruji di Stackage.
- Mengelola instalasi GHC per proyek secara otomatis.
- Mendukung konfigurasi modern berbasis `stack.yaml` dan Hpack (`package.yaml`).

## Specifications

- Format konfigurasi: `stack.yaml`, `package.yaml`
- Sumber snapshot: Stackage (LTS dan Nightly)

## Compatibility

| Aspek | Keterangan |
| --- | --- |
| GHC | Dikelola otomatis mengikuti resolver `stack.yaml` |
| Sistem operasi | Windows, macOS, Linux |
| Instalasi | Direkomendasikan melalui GHCup |

## Reference

- https://www.haskell.org/documentation/