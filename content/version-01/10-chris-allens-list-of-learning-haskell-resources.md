---
date: 2026-12-26T22:20:00+07:00
title: "Chris Allen's List of Learning Haskell Resources"
group: "Online Resources"
sorts: 10
terms: "haskell"
owner: Egiandra Putra Setiawan
description: "A list of selected Haskell learning resources by Chris Allen on GitHub."
---

## General

Chris Allen's List of Learning Haskell Resources adalah repositori GitHub bernama `learnhaskell` yang disusun oleh Chris Allen, salah satu penulis buku *Haskell Book*. Isinya berupa rekomendasi jalur belajar Haskell untuk pemula, berdasarkan pengalamannya membantu banyak orang belajar. Tujuannya sederhana: memudahkan pemula memilih materi yang tepat tanpa bingung di antara banyaknya tutorial di internet. Repositori ini berlisensi `CC0-1.0`, sehingga bebas dimanfaatkan dan disebarluaskan.

Cakupan filenya di GitHub tidak cuma daftar tautan di `README.md`. Ada juga file panduan terpisah untuk kebutuhan tertentu, seperti `install.md` (instalasi), `libraries.md` (daftar pustaka), `tools.md` (alat bantu), `code_to_learn_from.md` (contoh kode yang bisa dipelajari), `specific_topics.md` (topik khusus), `rts.md`, `dialogues.md`, `write_haskell_as_fast_as_c.md`, serta `tony_parametricity.pdf`. Selain versi bahasa Inggris, tersedia pula banyak terjemahan bahasa lain—termasuk `guide-id.md` dalam Bahasa Indonesia—beserta tautan kanal komunitas seperti IRC `#haskell-beginners` di Libera Chat dan milis Haskell.

Karena sifatnya daftar kurasi dan bukan buku teks yang menguraikan sintaks dari nol, ada beberapa prinsip utama yang menonjol dari repositori ini. Pertama, *kurasi bertahap*: materi dipisah per kebutuhan (dasar, alat, pustaka, dan topik khusus) agar pembaca fokus pada satu langkah saja. Kedua, *instalasi praktis*: pada panduan utamanya, Chris Allen mengarahkan pemula memasang GHC dan membangun proyek memakai Stack agar proses persiapan tidak berlarut-larut. Ketiga, *dukungan komunitas pemula*: kanal `#haskell-beginners` di Libera Chat (dengan pedoman perilaku di `coc.md`) memang disediakan khusus bagi yang sedang belajar maupun mengajar Haskell.

Cara mempelajarinya cukup santai. Mulailah dengan membuka versi bahasa yang paling nyaman—misalnya `guide-id.md` kalau ingin Bahasa Indonesia atau `README.md` untuk versi Inggris terbaru—lalu ikuti urutan instalasi dan sumber belajar yang direkomendasikan di sana. Di halaman depannya ada pesan penting agar pembaca tidak terlalu pusing jika ada materi yang belum langsung dipahami: cukup terus melangkah dan biasakan praktik. Karena sebagian file di repositori ini sudah berusia cukup lama, biasakan juga mengecek apakah tautan luar yang kamu buka masih aktif atau sudah berpindah alamat.

## Attribute

- **Penyusun**: Chris Allen
- **Jenis**: Daftar sumber belajar (kurasi)
- **Level**: Pemula
- **Format**: Repositori GitHub
- **Bahasa**: Inggris (tersedia terjemahan ke banyak bahasa, termasuk Bahasa Indonesia)
- **Lisensi**: CC0-1.0

## Example

Lima contoh latihan dasar Haskell yang cocok untuk menguji pemahaman awal.

### code snipet 1: FizzBuzz

Latihan klasik untuk melatih penggunaan guard dan `mapM_`.

```haskell
fizzBuzz :: Int -> String
fizzBuzz n
  | n `mod` 15 == 0 = "FizzBuzz"
  | n `mod` 3  == 0 = "Fizz"
  | n `mod` 5  == 0 = "Buzz"
  | otherwise       = show n

main :: IO ()
main = mapM_ (putStrLn . fizzBuzz) [1..15]
```

### code snipet 2: FPB dengan algoritma Euclid

Mencari faktor persekutuan terbesar memakai rekursi.

```haskell
fpb :: Int -> Int -> Int
fpb a 0 = a
fpb a b = fpb b (a `mod` b)

main :: IO ()
main = print (fpb 48 18)   -- 6
```

### code snipet 3: Menghitung huruf vokal

Menghitung jumlah huruf vokal pada sebuah kata dengan `filter` dan `elem`.

```haskell
vokal :: String -> Int
vokal = length . filter (`elem` "aiueo")

main :: IO ()
main = print (vokal "pemrograman")   -- 4
```

### code snipet 4: Faktorial dengan product

Menghitung faktorial secara singkat memakai fungsi bawaan `product`.

```haskell
main :: IO ()
main = print (product [1..10 :: Integer])   -- 3628800
```

### code snipet 5: Bilangan Fibonacci

Membentuk deret Fibonacci tak hingga yang dievaluasi hanya saat dibutuhkan.

```haskell
fib :: Int -> Integer
fib n = fibs !! n
  where
    fibs = 0 : 1 : zipWith (+) fibs (tail fibs)

main :: IO ()
main = print (fib 20)   -- 6765
```

## Security and Privacy

Karena daftar ini berisi banyak tautan ke situs luar, selalu periksa kembali reputasi situs, lisensi, dan apakah tautannya masih relevan sebelum dijadikan bahan rujukan.

## Technical Summary

- Merangkum jalur belajar pilihan untuk pemula dari repositori komunitas.
- Menyertakan terjemahan lintas bahasa (termasuk Bahasa Indonesia) serta file panduan tambahan di repositori.
- Berlisensi CC0-1.0 sehingga bebas dipakai ulang.

## Spesifications
- Sumber: repositori GitHub
- Praktik: GHC atau GHCi

## Compability

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup (menyediakan GHC, Cabal, Stack) |
| Tautan | Beberapa tautan luar mungkin sudah berubah atau tidak aktif seiring waktu |

## Reference

Daftar referensi memakai gaya sitasi APA.

- Allen, C. (n.d.). *learnhaskell: Learn Haskell* [Repository]. GitHub. https://github.com/bitemyapp/learnhaskell

