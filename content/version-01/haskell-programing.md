---
date: 2026-12-24T09:00:00+07:00
title: "Pemrograman dalam Haskell"
group: ""
sorts: 5
terms: "programing"
owner: Ni Wayan Nayaka Sanjiwani
description: "Pengenalan buku Programming in Haskell karya Graham Hutton"
---

## General

Judul asli: *Programming in Haskell*

Buku karya Graham Hutton ini adalah pengantar pemrograman fungsional menggunakan Haskell. Konsepnya dijelaskan dari dasar, mulai dari tipe dan fungsi hingga *monad* dan penalaran tentang program.

## Attribute

| Atribut | Keterangan |
|---|---|
| Penulis | Graham Hutton |
| Penerbit | Cambridge University Press |
| Edisi | Kedua |
| Tahun terbit | 2016 |
| Bahasa asli | Inggris |

## Example

Contoh berikut dibuat untuk dokumentasi ini, bukan dikutip dari buku.

### code snippet 1

Menampilkan teks.

```haskell
main :: IO ()
main = putStrLn "Halo, Haskell!"
```

### code snippet 2

Menghitung faktorial (untuk bilangan tidak negatif).

```haskell
factorial :: Integer -> Integer
factorial n = product [1..n]
```

### code snippet 3

Mengurutkan list secara rekursif.

```haskell
qsort :: Ord a => [a] -> [a]
qsort []     = []
qsort (x:xs) = qsort kecil ++ [x] ++ qsort besar
  where
    kecil = [a | a <- xs, a <= x]
    besar = [b | b <- xs, b > x]
```

### code snippet 4

Tipe data buatan dan *pattern matching*.

```haskell
data Bentuk = Lingkaran Double | Persegi Double

luas :: Bentuk -> Double
