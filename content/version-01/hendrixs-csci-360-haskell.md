---
date: 2026-12-28T09:00:00+07:00
title: Hendrix's CSCI 360
group: haskell
sorts: 6
terms: programing
owner: Elliya Ayu Pratiwi
description: Kuliah bahasa pemrograman dengan Haskell
---

## General

Mata kuliah **Programming Languages** oleh **Brent Yorgey**: perancangan dan implementasi bahasa pemrograman dengan Haskell. Keterangan ini merujuk halaman mata kuliah versi terbaru yang ditemukan.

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

### Code snippet 2: Token sederhana

```haskell
data Token = Num Int | Plus deriving Show

lexer :: String -> [Token]
lexer = map toToken . words
  where toToken "+" = Plus
        toToken n = Num (read n)

main :: IO ()
main = print (lexer "2 + 3")
```

### Code snippet 3: Parsing penjumlahan

```haskell
total :: [String] -> Maybe Int
total [n] = Just (read n)
total (n:"+":rest) = (read n +) <$> total rest
total _ = Nothing

main :: IO ()
main = print (total (words "1 + 2 + 3"))
```

### Code snippet 4: Pemeriksaan tipe

```haskell
data Expr = I Int | B Bool | Add Expr Expr
data Type = TInt | TBool deriving (Show, Eq)

typeOf :: Expr -> Maybe Type
typeOf (I _) = Just TInt
typeOf (B _) = Just TBool
typeOf (Add a b)
  | typeOf a == Just TInt && typeOf b == Just TInt = Just TInt
  | otherwise = Nothing

main :: IO ()
main = print (typeOf (Add (I 1) (B True)))
```

### Code snippet 5: DSL kecil

```haskell
data Cmd = Up | Down

run :: [Cmd] -> Int
run = sum . map step
  where step Up = 1
        step Down = -1

main :: IO ()
main = print (run [Up, Up, Down])
```

## Security and Privacy

Interpreter yang menerima masukan bebas harus **membatasi operasi** yang boleh dijalankan agar tidak disalahgunakan.

## Technical Summary

**Parsing**, pemeriksaan tipe, **interpreter**, abstraksi, komposisionalitas, dan **embedded domain-specific language**.

## Spesifications

Memakai Haskell dengan perkakas seperti **GHCup**.

## Compability

| Teknologi | Keterangan |
|---|---|
| **Haskell** | Bahasa implementasi |
| **GHCup** | Pemasang perkakas Haskell |

Contoh kode kutipan di dokumen ini dijalankan dengan GHC 9.4.7.

## Reference

- haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/
- Yorgey, B. (n.d.). *CSCI 360: Programming languages* [Course website]. Hendrix College. https://hendrix-cs.github.io/csci360/projects/arith/ArithCompiler.html
- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://haskell.org/onlinereport/haskell2010/
