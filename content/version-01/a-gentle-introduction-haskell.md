---
date: 2026-12-28T09:00:00+07:00
title: A Gentle Introduction to Haskell
group: haskell
sorts: 10
terms: programing
owner: Elliya Ayu Pratiwi
description: Tutorial klasik pengantar Haskell 98
---

## General

Tutorial karya **Paul Hudak**, **John Peterson**, dan **Joseph Fasel** untuk **Haskell 98**, direvisi Juni 2000.

## Attribute

| Atribut | Keterangan |
|---|---|
| **Jenis** | Tutorial |
| **Penulis** | Paul Hudak, John Peterson, Joseph Fasel |
| **Versi** | Haskell 98 |
| **Format** | HTML, PDF, PostScript, DVI |
| **Tautan** | <https://www.haskell.org/tutorial/> |

## Example

Kode berikut diambil dari [bab 2 tutorial](https://www.haskell.org/tutorial/goodies.html). Copyright (C) 1999 Paul Hudak, John Peterson, Joseph Fasel; boleh disalin dengan menyertakan pemberitahuan hak cipta dan izin ([halaman lisensi](https://www.haskell.org/tutorial/)). Perubahan: ditambahkan `main` dan penyesuaian agar bisa dijalankan.

### Code snippet 1: Fungsi dengan persamaan (bab 2)

```haskell
inc            :: Integer -> Integer
inc n          = n+1

main :: IO ()
main = print (inc (inc 3))
```

### Code snippet 2: Polimorfisme (bab 2.1)

```haskell
import Prelude hiding (length)

length                  :: [a] -> Integer
length []               =  0
length (x:xs)           =  1 + length xs

main :: IO ()
main = print (length [1,2,3])
```

### Code snippet 3: Tipe buatan sendiri (bab 2.2)

```haskell
data Point a            = Pt a a

main :: IO ()
main = case Pt 2.0 3.0 of
  Pt x y -> print (x, y)
```

### Code snippet 4: Tipe rekursif (bab 2.2.1)

```haskell
data Tree a             = Leaf a | Branch (Tree a) (Tree a)

fringe                     :: Tree a -> [a]
fringe (Leaf x)            =  [x]
fringe (Branch left right) =  fringe left ++ fringe right

main :: IO ()
main = print (fringe (Branch (Leaf 1) (Leaf 2)))
```

### Code snippet 5: List comprehension (bab 2.4.1)

```haskell
quicksort  []           =  []
quicksort (x:xs)        =  quicksort [y | y <- xs, y<x ]
                        ++ [x]
                        ++ quicksort [y | y <- xs, y>=x]

main :: IO ()
main = print (quicksort [3,1,2])
```

## Security and Privacy

Sebagian isi sudah lama; **periksa dokumentasi terbaru** sebelum memakainya pada program nyata, terutama soal keamanan dan pustaka.

## Technical Summary

**Nilai dan tipe**, fungsi, pencocokan pola, **kelas tipe**, IO, **monad**, bilangan, modul, dan array.

## Spesifications

Ditulis untuk **Haskell 98**; kode asli diuji pada **Hugs 98**.

## Compability

| Teknologi | Keterangan |
|---|---|
| **Haskell 98** | Versi bahasa yang dibahas |
| **Hugs 98** | Lingkungan pengujian kode asli |
| **PDF, PostScript, DVI, HTML** | Format unduhan |

## Reference

- haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/
- Hudak, P., Peterson, J., & Fasel, J. (2000). *A gentle introduction to Haskell, version 98*. https://www.haskell.org/tutorial/
- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://haskell.org/onlinereport/haskell2010/
