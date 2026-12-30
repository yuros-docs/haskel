---
date: 2026-12-28T09:00:00+07:00
title: Stanford's CS240h
group: haskell
sorts: 5
terms: programing
owner: Elliya Ayu Pratiwi
description: Kuliah sistem fungsional dengan Haskell di Stanford
---

## General

Mata kuliah Functional Systems in Haskell (Musim Semi 2014) oleh **David Mazières** dan **Bryan O'Sullivan**. Mengajarkan Haskell dari sudut pandang **pemrograman sistem**.

## Attribute

| Atribut | Keterangan |
|---|---|
| **Jenis** | Mata kuliah |
| **Pengajar** | David Mazières, Bryan O'Sullivan |
| **Semester** | Musim Semi 2014 |
| **Tautan** | <https://www.scs.stanford.edu/14sp-cs240h/> |

## Example

Kode berikut diambil dari [catatan kuliah CS240h: *Basics*](https://www.scs.stanford.edu/14sp-cs240h/notes/01-intro/intro.html) (catatan oleh Arun Debray, kuliah David Mazières). Perubahan: ditambahkan `main` atau `import` seperlunya agar bisa dijalankan.

### Code snippet 1: Binding lokal dengan let

```haskell
x = 2
y = 3
main = let z = x + y
       in print z
```

### Code snippet 2: Evaluasi lazy

```haskell
safeDiv x y =
    let q = div x y
    in if y == 0 then 0 else q
main = print (safeDiv 1 0)
```

### Code snippet 3: Faktorial dengan akumulator

```haskell
factorial n = loop 1 n
    where loop acc n' | n' > 1    = loop (acc * n') (n' - 1)
                      | otherwise = acc

main :: IO ()
main = print (factorial 5)
```

### Code snippet 4: Batu gunting kertas

```haskell
data Move = Rock | Paper | Scissors
     deriving (Eq, Read, Show, Enum, Bounded)

data Outcome = Lose | Tie | Win deriving (Show, Eq, Ord)

outcome :: Move -> Move -> Outcome
outcome Rock Scissors           = Win
outcome Paper Rock              = Win
outcome Scissors Paper          = Win
outcome us them | us == them    = Tie
                | otherwise     = Lose

main :: IO ()
main = print (outcome Paper Rock)
```

### Code snippet 5: Komposisi fungsi

```haskell
import Data.Char

countLowerCase :: String -> Int
countLowerCase = length . filter isLower

main :: IO ()
main = print (countLowerCase "Haskell")
```

## Security and Privacy

Binding di Haskell tidak dapat diubah (**immutable**), yang mengurangi kesalahan akibat perubahan keadaan. Untuk program sistem, **validasi masukan** dan penanganan exception tetap wajib.

## Technical Summary

Mencakup dasar Haskell, pengujian dengan **QuickCheck**, exception, **konkurensi**, phantom type, dan **desain API**.

## Spesifications

Kuliah tahun 2014 menyarankan Haskell Platform; sekarang pemasangan umumnya memakai **GHCup**.

## Compability

| Teknologi | Keterangan |
|---|---|
| **Haskell Platform** | Disarankan pada 2014 |
| **QuickCheck** | Materi pengujian |
| **Real World Haskell** | Bacaan latar yang disarankan |

## Reference

- haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/
- Mazières, D., & O'Sullivan, B. (2014). *CS240h: Functional systems in Haskell* [Course materials]. Stanford University. https://www.scs.stanford.edu/14sp-cs240h/
- Halaman contoh kode: https://www.scs.stanford.edu/14sp-cs240h/notes/01-intro/intro.html
- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://haskell.org/onlinereport/haskell2010/
