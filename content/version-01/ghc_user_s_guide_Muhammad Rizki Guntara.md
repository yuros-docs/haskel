---
date: 2026-12-28 11:20:07 +0700
title: GHC User's Guide
group: Manuals & Tools
sorts: 4
terms: haskell
owner: Muhammad Rizki Guntara
description: Dokumentasi resmi Glasgow Haskell Compiler (GHC) yang membahas penggunaan kompiler, GHCi, flag optimasi, dan ekstensi bahasa.
---

## General

*GHC User's Guide* adalah panduan resmi dari *Glasgow Haskell Compiler* (GHC), kompiler sekaligus lingkungan *runtime* utama yang paling banyak digunakan di dunia Haskell. Berbeda dari tutorial pemula yang mengajarkan cara membuat fungsi dari nol, dokumen ini ditulis sebagai buku manual teknis untuk membantu programmer memahami cara kerja suatu kompiler secara keseluruhan.

topik yang dicakup luas dan beragam serta terbagi menjadi beberapa bagian besar. Di awal, panduan menjelaskan cara menjalankan GHC dari terminal, memakai *interactive interpreter* `GHCi`, serta mengatur opsi peringatan (*warning flags*) seperti `-Wall`. Bagian lanjutan mengulas profil performa dan manajemen memori, kompilasi paralel/konkuren, *Foreign Function Interface* (FFI) untuk berinteraksi dengan bahasa C, hingga daftar lengkap ekstensi bahasa (*language extensions*) yang disediakan GHC di luar standar Haskell 2010.

Dalam prakteknya, tidak perlu membaca seluruh halaman dokumen ini secara berurutan. gunakan kolom pencariannya saat sedang butuh mencari arti suatu pesan error, mengetahui *flag* optimasi yang cocok (`-O2`), atau mengecek ekstensi GHC tertentu yang muncul di proyek orang lain. Setiap versi rilis GHC memiliki versi *User's Guide* sendiri, jadi pastikan nomor versinya cocok dengan GHC yang terpasang di computer masing-masing.

## Attribute

- **Pengelola**: Tim Pengembang GHC (Haskell.org)
- **Jenis**: Manual teknis resmi
- **Level**: Menengah sampai lanjut (bagian GHCi tetap berguna bagi pemula)
- **Format**: Online (HTML), tersedia juga opsi PDF
- **Bahasa**: Inggris

## Example

Lima contoh perintah dan direktif yang umum dirujuk di *GHC User's Guide*.

### code snippet 1: Mengompilasi program dengan peringatan lengkap

Mengaktifkan `-Wall` agar kompiler melaporkan potensi masalah pada kode.

```bash
ghc -Wall Main.hs -o program
./program
```

### code snippet 2: Menjalankan optimasi level 2

Meminta GHC melakukan optimasi performa saat membangun executable.

```bash
ghc -O2 Main.hs -o program-cepat
```

### code snippet 3: Menggunakan GHCi untuk memeriksa tipe

Mengecek tipe sebuah ekspresi dan memuat ulang file secara interaktif.

```text
ghci> :load Main.hs
ghci> :type map
map :: (a -> b) -> [a] -> [b]
ghci> :reload
```

### code snippet 4: Mengaktifkan ekstensi bahasa dengan pragma

Mengaktifkan fitur *OverloadedStrings* hanya pada file yang membutuhkannya.

```haskell
{-# LANGUAGE OverloadedStrings #-}

main :: IO ()
main = putStrLn "Pragma LANGUAGE mengatur ekstensi per file."
```

### code snippet 5: Menjalankan skrip langsung dengan runghc

Menjalankan file Haskell tanpa menghasilkan file biner di folder proyek.

```bash
runghc Main.hs
```

## Security and Privacy

*GHC User's Guide* adalah dokumentasi resmi proyek *open-source*. Saat memasang GHC di komputer lokal, gunakan jalur resmi seperti GHCup agar biner yang diunduh terjamin keasliannya.

## Technical Summary

- Dokumentasi resmi untuk GHC, GHCi, *flags* kompilasi, optimasi, *profiling*, dan FFI.
- Menyimpan daftar lengkap ekstensi bahasa (*LANGUAGE pragma*) beserta perilakunya.
- Diterbitkan mengikuti tiap versi rilis GHC.

## Specifications

- Kompiler: GHC (tersedia untuk arsitektur x86_64 dan ARM64)
- Antarmuka: baris perintah (CLI) dan REPL (GHCi)

## Compatibility

| Aspek | Keterangan |
| --- | --- |
| GHC | Dokumentasi tersedia terpisah per versi (misalnya 9.6, 9.8, 9.10) |
| Sistem operasi | Windows, macOS, Linux, FreeBSD |
| Instalasi | Direkomendasikan melalui GHCup |

## Reference

- https://www.haskell.org/documentation/