---
date: 2026-12-27T09:00:00+07:00  
title: "Hoogle API search"  
group: "3D"  
sorts: 56  
terms: "programing"  
owner: Syah Bandan Nuzi  
description: "Description of the Haskell programming language, Hoogle API search"
---

## General  

__Hoogle API search__
Selamat datang di Hoogle
Hoogle adalah mesin pencari API Haskell, yang memungkinkan Anda mencari pustaka Haskell di Stackage berdasarkan nama fungsi, atau berdasarkan perkiraan tanda tangan tipe.
```
Contoh pencarian:
map
(a -> b) -> [a] -> [b]
Ord a => [a] -> [a]
Data.Set.insert
+bytestring concat

Masukkan pencarian Anda sendiri di bagian atas halaman.
```
Manual Hoogle berisi detail lebih lanjut, termasuk detail tambahan tentang kueri pencarian, cara menginstal Hoogle sebagai aplikasi baris perintah, dan cara mengintegrasikan Hoogle dengan Firefox/Emacs/Vim, dll.  

Saya sangat tertarik dengan umpan balik apa pun yang Anda berikan. Silakan kirim email kepada saya , atau tambahkan entri ke pelacak bug saya.

---
## Attribute  
- Mesin pencari API Haskell berbasis nama fungsi, modul, paket, dan tanda tangan tipe

---
## Example
1. Cari fungsi fold dengan akumulator ketat  
```
foldl' (b -> a -> b) -> b -> t a -> b
+base foldl'
```
2. Cari berdasarkan tanda tangan tipe umum dan batasan typeclass
```
(a -> b) -> [a] -> [b]
Ord a => [a] -> [a]
```
3. Cari berdasarkan modul spesifik dan filter paket
```
Data.Set.insert
+bytestring concat
```
4. Cari combinator traverse untuk struktur Maybe
```
Traversable t => (a -> Maybe b) -> t a -> Maybe (t b)
+base traverse
```
5. Cari operasi bifunctor pada pasangan nilai
```
Bifunctor p => (a -> b) -> (c -> d) -> p a c -> p b d
+base bimap
```

---
## Security and Privacy

Tidak ada

---
## Technical Summary
- Mode pencarian: Mendukung pencocokan nama fungsi (map), jalur modul (Data.Set.insert), filter paket (+bytestring), dan perkiraan tanda tangan tipe (termasuk typeclass constraint seperti Ord a => ...).
- Cakupan dokumentasi: Menjembatani pencarian cepat pustaka Stackage; instalasi lokal (CLI) dan integrasi editor/browser dirujuk ke Manual Hoogle.

---
## Spesifications
- Jenis alat: Mesin pencari API Haskell (web & opsi CLI/integrasi).
- Sintaks kueri contoh: <fungsi>, <Modul.fungsi>, +<paket> <fungsi>, <signature tipe>.

---
## Compability  

| Alat / Komponen | Cocok? | Keterangan singkat |
| :--- | :--- | :--- |
| Stackage / Hackage docs | Ya | Sumber utama indeks fungsi dan tanda tangan tipe. |
| CLI lokal (`hoogle`) | Ya | Bisa dipakai offline/lokal sesuai manual, terpisah dari teks ini. |
| Firefox / Emacs / Vim | Bersyarat | Didukung lewat integrasi di Manual Hoogle, detailnya tidak ada di materi. |
| Bahasa non-Haskell | Kurang | Kueri dan pencocokan tipe dirancang khusus untuk ekosistem Haskell. |  

---
## Reference  
- Haskell.org. (n.d.). Documentation. https://www.haskell.org/documentation/  




