---
date: 2026-12-28 09:31:28 +0700
title: Bob Ippolito's Getting Started with Haskell
group: Online Resources
sorts: 1
terms: haskell
owner: Muhammad Rizki Guntara
description: Panduan praktis untuk pemula yang sudah terbiasa dengan bahasa lain agar cepat mulai menulis proyek Haskell.
---

## General

*Bob Ippolito's Getting Started with Haskell* adalah panduan pengantar ringkas yang ditulis oleh Bob Ippolito, seorang *software engineer* yang dikenal aktif di berbagai komunitas pemrograman. Alih-alih membahas teori pemrograman fungsional atau sejarah Haskell secara panjang lebar, tulisan ini dirancang khusus untuk membuat programmer yang sudah terbiasa dengan bahasa lain (seperti Python, JavaScript, atau Erlang) agar bisa segera menyiapkan lingkungan kerja dan memahami alur dasar pengembangan proyek Haskell.

Di dalam panduan ini, materi disusun langsung pada kebutuhan praktis sehari-hari. Pembaca diajak mengenal alat utama yang digunakan dalam ekosistem Haskell, mulai dari pemasangan kompiler GHC dan *build tool* (seperti Stack atau Cabal), cara menggunakan REPL interaktif `GHCi` untuk mencoba ekspresi secara cepat, hingga bagaimana mengelola dependensi pustaka. Selain urusan *tooling*, panduan ini juga merangkum cara membaca *type signature*, memahami perbedaan antara kode murni (*pure*) dan aksi `IO`, serta memanfaatkan sumber pencarian dokumentasi seperti Hoogle dan Hackage.

Ada prinsip-prinsip penting yang ditekankan supaya pemula tidak cepat kewalahan saat baru belajar Haskell. Pertama, fokus pada pemahaman tipe data dasar dan pesan error kompiler sejak awal, karena kompiler GHC sangat membantu memandu perbaikan kode bila kita terbiasa membaca *type signature*. Kedua, manfaatkan REPL `GHCi` untuk bereksperimen dengan potongan kode kecil sebelum memasukkannya ke dalam file proyek. Ketiga, jangan langsung terjun ke konsep abstrak tingkat lanjut seperti *monad transformers* atau teori kategori—cukup paham dulu alur menulis fungsi, bekerja dengan *list*, serta menangani nilai opsional dengan `Maybe`.

## Attribute

- **Penulis**: Bob Ippolito
- **Jenis**: Artikel / panduan pengantar online
- **Level**: Pemula (diutamakan bagi yang sudah kenal bahasa pemrograman lain)
- **Format**: Online (artikel web)
- **Bahasa**: Inggris
- **Biaya**: Gratis

## Example

Lima contoh kode Haskell sederhana yang sesuai dengan langkah awal di panduan ini.

### code snippet 1: Menjalankan fungsi di GHCi

Mendefinisikan fungsi penjumlahan dan sapaan sederhana untuk langsung diuji di GHCi.

```haskell
sapa :: String -> String
sapa nama = "Halo, " ++ nama ++ "! Selamat belajar Haskell."

main :: IO ()
main = putStrLn (sapa "Rizki")
```

### code snippet 2: Menggunakan tipe data Maybe untuk keamanan

Menangani kasus pembagian dengan nol secara aman tanpa membuat program *crash*.

```haskell
bagiAman :: Double -> Double -> Maybe Double
bagiAman _ 0 = Nothing
bagiAman a b = Just (a / b)

main :: IO ()
main = do
  print (bagiAman 10 2)   -- Just 5.0
  print (bagiAman 10 0)   -- Nothing
```

### code snippet 3: Mengolah list dengan map dan filter

Mengambil angka genap dari sebuah daftar lalu mengalikan setiap angkanya dengan dua.

```haskell
main :: IO ()
main = do
  let angka = [1..10] :: [Int]
  let hasil = map (* 2) (filter even angka)
  print hasil   -- [4,8,12,16,20]
```

### code snippet 4: Menggunakan record syntax

Membuat struktur data sederhana untuk menyimpan informasi pengguna.

```haskell
data Pengguna = Pengguna
  { namaPengguna :: String
  , umur         :: Int
  } deriving (Show, Eq)

main :: IO ()
main = do
  let user = Pengguna { namaPengguna = "Rizki", umur = 20 }
  putStrLn (namaPengguna user)
  print user
```

### code snippet 5: Memisahkan logika murni dari IO

Menghitung total nilai di fungsi murni, lalu mencetak hasilnya di blok `main`.

```haskell
totalNilai :: [Int] -> Int
totalNilai = sum

main :: IO ()
main = do
  let daftarNilai = [80, 85, 90, 95]
  putStrLn ("Total nilai: " ++ show (totalNilai daftarNilai))
```

## Security and Privacy

Panduan ini berisi materi belajar dan petunjuk penyiapan lingkungan pengembangan lokal. Saat memasang *toolchain* atau pustaka Haskell dari internet, pastikan selalu menggunakan sumber resmi seperti GHCup, Hackage, atau Stackage.

## Technical Summary

- Membantu programmer dari bahasa lain beradaptasi cepat dengan ekosistem dan *tooling* Haskell.
- Menekankan alur kerja praktis: instalasi, eksperimen di GHCi, membaca *type signature*, dan pemanfaatan Hoogle/Hackage.
- Mendorong pembelajaran bertahap dari fungsi murni dan tipe data dasar sebelum masuk ke topik abstrak.

## Specifications

- Kompiler/interpreter: GHC dan GHCi
- *Build tool*: Cabal atau Stack
- Editor teks: bebas (disarankan mendukung LSP/HLS, misalnya VS Code)

## Compatibility

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup (menyediakan GHC, Cabal, Stack, dan HLS) |
| Sumber belajar | Dapat dibuka lewat browser tanpa instalasi |

## Reference
- Haskell.org. (n.d.). *Documentation*. https://www.haskell.org/documentation/