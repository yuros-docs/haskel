---
date: 2026-12-26T22:20:00+07:00
title: "The Haskell Wiki"
group: "Online Resources"
sorts: 6
terms: "haskell"
owner: Egiandra Putra Setiawan
description: "A Haskell community wiki with tutorials, references, and learning guides."
---

## General

The Haskell Wiki (HaskellWiki) adalah wiki komunitas Haskell yang terbuka untuk semua level, baik pemula yang baru kenal maupun pengguna lama. Situs ini tidak dirancang sebagai satu buku berurutan yang dibaca dari awal sampai habis. Fungsinya lebih dekat ke pusat informasi dan pintu masuk yang mengarahkan pembaca ke tutorial, dokumentasi pustaka, alat kerja, dan kanal komunitas Haskell.

Di halaman utamanya, isi wiki dibagi menjadi beberapa kelompok yang mudah dipindai. Bagian *Learn* berisi tautan ke pengenalan *What is Haskell?*, *Try Haskell* di browser, daftar sumber belajar, buku dan tutorial, dokumentasi pustaka, serta *School of Haskell*. Bagian *Use* mencakup halaman unduhan, spesifikasi bahasa, Hackage, daftar aplikasi dan pustaka, Hoogle, hingga IDE, editor, dan alat. Bagian *Community* menautkan forum Discourse resmi, Reddit, Stack Overflow, milis, kanal IRC, *Planet Haskell*, *The Monad.Reader*, dan grup pengguna lokal. Selain itu, ada kolom *Headlines* dan daftar acara yang memuat kabar rilis (seperti GHC, Darcs, dan Stackage) serta agenda konferensi dan lokakarya.

Ada beberapa hal pokok yang langsung terlihat dari halaman utama wiki ini. Pertama, pengenalan karakter Haskell sebagai bahasa fungsional murni yang mendukung *concurrency*, paralelisme bawaan, integrasi dengan bahasa lain, *debugger*, dan *profiler*. Kedua, peran Hackage dan Hoogle dalam ekosistem Haskell: Hackage menjadi basis data pustaka tempat paket dikumpulkan, sementara Hoogle membantu mencari dokumentasi API dan fungsi dengan cepat. Ketiga, sifatnya sebagai wiki komunitas berlisensi permisif sederhana (*simple permissive license*), yang membuat isinya sangat luas meski tingkat keterkinian antarhalamannya bisa berbeda-beda.

Cara terbaik memanfaatkannya adalah sebagai peta belajar dan tempat mencari rujukan saat butuh. Kalau baru mulai, buka dulu tautan di bagian *Learn*, misalnya mencoba *Try Haskell* langsung lewat browser atau memilih satu panduan dari *Books & tutorials*. Begitu mulai praktik di komputer, pakai bagian *Use* untuk mengunduh Haskell dan mencari pustaka lewat Hackage atau Hoogle. Jika butuh bantuan atau ingin mengikuti diskusi, tinggal menuju tautan di *Community*. Tetap perhatikan tanggal suntingan tiap halaman—halaman utamanya sendiri tetap perlu disandingkan dengan dokumentasi resmi terbaru untuk memastikan informasi teknisnya masih sesuai.

## Attribute

- **Jenis**: Wiki komunitas
- **Level**: Semua level
- **Format**: Online
- **Bahasa**: Inggris
- **Pengelola**: Komunitas Haskell
- **Lisensi**: Lisensi permisif sederhana (*simple permissive license*, kecuali dinyatakan lain)

## Example

Lima contoh kode Haskell yang biasa dijumpai saat belajar lewat wiki ini.

### code snipet 1: Functor dan fmap

Menerapkan sebuah fungsi langsung ke isi wadah seperti `Maybe` atau list.

```haskell
main :: IO ()
main = do
  print (fmap (+1) (Just 5))     -- Just 6
  print (fmap (+1) [1, 2, 3])    -- [2,3,4]
```

### code snipet 2: do-notation pada Maybe

Merangkai perhitungan yang nilainya bisa saja kosong (`Nothing`).

```haskell
tambahAman :: Maybe Int -> Maybe Int -> Maybe Int
tambahAman a b = do
  x <- a
  y <- b
  return (x + y)

main :: IO ()
main = do
  print (tambahAman (Just 2) (Just 3))   -- Just 5
  print (tambahAman (Just 2) Nothing)    -- Nothing
```

### code snipet 3: foldr

Melipat isi list menjadi satu nilai akhir.

```haskell
main :: IO ()
main = print (foldr (\x acc -> x + acc) 0 [1..5])   -- 15
```

### code snipet 4: Klausa where

Memberi nama pada bagian perhitungan supaya rumus utama lebih enak dibaca.

```haskell
rataRata :: [Double] -> Double
rataRata xs = total / banyak
  where
    total  = sum xs
    banyak = fromIntegral (length xs)

main :: IO ()
main = print (rataRata [80, 90, 70])   -- 80.0
```

### code snipet 5: Mengurutkan data

Mengurutkan list sederhana dengan `sort` dan tuple dengan `sortBy`.

```haskell
import Data.List (sort, sortBy)
import Data.Ord (comparing)

main :: IO ()
main = do
  print (sort [3, 1, 2])                                      -- [1,2,3]
  print (sortBy (comparing snd) [("a",3),("b",1),("c",2)])    -- [("b",1),("c",2),("a",3)]
```

## Security and Privacy

Karena wiki dikelola banyak orang, tidak semua halaman langsung diperbarui mengikuti versi GHC terbaru. Untuk hal teknis yang krusial, tetap cocokkan dengan dokumentasi resmi.

## Technical Summary

- Menjadi pintu masuk ke dokumentasi, pustaka (Hackage), pencarian API (Hoogle), dan sumber belajar Haskell.
- Memuat catatan konsep bahasa maupun informasi komunitas dan rilis GHC.
- Kontennya tumbuh dan berubah mengikuti kontribusi komunitas.

## Spesifications
- Akses: browser web
- Tidak perlu instalasi

## Compability

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup (menyediakan GHC, Cabal, Stack) |
| Perangkat | Bisa dibuka lewat browser di komputer maupun HP |

## Reference

Daftar referensi memakai gaya sitasi APA.

- HaskellWiki. (n.d.). *HaskellWiki*. https://wiki.haskell.org

