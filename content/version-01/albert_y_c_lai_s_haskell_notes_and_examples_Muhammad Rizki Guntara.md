---
date: 2026-12-28 10:12:36 +0700
title: Albert Y.C. Lai's Haskell Notes and Examples
group: Online Resources
sorts: 2
terms: haskell
owner: Muhammad Rizki Guntara
description: Kumpulan catatan dan contoh kode Haskell karya Albert Y.C. Lai yang lugas dan langsung ke inti masalah.
---

## General

*Albert Y.C. Lai's Haskell Notes and Examples* adalah sebuah kumpulan catatan pribadi dan contoh kode Haskell yang ditulis oleh Albert Y.C. Lai, beliau adalah pendiri atau pencetus yang aktif di komunitas Haskell. dikemas dengan format buku teks yang panjang, halaman ini lebih menyerupai buku saku referensi berisi topik-topik spesifik yang sering melahirkan pertanyaan saat seorang individu baru mencoba menulis program Haskell.

Isinya terdiri dari beragam bahasan teknis, mulai dari hal dasar seperti *list*, rekursi, dan *type signature*, hingga persoalan yangsering bikin bingung di dunia nyata seperti perilaku *lazy evaluation*, penanganan I/O, *concurrency*, serta jebakan umum pada *strictness* dan *space leak*. Setiap catatan biasanya langsung dibuka dengan potongan kode pendek yang bisa langsung diuji di GHCi, lalu diikuti penjelasan singkat tentang mengapa kode tersebut berperilaku demikian.

Gaya penyampaiannya yang langsung ke pokok persoalan membuat catatan ini paling tepat dibaca ketika orang yang belajar haskell sudah mengenal sintaks dasar Haskell namun butuh penjelasan lebih dalam mengenai suatu perilaku tertentu di GHC atau pustaka standar. individu tidak harus mengurutkannya dari atas ke bawah, melainkan cukup memilih topik yang sedang dihadapi saat mengerjakan latihan atau proyek kecil.

## Attribute

- **Penulis**: Albert Y.C. Lai
- **Jenis**: Kumpulan catatan dan contoh kode
- **Level**: Pemula menuju menengah
- **Format**: Online (halaman web statis)
- **Bahasa**: Inggris
- **Biaya**: Gratis

## Example

Lima contoh kode singkat bergaya catatan teknis yang mencerminkan topik umum di sumber ini.

### code snippet 1: foldl' untuk menghindari penumpukan thunk

Menggunakan versi *strict* `foldl'` dari `Data.List` agar perhitungan jumlah list besar tidak membebani memori.

```haskell
import Data.List (foldl')

jumlahStrict :: [Int] -> Int
jumlahStrict = foldl' (+) 0

main :: IO ()
main = print (jumlahStrict [1..100000])
```

### code snippet 2: Perbedaan evaluasi lazy dengan take

Mengambil lima elemen pertama dari list tak hingga tanpa mengevaluasi seluruh isinya.

```haskell
genapTakHingga :: [Int]
genapTakHingga = [2, 4 ..]

main :: IO ()
main = print (take 5 genapTakHingga)   -- [2,4,6,8,10]
```

### code snippet 3: Membaca file secara sederhana

Menghitung jumlah baris pada teks menggunakan `lines`.

```haskell
hitungBaris :: String -> Int
hitungBaris isi = length (lines isi)

main :: IO ()
main = do
  let contoh = "baris satu\nbaris dua\nbaris tiga"
  print (hitungBaris contoh)   -- 3
```

### code snippet 4: Menggunakan seq untuk memaksa evaluasi

Memastikan sebuah nilai sudah dievaluasi sebelum dikembalikan.

```haskell
paksaEvaluasi :: Int -> Int -> Int
paksaEvaluasi x y = x `seq` (x + y)

main :: IO ()
main = print (paksaEvaluasi (2 + 3) 4)   -- 9
```

### code snippet 5: Pola pattern matching pada Either

Membedakan hasil sukses dan pesan kesalahan secara eksplisit.

```haskell
prosesHasil :: Either String Int -> String
prosesHasil (Left err) = "Gagal: " ++ err
prosesHasil (Right n)  = "Hasil: " ++ show n

main :: IO ()
main = do
  putStrLn (prosesHasil (Right 42))
  putStrLn (prosesHasil (Left "format tidak valid"))
```

## Security and Privacy

Catatan ini hanya memuat contoh kode dan konsep bahasa tanpa mengumpulkan data pengguna. Karena sebagian contoh ditulis sejak beberapa tahun lalu, biasakan membaca kode dan mengujinya secara lokal di GHC versi terbaru.

## Technical Summary

- Menyajikan catatan ringkas dan contoh kode langsung untuk berbagai kasus Haskell.
- Menyoroti hal praktis seperti evaluasi *lazy* vs *strict*, manipulasi *list*, dan I/O.
- Cocok dipakai sebagai bahan rujukan cepat ketika menemui perilaku kode yang membingungkan.

## Specifications

- Akses: browser web
- Praktik lokal: GHC atau GHCi

## Compatibility

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru (beberapa catatan lama mungkin memakai `Prelude` terdahulu) |
| Sistem operasi | Windows, macOS, Linux |
| Pustaka tambahan | Mayoritas cukup memakai `base` |

## Reference

- https://www.haskell.org/documentation/