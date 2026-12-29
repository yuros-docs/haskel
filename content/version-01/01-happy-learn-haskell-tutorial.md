---
date: 2026-12-26T22:20:00+07:00
title: "Happy Learn Haskell Tutorial"
group: "Tutorial"
sorts: 1
terms: "haskell"
owner: Egiandra Putra Setiawan
description: "A Haskell tutorial with pictures for new learners, with small steps, examples, and exercises."
---

## General

Happy Learn Haskell Tutorial adalah tutorial Haskell bergambar yang ditulis dan digambar oleh GetContented. Materi ini memang dibuat untuk pemula total yang baru pertama kali belajar Haskell dan belum terbiasa dengan pemrograman fungsional. Alih-alih langsung menyodorkan teori berat, penulisnya memakai metode bertahap dengan bantuan kartun lucu dan contoh program sehari-hari supaya proses belajar tetap ringan. Versi webnya bisa dibaca gratis, sementara edisi berbayarnya tersedia di Leanpub. Volume 1 sudah lengkap untuk membawa pembaca dari nol sampai bisa menulis program dasar kecil, sedangkan Volume 2 masih dalam tahap beta.

Topik yang dibahas di Volume 1 dimulai dari hal paling mendasar seperti ekspresi, definisi fungsi, tipe dan *type signature*, serta pemisahan `IO` dari fungsi murni. Setelah itu, pembaca diajak mengenal fungsi lambda, *currying*, *typeclass* dasar (`Num`, `Show`, `Eq`, `Ord`), percabangan (`if`, `case`, *guards*, dan *pattern matching*), operasi *list*, rekursi, `map`, *folding*, *tuple*, serta tipe data dengan *record syntax* dan `Maybe`. Di bagian akhir Volume 1, materi masuk ke blok `do`, input/output sederhana, panduan instalasi, dan tanya jawab umum. Untuk Volume 2 (beta), materinya bergeser ke latihan program mini seperti lempar dadu (`Random`, `Monad`), tebak angka (`Text`, `Either`, `Monoid`), permainan gunting-batu-kertas, baca/tulis file, argumen baris perintah, sampai sandi substitusi.

Ada beberapa konsep inti yang cukup menonjol di tutorial ini. Pertama, pembedaan antara fungsi murni dan `IO`: fungsi murni hanya fokus mengolah masukan menjadi keluaran, sedangkan urusan membaca input atau mencetak teks ke layar diletakkan di bagian `IO`. Kedua, pengolahan *list* dengan `map`, *folding*, dan rekursi sebagai cara utama memproses banyak data tanpa gaya perulangan seperti di bahasa imperatif. Ketiga, pengenalan *sum types* dan *product types* bersama `Maybe`, yang membantu merancang bentuk data sesuai masalah dan menangani nilai yang mungkin kosong dengan aman.

Di bab pembuka, penulis menjelaskan bahwa cara belajar yang dipakai terbagi menjadi dua tahap bertingkat. Pada tahap awal, pembaca disarankan membaca contoh program, memahaminya, lalu mengetik ulang kodenya sendiri sebelum mencoba memodifikasi bagian kecilnya untuk melihat perubahan hasil. Setelah mulai akrab dengan pola kode, tahap berikutnya mengajak pembaca berlatih merancang solusi dari masalah menuju kode lewat latihan bawaan di tiap bab. Penulisnya sengaja menekankan langkah kecil dan tidak terburu-buru agar motivasi belajar tidak cepat turun.

## Attribute

- **Penulis**: GetContented
- **Level**: Pemula (dasar)
- **Format**: Online (gratis) dan edisi Leanpub (PDF/ebook)
- **Bahasa**: Inggris
- **Lisensi**: CC BY-NC-SA 3.0 Unported (Attribution-NonCommercial-ShareAlike)

## Example

Lima contoh kode Haskell yang masih sejalan dengan materi dasar di tutorial ini.

### code snipet 1: Hello World

Contoh paling awal di Haskell, hanya menampilkan satu baris teks ke layar.

```haskell
main :: IO ()
main = putStrLn "Halo, saya belajar Haskell!"
```

### code snipet 2: Fungsi sederhana

Membuat fungsi sendiri dengan tipe `Int -> Int` untuk menghitung luas persegi.

```haskell
luasPersegi :: Int -> Int
luasPersegi sisi = sisi * sisi

main :: IO ()
main = print (luasPersegi 7)   -- 49
```

### code snipet 3: Kondisi if-then-else

Menentukan hasil berdasarkan batas nilai tertentu.

```haskell
kategori :: Int -> String
kategori nilai = if nilai >= 75 then "Lulus" else "Belum lulus"

main :: IO ()
main = putStrLn (kategori 80)   -- Lulus
```

### code snipet 4: Guards

Menulis beberapa cabang syarat sekaligus menggunakan tanda `|`.

```haskell
grade :: Int -> Char
grade n
  | n >= 85   = 'A'
  | n >= 70   = 'B'
  | n >= 55   = 'C'
  | otherwise = 'D'

main :: IO ()
main = print (map grade [90, 72, 60, 30])   -- "ABCD"
```

### code snipet 5: String dan list

Di Haskell, `String` itu sebenarnya list karakter. Karena itu, fungsi list bisa langsung dipakai.

```haskell
main :: IO ()
main = do
  let kata = "haskell"
  putStrLn (reverse kata)   -- lleksah
  print (length kata)       -- 7
  print (take 3 kata)       -- "has"
```

## Security and Privacy

Tutorial ini isinya materi belajar, bukan aplikasi yang mengolah data pribadi. Semua contoh kode dijalankan lokal di perangkat sendiri. Kalau mau membagikan ulang materinya, perhatikan lisensi CC BY-NC-SA 3.0: sumbernya wajib disebut, turunannya memakai lisensi serupa, dan tidak boleh untuk tujuan komersial.

## Technical Summary

- Mengenalkan dasar Haskell secara bertahap: ekspresi, tipe, fungsi, `IO`, kondisi, list, rekursi, dan tipe data sederhana.
- Menggabungkan ilustrasi, contoh program nyata, dan latihan supaya materi tidak hanya jadi teori.
- Volume 1 diarahkan untuk membangun kemampuan membaca dan menulis program Haskell sederhana.

## Spesifications
- Kompiler/interpreter: GHC atau GHCi
- Editor teks bebas (misalnya VS Code)

## Compability

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup (menyediakan GHC, Cabal, Stack) |
| Materi lanjutan | Berlanjut ke Volume 2 (beta) dari penulis yang sama |

## Reference

Daftar referensi memakai gaya sitasi APA.

- GetContented. (n.d.). *Happy Learn Haskell Tutorial*. https://www.happylearnhaskelltutorial.com/

