---
date: 2026-12-28T09:00:00+07:00
title: University of Nottingham's Introductory Haskell Course
group: haskell
sorts: 8
terms: programing
owner: Elliya Ayu Pratiwi
description: Kuliah video pengantar Haskell oleh Graham Hutton
---

## General

Kuliah video oleh **Graham Hutton** yang membahas **dasar pemrograman fungsional**, dari tipe dan fungsi sampai evaluasi lazy.

## Attribute

| Atribut | Keterangan |
|---|---|
| **Jenis** | Kuliah video |
| **Pengajar** | Graham Hutton |
| **Jumlah judul kuliah** | 17 |
| **Tautan** | <https://people.cs.nott.ac.uk/pszgmh/pgp.html> |

## Example

### Code snippet 1: Tipe dan fungsi

```haskell
add :: Int -> Int -> Int
add x y = x + y

main :: IO ()
main = print (add 2 3)
```

### Code snippet 2: List comprehension

```haskell
factors :: Int -> [Int]
factors n = [x | x <- [1..n], n `mod` x == 0]

main :: IO ()
main = print (factors 12)
```

### Code snippet 3: Rekursi

```haskell
len :: [a] -> Int
len [] = 0
len (_:xs) = 1 + len xs

main :: IO ()
main = print (len "haskell")
```

### Code snippet 4: Fungsi tingkat tinggi

```haskell
sumEvenSquares :: [Int] -> Int
sumEvenSquares = sum . map (^ 2) . filter even

main :: IO ()
main = print (sumEvenSquares [1..6])
```

### Code snippet 5: Evaluasi lazy

```haskell
evens :: [Int]
evens = [0, 2 ..]

main :: IO ()
main = print (take 5 evens)
```

## Security and Privacy

Menonton video di platform pihak ketiga tunduk pada **kebijakan privasi platform** tersebut. Fungsi murni membantu membatasi efek samping.

## Technical Summary

Tipe dan kelas, list comprehension, rekursi, fungsi tingkat tinggi, soal Countdown, program interaktif, dan **evaluasi lazy**.

## Spesifications

Berkaitan dengan buku **Programming in Haskell**.

## Compability

| Teknologi | Keterangan |
|---|---|
| **Haskell** | Bahasa kuliah |
| **Programming in Haskell** | Buku terkait |

## Reference

- haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/
- Hutton, G. (n.d.). *Functional programming* [Lecture series]. University of Nottingham. https://people.cs.nott.ac.uk/pszgmh/pgp.html
- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://haskell.org/onlinereport/haskell2010/
