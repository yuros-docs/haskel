---
date: 2026-12-28T09:00:00+07:00
title: University of Nottingham's Advanced Haskell Course
group: haskell
sorts: 9
terms: programing
owner: Elliya Ayu Pratiwi
description: Kuliah video Haskell lanjutan oleh Graham Hutton
---

## General

Kuliah lanjutan untuk mahasiswa **tahun kedua**, berdasarkan **bagian II** buku Programming in Haskell.

## Attribute

| Atribut | Keterangan |
|---|---|
| **Jenis** | Kuliah video |
| **Pengajar** | Graham Hutton |
| **Jumlah judul kuliah** | 15 |
| **Tautan** | <https://people.cs.nott.ac.uk/pszgmh/afp.html> |

## Example

### Code snippet 1: Functor

```haskell
data Pair a = Pair a a deriving Show

instance Functor Pair where
  fmap f (Pair x y) = Pair (f x) (f y)

main :: IO ()
main = print (fmap (* 2) (Pair 1 2))
```

### Code snippet 2: Applicative

```haskell
both :: Maybe Int
both = (+) <$> Just 2 <*> Just 3

main :: IO ()
main = print both
```

### Code snippet 3: Monad

```haskell
safeDiv :: Int -> Int -> Maybe Int
safeDiv _ 0 = Nothing
safeDiv x y = Just (x `div` y)

main :: IO ()
main = print (safeDiv 100 5 >>= (`safeDiv` 2))
```

### Code snippet 4: Append dengan akumulator

```haskell
data Tree = Leaf Int | Node Tree Tree

flatten :: Tree -> [Int]
flatten t = go t []
  where go (Leaf n) acc = n : acc
        go (Node l r) acc = go l (go r acc)

main :: IO ()
main = print (flatten (Node (Leaf 1) (Leaf 2)))
```

### Code snippet 5: Sudoku: cek baris

```haskell
import Data.List (nub)

validRow :: [Int] -> Bool
validRow xs = nub xs == xs

main :: IO ()
main = print (validRow [1,2,3,4])
```

## Security and Privacy

Penalaran formal dan pembuktian program membantu memastikan perilaku kode sesuai spesifikasi, tetapi **tidak menggantikan validasi masukan**.

## Technical Summary

**Studi kasus Sudoku**, functor, applicative, **monad**, **induksi**, optimasi append, dan kebenaran kompilator.

## Spesifications

Membutuhkan **pemahaman dasar Haskell**.

## Compability

| Teknologi | Keterangan |
|---|---|
| **Haskell** | Bahasa kuliah |
| **Programming in Haskell, bagian II** | Dasar materi |
| **YouTube** | Tempat video |

## Reference

- haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/
- Hutton, G. (n.d.). *Advanced functional programming* [Lecture series]. University of Nottingham. https://people.cs.nott.ac.uk/pszgmh/afp.html
- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://haskell.org/onlinereport/haskell2010/
