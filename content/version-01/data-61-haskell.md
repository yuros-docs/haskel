---
date: 2026-12-28T09:00:00+07:00
title: Data61 (NICTA) Functional Programming Course
group: haskell
sorts: 4
terms: programing
owner: Elliya Ayu Pratiwi
description: Latihan pemrograman fungsional dengan Haskell
---

## General

Kumpulan latihan di GitHub karya **Tony Morris** dan **Mark Hibberd**. Disusun secara berurutan untuk mengajarkan konsep pemrograman fungsional dengan Haskell. NICTA kini bernama **Data61**.

## Attribute

| Atribut | Keterangan |
|---|---|
| **Jenis** | Repositori latihan |
| **Penulis** | Tony Morris, Mark Hibberd |
| **Lokasi** | GitHub: system-f/fp-course |
| **Tautan** | <https://github.com/system-f/fp-course> |

## Example

Kode berikut diambil dari repositori [system-f/fp-course](https://github.com/system-f/fp-course) (berkas `Optional.hs`, `List.hs`, `ExactlyOne.hs`), Copyright Tony Morris, National ICT Australia Limited, CSIRO, dan kontributor ([lisensi](https://github.com/system-f/fp-course/blob/master/etc/LICENCE)). Perubahan: ditambahkan `main` (serta `infixr` pada List) agar berdiri sendiri. Fungsi lain di repositori sengaja dikosongkan sebagai soal latihan sehingga tidak dicantumkan.

### Code snippet 1: Tipe data Optional

```haskell
data Optional a =
  Full a
  | Empty
  deriving (Eq, Show)

main :: IO ()
main = print (Full 8)
```

### Code snippet 2: Tipe data List

```haskell
infixr 5 :.

data List t =
  Nil
  | t :. List t
  deriving (Eq, Ord)

main :: IO ()
main = print ((1 :. 2 :. Nil) == Nil)
```

### Code snippet 3: Tipe data ExactlyOne

```haskell
data ExactlyOne a = ExactlyOne a deriving (Eq, Show)

runExactlyOne :: ExactlyOne a -> a
runExactlyOne (ExactlyOne a) = a

main :: IO ()
main = print (runExactlyOne (ExactlyOne 5))
```

### Code snippet 4: Fungsi pada Optional

```haskell
data Optional a = Full a | Empty

valueOr :: a -> Optional a -> a
valueOr _ (Full a) = a
valueOr d Empty = d

main :: IO ()
main = print (valueOr 0 (Full 8))
```

### Code snippet 5: Functor sederhana

```haskell
newtype Box a = Box a deriving Show

instance Functor Box where
  fmap f (Box a) = Box (f a)

main :: IO ()
main = print (fmap (+ 1) (Box 2))
```

## Security and Privacy

**Periksa asal repositori** sebelum menjalankan kode. **Jangan memasukkan kata sandi atau token** ke dalam kode yang diunggah ke GitHub.

## Technical Summary

Belajar dengan **melengkapi latihan** di dalam kode. Sangat bergantung pada tipe; perintah `:type` dan `:info` di GHCi membantu.

## Spesifications

Membutuhkan **GHC versi 7.10** atau lebih baru menurut petunjuk kursus.

## Compability

| Teknologi | Keterangan |
|---|---|
| **GHC 7.10 atau lebih baru** | Syarat minimum kursus |
| **GHCi** | Perintah `:type` dan `:info` |
| **Git / GitHub** | Tempat repositori latihan |

## Reference

- haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/
- Morris, T., & Hibberd, M. (n.d.). *Functional programming course* [Source code]. GitHub. https://github.com/system-f/fp-course
- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://haskell.org/onlinereport/haskell2010/
