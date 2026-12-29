---
date: 2026-12-27T09:00:00+07:00
title: "Hackage"
group: "3D"
sorts: 57
terms: "programing"
owner: Syah Bandan Nuzi
description: "Haskell programming language description on Hackage"
---

## General  
 
__Hackage: Repositori Paket Haskell__ 
Hackage adalah arsip paket pusat perangkat lunak sumber terbuka komunitas Haskell . Hackage telah online sejak Januari 2007 dan terus berkembang. Anda dapat menerbitkan pustaka dan program atau mengunduh dan menginstal paket dengan alat seperti cabal-install (atau melalui pengelola paket distribusi Anda).  

__Unduhan Paket__  
- Jelajahi paket
- Cari paket
- Unggahan terbaru

Tampilan tambahan:  
- Paket berdasarkan kategori
- Tag
- Paket yang sudah usang
- Paket kandidat
- Informasi versi yang disarankan dan yang sudah tidak digunakan lagi.

__Unggahan Paket__  
- Daftar akun
- Unggah paket

Pedoman untuk Paket Hackage:  
- Hackage menerima unggahan paket Cabal.
- Paket harus dalam format tarball terkompresi standar yang dihasilkan oleh perintah sdist Cabal .
- Paket tidak dapat dihapus , jadi Anda harus mempertimbangkan untuk mengunggah versi paket baru sebagai kandidat paket dan mengujinya sebelum menerbitkan ke indeks utama.
- Semua paket yang dikurasi harus mengikuti Kebijakan Versi Paket (Package Versioning Policy/PVP) .
- Unggahan paket dapat memilih untuk tidak dikurasi melalui penggunaan kolom x-curation.
- Silakan lihat dokumentasi pengunggahan paket untuk informasi lebih mendalam tentang kebijakan Hackage, termasuk penggunaan kolom x-curation .

__Masalah administratif__  
- Mengambil alih sebuah paket
- Meninggalkan paket
- Para pengurus Hackage dan apa yang mereka lakukan
- Mengirimkan perubahan untuk pustaka dasar.
  
__Melaporkan masalah__  
Untuk masalah terkait akun atau izin, silakan hubungi administrator melalui email di hackage-admin@haskell.org  
Kesalahan pada kode situs atau masalah server/hosting harus dilaporkan di pelacak masalah.  

Informasi status infrastruktur terjadwal tersedia di status.haskell.org dan informasi waktu aktif otomatis di auto-status.haskell.org . Masalah serius yang memerlukan tindakan segera harus dilaporkan ke admin@haskell.org atau di saluran IRC #haskell-infrastructure di libera.chat.  

__API Hackage__  
Hackage menyajikan sebagian besar sumber daya dalam format JSON dan HTML. Hackage juga menyediakan dokumentasi API situs yang dihasilkan secara otomatis . Operasi inti klien yang berinteraksi dengan Hackage sebagai repositori harus dilakukan melalui pustaka hackage-security.  

__Berkontribusi pada pengembangan__  
Hackage-server ada di GitHub dan kami menerima kontribusi termasuk permintaan pull, laporan bug, dan permintaan fitur. Dokumentasi pengembang ada di README GitHub, termasuk panduan singkat untuk menjalankan instance server Anda sendiri, dan melakukan mirroring server pusat. Anda dapat mengajukan pertanyaan di milis cabal-devel#hackage atau di IRC di saluran libera.chat.  

__Kredit__ 
Kode program Hackage saat ini dipelopori oleh Well-Typed . Situs web ini dikelola oleh para sukarelawan dari komunitas Haskell, dengan dukungan dari Haskell Foundation. Hosting disediakan oleh DigitalOcean dan CDN real-time oleh Fastly.  

---
## Attribute  
- Merupakan dokumentasi repositori paket pusat komunitas Haskell (daring sejak Januari 2007)

---
## Example  
1. Membuat tarball rilis standar dengan cabal sdist
```
cabal check
cabal sdist
```
2. Mengunggah paket kandidat untuk uji coba sebelum rilis utama
```
cabal v2-haddock --haddock-for-hackage
cabal upload --candidate dist-newstyle/sdist/nama-paket-1.0.0.0.tar.gz
```
3. Mempublikasikan paket final ke indeks utama Hackage
```
cabal update
cabal upload dist-newstyle/sdist/nama-paket-1.0.0.0.tar.gz
```
4. Menentukan pengecualian kurasi di berkas .cabal (x-curation)
```
cabal-version:      3.0
x-curation:         uncurated
```
5. Mengambil metadata paket dalam format JSON dari API Hackage
```
curl -s -H "Accept: application/json" https://hackage.haskell.org/package/text \
  | head -c 200
```

---
## Security and Privacy  

Tidak ada

---
## Technical Summary 
- Format distribusi: Menerima tarball Cabal standar (sdist) dan menyajikan sumber daya dalam JSON serta HTML.
- Kurasi & versi: Mengacu pada PVP untuk paket terkurasi, dengan opsi pengecualian lewat x-curation dan pelacakan versi yang disarankan/dihentikan.

---
## Spesifications  
- Format arsip: Tarball terkompresi hasil Cabal sdist.
- Format API: JSON dan HTML (dengan dokumentasi API tergenerate).

---
## Compability

| Alat / Komponen | Cocok? | Keterangan singkat |
| :--- | :--- | :--- |
| `cabal-install` & `sdist` | Ya | Jalur utama membuat tarball dan menginstal paket dari Hackage. |
| `hackage-security` | Ya | Direkomendasikan untuk operasi klien terhadap repositori Hackage. |
| Pengelola paket distro Linux | Bersyarat | Bisa mengunduh/memasang sebagian paket, tapi tidak menggantikan alur rilis Hackage. |
| Penghapusan paket terbit | Kurang | Tidak didukung; harus rilis versi baru atau uji dulu sebagai kandidat. |  

---
## Reference   
- Haskell.org. (n.d.). Documentation. https://www.haskell.org/documentation/


 
  
