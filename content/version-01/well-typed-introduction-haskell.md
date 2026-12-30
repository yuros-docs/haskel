---
date: 2026-12-28T09:00:00+07:00
title: Well-Typed's Introduction to Haskell
group: haskell
sorts: 2
terms: programing
owner: Elliya Ayu Pratiwi
description: Kursus pengantar Haskell dari Well-Typed
---

## General

Kursus daring yang terdiri dari **bagian 0 sampai 6**, berisi video, salindia, soal uji mandiri, dan latihan pemrograman. Tersedia **versi gratis** dan **versi berbayar** dengan pendampingan.

## Attribute

| Atribut | Keterangan |
|---|---|
| **Jenis** | Kursus daring |
| **Penyelenggara** | Well-Typed LLP |
| **Materi** | Persiapan, pengantar, tipe data dan fungsi, fungsi tingkat tinggi, polimorfisme, IO, monad |
| **Tautan** | <https://teaching.well-typed.com/intro/> |

## Example

### Code snippet 1: Tipe data

```haskell
data Shape = Circle Double | Square Double

area :: Shape -> Double
area (Circle r) = pi * r * r
area (Square s) = s * s

main :: IO ()
main = print (area (Square 3))
```

### Code snippet 2: Fungsi

```haskell
double :: Int -> Int
double x = x * 2

main :: IO ()
main = print (double 21)
```

### Code snippet 3: Fungsi tingkat tinggi

```haskell
squares :: [Int] -> [Int]
squares = map (^ 2)

main :: IO ()
main = print (squares [1,2,3])
```

### Code snippet 4: Polimorfisme

```haskell
swapPair :: (a, b) -> (b, a)
swapPair (x, y) = (y, x)

main :: IO ()
main = print (swapPair (1, "a"))
```

### Code snippet 5: IO dan monad

```haskell
greet :: String -> String
greet name = "Halo, " ++ name

main :: IO ()
main = do
  name <- pure "Budi"
  putStrLn (greet name)
```

## Security and Privacy

Video versi gratis disiarkan lewat YouTube, sehingga **kebijakan privasi YouTube** berlaku. Dalam kode, efek samping ditandai dengan **tipe IO** sehingga mudah dikenali.

## Technical Summary

Menekankan **tipe data, fungsi, polimorfisme, efek eksplisit, dan monad**.

## Spesifications

**Tujuh bagian** (0-6). Latihan dikerjakan dengan **GHC**.

## Compability

| Teknologi | Keterangan |
|---|---|
| **GHC** | Dipakai untuk latihan pemrograman |
| **YouTube** | Video versi gratis |
| **Vimeo** | Video versi berbayar |

## Reference

- haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/
- Well-Typed. (n.d.). *Introduction to Haskell*. https://teaching.well-typed.com/intro/
- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://haskell.org/onlinereport/haskell2010/
