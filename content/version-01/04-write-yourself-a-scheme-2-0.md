---
date: 2026-12-26T22:20:00+07:00
title: "Write Yourself a Scheme 2.0"
group: "Tutorial"
sorts: 4
terms: "haskell"
owner: Egiandra Putra Setiawan
description: "A newer tutorial about building a Scheme interpreter with Haskell."
---

## General

Write Yourself a Scheme 2.0 adalah tutorial berbasis proyek karya Adam Wespiser yang terbit pada 28 November 2016. Di halaman sumbernya sendiri, judul yang tertulis adalah *Write You A Scheme, Version 2*. Materi ini melanjutkan gagasan belajar Haskell lewat pembuatan interpreter bahasa Scheme, tapi dikemas ulang agar lebih dekat dengan praktik Haskell yang lebih modern. Karena langsung masuk ke arsitektur interpreter dan *monad transformers*, tutorial ini lebih cocok untuk pembaca tingkat menengah yang sudah paham dasar Haskell sebelumnya.

Topik yang dibahas tersusun runtut dari awal sampai akhir proyek. Dimulai dari *Overview* dan *Introduction* (sintaks dan semantik Scheme serta gambarannya di Haskell), lalu berlanjut ke *Parsing*, *Evaluation*, *Error Checking and Exceptions*, dan *The Primitive Environment*. Sesudah bagian inti itu, pembaca membangun *Read Eval Print Loop* (REPL), menambahkan *Input/Output* file untuk membaca maupun menulis program Scheme, menyusun *Standard Library* dari fungsi-fungsi primitif, memeriksa kebenaran sintaks dan semantik lewat *Test*, lalu menutupnya di bagian *Conclusion*.

Ada tiga konsep penting yang jadi tulang punggung proyek ini. Pertama, *parsing* ke *abstract syntax tree* (AST), yaitu mengubah teks perintah Scheme menjadi struktur pohon data di Haskell agar mudah dievaluasi. Kedua, evaluasi AST memakai *monad transformers*, sehingga berbagai kebutuhan seperti lingkungan variabel dan penanganan error bisa digabungkan dalam satu alur kerja yang rapi. Ketiga, *primitive environment* dan REPL: fungsi bawaan Scheme dimuat lebih dulu ke lingkungan awal, lalu REPL dipakai untuk membaca perintah, mengevaluasinya, dan mencetak hasilnya berulang-ulang saat pengujian.

Untuk mempelajarinya, ikuti babnya secara berurutan dari *Overview* sampai *Test* supaya potongan kode di tiap tahap nyambung satu sama lain. Halaman sumbernya juga menyediakan tautan ke repositori GitHub (*Fork me on github*) yang bisa dipakai untuk melihat struktur kode lengkapnya. Saat mempraktikkannya sendiri di komputer, gunakan GHC dan pustaka `containers` (seperti `Data.Map`), lalu manfaatkan REPL dan tahap *Test* untuk memastikan setiap fitur Scheme yang dibuat berjalan sesuai harapan.

## Attribute

- **Penulis**: Adam Wespiser
- **Jenis**: Tutorial berbasis proyek (versi pembaruan)
- **Level**: Menengah (sebaiknya paham dasar Haskell dulu)
- **Format**: Online (blog Wespiser) dan tautan repositori GitHub
- **Bahasa**: Inggris
- **Tanggal terbit**: 28 November 2016
- **Hubungan**: Pembaruan dari gagasan Write Yourself a Scheme in 48 Hours

## Example

Lima contoh kode Haskell yang relevan dengan proyek interpreter di tutorial ini.

### code snipet 1: Lingkungan variabel dengan Data.Map

Menyimpan pasangan nama variabel dan nilainya menggunakan `Map`.

```haskell
import qualified Data.Map as Map

type Env = Map.Map String Integer

main :: IO ()
main = do
  let env = Map.fromList [("x", 10), ("y", 5)] :: Env
  print (Map.lookup "x" env)   -- Just 10
  print (Map.lookup "z" env)   -- Nothing
```

### code snipet 2: Tabel operator primitif

Mencari fungsi operasi berdasarkan nama operator dalam bentuk string.

```haskell
primitif :: [(String, Integer -> Integer -> Integer)]
primitif = [("+", (+)), ("-", (-)), ("*", (*))]

terapkan :: String -> Integer -> Integer -> Maybe Integer
terapkan op a b = fmap (\f -> f a b) (lookup op primitif)

main :: IO ()
main = do
  print (terapkan "+" 3 4)   -- Just 7
  print (terapkan "^" 3 4)   -- Nothing
```

### code snipet 3: Instance Show buatan sendiri

Mengatur cara tampilan nilai saat dicetak ke layar.

```haskell
data Nilai = Angka Integer | Teks String

instance Show Nilai where
  show (Angka n) = show n
  show (Teks s)  = "\"" ++ s ++ "\""

main :: IO ()
main = print [Angka 1, Teks "dua"]   -- [1,"dua"]
```

### code snipet 4: mapM dengan Either

Mengubah daftar teks menjadi angka, lalu berhenti pada kesalahan pertama yang ditemukan.

```haskell
angka :: String -> Either String Int
angka s = case reads s of
  [(n, "")] -> Right n
  _         -> Left ("Bukan angka: " ++ s)

main :: IO ()
main = do
  print (mapM angka ["1", "2", "3"])      -- Right [1,2,3]
  print (mapM angka ["1", "dua", "3"])    -- Left "Bukan angka: dua"
```

### code snipet 5: Operator dengan banyak argumen

Meniru ekspresi seperti `(+ 1 2 3 4)` di Scheme memakai `foldl`.

```haskell
tambah :: [Integer] -> Integer
tambah = foldl (+) 0

main :: IO ()
main = print (tambah [1, 2, 3, 4])   -- 10
```

## Security and Privacy

Sama seperti proyek interpreter lain, masukan dari pengguna harus dianggap belum tentu aman. Tangani kesalahan dengan `Either` dan hindari fungsi parsial yang bisa membuat program berhenti tiba-tiba.

## Technical Summary

- Membahas alur pembuatan interpreter Scheme: parsing ke *abstract syntax tree*, evaluasi dengan *monad transformers*, error handling, *primitive environment*, REPL, I/O file, pustaka standar, dan pengujian.
- Memakai struktur data seperti `Data.Map` untuk menyimpan lingkungan variabel.
- Memisahkan bagian parser, evaluator, dan tabel fungsi primitif agar rapi.

## Spesifications
- Kompiler: GHC
- Pustaka: containers (disertakan bersama GHC)

## Compability

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup (menyediakan GHC, Cabal, Stack) |
| Versi GHC | Lebih dekat ke praktik dan alat build modern dibanding versi 48 jam, meski tutorial aslinya ditulis pada 2016 |

## Reference

Daftar referensi memakai gaya sitasi APA.

- Wespiser, A. (2016, November 28). *Write you a Scheme, version 2*. https://wespiser.com/writings/wyas/home.html

