---
date: 2026-12-28T09:00:00+07:00
title: Algorithm Design with Haskell
group: haskell
sorts: 1
terms: programing
owner: Elliya Ayu Pratiwi
description: Buku perancangan algoritma dengan bahasa Haskell
---

## General

Buku tingkat menengah (berbayar) karya **Richard Bird** dan **Jeremy Gibbons**. Membahas **lima prinsip perancangan algoritma**: bagi dan taklukkan, greedy, thinning, pemrograman dinamis, dan pencarian menyeluruh.

## Attribute

| Atribut | Keterangan |
|---|---|
| **Jenis** | Buku, berbayar |
| **Penulis** | Richard Bird, Jeremy Gibbons |
| **Tahun** | 2020 |
| **Penerbit** | Cambridge University Press |
| **Tautan** | <https://www.cs.ox.ac.uk/publications/books/adwh/> |

## Example

### Code snippet 1: Divide and conquer: nilai terbesar

```haskell
maxList :: [Int] -> Int
maxList [x] = x
maxList xs = max (maxList l) (maxList r)
  where (l, r) = splitAt (length xs `div` 2) xs

main :: IO ()
main = print (maxList [3,9,2,7])
```

### Code snippet 2: Greedy: kembalian koin

```haskell
change :: Int -> [Int] -> [Int]
change 0 _ = []
change _ [] = []
change n (c:cs)
  | c <= n = c : change (n - c) (c:cs)
  | otherwise = change n cs

main :: IO ()
main = print (change 18 [10,5,2,1])
```

### Code snippet 3: Pemrograman dinamis: Fibonacci

```haskell
fib :: Int -> Integer
fib n = go n 0 1
  where go 0 a _ = a
        go k a b = go (k - 1) b (a + b)

main :: IO ()
main = print (fib 30)
```

### Code snippet 4: Pencarian menyeluruh: subset

```haskell
import Data.List (subsequences)

withSum :: Int -> [Int] -> [[Int]]
withSum n = filter ((== n) . sum) . subsequences

main :: IO ()
main = print (withSum 5 [1,2,3,4])
```

### Code snippet 5: Thinning: buang kandidat yang kalah

```haskell
-- (berat, nilai), berat sudah urut naik
thin :: [(Int, Int)] -> [(Int, Int)]
thin = go (-1)
  where go _ [] = []
        go best ((w, v):xs)
          | v > best = (w, v) : go v xs
          | otherwise = go best xs

main :: IO ()
main = print (thin [(1,5),(2,4),(3,8)])
```

## Security and Privacy

Algoritma murni tidak mengubah keadaan luar sehingga lebih mudah diperiksa. Untuk masukan dari pengguna, **batasi ukuran data** karena pencarian menyeluruh dapat menghabiskan waktu dan memori. Membaca buku ini tidak memerlukan data pribadi.

## Technical Summary

**Penalaran persamaan** (equational reasoning) dipakai untuk menurunkan dan membuktikan algoritma. **Kompleksitas waktu** menjadi perhatian utama.

## Spesifications

Paradigma fungsional murni, evaluasi lazy, sistem tipe statis. Berisi **hampir 300 latihan** beserta jawaban.

## Compability

| Teknologi | Keterangan |
|---|---|
| **Haskell** | Semua algoritma dalam buku ditulis dalam Haskell |
| **Thinking Functionally with Haskell** | Buku pendahulu yang dilanjutkan oleh buku ini |
| **Cetak dan eBook** | Format terbit buku |

## Reference

- haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/
- Bird, R., & Gibbons, J. (2020). *Algorithm design with Haskell*. Cambridge University Press.
- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://haskell.org/onlinereport/haskell2010/
