--- 
date: 2026-12-25T09:00:00+07:00  
title: "how to write Haskell programs"   
group: "3D"  
sorts: 52  
terms: "programing"  
owner: Syah Bandan Nuzi    
description: "Discussing the Haskell programming language, how to write Haskell programs"  
---

## General  
__how to write Haskell programs__  
__Halaman__

__Alat yang direkomendasikan__  
Hampir semua proyek Haskell baru menggunakan alat-alat berikut. Masing-masing alat memiliki kegunaan tersendiri, tetapi menggunakan seperangkat alat umum juga membantu semua orang dengan meningkatkan produktivitas, dan Anda lebih mungkin mendapatkan patch.  

__Kontrol revisi__  
Gunakan git atau darcs kecuali Anda memiliki alasan khusus untuk tidak melakukannya. Keduanya adalah sistem kontrol revisi terdistribusi yang ringan. Darcs ditulis dalam Haskell. Keduanya adalah dua DVCS ( Distributed Revised Version System) paling populer di dunia Haskell. Jika Anda ingin mendorong kontribusi dari peretas Haskell lainnya, maka git adalah yang terbaik. Untuk git, GitHub sangat populer. Hosting Darcs tersedia di hub.darcs.net.  

__Rantai Alat__  
Sistem build Haskell disebut Cabal . Anda sebaiknya membaca setidaknya "How to package Haskell code". Gunakan GHCup untuk menyediakan toolchain Haskell Anda dengan Cabal, GHC, dan Haskell Language Server.  

__Dokumentasi__  
Untuk pustaka, gunakan Haddock . Haddock menghasilkan dokumentasi HTML dengan tautan ke kode sumber. Anda dapat menggunakannya dengan ` stack haddock --haddock-hyperlink-source. Gunakan ` `--open` untuk membuka dokumentasi yang dihasilkan di peramban web default Anda.  

__Pengujian__  
Framework pengujian Tasty direkomendasikan karena keserbagunaan dan plugin-nya. Anda dapat menulis beberapa jenis pengujian dengannya:  
- Pengujian unit dengan HSpec dan HUnit  
- Pengujian properti dengan QuickCheck , Hedgehog, dan SmallCheck.  
- Tes emas dengan rasa emas yang lezat  
- Tolok ukur dengan tasty-bench

Doctest didukung oleh paket doctest , yang memungkinkan Anda untuk menulis komentar yang dapat dieksekusi untuk fungsi Anda. Untuk memulai pengujian properti, lihat Pengantar QuickCheck dan Desain dan Penggunaan QuickCheck.

__Distribusi__  
Mekanisme standar untuk mendistribusikan pustaka Haskell adalah Hackage . Hackage dapat menampung rilis tarball Cabalised Anda, dan menautkan ke dependensi pustaka apa pun yang dimiliki kode Anda. Pengguna akan menemukan dan menginstal paket Anda dengan menambahkannya ke file .cabal mereka , dan paket Anda akan diintegrasikan ke dalam mesin pencari Haskell, seperti Hoogle dan Flora.  

__Lingkungan Target__  
Jika memungkinkan, gunakan pustaka yang disediakan oleh paket Stackage versi stabil terbaru . Idealnya, paket Anda harus dapat dibangun oleh pengguna yang selalu memperbarui Stackage.
Seperangkat paket adalah kumpulan dependensi yang telah teruji dan disertifikasi agar semuanya dapat bekerja bersama.  

__Buat dan bangun proyek Anda__  
Anda dapat membuat proyek dengan cabal init. Panduan interaktifnya akan membuat struktur proyek untuk Anda.
Sekarang, bangunlah! Dengan toolchain Haskell yang disediakan oleh GHCup, Anda dapat menjalankan cabal build.
Untuk menggunakan paket Stackage, buatlah cabal.project dengan isi sebagai berikut:  
paket:  
impor: https://www.stackage.org/lts-24.56/cabal.config  

---
### __Diskusi__  
Bagaimana perasaan orang-orang tentang hal ini?  
``` 
#!/usr/bin/env runhaskell
\begin{code}
impor Distribution.Simple
main = defaultMain
\end{code}
``` 
sebagai pengganti
``` 
#!/usr/bin/env runhaskell
> impor Distribution.Simple
> main = defaultMain 
```  
dons 07:59, 31 Oktober 2006 (UTC)Sebenarnya, hanya ini yang berhasil:
```  
#!/usr/bin/env runhaskell
impor Distribution.Simple
main = defaultMain
```
yang paling sederhana dari semuanya  

__Struktur direktori__  
Bukankah seharusnya sarannya adalah mengumpulkan semua kode sumber di bawah src/ dan pengujian di bawah test/, skrip tambahan di bawah scripts/, dan seterusnya?  

__Terima kasih!__
Saya menunda (dan berniat untuk segera mengerjakan) pengonversian perangkat lunak saya ke dalam sistem kabal hingga saya melihat betapa mudahnya hal itu di halaman ini. Omong-omong, saya cukup menyukai jejak burung apa adanya -- kowey 09:20, 31 Oktober 2006 (UTC)  

__Diimpor ke wikibook__  
Saya menggunakan tutorial ini untuk memulai bab Packaging di wikibook Haskell . Versi wikibook agak berbeda karena mengabaikan materi komunitas Haskell, dan (suatu hari nanti) mencoba untuk selaras dengan bagian buku lainnya. -- EricKow 15:33, 10 Januari 2007 (UTC)  

