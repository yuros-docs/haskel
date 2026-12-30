---
date: 2026-12-29 13:57:05 +0700
title: "Haskeleton: A Haskell Project Skeleton"
group: Manuals & Tools
sorts: 10
terms: haskell
owner: Muhammad Rizki Guntara
description: Contoh templat kerangka proyek Haskell yang rapi dan terstruktur untuk memisahkan library, executable, pengujian, dan benchmark.
---

## General

*Haskeleton: A Haskell Project Skeleton* adalah proyek contoh dan panduan struktur direktori yang dirancang untuk menunjukkan bagaimana sebuah paket Haskell semestinya disusun agar rapi, mudah dikembangkan, dan mengikuti konvensi komunitas. Dibandingkan menaruh semua kode dalam satu file besar, Haskeleton membagi ke beberapa folder terpisah sehingga pengujian dan pemeliharaan menjadi jauh lebih mudah.

Di dalam struktur dasarnya, kode logika utama diletakkan di direktori `library/` agar dapat diimpor ulang, sementara titik masuk aplikasi berada di `executable/Main.hs` yang isinya dibuat seminimal mungkin. Selain itu, tersedia folder khusus `test-suite/` untuk pengujian otomatis dan `benchmark/` untuk mengukur performa fungsi secara terukur, dilengkapi file metadata seperti `README.md`, `CHANGELOG.md`, dan konfigurasi paket.

Struktur ini cocok dijadikan referensi ketika pengguna baru naik level dari latihan satu file di GHCi ke proyek Haskell utuh. Dengan memisahkan logika murni dari `executable`, fungsi yang ditulis jadi jauh lebih gampang diuji secara terpisah tanpa harus menjalankan ulang keseluruhan aplikasi lewat terminal.

## Attribute

- **Jenis**: Kerangka proyek (*project skeleton*) dan panduan tata letak repositori
- **Level**: Pemula menengah sampai menengah
- **Format**: Repositori kode / templat proyek online
- **Bahasa**: Inggris
- **Biaya**: Gratis

## Example

Lima contoh tata letak dan isi komponen yang mencerminkan pola pemisahan pada *Haskeleton*.

### code snippet 1: Contoh struktur direktori proyek

Memisahkan pustaka, executable, pengujian, dan benchmark dalam folder tersendiri.

```text
nama-proyek/
├── library/
│   └── Contoh.hs
├── executable/
│   └── Main.hs
├── test-suite/
│   └── Main.hs
├── benchmark/
│   └── Main.hs
├── CHANGELOG.md
├── README.md
└── nama-proyek.cabal
```

### code snippet 2: Isi modul pada folder library

Menyimpan fungsi murni yang mudah digunakan kembali oleh executable dan test-suite.

```haskell
module Contoh (kuadrat) where

kuadrat :: Int -> Int
kuadrat x = x * x
```

### code snippet 3: Isi tipis pada executable/Main.hs

Menjaga agar `Main.hs` hanya memanggil fungsi dari modul `library`.

```haskell
module Main (main) where

import Contoh (kuadrat)

main :: IO ()
main = print (kuadrat 9)   -- 81
```

### code snippet 4: Pemeriksaan sederhana di test-suite/Main.hs

Menguji fungsi `kuadrat` tanpa bergantung pada pustaka pengujian eksternal yang berat.

```haskell
module Main (main) where

import Contoh (kuadrat)
import System.Exit (exitFailure)

main :: IO ()
main =
  if kuadrat 4 == 16
    then putStrLn "Tes berhasil."
    else exitFailure
```

### code snippet 5: File .gitignore dasar proyek Haskell

Mencegah folder hasil build lokal ikut terunggah ke repositori Git.

```text
dist-newstyle/
.stack-work/
*.hi
*.o
```

## Security and Privacy

Saat menyalin kerangka proyek dari repositori publik, periksa kembali isi file konfigurasi dan skrip build sebelum dijalankan. Pastikan juga folder hasil kompilasi dan file lingkungan rahasia masuk ke `.gitignore`.

## Technical Summary

- Menunjukkan praktik pemisahan folder `library/`, `executable/`, `test-suite/`, dan `benchmark/`.
- Memudahkan pengujian otomatis serta penggunaan ulang logika program.
- Dilengkapi file standar repositori seperti `README.md` dan `CHANGELOG.md`.

## Specifications

- Sistem build: Cabal atau Stack
- Kontrol versi: Git

## Compatibility

| Aspek | Keterangan |
| --- | --- |
| GHC | Kompatibel dengan GHC 9.x |
| Sistem operasi | Windows, macOS, Linux |
| Alat pendukung | Cabal, Stack, Git, HLS |

## Reference

- Haskell. Haskeleton: a Haskell project skeleton. (https://taylor.fausak.me/2014/03/04/haskeleton-a-haskell-project-skeleton/)
