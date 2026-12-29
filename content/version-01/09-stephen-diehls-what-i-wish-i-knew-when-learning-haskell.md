---
date: 2026-12-26T22:20:00+07:00
title: "Stephen Diehl's What I Wish I Knew When Learning Haskell"
group: "Online Resources"
sorts: 9
terms: "haskell"
owner: Egiandra Putra Setiawan
description: "A Haskell reference guide by Stephen Diehl about important ideas and tools."
---

## General

What I Wish I Knew When Learning Haskell (versi 2.5) adalah panduan referensi karya Stephen Diehl yang sudah melewati lima draf besar sejak 2009. Dokumen ini ditulis untuk *software engineer* yang sudah terbiasa dengan sistem operasi, terminal (*shell*), dan bahasa imperatif lain seperti Python atau Java, jadi bukan tutorial pengantar dari nol. Penulisnya juga mencatat langsung di halaman depan bahwa panduan ini sudah tidak lagi didukung secara aktif dan hanya dibiarkan online sebagai catatan arsip. Karena itu, sebagian contoh kodenya kemungkinan sudah tertinggal dibanding GHC dan pustaka versi terbaru.

Cakupan topiknya sangat luas. Bagian *Basics* merangkum GHC, `ghcup`, Cabal, Stack, Hpack, `base`, `Prelude`, Hackage, Stackage, GHCi, integrasi editor, sintaks dasar, `newtype`, *typeclasses*, sampai alat bantu seperti `ghcid`, HLint, Ormolu, dan Haddock. Bab-bab selanjutnya membahas *Monads*, *Monad Transformers* (`mtl`, `transformers`, *effect systems* seperti `polysemy` dan `fused-effects`), *Language Extensions*, *Laziness* dan *Strictness*, *Strings*, *Error Handling*, *GADTs*, *Testing* (QuickCheck, Tasty), *Type Families*, *Data Structures*, *FFI*, *Concurrency*, *Parsing*, *Streaming*, jaringan/web, basis data, *Profiling*, *Template Haskell*, hingga teori kategori.

Ada tiga konsep inti yang sering jadi patokan dalam dokumen ini. Pertama, `newtype`, yakni pembungkus *zero-cost* yang memberi nama baru pada tipe lama tanpa menambah beban saat dijalankan—berguna supaya kompiler dapat mencegah salah tukar antar nilai yang bentuk datanya sama namun artinya berbeda. Kedua, hierarki *typeclass* standar (`Semigroup`, `Monoid`, `Functor`, `Applicative`, `Monad`, `Foldable`, dan `Traversable`), yang dipakai untuk menyeragamkan perilaku berbagai tipe data sekaligus. Ketiga, *monad* dan *monad transformers*: penulis menekankan bahwa *monad* cukup dipahami lewat dua operasinya (`return` dan `>>=`) serta hukum-hukumnya tanpa perlu banyak analogi, sementara *monad transformers* dipakai saat kita perlu menggabungkan beberapa efek monad sekaligus.

Di bagian *How to Read*, Stephen Diehl menyarankan pembaca memulai dari bab pertama saja untuk menyiapkan GHC dan *tooling* dasar. Setelah itu tidak ada urutan baku—pembaca bebas melompat ke bab mana pun yang sedang dibutuhkan. Kalau ada konsep yang belum langsung nyambung, lewati saja dulu dan lanjutkan. Ia juga menekankan bahwa Haskell tidak cukup dibaca dari kursi saja: pembaca perlu langsung mencoba dan menulis banyak kode sendiri agar makin akrab dengan pesan error GHC.

## Attribute

- **Penulis**: Stephen Diehl
- **Jenis**: Panduan referensi online (versi 2.5)
- **Level**: Menengah sampai lanjut
- **Format**: Online (HTML) dan PDF layar
- **Bahasa**: Inggris
- **Hak cipta**: 2009–2025 Stephen Diehl (kode sumber *public domain*; teks boleh dibagikan penuh dengan atribusi)

## Example

Lima contoh kode Haskell yang berkaitan dengan konsep inti dalam panduan ini.

### code snipet 1: newtype

Membungkus tipe lama ke tipe baru tanpa beban tambahan saat dijalankan.

```haskell
newtype Rupiah = Rupiah Int
  deriving (Show, Eq, Ord)

main :: IO ()
main = print (Rupiah 5000 < Rupiah 10000)   -- True
```

### code snipet 2: Semigroup dan Monoid

Menggabungkan beberapa nilai bertipe sama menjadi satu nilai.

```haskell
newtype Total = Total Int deriving Show

instance Semigroup Total where
  Total a <> Total b = Total (a + b)

instance Monoid Total where
  mempty = Total 0

main :: IO ()
main = print (mconcat [Total 1, Total 2, Total 3])   -- Total 6
```

### code snipet 3: Instance Functor

Membuat wadah data sendiri yang bisa dipetakan dengan `fmap`.

```haskell
data Kotak a = Kotak a deriving Show

instance Functor Kotak where
  fmap f (Kotak x) = Kotak (f x)

main :: IO ()
main = print (fmap (*2) (Kotak 21))   -- Kotak 42
```

### code snipet 4: Applicative pada Maybe

Menerapkan fungsi pada beberapa nilai yang bisa saja kosong.

```haskell
main :: IO ()
main = do
  print ((+) <$> Just 3 <*> Just 4)    -- Just 7
  print ((+) <$> Just 3 <*> Nothing)   -- Nothing
```

### code snipet 5: Foldable

Menunjukkan bahwa `sum` dan `length` bisa bekerja pada berbagai wadah selain list.

```haskell
main :: IO ()
main = do
  print (sum (Just 3), length (Just 3))   -- (3,1)
  print (maximum [1, 5, 2 :: Int])        -- 5
```

## Security and Privacy

Panduan ini membahas banyak alat dan paket pihak ketiga. Kalau memasang paket, selalu ambil dari sumber resmi seperti Hackage atau Stackage, lalu periksa dokumentasi dan status pemeliharaannya.

## Technical Summary

- Merangkum type class inti, monad, *monad transformers*, ekstensi GHC, dan alat ekosistem seperti Cabal serta Stack.
- Sudah mencapai versi 2.5 (draf besar kelima sejak 2009), namun tidak lagi dirawat secara aktif.
- Lebih cocok dibaca sebagai rujukan cepat daripada buku belajar urut dari nol.

## Spesifications
- Kompiler: GHC
- Alat build: Cabal atau Stack

## Compability

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup (menyediakan GHC, Cabal, Stack) |
| Ekstensi GHC | Sebagian contoh asli dokumen sudah cukup lama sehingga mungkin butuh penyesuaian di GHC 9.x |

## Reference

Daftar referensi memakai gaya sitasi APA.

- Diehl, S. (2025). *What I wish I knew when learning Haskell* (Version 2.5). https://sdiehl.github.io/wiwinwlh/

