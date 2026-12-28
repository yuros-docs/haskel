---
date: 2026-12-28 
title: Hendrix's CSCI 360
group: Haskell
sorts: 6
terms: programing
owner: Elliya Ayu Pratiwi
description: Kuliah bahasa pemrograman dengan Haskell
---

## General

Mata kuliah Programming Languages oleh Brent Yorgey: perancangan dan implementasi bahasa pemrograman dengan Haskell. Keterangan ini merujuk halaman mata kuliah versi terbaru yang ditemukan.

## Attribute

| Atribut | Keterangan |
|---|---|
| **Jenis** | Mata kuliah |
| **Pengajar** | Brent Yorgey |
| **Institusi** | Hendrix College |
| **Tautan** | <http://ozark.hendrix.edu/~yorgey/360/f16/> |

## Example

Kode berikut diambil dari [Hendrix CSCI 360, proyek *Arith Compiler*](https://hendrix-cs.github.io/csci360/projects/arith/ArithCompiler.html) (versi situs mata kuliah yang lebih baru daripada tautan f16). Perubahan: definisi `Op`, `interpOp`, dan `main` **ditambahkan sendiri** agar bisa dijalankan.

### Code snippet 1: Interpreter ekspresi aritmetika

```haskell
{-# LANGUAGE GADTs #-}

data Op where
  Plus :: Op
  Times :: Op
  deriving (Show, Eq)

data Arith where
  Lit :: Integer -> Arith
  Bin :: Op -> Arith -> Arith -> Arith
  deriving (Show)

interp :: Arith -> Integer
interp (Lit n)        = n
interp (Bin op a1 a2) = interpOp op (interp a1) (interp a2)

interpOp :: Op -> Integer -> Integer -> Integer
interpOp Plus  = (+)
interpOp Times = (*)

main :: IO ()
main = print (interp (Bin Times (Bin Plus (Lit 2) (Lit 3)) (Lit 4)))
```

## Security and Privacy

Interpreter yang menerima masukan bebas harus **membatasi operasi** yang boleh dijalankan agar tidak disalahgunakan.

## Technical Summary

**Parsing**, pemeriksaan tipe, **interpreter**, abstraksi, komposisionalitas, dan **embedded domain-specific language**.

## Specifications

Memakai Haskell dengan perkakas seperti **GHCup**.

## Compatibility

| Teknologi | Keterangan |
|---|---|
| **Haskell** | Bahasa implementasi |
| **GHCup** | Pemasang perkakas Haskell |


## Reference

- haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/
- Yorgey, B. (n.d.). *CSCI 360: Programming languages* [Course website]. Hendrix College. https://hendrix-cs.github.io/csci360/projects/arith/ArithCompiler.html
- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://haskell.org/onlinereport/haskell2010
