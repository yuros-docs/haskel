---
date: 2026-12-28T09:00:00+07:00
title: "Dokumentasi Bahasa Pemrograman Haskell"
group: "Haskell"
sorts: 1
terms: "programing"
owner: Syalwa Rahmadhani
description: "Dokumentasi mengenai pengenalan bahasa pemrograman Haskell, konsep pemrograman fungsional, tipe data, fungsi, modul, input dan output, serta penerapan Monad dan Zipper."
---

## General

Haskell merupakan bahasa pemrograman fungsional yang menggunakan fugsi senagai dasar penyusunan program. Haskell bersifat purely functional, sehingga fungsi tidak mengubah keadaan di luar dirinya dan menghasilkan keluaran berdasarkan masukan yang diberikan. Bahasa ini juga memiliki sistem tipe statis, _type inference_, dan _lazy evaluation_. Karakteristik tersebut membantu pengembang membuat program yang lebih terstruktur, dapat diprediksi, dan mudah diuji.


## Attribute

- **Bahasa Pemrograman:** Haskell
- **Paradigma Pemrograman:** Fungsional (*Functional Programming*)
- **Karakteristik:** Purely Functional
- **Sistem Tipe:** Statis (*Static Typing*)
- **Type Inference:** Mendukung
- **Evaluasi:** Lazy Evaluation
- **Kompiler:** Glasgow Haskell Compiler (GHC)
- **Lingkungan Interaktif:** GHCi

## Example

###  code snipet 1 - Menampilkan Informasi

Contoh penggunaan `putStrLn` untuk menampilkan informasi buku ke layar:

```
main :: IO ()
main = do
    putStrLn "Judul: Pemrograman Haskell"
    putStrLn "Penulis: John"
    putStrLn "Tahun: 2026"
```

###  code snipet 2 - Menghitung Luas Persegi Panjang

Contoh pembuatan fungsi dengan dua parameter untuk menghitung luas persegi panjang:

```
luasPersegiPanjang :: Int -> Int -> Int
luasPersegiPanjang panjang lebar = panjang * lebar
```

###  code snipet 3 - Memilih Bilangan

Contoh penggunaan _list comprehension_ untuk mengambil bilangan yang memenuhi kondisi tertentu:

```
bilanganBesar :: [Int]
bilanganBesar = [x | x <- [1..15], x > 5]
```

###  code snipet 4 - Menentukan Kategori

Contoh penggunaan _pattern matching_ untuk menentukan kategori berdasarkan umur:

```
kategoriUmur :: Int -> String
kategoriUmur 0 = "Bayi"
kategoriUmur 1 = "Balita"
kategoriUmur umur
    | umur < 13 = "Anak-anak"
    | umur < 18 = "Remaja"
    | otherwise = "Dewasa"
```

###  code snipet 5 - Mengubah Daftar

Contoh penggunaan `map` untuk menaikkan setiap harga dalam daftar sebesar 2.000

```
naikkanHarga :: [Int] -> [Int]
naikkanHarga daftar = map (+2000) daftar

hargaBuku :: [Int]
hargaBuku = [10000, 15000, 20000]
```

## Security and Privacy

Haskell bersifat purely functional, sehingga fungsi tidak mengubah keadan di luar dirinya dan menghasilkan keluaran berdasarkan masukan yang diberikan. Karakteristik ini membantu membuat program lebih mudah diprediksi dan diuji.

Operasi yang berhubungan dengan lingkungan luar, seperti masukan dan keluaran, dikelola menggunakan `I/O actions`. Haskell juga menyediakan mekanisme penanganan exception untuk menghadapi kesalahan yang terjadi ketika program berjalan.

## Technical Summary

Materi teknis bahasa pemrograman Haskell mencakup:

- **Basic Syntax:** Operasi matematika, ekspresi Boolean, fungsi, dan ekspresi.
- **Data Structures:** List, tuple, dan struktur data lainnya.
- **Types and Typeclasses:** Sistem tipe, variabel tipe, serta typeclass.
- **Pattern Matching:** Pencocokan nilai berdasarkan pola tertentu.
- **Guards:** Penentuan hasil fungsi berdasarkan kondisi.
- **Recursion:** Teknik fungsi yang memanggil dirinya sendiri.
- **Higher Order Functions:** Fungsi yang menerima fungsi lain sebagai argumen atau menghasilkan fungsi.
- **Modules:** Pengelompokan fungsi dan definisi berdasarkan kegunaannya.
- **Algebraic Data Types:** Pembuatan tipe data baru.
- **Input and Output:** Pengelolaan masukan, keluaran, dan berkas.
- **Functors:** Penerapan fungsi pada nilai di dalam suatu konteks.
- **Applicative Functors:** Penerapan fungsi dalam suatu konteks terhadap nilai yang juga berada dalam konteks.
- **Monoids:** Penggabungan nilai menggunakan operasi asosiatif dan nilai identitas.
- **Monads:** Penghubungan rangkaian operasi yang memiliki konteks tertentu.
- **Zippers:** Teknik untuk berpindah dan mengakses bagian tertentu dari struktur data.


## Spesifications

- **Kompiler:** GHC (*Glasgow Haskell Compiler*).
- **Interpreter:** GHCi untuk menjalankan ekspresi dan fungsi secara interaktif.
- **Tipe Data Dasar:** `Int`, `Integer`, `Float`, `Double`, `Bool`, dan `Char`.
- **Struktur Data:** List, Tuple, Map, Set, dan struktur data rekursif.
- **Fungsi:** Curried Functions, Higher Order Functions, Lambda, Map, Filter, dan Fold.
- **Modul:** `Data.List`, `Data.Char`, `Data.Map`, dan `Data.Set`.
- **Input dan Output:** `putStrLn`, `readFile`, `writeFile`, dan `getArgs`.
- **Penanganan Kesalahan:** Exception, `catch`, dan `try`.
- **Konsep Lanjutan:** Functor, Applicative Functor, Monoid, Monad, dan Zipper.

## Compability

| Teknologi atau Komponen | Kegunaan |
|---|---|
| GHC | Mengompilasi program Haskell. |
| GHCi | Menjalankan ekspresi dan fungsi Haskell secara interaktif. |
| Data.List | Menyediakan fungsi untuk mengolah daftar. |
| Data.Char | Menyediakan fungsi untuk mengolah karakter. |
| Data.Map | Mengelola pasangan kunci dan nilai (*key-value*). |
| Data.Set | Mengelola kumpulan data tanpa elemen duplikat. |
| System.Random | Menghasilkan nilai acak. |
| Data.ByteString | Mengelola data dalam bentuk kumpulan byte. |
## Reference

Lipovaca, M. (n.d.). _Learn You a Haskell for Great Good!_. https://learnyouahaskell.github.io/chapters.html
