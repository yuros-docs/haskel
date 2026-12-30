---
date: 2026-12-24T09:00:00+07:00
title: "Haskell dari Dasar"
group: "haskel"
sorts: 1
terms: "programing"
owner: Ni Wayan Nayaka Sanjiwani
description: "Pengenalan buku Haskell from the Very Beginning karya John Whitington"
---

## General

Judul asli: *Haskell from the Very Beginning*

John Whitington menggunakan pendekatan tanpa prasyarat untuk mengajarkan dasar-dasar bahasa pemrograman serbaguna modern. Setiap bab yang ringkas dan berdiri sendiri memperkenalkan topik baru, hingga pembaca mampu menulis program yang cukup besar. Tersedia banyak soal beserta jawaban dan petunjuk.

Buku ini ditujukan bagi pemrogram pemula maupun pemrogram berpengalaman yang ingin mendalami bahasa fungsional.

## Attribute

| Atribut | Keterangan |
|---|---|
| Penulis | John Whitington |
| Penerbit | Coherent Press |
| Tahun terbit | 2019 |
| ISBN | 978-0-9576711-3-3 |
| Bahasa asli | Inggris |

## Example

Contoh berikut dibuat untuk dokumentasi ini, bukan dikutip dari buku.

### code snippet 1

Fungsi sederhana.

```haskell
kuadrat :: Int -> Int
kuadrat x = x * x
```

### code snippet 2

Memilih hasil dengan *guard*.

```haskell
tanda :: Int -> String
tanda n
  | n > 0     = "positif"
  | n < 0     = "negatif"
  | otherwise = "nol"
```

### code snippet 3

Menghitung panjang list secara rekursif.

```haskell
panjang :: [a] -> Int
panjang []     = 0
panjang (_:xs) = 1 + panjang xs
```

### code snippet 4

Menggunakan *higher-order function*.

```haskell
gandakanSemua :: [Int] -> [Int]
gandakanSemua = map (* 2)
```

### code snippet 5

Membaca masukan pengguna.

```haskell
main :: IO ()
main = do
  putStrLn "Siapa nama Anda?"
  nama <- getLine
  putStrLn ("Halo, " ++ nama)
```

## Security and Privacy

- Sistem tipe membantu mencegah banyak kesalahan, tetapi tidak menjamin program aman.
- Validasi masukan pengguna dan hindari fungsi parsial seperti `head` pada list yang mungkin kosong.
- Jangan menyimpan data pribadi atau kata sandi langsung di dalam kode sumber.

## Technical Summary

Haskell adalah bahasa fungsional murni dengan pengetikan statis, inferensi tipe, dan *lazy evaluation*.

## Specifications

| Komponen | Keterangan |
|---|---|
| Standar bahasa | Haskell 2010 |
| Kompiler utama | GHC |
| Mode interaktif | GHCi |
| Ekstensi berkas | `.hs`, `.lhs` |

## Compatibility

| Teknologi | Dukungan |
|---|---|
| Windows, Linux, macOS | Didukung oleh GHC |
| Bahasa C | Melalui *Foreign Function Interface* (FFI) |
| JavaScript dan WebAssembly | *Backend* GHC sejak versi 9.6, masih terus dikembangkan |

## Reference

- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://www.haskell.org/onlinereport/haskell2010/
- Whitington, J. (2019). *Haskell from the very beginning*. Coherent Press.
