---
date: 2026-12-28T09:00:00+07:00
title: "Stackage (with API search)"
group: "3D"
sorts: 58
terms: "programing"
owner: Syah Bandan Nuzi
description: "Haskell programming language description, Stackage (with API search)"
---

## General  
__Set paket Haskell yang stabil__  
- Distribusi paket Haskell yang kompatibel dari Hackage yang dapat dibangun bersama.
- Stackage adalah proyek komunitas: cara menambahkan paket ke Stackage
- Stack memudahkan penggunaan Stackage.  

__Berita__  
Rilis LTS 25 untuk ghc-9.12 dan Nightly sekarang di ghc-9.14 , 5 hari yang lalu

**Rilis terbaru per versi GHC**
  * Stackage Nightly 2026-12-26 (`ghc-9.14.2`) — hari ini
  * LTS 25.2 (`ghc-9.12.5`) — diterbitkan 4 hari yang lalu
  * LTS 24.73 (`ghc-9.10.3`) — diterbitkan seminggu yang lalu
  * LTS 24.11 (`ghc-9.10.2`) — diterbitkan setahun yang lalu
  * LTS 23.28 (`ghc-9.8.4`) — diterbitkan setahun yang lalu
  * LTS 22.44 (`ghc-9.6.7`) — diterbitkan setahun yang lalu
  * LTS 22.43 (`ghc-9.6.6`) — diterbitkan 2 tahun lalu
  * LTS 22.27 (`ghc-9.6.5`) — diterbitkan 3 tahun yang lalu
  * LTS 22.20 (`ghc-9.6.4`) — diterbitkan 3 tahun yang lalu
  * LTS 22.6 (`ghc-9.6.3`) — diterbitkan 3 tahun yang lalu
  * LTS 21.25 (`ghc-9.4.8`) — diterbitkan 3 tahun yang lalu
  * LTS 21.21 (`ghc-9.4.7`) — diterbitkan 3 tahun yang lalu
  * LTS 21.11 (`ghc-9.4.6`) — diterbitkan 3 tahun yang lalu
  * LTS 21.7 (`ghc-9.4.5`) — diterbitkan 3 tahun yang lalu
  * LTS 20.26 (`ghc-9.2.8`) — diterbitkan 4 tahun yang lalu
  * LTS 20.24 (`ghc-9.2.7`) — diterbitkan 4 tahun yang lalu
  * LTS 20.12 (`ghc-9.2.6`) — diterbitkan 4 tahun yang lalu
  * LTS 20.11 (`ghc-9.2.5`) — diterbitkan 4 tahun yang lalu
  * LTS 19.33 (`ghc-9.0.2`) — diterbitkan 4 tahun yang lalu
  * LTS 18.28 (`ghc-8.10.7`) — diterbitkan 5 tahun yang lalu
  * LTS 18.8 (`ghc-8.10.6`) — diterbitkan 5 tahun yang lalu
  * LTS 18.6 (`ghc-8.10.4`) — diterbitkan 5 tahun yang lalu
  * LTS 17.2 (`ghc-8.10.3`) — diterbitkan 6 tahun yang lalu
  * LTS 16.31 (`ghc-8.8.4`) — diterbitkan 6 tahun yang lalu
  * LTS 16.11 (`ghc-8.8.3`) — diterbitkan 6 tahun yang lalu
  * LTS 15.3 (`ghc-8.8.2`) — diterbitkan 7 tahun yang lalu
  * LTS 14.27 (`ghc-8.6.5`) — diterbitkan 7 tahun yang lalu
  * LTS 13.19 (`ghc-8.6.4`) — diterbitkan 8 tahun yang lalu
  * LTS 13.11 (`ghc-8.6.3`) — diterbitkan 8 tahun yang lalu
  * LTS 12.26 (`ghc-8.4.4`) — diterbitkan 8 tahun yang lalu
  * LTS 12.14 (`ghc-8.4.3`) — diterbitkan 8 tahun yang lalu
  * LTS 11.22 (`ghc-8.2.2`) — diterbitkan 8 tahun yang lalu
  * LTS 9.21 (`ghc-8.0.2`) — diterbitkan 9 tahun yang lalu
  * LTS 7.24 (`ghc-8.0.1`) — diterbitkan 10 tahun yang lalu
  * LTS 6.35 (`ghc-7.10.3`) — diterbitkan 10 tahun yang lalu
  * LTS 3.22 (`ghc-7.10.2`) — diterbitkan 11 tahun yang lalu
  * LTS 2.22 (`ghc-7.8.4`) — diterbitkan 12 tahun yang lalu
  * LTS 0.7 (`ghc-7.8.3`) — diterbitkan 12 tahun yang lalu

