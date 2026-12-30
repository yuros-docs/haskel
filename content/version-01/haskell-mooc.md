---
date: 2026-12-28T09:00:00+07:00
title: University of Helsinki's Haskell MOOC
group: haskell
sorts: 7
terms: programing
owner: Elliya Ayu Pratiwi
description: Kursus daring terbuka pemrograman fungsional dengan Haskell
---

## General

Kursus daring terbuka yang dapat dipelajari **sesuai kecepatan sendiri**. Terdiri dari **dua bagian**, masing-masing **5 ECTS** bagi mahasiswa Universitas Helsinki. Penyusun materi antara lain Joel Kaasinen dan John Lång.

## Attribute

| Atribut | Keterangan |
|---|---|
| **Jenis** | MOOC |
| **Penyelenggara** | University of Helsinki dan Nitor |
| **Lisensi materi** | CC BY-SA 4.0 |
| **Tautan** | <https://haskell.mooc.fi/> |

## Example

Kode berikut diambil dari [Haskell MOOC Part 1](https://haskell.mooc.fi/part1) oleh Joel Kaasinen dan John Lång, lisensi CC BY-SA 4.0. Perubahan: ditambahkan `main` (atau contoh pemanggilan) agar bisa dijalankan.

### Code snippet 1: Pencocokan pola (bagian 1.9.4)

```haskell
greet :: String -> String -> String
greet "Finland" name = "Hei, " ++ name
greet "Italy"   name = "Ciao, " ++ name
greet "England" name = "How do you do, " ++ name
greet _         name = "Hello, " ++ name

main :: IO ()
main = putStrLn (greet "Finland" "Pekka")
```

### Code snippet 2: Rekursi faktorial (bagian 1.9.5)

```haskell
factorial :: Int -> Int
factorial 1 = 1
factorial n = n * factorial (n-1)

main :: IO ()
main = print (factorial 3)
```

### Code snippet 3: Guard (bagian 2.2.1)

```haskell
describe :: Int -> String
describe n
  | n==2      = "Two"
  | even n    = "Even"
  | n==3      = "Three"
  | n>100     = "Big!!"
  | otherwise = "The number "++show n

main :: IO ()
main = putStrLn (describe 4)
```

### Code snippet 4: Fungsi tingkat tinggi (bagian 3.1)

```haskell
doTwice :: (a -> a) -> a -> a
doTwice f x = f (f x)

main :: IO ()
main = print (doTwice tail "abcd")
```

### Code snippet 5: Memproses list (bagian 3.8.3)

```haskell
countNothings :: [Maybe a] -> Int
countNothings [] = 0
countNothings (Nothing : xs) = 1 + countNothings xs
countNothings (Just _  : xs) = countNothings xs

main :: IO ()
main = print (countNothings [Nothing,Just 1,Nothing])
```

## Security and Privacy

Pengiriman jawaban memakai fitur login di situs kursus. Gunakan **kata sandi yang unik** dan jangan menaruh data pribadi di dalam kode.

## Technical Summary

Latihan berupa berkas Haskell yang dilengkapi; mencakup **rekursi**, **kelas tipe**, Functor, hingga **Monad**.

## Spesifications

Repositori latihan memakai **Stack**; pembaruan yang ditemukan menyebut **GHC 9.2.8**.

## Compability

| Teknologi | Keterangan |
|---|---|
| **Stack** | Disarankan untuk latihan |
| **Cabal** | Alternatif jika Stack tidak dipakai |
| **GHC 9.2.8** | Versi pada contoh sesi GHCi |
| **Git** | Mengunduh latihan |
| **Ubuntu** | Mungkin perlu zlib1g-dev dan libncurses-dev |
| **Fedora** | Mungkin perlu ncurses-devel |
| **ARM + GHC 8.10.7** | Ada bug penyuntingan baris di GHCi |


## Reference

- haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/
- Kaasinen, J., & Lång, J. (n.d.). *Haskell MOOC* [Online course]. University of Helsinki. https://haskell.mooc.fi/
- Marlow, S. (Ed.). (2010). *Haskell 2010 language report*. https://haskell.org/onlinereport/haskell2010/
