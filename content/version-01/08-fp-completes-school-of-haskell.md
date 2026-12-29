---
date: 2026-12-26T22:20:00+07:00
title: "FP Complete's School of Haskell"
group: "Online Resources"
sorts: 8
terms: "haskell"
owner: Egiandra Putra Setiawan
description: "A website with Haskell tutorials and articles from FP Complete."
---

## General

School of Haskell adalah situs kumpulan artikel dan tutorial Haskell yang dikelola oleh FP Complete. Platform ini ditujukan untuk pembelajar dari berbagai tingkat, mulai dari pemula yang baru mulai sampai programmer Haskell tingkat lanjut. Halaman utamanya menampilkan pemberitahuan penting bahwa sejak Maret 2020, School of Haskell telah diubah ke mode baca saja (*read-only*). Artinya, materi lama tetap bisa dibaca sebagai arsip, tapi situs ini sudah tidak menerima konten baru atau interaksi seperti sebelumnya.

Berdasarkan kategori yang tampil di halaman depannya, topik di situs ini dibagi ke empat kelompok. Pertama, *Starting with Haskell* yang berisi tutorial pengantar Haskell sekaligus cara menggunakan platformnya. Kedua, *Writing tutorials* yang dulu dipakai untuk belajar, bereksperimen, dan mengikuti perkembangan terbaru lewat tulisan. Ketiga, *Advanced Haskell* yang menghimpun artikel dan tutorial untuk programmer Haskell berpengalaman. Keempat, *To infinity and beyond* yang berisi topik hangat, pilihan mingguan, pemenang kompetisi, dan bacaan menarik lain seputar Haskell.

Ada tiga hal yang perlu dipahami saat membaca arsip ini. Pertama, materinya disusun bertingkat lewat kategori, dari pengantar sampai lanjutan. Kedua, situsnya kini berupa arsip statis, jadi isinya tidak lagi bertambah. Ketiga, karena mode *read-only* berlaku sejak Maret 2020, sebagian contoh kode atau alat yang dibahas mungkin masih merujuk ke ekosistem Haskell lama.

Cara paling aman untuk mempelajarinya adalah menjadikan situs ini sebagai bacaan pelengkap, bukan satu-satunya sumber utama. Pembaca pemula bisa memulai dari kategori *Starting with Haskell*, lalu pindah ke *Advanced Haskell* atau *To infinity and beyond* sesuai kebutuhan. Karena statusnya *read-only*, setiap contoh kode sebaiknya disalin dan diuji sendiri di GHC atau GHCi lokal agar ketahuan jika ada penyesuaian yang diperlukan pada GHC versi baru.

## Attribute

- **Pengelola**: FP Complete
- **Jenis**: Arsip tutorial dan artikel online (*read-only* sejak Maret 2020)
- **Level**: Pemula sampai lanjut
- **Format**: Online
- **Bahasa**: Inggris

## Example

Lima contoh kode Haskell sederhana yang cocok sebagai latihan tambahan.

### code snipet 1: Mengubah huruf menjadi kapital

Mengubah seluruh huruf pada string menjadi huruf besar dengan `toUpper`.

```haskell
import Data.Char (toUpper)

main :: IO ()
main = putStrLn (map toUpper "belajar haskell")   -- BELAJAR HASKELL
```

### code snipet 2: Memecah kalimat menjadi kata

Menggunakan `words` untuk memisahkan string berdasarkan spasi.

```haskell
main :: IO ()
main = do
  let kalimat = "saya suka belajar haskell"
  print (words kalimat)            -- ["saya","suka","belajar","haskell"]
  print (length (words kalimat))   -- 4
```

### code snipet 3: zipWith

Menggabungkan dua list sekaligus menggunakan fungsi perkalian.

```haskell
main :: IO ()
main = print (zipWith (*) [1, 2, 3] [4, 5, 6])   -- [4,10,18]
```

### code snipet 4: Cek palindrom

Mengecek apakah sebuah kata tetap sama ketika dibalik.

```haskell
palindrom :: String -> Bool
palindrom s = s == reverse s

main :: IO ()
main = print (map palindrom ["katak", "haskell"])   -- [True,False]
```

### code snipet 5: Menghitung frekuensi huruf

Mengurutkan huruf lalu mengelompokkan huruf yang sama dengan `group`.

```haskell
import Data.List (group, sort)

main :: IO ()
main = print (map (\g -> (head g, length g)) (group (sort "mama")))
-- [('a',2),('m',2)]
```

## Security and Privacy

Karena situs ini berstatus *read-only* dan tutorialnya mungkin membahas paket atau alat lama, jangan asal memasukkan data pribadi atau menjalankan contoh tanpa diperiksa lebih dulu.

## Technical Summary

- Menyediakan artikel dan tutorial dari tingkat dasar sampai lanjut.
- Berstatus arsip baca saja sejak Maret 2020.
- Lebih pas dijadikan bacaan pelengkap daripada satu-satunya rujukan utama.

## Spesifications
- Akses: browser web
- Praktik lokal: GHC atau GHCi

## Compability

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup (menyediakan GHC, Cabal, Stack) |
| Perangkat | Bisa dibuka lewat browser di komputer atau HP |

## Reference

Daftar referensi memakai gaya sitasi APA.

- FP Complete. (n.d.). *School of Haskell*. https://www.schoolofhaskell.com/

