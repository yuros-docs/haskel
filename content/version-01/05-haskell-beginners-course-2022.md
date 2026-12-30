---
date: 2026-12-26T22:20:00+07:00
title: "Haskell Beginners Course 2022"
group: "Tutorial"
sorts: 5
terms: "haskell"
owner: Egiandra Putra Setiawan
description: "A 2022 Haskell course plan for beginners, saved in a GitHub repository."
---

## General

Haskell Beginners Course 2022 adalah repositori rencana kursus (*course plan*) Haskell dan pemrograman fungsional untuk pemula total. Di dalamnya tersimpan materi lengkap berupa empat video kuliah di YouTube yang masing-masing berdurasi sekitar satu jam, tautan slide presentasi, latihan praktis, serta panduan instalasi Haskell. Seluruh materinya gratis dan terbuka untuk umum. Pengelola kursus sudah memberi catatan bahwa mereka tidak lagi memeriksa atau mengulas jawaban latihan peserta, tapi repositorinya tetap sangat rapi dipakai untuk belajar mandiri.

Topik di repositori ini dibagi rata ke dalam empat pertemuan. *Lecture 1: Fundamentals* mengenalkan konsep pemrograman fungsional, *toolchain* (GHC, GHCi, ghcup, Cabal, HLS), tipe dasar, list, *laziness*, `if-then-else`, *guards*, `let-in`/`where`, rekursi, sampai *higher-order functions* seperti `map` dan `filter`. *Lecture 2: Data types* membahas *pattern matching*, tuple, *Algebraic Data Types* (*product* dan *sum types*), *records*, enumerasi, `type`/`newtype`, polimorfisme, Hoogle, serta komposisi fungsi. Selanjutnya, *Lecture 3: Typeclasses* masuk ke `class`/`instance`, `Eq`, `Ord`, `Num`, `deriving`, `Semigroup`, `Monoid`, `Functor`, `foldr`/`foldl'`, `Foldable`, dan evaluasi *strict* vs *lazy*. Terakhir, *Lecture 4: Monads and IO* mengupas *monad* (`Maybe`, `Either`, list), keluarga *Functor–Applicative–Monad*, `IO`, `do`-notation, Cabal, serta pendekatan *Functional Core, Imperative Shell*.

Tiga konsep yang menonjol dari alur kursus ini mudah dipahami sebagai satu kesatuan. Pertama, *Algebraic Data Types* dan *pattern matching*, yang membantu merancang tipe data sesuai kasus nyata (entah berupa pilihan nilai atau gabungan beberapa field) lalu membongkarnya secara aman. Kedua, *typeclasses*, yakni mekanisme untuk mendefinisikan perilaku bersama—seperti membandingkan kesamaan dengan `Eq` atau urutan dengan `Ord`—agar bisa dipakai di banyak tipe berbeda (*ad-hoc polymorphism*). Ketiga, *monad* dan `IO`: *monad* menyatukan cara merangkai perhitungan yang membawa konteks khusus (seperti nilai opsional `Maybe`), sedangkan `IO` menjaga agar urusan input/output terpisah dari logika program yang murni.

Untuk mempelajarinya, mulailah dengan menyiapkan *toolchain* Haskell mengikuti panduan instalasi di repositori, lalu tonton keempat video kuliah secara berurutan sambil membuka slide pendukungnya. Kerjakan latihan praktis di tiap pertemuan agar materi tidak berhenti di teori saja. Karena tidak ada lagi sesi *review* dari penulis kursus, peserta bisa memanfaatkan GHCi dan Hoogle untuk bereksperimen atau bertanya di komunitas Haskell. Setelah selesai empat kuliah, bagian *What's next?* di README repositori juga menyediakan daftar sumber lanjutan untuk naik ke tahap berikutnya.

## Attribute

- **Jenis**: Rencana kursus (*course plan*)
- **Level**: Pemula total
- **Format**: Repositori GitHub (video YouTube, slide, latihan)
- **Bahasa**: Inggris
- **Lisensi**: MPL-2.0
- **Tahun**: 2022

## Example

Lima contoh kode Haskell yang sejalan dengan topik dasar sampai tipe data di kursus ini.

### code snipet 1: Record

Mendefinisikan tipe data dengan nama field yang jelas.

```haskell
data Buku = Buku
  { judul :: String
  , tahun :: Int
  } deriving (Show, Eq)

main :: IO ()
main = do
  let b = Buku { judul = "Haskell Dasar", tahun = 2022 }
  print b
  putStrLn (judul b)
```

### code snipet 2: Tipe enumerasi

Dengan `deriving`, tipe bisa langsung didaftar dan dibandingkan.

```haskell
data Hari = Senin | Selasa | Rabu
  deriving (Show, Eq, Ord, Enum, Bounded)

main :: IO ()
main = do
  print [minBound .. maxBound :: Hari]   -- [Senin,Selasa,Rabu]
  print (Senin < Rabu)                   -- True
```

### code snipet 3: Pattern matching pada list

Mengambil elemen pertama list dengan aman memakai `Maybe`.

```haskell
kepala :: [a] -> Maybe a
kepala []    = Nothing
kepala (x:_) = Just x

main :: IO ()
main = do
  print (kepala [3, 2, 1])        -- Just 3
  print (kepala ([] :: [Int]))    -- Nothing
```

### code snipet 4: List comprehension

Membentuk list baru dari list yang sudah ada dengan syarat tertentu.

```haskell
main :: IO ()
main = print [x * x | x <- [1..10], odd x]   -- [1,9,25,49,81]
```

### code snipet 5: case pada Maybe

Menangani dua kemungkinan nilai: kosong (`Nothing`) atau ada isinya (`Just`).

```haskell
sapa :: Maybe String -> String
sapa m = case m of
  Nothing -> "Halo, tamu!"
  Just n  -> "Halo, " ++ n ++ "!"

main :: IO ()
main = mapM_ (putStrLn . sapa) [Just "Dina", Nothing]
```

## Security and Privacy

Isinya berupa materi belajar terbuka. Kalau ingin menjalankan kode dari repositori, biasakan cek dulu isi file dan patuhi ketentuan lisensi MPL-2.0 sebelum dipakai ulang.

## Technical Summary

- Terdiri dari 4 sesi: *Fundamentals*, *Data types*, *Typeclasses*, serta *Monads and IO*.
- Menyediakan panduan alat standar Haskell (GHC, GHCi, ghcup, Cabal, HLS).
- Cocok dipakai sebagai alur belajar mandiri dari nol sampai menulis program kecil.

## Spesifications
- Alat: GHC, Cabal atau Stack, Git
- Sumber: repositori GitHub

## Compability

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup (menyediakan GHC, Cabal, Stack) |
| Git | Bisa dibuka lewat browser atau di-clone dengan Git |

## Reference

Daftar referensi memakai gaya sitasi APA.

- Haskell Beginners 2022. (2022). *course-plan* [Repository]. GitHub. https://github.com/haskell-beginners-2022/course-plan

