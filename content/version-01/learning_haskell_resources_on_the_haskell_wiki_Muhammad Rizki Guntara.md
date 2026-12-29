---
date: 2026-12-28 10:34:10 +0700
title: Learning Haskell Resources on the Haskell Wiki
group: Online Resources
sorts: 3
terms: haskell
owner: Muhammad Rizki Guntara
description: Halaman kurasi sumber belajar Haskell di HaskellWiki yang mengelompokkan buku, kursus, latihan, dan tutorial online.
---

## General

*Learning Haskell Resources on the Haskell Wiki* adalah halaman direktori di HaskellWiki yang menghimpun berbagai jalur belajar Haskell dalam satu tempat. Karena dikelola bersama komunitas, isinya tidak hanya satu tutorial tunggal, tetapi peta rujukan yang membantu pembaca memilih sumber belajar yang paling cocok dengan latar belakang dan tujuan masing-masing.

Tautan yang ada dikelompokkan cukup rapi berdasarkan jenis media dan tingkat kesusahan. Di sana terdapat daftar tutorial interaktif berbasis browser, kursus video dan kuliah universitas, buku cetak maupun *e-book* gratis, hingga kumpulan soal latihan untuk mengasah logika fungsional. Pembaca juga dapat menemukan kategori bacaan khusus, misalnya pengantar untuk yang sudah mahir di bahasa imperatif atau materi tentang teori tipe dan *monad*.

Halaman ini berguna sebagai titik awal sebelum memutuskan mau mendalami buku atau kursus mana. Tinggal lihat deskripsi singkat tiap tautan, lalu pilih satu sumber utama untuk diikuti sampai tuntas agar tidak bingung karena berpindah-pindah materi. Perlu digarisbawahi juga bahwa karena berformat wiki, sebagian tautan lama terkadang sudah tidak aktif atau mengarah ke materi era GHC lama, sehingga tetap perlu bandingkan dengan halaman dokumentasi resmi Haskell.

## Attribute

- **Pengelola**: Komunitas Haskell (HaskellWiki)
- **Jenis**: Direktori / kurasi sumber belajar
- **Level**: Pemula sampai lanjut
- **Format**: Online (halaman wiki)
- **Bahasa**: Inggris

## Example

Lima contoh latihan dasar yang sering ditemui pada sumber belajar di daftar HaskellWiki.

### code snippet 1: Fungsi faktorial dengan rekursi

Contoh klasik latihan pemrograman fungsional menggunakan *pattern matching*.

```haskell
faktorial :: Integer -> Integer
faktorial 0 = 1
faktorial n = n * faktorial (n - 1)

main :: IO ()
main = print (faktorial 5)   -- 120
```

### code snippet 2: Deret Fibonacci tak hingga dengan zipWith

Memanfaatkan evaluasi malas untuk membangun deret Fibonacci secara ringkas.

```haskell
fib :: [Integer]
fib = 0 : 1 : zipWith (+) fib (tail fib)

main :: IO ()
main = print (take 10 fib)   -- [0,1,1,2,3,5,8,13,21,34]
```

### code snippet 3: Fungsi tingkat tinggi filter

Menyaring bilangan yang habis dibagi tiga dari rentang 1 sampai 20.

```haskell
main :: IO ()
main = print (filter (\x -> x `mod` 3 == 0) [1..20 :: Int])
-- [3,6,9,12,15,18]
```

### code snippet 4: Komposisi fungsi sederhana

Menggabungkan dua fungsi string menggunakan operator titik `.`.

```haskell
import Data.Char (toUpper)

formatJudul :: String -> String
formatJudul = map toUpper . reverse

main :: IO ()
main = putStrLn (formatJudul "lleksah")   -- HASKELL
```

### code snippet 5: Tuple dan pencocokan pola

Mengambil komponen pasangan koordinat untuk menghitung jarak kuadrat dari titik asal.

```haskell
jarakKuadrat :: (Int, Int) -> Int
jarakKuadrat (x, y) = x * x + y * y

main :: IO ()
main = print (jarakKuadrat (3, 4))   -- 25
```

## Security and Privacy

Karena berisi banyak tautan ke situs eksternal, pastikan domain tujuan terlihat wajar sebelum mengunduh buku atau menjalankan skrip dari sumber pihak ketiga.

## Technical Summary

- Merangkum tautan buku, kursus, video kuliah, dan latihan Haskell untuk berbagai level.
- Membantu pembaca menentukan jalur belajar yang sesuai tanpa harus mencari satu per satu.
- Bersifat kolaboratif, sehingga keterbaruan tiap tautan perlu diperiksa kembali.

## Specifications

- Akses: browser web
- Tidak memerlukan instalasi khusus untuk membaca direktori

## Compatibility

| Aspek | Keterangan |
| --- | --- |
| Perangkat | Komputer maupun ponsel dengan browser modern |
| Sistem operasi | Lintas platform |
| Ekosistem | Menautkan materi untuk GHC, Cabal, Stack, dan HaskellWiki |

## Reference

- https://wiki.haskell.org