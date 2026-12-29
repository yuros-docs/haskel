---
date: 2026-12-27T09:00:00+07:00  
title: Pencarian API Hoogle  
group: 3D  
sorts: 56  
terms: "programing"  
owner: Syah Bandan Nuzi  
description: Description of the Haskell programming language, Hoogle API search
---

## General  
## 5. __Pencarian API Hoogle__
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
1. Cari berdasarkan nama fungsi
`map`  
2. Cari berdasarkan tanda tangan tipe umum
`(a -> b) -> [a] -> [b]`
3. Cari berdasarkan tipe dengan batasan kelas tipe (typeclass)  
`Ord a => [a] -> [a]`
4. Cari modul dan fungsi spesifik
`Data.Set.insert`
5. Filter paket tertentu lalu cari fungsi (dan contoh CLI)
`+bytestring concat`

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




