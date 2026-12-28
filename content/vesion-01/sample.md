
---
date: 2026-12-28
title: "Dokumentasi Haskell – Paket 12"
group: "Paket 12"
sorts: 1
terms: programming
owner: Ni Wayan Nayaka Sanjiwani Widiana
description: An explanation of the Haskell programming language based on ten references, including five examples of its application.
---

# Dokumentasi Haskell – Paket 12

**Nama:** Ni Wayan Nayaka Sanjiwani Widiana  
**NIM:** 1251170163

## Pengertian Haskell

Haskell adalah bahasa pemrograman yang menggunakan pendekatan pemrograman fungsional. Dalam pendekatan ini, suatu permasalahan diselesaikan dengan mendefinisikan fungsi dan mengolah nilai yang diterima fungsi tersebut. Sebagai contoh, fungsi yang menerima harga dan jumlah barang dapat menghasilkan total pembayaran.

Haskell memiliki sistem tipe statis, sehingga kesesuaian tipe data dapat diperiksa sebelum program dijalankan. Haskell juga menggunakan evaluasi non-ketat (lazy evaluation), yaitu suatu ekspresi dapat ditunda evaluasinya sampai hasilnya diperlukan. Fungsi murni menghasilkan nilai berdasarkan masukannya, sedangkan kegiatan seperti membaca berkas dan menampilkan hasil ditangani melalui `IO`.

