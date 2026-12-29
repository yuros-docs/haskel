---
date: 2026-12-29 13:23:40 +0700
title: Haddock User Guide
group: Manuals & Tools
sorts: 9
terms: haskell
owner: Muhammad Rizki Guntara
description: Panduan resmi Haddock untuk menulis komentar dokumentasi API dan menghasilkan halaman HTML dokumentasi pustaka Haskell.
---

## General

*Haddock User Guide* adalah panduan resmi untuk **Haddock**, alat standar pembuat dokumentasi API di ekosistem Haskell. Jika pernah membuka halaman dokumentasi pustaka di Hackage dan melihat tampilan HTML berisi daftar modul, *type signature*, serta deskripsi fungsi yang rapi, halaman tersebut dibuat memakai Haddock langsung dari komentar khusus di dalam kode sumber.

Panduan ini menjelaskan sintaks penandaan (*markup*) Haddock dengan sangat jelas: cara menulis komentar dokumentasi tepat di atas fungsi (`-- |`) atau di sampingnya (`-- ^`), memformat teks tebal dan miring, menyisipkan blok kode contoh (`>>>` yang bahkan bisa diuji lewat *doctest*), membuat tautan otomatis ke fungsi maupun modul lain menggunakan tanda kutip tunggal (`'namaFungsi'`), serta mengelompokkan isi modul dengan judul bagian (`-- * Nama Bagian`).

Membiasakan diri menulis komentar Haddock sejak proyek kecil akan sangat memudahkan perawatan kode di kemudian hari. Selain itu, baik Cabal (`cabal haddock`) maupun Stack (`stack haddock`) sudah integrasi langsung ke Haddock sehingga pengguna bisa membuat situs dokumentasi HTML lokal hanya dengan satu perintah.

## Attribute

- **Pengelola**: Tim Pengembang Haddock / GHC (Haskell.org)
- **Jenis**: Manual pengguna resmi
- **Level**: Pemula menengah sampai lanjut
- **Format**: Online (HTML / Read the Docs)
- **Bahasa**: Inggris

## Example

Lima contoh penulisan komentar Haddock dan perintah untuk membangkitkan dokumentasi.

### code snippet 1: Komentar dokumentasi di atas fungsi

Menggunakan `-- |` untuk menjelaskan tujuan dan parameter sebuah fungsi.

```haskell
-- | Menghitung luas persegi panjang dari panjang dan lebarnya.
luasPersegiPanjang :: Double -> Double -> Double
luasPersegiPanjang p l = p * l
```

### code snippet 2: Mendokumentasikan field pada record

Menggunakan `-- ^` untuk memberi keterangan di samping konstruktor atau field data.

```haskell
data Mahasiswa = Mahasiswa
  { nama :: String -- ^ Nama lengkap mahasiswa
  , nim  :: String -- ^ Nomor induk mahasiswa
  }
```

### code snippet 3: Membagi modul ke dalam bagian dengan heading

Menggunakan `-- *` agar daftar fungsi di halaman HTML terkelompok rapi.

```haskell
-- * Operasi Dasar

-- | Menambahkan satu ke nilai bilangan bulat.
tambahSatu :: Int -> Int
tambahSatu x = x + 1
```

### code snippet 4: Menyisipkan contoh interaktif GHCi

Menulis blok contoh `>>>` beserta keluaran yang diharapkan.

```haskell
-- | Membalik urutan karakter pada string.
--
-- >>> balik "haskell"
-- "lleksah"
balik :: String -> String
balik = reverse
```

### code snippet 5: Membuat dokumentasi HTML dengan Cabal atau Stack

Menjalankan pembuatan dokumentasi proyek langsung dari terminal.

```bash
cabal haddock
# atau jika menggunakan Stack:
stack haddock
```

## Security and Privacy

Haddock hanya memproses file kode sumber lokal menjadi berkas HTML statis tanpa mengirim informasi apa pun ke luar. Saat membagikan dokumentasi hasil *build* secara publik, pastikan tidak ada kredensial atau data sensitif yang tertulis di komentar kode.

## Technical Summary

- Alat standar pembuat dokumentasi API berbasis komentar langsung di kode Haskell.
- Mendukung penautan otomatis ke tipe/fungsi, pemisahan bagian modul, dan contoh bergaya GHCi.
- Terintegrasi penuh dengan `cabal haddock` dan `stack haddock`.

## Specifications

- Format keluaran utama: HTML (tersedia juga dukungan Hoogle index)
- Sintaks markup: `-- |`, `-- ^`, `-- *`, `'referensi'`, `>>>`

## Compatibility

| Aspek | Keterangan |
| --- | --- |
| GHC | Dibundel sesuai versi GHC (9.x) |
| Integrasi build | Cabal, Stack, dan repositori Hackage |
| Sistem operasi | Windows, macOS, Linux |

## Reference

- https://www.haskell.org/documentation/