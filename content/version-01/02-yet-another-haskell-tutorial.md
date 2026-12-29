---
date: 2026-12-26T22:20:00+07:00
title: "Yet Another Haskell Tutorial"
group: "Tutorial"
sorts: 2
terms: "haskell"
owner: Egiandra Putra Setiawan
description: "A classic and free Haskell tutorial, from basic to advanced topics."
---

## General

Yet Another Haskell Tutorial (YAHT) adalah tutorial Haskell klasik yang awalnya disusun oleh Hal Daumé III dan kini tersedia di Wikibooks. Materi ini dibuat untuk pembaca yang belum pernah belajar Haskell maupun pemrograman fungsional. Meski begitu, dokumen pembukanya menegaskan bahwa tutorial ini bukan pengantar pemrograman dari nol. Pembaca tetap diharapkan sudah akrab dengan konsep dasar pemrograman (misalnya algoritma), terbiasa memakai sistem operasi, dan bisa menggunakan editor teks.

Topik yang dibahas cukup luas dan tersusun seperti buku teks. Berdasarkan daftar bab di halaman Wikibooks, isinya dimulai dari *Preamble*, *Introduction*, dan *Getting Started*, lalu masuk ke *Language Basics*, *Type Basics*, *IO*, serta *Modules*. Setelah bagian dasar, pembaca diarahkan ke *Advanced Language*, *Advanced Types*, *Monads*, *Advanced IO*, *Recursion*, sampai *Complexity*. Penulisnya memfokuskan sebagian besar pembahasan pada standar Haskell 98, sambil memberi catatan ketika ada fitur atau ekstensi kompiler di luar standar itu.

Di bagian pembuka (*What is Haskell?*), ada tiga sifat utama Haskell yang dijelaskan secara singkat dan mudah dicerna. Pertama, *lazy evaluation* (evaluasi malas), yaitu ekspresi hanya akan dihitung ketika nilainya benar-benar dibutuhkan—berbeda dari bahasa *strict* seperti C, C++, atau Java yang umumnya mengevaluasi ekspresi lebih dulu. Kedua, *pure* (murni), artinya fungsi di Haskell tidak mengubah keadaan luar (*side effect*) seperti mencetak teks ke layar atau mengubah variabel global; urusan yang punya efek samping itu diisolasi secara aman memakai *monad*. Ketiga, *functional* (fungsional), di mana eksekusi program dipahami seperti mengevaluasi fungsi matematika, bukan deretan instruksi berurutan seperti pada bahasa imperatif.

Penulis juga memberikan gambaran yang seimbang mengenai kelebihan dan keterbatasan Haskell. Selain meminimalkan kemunculan bug umum dan menghemat waktu penulisan kode, terdapat dua catatan kekurangan utama: kecepatan eksekusi program yang cenderung lebih lambat dibandingkan bahasa seperti C, serta proses *debugging* yang terkadang lebih menantang. Namun, kekurangan kecepatan ini dapat diatasi dengan memanfaatkan *foreign-function interface* (FFI) untuk menautkan kode dari bahasa lain jika performa maksimal dibutuhkan.

Untuk mempelajarinya, pembaca paling pas mengikuti bab-babnya secara berurutan dari bagian dasar sampai lanjut. Hampir setiap bab inti di Wikibooks (mulai dari *Language Basics* sampai *Monads*) juga menyediakan tautan *Solutions*, jadi latihan bisa dikerjakan sendiri dulu sebelum dicocokkan. Penulisnya sengaja menekankan contoh praktis dan membahas jebakan umum (*common pitfalls*) agar pembaca tahu bagaimana Haskell dipakai di dunia nyata. Sebelum mulai, pastikan perangkat sudah memiliki kompiler/interpreter Haskell (di dokumen aslinya panduan instalasi berfokus pada Windows dan sistem mirip Unix) serta editor teks yang nyaman dipakai.

## Attribute

- **Penulis awal**: Hal Daumé III
- **Level**: Pemula pemrograman fungsional sampai menengah (sudah kenal dasar pemrograman umum)
- **Format**: Online (Wikibooks)
- **Bahasa**: Inggris
- **Biaya**: Gratis
- **Lisensi**: CC BY-SA 4.0 (di halaman Wikibooks)

## Example

Lima contoh kode Haskell yang sesuai dengan cakupan materi di tutorial ini.

### code snipet 1: Input dan output interaktif

Membaca teks dari pengguna dengan `getLine` lalu menampilkannya kembali.

```haskell
main :: IO ()
main = do
  putStrLn "Siapa nama Anda?"
  nama <- getLine
  putStrLn ("Halo, " ++ nama ++ "!")
```

### code snipet 2: Rekursi pada list

Menjumlahkan seluruh isi list dengan fungsi rekursif.

```haskell
jumlah :: [Int] -> Int
jumlah []     = 0
jumlah (x:xs) = x + jumlah xs

main :: IO ()
main = print (jumlah [1..10])   -- 55
```

### code snipet 3: Tipe data buatan sendiri

Membuat tipe `Bentuk` dengan dua konstruktor untuk menghitung luas.

```haskell
data Bentuk = Lingkaran Double | Persegi Double
  deriving Show

luas :: Bentuk -> Double
luas (Lingkaran r) = pi * r * r
luas (Persegi s)   = s * s

main :: IO ()
main = do
  print (luas (Persegi 4))    -- 16.0
  print (luas (Lingkaran 1))  -- 3.14159...
```

### code snipet 4: Type class

Mendefinisikan type class sederhana beserta instance untuk satu tipe data.

```haskell
class Sapa a where
  sapa :: a -> String

data Mahasiswa = Mahasiswa String

instance Sapa Mahasiswa where
  sapa (Mahasiswa n) = "Halo, mahasiswa " ++ n

main :: IO ()
main = putStrLn (sapa (Mahasiswa "Rina"))
```

### code snipet 5: Mencari data dengan Maybe

`lookup` mengembalikan `Maybe`, jadi data yang tidak ketemu bisa ditangani tanpa error.

```haskell
nilai :: [(String, Int)]
nilai = [("Ani", 80), ("Budi", 65)]

main :: IO ()
main = do
  print (lookup "Ani" nilai)    -- Just 80
  print (lookup "Cici" nilai)   -- Nothing
```

## Security and Privacy

Kalau membaca masukan lewat `getLine`, jangan langsung menganggap teksnya pasti benar. Hindari memakai fungsi yang bisa membuat program gagal mendadak, seperti `read` pada input sembarang. Lebih aman dicek dulu sebelum diproses.

## Technical Summary

- Membahas dasar bahasa, tipe, I/O, modul, tipe lanjut, monad, rekursi, sampai kompleksitas.
- Menjelaskan konsep Haskell sebagai bahasa fungsional murni yang malas (*lazy*) dan memakai monad untuk mengisolasi efek samping.
- Sebagian besar materi mengikuti standar Haskell 98, lalu menyinggung beberapa ekstensi kompiler seperlunya.

## Spesifications
- Kompiler/interpreter: GHC atau GHCi
- Standar bahasa: Haskell 98

## Compability

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup (menyediakan GHC, Cabal, Stack) |
| Standar bahasa | Haskell 98; sebagian contoh lama mungkin butuh penyesuaian di GHC baru |

## Reference

Daftar referensi memakai gaya sitasi APA.

- Daumé, H., III. (n.d.). *Yet another Haskell tutorial*. Wikibooks. https://en.wikibooks.org/wiki/Yet_Another_Haskell_Tutorial/Preamble