__Tentang Stackage__  
Stackage menyediakan serangkaian paket Haskell yang konsisten, yang diketahui dapat dibangun bersama dan lolos pengujian sebelum menjadi snapshot Stackage Nightly dan rilis LTS ( Long Term Support ).  
Ini adalah distribusi subset paket dari Hackage , setiap paket dipilih pada versi tertentu agar set tersebut konsisten. Perlu dicatat bahwa Stackage tidak melakukan patch pada paket apa pun.  

Kami merekomendasikan penggunaan alat Stack , yang membuat penggunaan snapshot Stackage menjadi mudah dan nyaman. Namun Stackage juga dapat digunakan dengan cara lain: sebagai sumber paket yang konsisten dan berfungsi dengan baik bersama-sama, atau untuk memastikan bahwa paket Haskell yang Anda buat atau yang Anda pedulikan berfungsi dengan baik dengan paket lainnya. Mulailah menggunakan Stack .

Stackage adalah proyek komunitas: pengguna Haskell di seluruh dunia bekerja sama untuk menjaga agar snapshot Stackage selalu mutakhir dengan versi paket terbaru: Stackage sendiri dan semua alat di sekitarnya bersifat open-source. Lihat cara menambahkan paket ke Stackage .  
Masih ada pertanyaan? Kami memiliki bagian FAQ di Github.  
 
Infrastruktur Stackage, mesin build, pembuatan awal, dan pemeliharaan berkelanjutannya dengan bangga disponsori oleh FP Complete dari tahun 2014 hingga 2024.  
Saat ini, layanan tersebut disediakan oleh Haskell Foundation .  

---
## Attribute  
- Merupakan ringkasan distribusi snapshot paket Haskell yang teruji (LTS & Nightly) serta daftar rilis per versi GHC

---
## Example  
1. Mengunci snapshot LTS 25.2 pada stack.yaml
```
resolver: lts-25.2
packages:
  - .
```
2. Menguji kompatibilitas dengan kanal Nightly
```
stack --resolver nightly-2026-12-26 build
stack --resolver nightly-2026-12-26 test
```
3. Inisialisasi proyek baru dengan resolver LTS tertentu
```
stack new proyek-haskell --resolver lts-25.2
cd proyek-haskell && stack setup
```
4. Menyelaraskan cabal.project dengan index-state snapshot
```
packages: ./*.cabal
index-state: 2026-12-26T00:00:00Z
```
5. Menjalankan REPL/GHCI sesuai resolver aktif
```
stack --resolver lts-25.2 ghci
:set prompt "lts-25.2> "
```

---
## Security and Privacy  

Tidak ada

---
## Technical Summary  
- Konsistensi dependensi: Setiap snapshot LTS atau Nightly mengunci set paket yang teruji dapat dibangun bersama.
- Alur penggunaan: Umumnya dipakai lewat Stack (resolver), tetapi bisa juga dirujuk sebagai acuan kompatibilitas paket di luar Stack.

---
## Spesifications  
- Jenis rilis: LTS (Long Term Support) dan Nightly.
- Kebijakan paket: Subset Hackage, tanpa patch internal pada paket.

---
## Compability  

| Alat / Komponen | Cocok? | Keterangan singkat |
| :--- | :--- | :--- |
| Stack (`resolver`) | Ya | Jalur paling langsung untuk memakai snapshot LTS atau Nightly. |
| Cabal (`cabal.project`) | Bersyarat | Bisa memakai konfigurasi/batasan yang selaras, meski alur *resolver*-nya beda. |
| Paket di luar subset Hackage | Kurang | Perlu penyesuaian terpisah karena tidak otomatis masuk set snapshot. |
| GHC versi lama (`ghc-7.8`–`ghc-8.x`) | Kurang | Hanya relevan untuk arsip/proyek lama, bukan target rilis LTS terbaru. |  

---
## Reference  
- Haskell.org. (n.d.). Documentation. https://www.haskell.org/documentation/



