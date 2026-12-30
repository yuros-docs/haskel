---
date: 2026-12-26T22:20:00+07:00
title: "The Haskell Wikibook"
group: "Online Resources"
sorts: 7
terms: "haskell"
owner: Egiandra Putra Setiawan
description: "A free Haskell book on Wikibooks, from basic to advanced."
---

## General

The Haskell Wikibook adalah buku terbuka di Wikibooks yang ditulis bersama komunitas dan berstatus *featured book*. Tujuannya memperkenalkan Haskell mulai dari hal paling dasar sampai fitur tingkat lanjut, sekaligus mengenalkan pemrograman komputer secara umum. Buku ini cocok untuk pemula, tapi juga bisa dipakai programmer berpengalaman yang ingin mengenal paradigma fungsional—asal mau bersabar melepas kebiasaan dari bahasa imperatif yang cara kerjanya cukup berbeda.

Isinya dibagi menjadi tiga bagian besar. *Beginner's Track* mencakup *Haskell Basics* (instalasi, variabel dan fungsi, nilai kebenaran, tipe dasar, *list*, *tuple*, serta I/O sederhana), *Elementary Haskell* (rekursi, `map`, *folds*, *list comprehensions*, *pattern matching*, struktur kontrol, fungsi tingkat tinggi, dan GHCi), *Intermediate Haskell* (modul, indentasi, tipe data, *classes and types*, dan `Functor`), serta *Monads* (`Maybe`, *list*, `do`-notation, `IO`, `State`, *Alternative*, dan *monad transformers*). *Advanced Track* masuk ke topik seperti *Monoids*, *Applicative*, *Foldable*, *Traversable*, *Arrow*, *Zippers*, *Lenses*, *GADTs*, teori kategori, *Curry–Howard isomorphism*, sampai performa dan paralelisme—meski beberapa babnya masih belum rampung seluruhnya. Sementara *Haskell in Practice* membahas referensi pustaka (`Maybe`, `IO`, `Random`, *Arrays*, *Maps*), praktik sehari-hari (*debugging*, *testing*, Cabal, FFI), serta tugas khusus seperti GUI, basis data, XML, dan *parsing*.

Di halaman pembuka bukunya, ada tiga ciri utama Haskell yang langsung ditekankan. Pertama, sifat *pure* (murni): setiap fungsi yang diberi argumen sama akan selalu menghasilkan keluaran yang sama, sehingga kode lebih gampang dipahami. Kedua, evaluasi *lazy* (malas), artinya perhitungan hanya dijalankan ketika hasilnya benar-benar dibutuhkan. Ketiga, sistem tipe modern yang punya fitur seperti *type classes* dan *generalized algebraic data types* (GADTs), yang membantu menangkap banyak kesalahan konyol sebelum program sempat berjalan.

Untuk mempelajarinya, mulai saja dari *Beginner's Track* secara berurutan sambil mencoba latihan yang tersedia di sebagian besar babnya; kunci jawabannya bisa dicocokkan lewat bagian *Answers to exercises* di lampiran. Setelah jalur pemula selesai, pembaca bisa langsung melompat ke *Haskell in Practice* tanpa harus menyelesaikan *Advanced Track* lebih dulu, karena bagian praktik tersebut hanya mensyaratkan pemahaman dasar. Selain dibaca langsung di web, buku ini juga menyediakan versi *printable*, PDF biasa, dan PDF yang dioptimalkan untuk e-reader.

## Attribute

- **Jenis**: Buku kolaboratif online
- **Level**: Pemula sampai lanjut
- **Format**: Online (Wikibooks), tersedia versi cetak/PDF dan PDF untuk e-reader
- **Bahasa**: Inggris
- **Biaya**: Gratis
- **Lisensi**: CC BY-SA 4.0 (di halaman Wikibooks)

## Example

Lima contoh kode Haskell yang sesuai dengan materi dasar dan menengah di buku ini.

### code snipet 1: map dan filter

Menggunakan fungsi tingkat tinggi untuk menyaring lalu mengubah elemen list.

```haskell
main :: IO ()
main = print (map (*2) (filter even [1..10]))   -- [4,8,12,16,20]
```

### code snipet 2: zip

Memasangkan dua list menjadi list tuple.

```haskell
main :: IO ()
main = print (zip [1 :: Int ..] ["satu", "dua", "tiga"])
-- [(1,"satu"),(2,"dua"),(3,"tiga")]
```

### code snipet 3: Evaluasi malas (lazy)

Mengambil lima elemen pertama dari list tak hingga tanpa membuat program macet.

```haskell
main :: IO ()
main = print (take 5 (filter even [1 :: Int ..]))   -- [2,4,6,8,10]
```

### code snipet 4: Komposisi fungsi

Merangkai dua fungsi secara berurutan dengan operator `.`.

```haskell
tambahDua :: Int -> Int
tambahDua = (+2) . (*3)

main :: IO ()
main = print (tambahDua 4)   -- 14
```

### code snipet 5: Rekursi dengan IO

Membuat hitung mundur sederhana dengan aksi `IO`.

```haskell
ulang :: Int -> IO ()
ulang 0 = putStrLn "Selesai"
ulang n = do
  putStrLn ("Hitung mundur: " ++ show n)
  ulang (n - 1)

main :: IO ()
main = ulang 3
```

## Security and Privacy

Karena buku ini bisa diedit kontributor kapan saja, isi tiap halaman bisa berubah. Kalau dipakai sebagai sumber kutipan tugas kuliah, sebaiknya catat tanggal aksesnya.

## Technical Summary

- Membagi materi ke tiga bagian utama: *Beginner's Track*, *Advanced Track*, dan *Haskell in Practice*.
- Sebagian besar bab pemula dilengkapi latihan dan kunci jawaban.
- Sebagian bab tingkat lanjut masih belum lengkap seluruhnya.

## Spesifications
- Akses: browser web
- Praktik: GHCi atau GHC

## Compability

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup (menyediakan GHC, Cabal, Stack) |
| Lisensi | CC BY-SA 4.0 (kecuali dinyatakan lain di halaman) |

## Reference

Daftar referensi memakai gaya sitasi APA.

- Wikibooks contributors. (n.d.). *Haskell*. Wikibooks. https://en.wikibooks.org/wiki/Haskell