__Pesan kesalahan tentang kolom lisensi__  
Sekadar pemberitahuan, saya mendapatkan pesan kesalahan ini setelah membuat proyek dengan mkcabal:  
` $ runhaskell Setup.lhs configure
Setup.lhs: testing.cabal:4: Penguraian bidang 'license' gagal: `  
Setelah diperiksa, tampaknya program tersebut tidak menyukai 'GPL2' atau 'GPL3'. Saya mengubahnya secara manual menjadi 'GPL', seperti yang ditunjukkan di halaman wiki, dan berhasil. Saya menguji ini pada ghc 6.6 dan ghc 6.6.1. -- tanimoto. Mungkin bisa mengirimkan patch untuk menambahkan dukungan untuk lisensi lain? dons 09:25, 12 Juli 2007 (UTC). Terima kasih, dons, tapi izinkan saya memeriksa apakah ini memang disebabkan karena saya menggunakan versi Cabal yang lebih lama. tanimoto  

__ghci :module__  
Ada baris seperti ini  
Pendahuluan> :m + Data.LTree  
Ini tidak berhasil untuk saya karena :m tidak cukup spesifik untuk ghci. Ada juga perintah :main (saya kira :main adalah perintah baru). Seharusnya diubah menjadi :mo atau :module  

__"Pemrograman literasi"__  
Sebagai seorang programmer bahasa imperatif berpengalaman yang baru mengenal Haskell, saya ingin mendorong penggunaan "pemrograman literasi" (menulis program agar dapat dibaca dan dipahami oleh manusia, bukan hanya komputer) di Haskell. Argumen Donald Knuth tentang pemrograman literasi dalam bahasa imperatif bahkan lebih kuat berlaku untuk bahasa fungsional karena keringkasannya. Oleh karena itu, saya menyarankan agar pemrograman literasi didorong sebagai praktik terbaik bersama dengan semua praktik lain dalam artikel yang sangat baik ini.  
Pengalaman saya sejauh ini adalah saya mencoba membaca sekilas kode Haskell seolah-olah itu adalah Python dan (tentu saja) saya tidak bisa melakukannya. Meskipun saya (sebagai pembaca) perlu memperlambat kecepatan membaca, saya percaya bahwa pendekatan membaca sekilas saya akan diulangi oleh orang lain yang beralih ke Haskell dari bahasa imperatif. Bagi saya, ini menunjukkan manfaat dari programmer Haskell yang menggunakan gaya penulisan yang terstruktur untuk memberi tahu pembaca tentang esensi fungsi dan membantu pembaca memahami kode. Saya percaya ini akan meningkatkan pemahaman tentang program tertentu dan adopsi bahasa pemrograman fungsional secara umum. -- HowardBGolden 07:54, 2 Januari 2008 (UTC)  

---
## Attribute

- Fokus topik pada cara menulis program Haskell (alur kerja, alat, dan diskusi komunitas)

---
## Example  

1. Inisialisasi dan membangun proyek dengan Cabal
```
cabal init
cabal build
```
2. Mengaitkan snapshot Stackage di cabal.project
```
packages: ./*.cabal
import: https://www.stackage.org/lts-24.56/cabal.config
```
3. Membuat dan membuka dokumentasi Haddock
```
cabal haddock --haddock-hyperlink-source
cabal haddock --open
```
4. Menggabungkan saran Struktur direktori (src/, test/) dan Pengujian (Tasty, HSpec/QuickCheck, doctest):
```
proyek-haskell/
├── app/
├── src/
│   └── Lib.hs          -- komentar doctest & fungsi utama
├── test/
│   └── Spec.hs         -- suite Tasty (HSpec / QuickCheck / golden)
└── proyek-haskell.cabal
```
5. Gaya literate programming pada Setup.lhs Sesuai bagian Diskusi (\begin{code} dan > sebagai alternatif skrip runhaskell):
```
#!/usr/bin/env runhaskell
\begin{code}
import Distribution.Simple
main = defaultMain
\end{code}
```
---
## Security and Privacy

Tidak ada

---
## Technical Summary  

- Haddock mengekstrak komentar ke HTML dengan tautan sumber; Tasty menyatukan unit test, property test, golden test, dan benchmark, sementara doctest memverifikasi contoh di komentar.
- cabal init menghasilkan berkas .cabal dan kerangka direktori; cabal build mengompilasi target menggunakan toolchain yang dikelola GHCup.

---
## Spesifications  

- GHCup untuk mengelola GHC, Cabal, dan Haskell Language Server.
- Keluaran dokumentasi: HTML statis hasil Haddock dengan opsi tautan kode sumber dan pembukaan otomatis.

---
## Compability  

| Alat / Komponen | Cocok? | Keterangan singkat |
| :--- | :--- | :--- |
| Git / GitHub | Ya | Paling umum buat kolaborasi dan terima PR. |
| Darcs | Lumayan | Bisa dipakai, tapi peminatnya lebih sedikit dari Git. |
| GHCup & Cabal | Ya | Jalur standar build dan atur versi alat Haskell. |
| Haddock + Hackage/Hoogle | Ya | Nyambung buat dokumen dan cari fungsi. |
| Tasty + doctest | Ya | Bisa jalan bareng buat ngetes kode dan contoh. |

---
## Reference
- Haskell.org. (n.d.). Documentation. https://www.haskell.org/documentation/