Pembahasan berikut merangkum dan menjelaskan kembali sepuluh referensi yang terdaftar dalam [Haskell Documentation](https://www.haskell.org/documentation/). Penjelasan disusun dalam bahasa Indonesia berdasarkan dokumentasi, daftar isi, contoh bab, atau deskripsi publik penulis dan penerbit. Lima program latihan merupakan contoh penerapan mandiri, bukan salinan dari buku.

## Materi Pembelajaran

### 1. Real World Haskell

**Terjemahan judul:** Haskell dalam Dunia Nyata

Materi ini membahas pemanfaatan Haskell untuk menyelesaikan persoalan praktis. Pemrograman fungsional tidak hanya dipakai untuk mempelajari teori, tetapi juga dapat digunakan untuk mengolah data, membangun skrip, dan mengembangkan aplikasi yang lebih besar.

Beberapa konsep dasar yang dapat diterapkan adalah:

- **Fungsi:** menerima masukan dan menghasilkan nilai sesuai aturan tertentu.
- **List (daftar):** menyimpan beberapa nilai dengan tipe elemen yang sama.
- **Tuple:** mengelompokkan sejumlah nilai, misalnya harga dan jumlah buku.
- **List comprehension:** membentuk daftar baru melalui operasi terhadap setiap elemen.
- **Input/output (IO):** memungkinkan program berinteraksi dengan pengguna, berkas, atau lingkungan di luar fungsi murni.

Konsep ini dapat digunakan untuk pengolahan transaksi, perhitungan inventaris, dan penyusunan laporan sederhana agar penghitungan berulang tidak perlu dikerjakan secara manual.

**Sumber:** [Real World Haskell – John Goerzen](https://www.complete.org/real-world-haskell/)

#### Penerapan 1 – Menghitung Total Belanja Buku

**Tujuan:** Menghitung harga seluruh buku berdasarkan harga satuan dan jumlah pembelian.

**Kode program:**

```haskell
totalBelanja :: [(Int, Int)] -> Int
totalBelanja barang =
  sum [harga * jumlah | (harga, jumlah) <- barang]

main :: IO ()
main = do
  let belanja = [(15000, 2), (20000, 1), (5000, 3)]
  putStrLn ("Total: Rp" ++ show (totalBelanja belanja))
```

**Hasil yang diharapkan:**

```text
Total: Rp65000
```

**Penjelasan kode:** Fungsi `totalBelanja` menerima daftar pasangan harga dan jumlah. Setiap harga dikalikan jumlah barang, kemudian `sum` menjumlahkan semua subtotal. Bagian `main` menampilkan hasil ke layar.

### 2. Learn Haskell by Building a Blog Generator

**Terjemahan judul:** Belajar Haskell dengan Membuat Generator Blog

Materi ini mengajarkan Haskell melalui proses membangun generator blog statis. Generator tersebut mengubah dokumen yang ditulis dengan bahasa markup menjadi halaman HTML yang dapat dibuka melalui browser.

Tahapan pembelajarannya meliputi:

1. Membuat fungsi untuk menyusun HTML, seperti judul dan paragraf.
2. Menentukan bentuk data yang mewakili isi dokumen.
3. Melakukan parsing, yaitu membaca dan mengubah teks sesuai aturan markup.
4. Menggabungkan hasil pengolahan dengan operasi membaca dan menulis berkas.
5. Menangani kesalahan, melakukan pengujian, dan menyiapkan dokumentasi.

Pemisahan fungsi pembentuk HTML dari operasi `IO` memungkinkan logika pengolahan teks dipahami dan diuji secara terpisah. Konsep generator blog dapat diterapkan, misalnya, untuk membuat halaman informasi perpustakaan dari konten yang telah disiapkan.

**Sumber:** [Learn Haskell by Building a Blog Generator – About this book](https://learn-haskell.blog/)

#### Penerapan 2 – Membuat Generator Blog Sederhana

**Tujuan:** Membuat halaman HTML berisi judul dan paragraf menggunakan Haskell.

**Kode program:**

```haskell
buatBlog :: String -> String -> String
buatBlog judul isi =
  "<!DOCTYPE html>\n<html>\n<head>\n" ++
  "<meta charset=\"UTF-8\">\n<title>" ++ judul ++
  "</title>\n</head>\n<body>\n<h1>" ++ judul ++
  "</h1>\n<p>" ++ isi ++ "</p>\n</body>\n</html>\n"

main :: IO ()
main = do
  let html = buatBlog "Perpustakaan Digital"
             "Selamat datang di blog perpustakaan!"
  writeFile "blog.html" html
  putStrLn "File blog.html berhasil dibuat."
  putStrLn html
```

**Hasil yang diharapkan:**

```text
File blog.html berhasil dibuat.
... (diikuti kode HTML)
```

**Penjelasan kode:** Fungsi `buatBlog` menggabungkan potongan HTML dan teks menggunakan operator `++`. Fungsi `writeFile` menghasilkan berkas `blog.html`, lalu program menampilkan HTML. Ketika dijalankan secara lokal, buka berkas tersebut di browser; halaman akan menampilkan judul Perpustakaan Digital dan paragraf sambutan. Contoh memakai teks tetap. Jika menerima masukan bebas, karakter khusus HTML perlu di-escape. Program akan menimpa berkas dengan nama yang sama jika sudah ada.

### 3. Haskell: The Craft of Functional Programming

**Terjemahan judul:** Haskell: Seni Pemrograman Fungsional

Materi ini memberikan dasar untuk merancang program dengan menggunakan fungsi, tipe data, dan penalaran terhadap hasil program. Pendekatan fungsional membantu programmer menyatakan cara memperoleh hasil tanpa harus selalu menjelaskan urutan perubahan suatu variabel.

Salah satu teknik yang penting adalah **rekursi**, yaitu teknik ketika suatu fungsi menggunakan kembali dirinya untuk menyelesaikan bagian masalah yang lebih kecil. Rekursi pada daftar memiliki kondisi dasar, misalnya daftar kosong, dan kondisi lanjutan yang memproses elemen berikutnya.

Materi ini juga menekankan pentingnya tipe fungsi, penggunaan pustaka, serta pengujian program. Tanda tangan tipe (type signature) membantu menjelaskan bentuk masukan dan hasil suatu fungsi. Pengujian dapat membantu menemukan kesalahan dan memeriksa apakah program memenuhi sifat yang diharapkan.

**Sumber:** [Haskell: The Craft of Functional Programming – Simon Thompson](https://simonjohnthompson.github.io/haskellcraft/)

#### Penerapan 3 – Menghitung Total Halaman Buku

**Tujuan:** Menjumlahkan halaman dari beberapa buku menggunakan fungsi rekursif.

**Kode program:**

```haskell
hitungHalaman :: [Int] -> Int
hitungHalaman [] = 0
hitungHalaman (x:xs) = x + hitungHalaman xs

main :: IO ()
main = do
  let halaman = [120, 80, 150]
  putStrLn ("Total halaman: " ++ show (hitungHalaman halaman))
```

**Hasil yang diharapkan:**

```text
Total halaman: 350
```

**Penjelasan kode:** Ketika daftar kosong, fungsi menghasilkan 0. Jika daftar tidak kosong, pola `(x:xs)` memisahkan elemen pertama dari sisa daftar. Elemen pertama dijumlahkan dengan hasil rekursi pada sisa daftar sampai semua elemen selesai diproses.

### 4. Haskell from the Very Beginning

**Terjemahan judul:** Haskell dari Dasar

Materi ini cocok untuk pemula karena pembahasannya dimulai dari konsep dasar tanpa mengharuskan pembaca menguasai bahasa pemrograman sebelumnya. Pembelajaran dilakukan secara bertahap melalui fungsi, pengambilan keputusan, daftar, tipe data, dan operasi masukan atau keluaran.

Beberapa tipe data dasar yang sering digunakan dalam Haskell antara lain:

| Tipe | Keterangan | Contoh |
| --- | --- | --- |
| `Int` | Bilangan bulat dengan ukuran terbatas | `84` |
| `Double` | Bilangan pecahan berpresisi ganda | `3.5` |
| `Bool` | Nilai logika | `True`, `False` |
| `Char` | Satu karakter | `'A'` |
| `String` | Rangkaian karakter | `"Buku"` |

Pengambilan keputusan dapat dinyatakan dengan `if ... then ... else` atau *guard*. Guard memeriksa suatu kondisi dan memilih hasil yang sesuai. Konsep ini dapat diterapkan pada klasifikasi nilai mahasiswa, penentuan kategori buku, maupun pemeriksaan kondisi lain.

**Sumber:** [Haskell from the Very Beginning – John Whitington](https://johnwhitington.net/haskellbook/)

#### Penerapan 4 – Menentukan Status Kelulusan

**Tujuan:** Menentukan kelulusan berdasarkan nilai mahasiswa, dengan batas kelulusan contoh 75.

**Kode program:**

```haskell
statusNilai :: Int -> String
statusNilai nilai
  | nilai >= 75 = "Lulus"
  | otherwise   = "Belum lulus"

main :: IO ()
main = do
  putStrLn ("Nilai 84: " ++ statusNilai 84)
  putStrLn ("Nilai 65: " ++ statusNilai 65)
```

**Hasil yang diharapkan:**

```text
Nilai 84: Lulus
Nilai 65: Belum lulus
```

**Penjelasan kode:** Guard pertama memeriksa apakah nilai lebih besar dari atau sama dengan 75. Jika syarat tidak terpenuhi, `otherwise` menghasilkan Belum lulus. Ambang 75 hanya digunakan sebagai contoh latihan.

### 5. Haskell Programming from First Principles

**Terjemahan judul:** Pemrograman Haskell dari Prinsip-Prinsip Dasar

Referensi ini membangun pemahaman Haskell dari fondasi, mulai dari fungsi, tipe, *lambda calculus*, rekursi, hingga cara menyusun abstraksi pemrograman. Topik yang lebih kompleks diperkenalkan secara bertahap agar konsep sebelumnya dapat digunakan untuk memahami konsep berikutnya.

Salah satu bagian penting adalah **algebraic data type**, yaitu cara mendefinisikan struktur data sesuai kebutuhan program. Sebagai contoh, status sebuah buku dapat dinyatakan dengan dua pilihan: tersedia atau dipinjam. Dengan tipe tersebut, status tidak perlu disimpan sebagai sembarang teks yang mudah menimbulkan ketidakkonsistenan.

Haskell juga memiliki **pattern matching**, yaitu pencocokan terhadap pola atau bentuk suatu nilai. Dengan teknik tersebut, fungsi dapat menentukan data yang ingin diproses berdasarkan konstruktor atau strukturnya. Dalam aplikasi perpustakaan, teknik ini dapat dimanfaatkan untuk memilih koleksi berdasarkan status ketersediaannya.

**Sumber:** [Haskell Programming from First Principles – Christopher Allen dan Julie Moronuki](https://haskellbook.com/)

#### Penerapan 5 – Menampilkan Buku yang Tersedia

**Tujuan:** Menampilkan daftar judul buku yang berstatus tersedia di perpustakaan.

**Kode program:**

```haskell
data Status = Tersedia | Dipinjam
data Buku = Buku String Status

judulTersedia :: [Buku] -> [String]
judulTersedia koleksi =
  [judul | Buku judul Tersedia <- koleksi]

main :: IO ()
main = do
  let koleksi = [Buku "Budaya Indonesia" Tersedia,
                 Buku "Statistik Sosial" Dipinjam,
                 Buku "Ilmu Perpustakaan" Tersedia]
  putStrLn "Buku yang tersedia:"
  mapM_ putStrLn (judulTersedia koleksi)
```

**Hasil yang diharapkan:**

```text
Buku yang tersedia:
Budaya Indonesia
Ilmu Perpustakaan
```

**Penjelasan kode:** Tipe `Status` memiliki konstruktor `Tersedia` dan `Dipinjam`. Tipe `Buku` menyimpan judul dan status. List comprehension menggunakan pencocokan pola untuk memilih buku yang tersedia saja. Fungsi `mapM_` menampilkan setiap judul hasil seleksi.

### 6. Thinking Functionally with Haskell

**Terjemahan judul:** Berpikir secara Fungsional dengan Haskell

Materi ini menekankan kemampuan berpikir secara fungsional dengan memanfaatkan prinsip matematika untuk memahami perilaku program. Pemecahan masalah dilakukan dengan membagi persoalan menjadi fungsi yang lebih kecil, kemudian menggabungkan fungsi-fungsi tersebut.

Dalam pemrograman fungsional, fungsi dapat diteruskan sebagai argumen kepada fungsi lainnya. Misalnya, `map` menerapkan perubahan kepada setiap elemen daftar, `filter` menyeleksi elemen menurut suatu kondisi, dan `foldr` menggabungkan unsur daftar menurut aturan tertentu. Teknik tersebut membantu menyusun proses pengolahan data secara sistematis.

Penalaran berdasarkan persamaan memungkinkan suatu fungsi dipelajari atau direvisi tanpa mengubah hasil yang seharusnya diberikan. Konsep ini bermanfaat untuk memeriksa hasil perhitungan, membandingkan cara penyelesaian, dan meningkatkan efisiensi ketika mengolah data.

**Sumber:** [Thinking Functionally with Haskell – Cambridge University Press](https://www.cambridge.org/core/books/thinking-functionally-with-haskell/79F91D976F0C7229082325B41824EBBC)

### 7. Programming in Haskell

**Terjemahan judul:** Pemrograman dalam Haskell

Referensi ini menjelaskan konsep dasar Haskell maupun materi lanjutan secara bertahap. Pembahasannya mencakup pemrograman murni dan pemrograman yang berinteraksi dengan lingkungan luar.

Fungsi murni tidak menimbulkan efek samping yang dapat diamati dan menghasilkan nilai yang sama untuk masukan yang sama. Operasi seperti menampilkan pesan atau membaca masukan digunakan melalui tipe `IO`. Pemisahan ini membantu programmer membedakan bagian perhitungan dari bagian interaksi program.

Selain fungsi dan tipe, materi ini membahas list comprehension, rekursi, fungsi tingkat tinggi, deklarasi tipe, serta abstraksi seperti monad. Monad memungkinkan operasi yang membawa suatu konteks atau efek disusun secara berurutan. Sebagai contoh penggunaan, logika pencarian koleksi dapat dipisahkan dari kode antarmuka yang meminta masukan dan menampilkan hasil.

**Sumber:** [Programming in Haskell – Graham Hutton](https://people.cs.nott.ac.uk/pszgmh/pih.html)

### 8. The Haskell School of Music

**Terjemahan judul:** Sekolah Musik Haskell

Referensi ini menghubungkan pemrograman fungsional dengan musik komputasional. Melalui Haskell, informasi musikal seperti tinggi nada dan durasi dapat direpresentasikan sebagai data. Struktur data tersebut memungkinkan hubungan antarelemen musik dijelaskan melalui fungsi.

Salah satu pustaka yang diperkenalkan adalah Euterpea, yang mendukung representasi musik dan kegiatan komputasi dalam konteks Haskell. Materi juga membahas pendekatan algoritmik, penggunaan pola, dan konsep pemrosesan sinyal.

Dalam pengembangan sistem informasi, gagasan representasi ini dapat diterapkan pada pengelolaan metadata koleksi musik, misalnya membedakan durasi, jenis instrumen, dan karakteristik sebuah koleksi. Hal ini memperlihatkan bahwa penerapan konsep fungsi dan tipe data dapat diperluas ke berbagai bidang, termasuk seni dan musik.

**Sumber:** [The Haskell School of Music – Cambridge University Press](https://www.cambridge.org/core/books/haskell-school-of-music/6B377BCD40386E9D27EB93FC2F3B13FB)

### 9. Get Programming with Haskell

**Terjemahan judul:** Mulai Memprogram dengan Haskell

Materi ini mengutamakan pembelajaran melalui praktik dan latihan yang terarah. Pembaca mempelajari cara berpikir fungsional, penggunaan fungsi, pemrograman dengan tipe, serta penerapan Haskell untuk menyelesaikan persoalan yang nyata.

Dalam menyusun sebuah program, fungsi dapat dibagi berdasarkan tanggung jawabnya. Misalnya, satu fungsi memeriksa kelengkapan data, fungsi lain mengolah nilai, dan fungsi berikutnya menampilkan hasil. Modul dapat digunakan untuk mengelompokkan fungsi-fungsi tersebut agar program lebih terorganisasi dan mudah dipelihara.

Materi ini menekankan manfaat praktik berulang dan pengujian. Dalam aplikasi pengelolaan informasi, latihan sederhana dapat dikembangkan menjadi program pencarian data bibliografi, penghitungan jumlah koleksi, atau pengelompokan informasi berdasarkan kategori tertentu.

**Sumber:** [Get Programming with Haskell – Will Kurt, Manning](https://www.manning.com/books/get-programming-with-haskell)

### 10. Effective Haskell

**Terjemahan judul:** Haskell yang Efektif

Materi ini membahas cara menggunakan Haskell secara efektif untuk mengembangkan perangkat lunak yang andal, mudah dikembangkan, dan dapat dipelihara. Pembahasannya meliputi sistem tipe, operasi masukan dan keluaran, pengujian, aplikasi web, serta kinerja program.

Sistem tipe dapat membantu mencegah penggunaan nilai yang tidak sesuai dengan kebutuhan program. Selain itu, logika murni dapat dipisahkan dari operasi yang berinteraksi dengan dunia luar, sehingga bagian-bagian program lebih mudah diuji dan ditelusuri.

Pengembangan program yang efektif juga memerlukan perhatian terhadap penanganan kesalahan, penggunaan memori, dan struktur kode. Sebagai contoh dalam perpustakaan, hasil pencarian buku yang mungkin tidak ditemukan dapat direpresentasikan dengan tipe `Maybe`, sehingga kemungkinan ketidaktersediaan data ditangani secara jelas dan bukan diabaikan.

**Sumber:** [Effective Haskell – Rebecca Skinner, The Pragmatic Bookshelf](https://www.pragprog.com/titles/rshaskell/effective-haskell/)

## Cara Menjalankan Lima Penerapan

Setiap kode merupakan program yang berdiri sendiri dan tidak memerlukan pustaka eksternal. Salin satu blok kode Haskell secara utuh, bukan seluruh dokumen Markdown.

### Melalui browser

1. Buka [Haskell Playground](https://play.haskell.org/).
2. Tempel kode contoh pertama pada editor.
3. Jalankan program dan lihat hasilnya.
4. Ulangi untuk empat kode lainnya.
5. Jika dibutuhkan sebagai bukti praktik, ambil tangkapan layar hasil eksekusi masing-masing program.

### Melalui komputer dengan GHC

Instal alat Haskell jika belum tersedia, mengikuti [panduan resmi Haskell](https://www.haskell.org/get-started/). Simpan kode setiap contoh sebagai berkas berekstensi `.hs`, kemudian jalankan perintah berikut di terminal pada folder penyimpanannya:

```bash
runghc 01_total_belanja.hs
runghc 02_blog_generator.hs
runghc 03_total_halaman.hs
runghc 04_status_kelulusan.hs
runghc 05_ketersediaan_buku.hs
```

Untuk penerapan kedua, berkas `blog.html` dapat dibuka menggunakan browser setelah program berhasil dijalankan secara lokal.

> Catatan: Hasil di atas merupakan keluaran yang diharapkan berdasarkan kode. Kelima program perlu dijalankan melalui compiler Haskell untuk memperoleh bukti eksekusi yang sebenarnya.

## Kesimpulan

Haskell dapat digunakan untuk mempelajari berbagai konsep pemrograman fungsional, mulai dari fungsi dan tipe data hingga pengembangan aplikasi praktis. Berdasarkan sepuluh materi Paket 12, lima contoh penerapan memperlihatkan cara mengolah transaksi, membuat halaman web, menjumlahkan data secara rekursif, menentukan status berdasarkan kondisi, dan menyeleksi koleksi perpustakaan. Contoh ini menunjukkan hubungan antara konsep dasar Haskell dan kebutuhan pengolahan informasi sehari-hari.
