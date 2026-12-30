---
date: 2026-12-28T09:00:00+07:00
title: "University of Pennsylvania's CIS 194"
group: haskell
sorts: 3
terms: programing
owner: Elliya Ayu Pratiwi
description: "Mata kuliah pengantar Haskell dari University of Pennsylvania"
---

## General

Mata kuliah pengantar yang **gratis** (Musim Semi 2013, **Brent Yorgey**) dan direkomendasikan haskell.org untuk pemula. Tiga perempat awal membahas **pemrograman fungsional murni**, lazy, dan bertipe; sisanya studi kasus.

## Attribute

| Atribut | Keterangan |
|---|---|
| **Jenis** | Mata kuliah, gratis |
| **Pengajar** | Brent Yorgey |
| **Semester** | Musim Semi 2013 |
| **Bahan** | Catatan kuliah dan tugas |
| **Tautan** | <https://www.seas.upenn.edu/~cis1940/spring13/> |

## Example

Kode berikut diambil dari [CIS 194, catatan kuliah minggu 1: *Haskell Basics*](https://www.seas.upenn.edu/~cis194/spring13/lectures/01-intro.html) oleh Brent Yorgey. Perubahan: ditambahkan `main` agar bisa dijalankan; komentar asli dihapus.

### Code snippet 1: Deklarasi variabel

```haskell
x :: Int
x = 3

main :: IO ()
main = print x
```

### Code snippet 2: Rekursi sumtorial

```haskell
sumtorial :: Integer -> Integer
sumtorial 0 = 0
sumtorial n = n + sumtorial (n-1)

main :: IO ()
main = print (sumtorial 3)
```

### Code snippet 3: Guard

```haskell
hailstone :: Integer -> Integer
hailstone n
  | n `mod` 2 == 0 = n `div` 2
  | otherwise      = 3*n + 1

main :: IO ()
main = print (hailstone 3)
```

### Code snippet 4: Pencocokan pola pada pasangan

```haskell
sumPair :: (Int,Int) -> Int
sumPair (x,y) = x + y

main :: IO ()
main = print (sumPair (2,3))
```

### Code snippet 5: Fungsi pada list

```haskell
intListLength :: [Integer] -> Integer
intListLength []     = 0
intListLength (x:xs) = 1 + intListLength xs

main :: IO ()
main = print (intListLength [1,2,3])
```

## Security and Privacy

Materi dapat dibaca tanpa akun. Waspadai salinan jawaban tugas di repositori publik karena berkaitan dengan **kejujuran akademik**.

## Technical Summary

Mencakup **tipe data aljabar**, pola rekursi, polimorfisme, Prelude, fungsi tingkat tinggi, dan **inferensi tipe**.

## Spesifications

Berkas sumber berakhiran `.hs` atau `.lhs` (literate Haskell). Memakai **GHC dan GHCi**.

## Compability

| Teknologi | Keterangan |
|---|---|
| **GHC / GHCi** | Kompiler dan REPL yang dipakai |
| **.hs** | Berkas sumber biasa |
| **.lhs** | Literate Haskell |

## Reference

- haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/
- Yorgey, B. (2013). *CIS 194: Introduction to Haskell* [Course materials]. University of Pennsylvania. https://www.seas.upenn.edu/~cis1940/spring13/
- Halaman contoh kode: https://www.seas.upenn.edu/~cis194/spring13/lectures/01-intro.html
- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://haskell.org/onlinereport/haskell2010/
