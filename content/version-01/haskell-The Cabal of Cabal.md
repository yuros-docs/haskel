---
date: 2026-12-27T09:00:00+07:00  
title: Kelompok Rahasia dari Kelompok Rahasia  
group: 3D  
sorts: 55  
terms: "programing"  
owner: Syah Bandan Nuzi  
description: Description of the Haskell programming language, The Cabal of Cabal
---

## General  
## 4. __Kelompok Rahasia dari Kelompok Rahasia__   

Albert Y. C. Lai, trebla [at] vex [dot] net
> ca·bal kata benda: muslihat dan intrik dari sekelompok orang yang bersatu secara rahasia dalam sebuah persekongkolan

Muslihat dan intrik Cabal yang tidak terdokumentasi atau kurang dikenal. Dan ini hanyalah beberapa di antaranya yang penting dan berguna!  

__Panduan Pengguna__  
Cabal punya panduan pengguna! Tahukah Anda? Tautan  
Namun, panduan itu tetap saja tidak memberi tahu Anda segalanya…  

__Default yang Salah__  
Bawaan .cabal/config seolah ingin Anda tidak pernah menulis kode di Haskell! Atau tidak pernah membaca dokumentasi dan tidak pernah melakukan profiling. Lihat baris-baris ini:
```
-- library-profiling: False
...
-- documentation: False
```
Ini adalah kesalahan yang mahal. Suatu hari, Anda akan menginginkan dokumentasi pustaka di diska keras Anda sendiri. Suatu hari, Anda akan membutuhkan profiling. Ketika hari itu tiba, Anda harus mengalihkan fokus dan memasang ulang banyak paket. Memasang ulang itu lambat atau tidak aman: pilih salah satu.  

Untuk memperbaiki kesalahan ini, hapus komentar dan ubah baris-baris tersebut:  
```
library-profiling: True
...
documentation: True
```
(Paragraf ini mengasumsikan Anda memiliki hscolour.) Bahkan ini pun belum mengaktifkan tautan langsung (hyperlink) dari dokumentasi ke kode sumber berwarna. Pada cabal-install ≤ 1.18, tidak ada baris konfigurasi untuk itu; Anda harus mengetik cabal install --haddock-hyperlink-source secara manual setiap kali, setiap saat. Pada cabal-install ≥ 1.20, bagian konfigurasi yang relevan adalah:  
```
-- requires cabal-install ≥ 1.20
haddock
  ...
  hyperlink-source: True
  ...
```
Oke, sekarang Anda sudah menyesuaikan konfigurasi dan siap menelan pil pahit lalu memasang ulang. Ini adalah kebijakan bumi hangus yang lambat dan aman. Jangan tunduk pada sunk cost fallacy (kekeliruan biaya hangus).  
1. Pahami cara saya menghapus paket. Bahkan, pahami keseluruhan mekanismenya.  
2. Kita akan menghapus semua paket user. Kebijakan bumi hangus yang lambat dan aman. Jangan tunduk pada sunk cost fallacy.  
3. Oleh karena itu, sebelum menghapus, catatlah paket mana saja yang tidak berasal dari GHC dan Haskell Platform (jika Anda memilikinya) yang ingin Anda pasang kembali setelah penghapusan.  
Jangan mencatat paket dari installer GHC dan Haskell Platform—paket-paket itu sudah menyertakan dokumentasi, profiling, penautan dinamis, semuanya. Hanya cabal-install yang menonaktifkan semuanya, seolah-olah membenci pemrogram Haskell.  
4. Hapus: hapus direktori metadata yang sesuai, $HOME/.ghc/arch-ghcversion.  
5. Pasang kembali: Gunakan cabal install untuk memasang kembali paket-paket yang sudah Anda catat. Jangan gunakan beberapa perintah. Gunakan satu perintah tunggal untuk seluruh daftar, agar cabal-install dapat menghitung satu himpunan yang koheren. Contoh:
`cabal install --haddock-hyperlink-source lens netwire hxt hxt-http`  
(Jika Anda tidak memiliki hscolour, --haddock-hyperlink-source tidak berlaku.)

__Kunci Versi Pustaka__  
Keberadaan beberapa versi atau instans dari sebuah pustaka secara bersamaan itu bermasalah, lihat penipuan pigeon-drop saya. Tidak ada yang namanya “upgrade”; yang ada hanya pasang ulang dan pasang lebih banyak lagi.

Untuk melindungi dari beberapa versi atau instans bytestring dan containers (misalnya) saat cabal install, tambahkan flag berikut:  
`--constraint="bytestring installed" --constraint="containers installed"`  
atau masukkan baris-baris ini ke dalam $HOME/.cabal/config:  
```
constraint: bytestring installed
constraint: containers installed
```
Daftar lengkap untuk Haskell Platform ada di artikel Haskell Platform saya.  

__Optimasi Lebih Lanjut__  
Bawaan .cabal/config mengatur optimasi ke  
`-- optimization: True`  

Ini berarti meneruskan -O ke GHC. Apakah Anda ingin -O2 sebagai gantinya? Tanpa opsi baris perintah? Anda dapat mengubah baris konfigurasi tersebut menjadi:  
`optimization: 2`  

Benar sekali, nilainya tidak harus berupa boolean! Daftar lengkap nilai yang valid adalah: False, false (akan menimbulkan peringatan), 0, True, true (akan menimbulkan peringatan), 1, 2.  

__Haskell 2010__  
Cabal biasanya menyuruh GHC untuk menggunakan Haskell 98. Inilah mengapa beberapa berkas diterima saat menggunakan GHC secara manual tetapi ditolak saat menggunakan Cabal. Untuk memperbaiki kesalahan ini: Di dalam berkas project.cabal, di bawah setiap bagian library dan bagian executable, tambahkan field yang tidak terdokumentasi ini:  
`default-language: Haskell2010`  

Sebagai konsekuensi dari penggunaan pengaturan ini, ada baiknya juga meminta versi Cabal 1.10 atau lebih tinggi di bagian global (paling atas):  
`cabal-version: >=1.10`  

Jadi beginilah tampilannya pada contoh berkas project.cabal:  
```
name: dummy
version: 1.1
cabal-version: >= 1.10
build-type: Simple
author: Albert Y. C. Lai
category: Dummy
synopsis: Example executable and example library.

executable dummy
  main-is: dummy.hs
  build-depends: base >= 4
  default-language: Haskell2010

library
  exposed-modules: Dummy
  build-depends: base >= 4
  default-language: Haskell2010
```  
Signifikansinya dicontohkan oleh berkas berikut, yang menggunakan fitur-fitur baru Haskell 2010 di sana-sini. Seperti yang disebutkan, berkas ini biasanya diterima oleh GHC, tetapi biasanya ditolak lewat Cabal, kecuali jika Anda menambahkan baris di atas.  
```
import Data.Set(empty, minView)

-- foreign declarations
foreign import ccall abort :: IO ()

-- pattern guards
f s | Just (x, s1) <- minView s = x
    | Nothing <- minView s = "empty"

-- do and if-then-else
main = do
  if False
  then abort
  else putStrLn (f empty)
```
Dan field valid apa lagi yang tidak terdokumentasi yang bisa Anda gunakan di berkas project.cabal? Ini membawa kita ke…  

__Field di project.cabal__  
Untuk mengetahui lebih banyak field valid yang tidak terdokumentasi di project.cabal, sengaja tambahkan field (dan nilai) yang tidak valid di bawah bagian yang diinginkan, lalu jalankan cabal configure.  

__Batasan Majemuk (Compound Constraints)__  
Batasan versi dapat mencampur && (presedensi lebih tinggi) dan || (presedensi lebih rendah), serta menggunakan tanda kurung untuk menimpa presedensi. Contoh:  
`base  ==10.*  ||  <9 && (<3 || >4)  ||  ==12.*`  

__Dan Pembatasan Modul__  
Sejak Cabal 1.20 dan GHC 7.10, Anda dapat membatasi modul mana dari sebuah paket yang boleh digunakan beserta penggantian nama (renaming), atau menambahkan alias, langsung di dalam field build-depends.  
Contoh hanya menambahkan beberapa alias modul:  
```
build-depends: base with (Data.List as List, System.IO as IO),
               containers
```
Contoh hanya mengizinkan beberapa modul, dengan beberapa penggantian nama:
```
build-depends: base,
               containers (Data.Set, Data.Map.Strict as M)
```
Sejauh ini sebenarnya ada di panduan pengguna. Yang lupa mereka sebutkan adalah: di mana Anda juga menentukan batasan versi? Jawabannya:  
```
build-depends: base >= 4.8 && <4.9 with (Data.List as List, System.IO as IO),
               containers >=0.5 && < 0.6 (Data.Set, Data.Map.Strict as M)
```

__Repositori Lokal__  
Anda dapat menghosting repositori paket tambahan di sistem berkas Anda! Dan ya, itu jamak—Anda bisa memiliki lebih dari satu.  

Misalnya, satu repositori berada di /home/trebla/must-have, dan memiliki paket-paket berikut: doggie 1.0, kitteh 1.1, kitteh 1.2. Berikut tata letak sistem berkas yang diharapkan di /home/trebla/must-have:  
- doggie/1.0/doggie-1.0.tar.gz  
kitteh/1.1/kitteh-1.1.tar.gz  
kitteh/1.2/kitteh-1.2.tar.gz    

- 00-index.tar, yang mengarsipkan (urutan tidak penting):  
  - doggie/1.0/doggie.cabal  
    kitteh/1.1/kitteh.cabal  
    kitteh/1.2/kitteh.cabal  

preferred-versions  
Berkas ini opsional. Isinya dapat memuat preferensi versi, agar beberapa paket secara bawaan memilih versi yang bukan terbaru. Semantiknya sama seperti --preference di baris perintah. Berikut contohnya:
```
-- this is a comment
doggie < 2 || >= 5
kitteh > 1 && < 6
```
Tidak apa-apa memiliki berkas lain demi kenyamanan Anda sendiri.  
Tata letak sistem berkas ini berbeda dari repositori jarak jauh yang dijelaskan berikutnya, dan bukan sekadar karena 00-index.tar tidak dikompresi di sini. Bukankah Anda menyukai inkonsistensi yang tidak perlu?

Dan berikut baris di .cabal/config untuk menggunakan repositori tersebut:  
`local-repo: /home/trebla/must-have`  
Anda dapat menggunakan banyak repositori lokal. Cukup tambahkan lebih banyak baris local-repo.  

cabal-install akan menambahkan berkas 00-index.cache ke repositori untuk keperluannya sendiri. Anda tidak perlu repot merawatnya. Cukup jaga agar 00-index.tar tetap mutakhir, dan cabal-install akan melakukan hal yang benar.  
Anda tidak perlu menjalankan cabal update untuk perubahan pada repositori lokal.  

__Repositori Jarak Jauh__
Anda juga dapat menghosting dan/atau menggunakan repositori paket jarak jauh tambahan! Dan ya, itu juga jamak—Anda bisa memiliki lebih dari satu.

Misalnya, satu repositori berada di [http://aminal-libs.com/kittehdoggie/](http://aminal-libs.com/kittehdoggie/), dan memiliki paket-paket berikut: doggie 1.0, kitteh 1.1, kitteh 1.2. Berikut jalur relatif berkas yang diharapkan:  
- package/doggie-1.0.tar.gz  
package/kitteh-1.1.tar.gz  
package/kitteh-1.2.tar.gz

- 00-index.tar.gz, which tars up and compresses (order unimportant):
  - doggie/1.0/doggie.cabal  
    kitteh/1.1/kitteh.cabal  
    kitteh/1.2/kitteh.cabal

preferred-versions  
Berkas ini opsional. Isinya dapat memuat preferensi versi, agar beberapa paket secara bawaan memilih versi yang bukan terbaru. Semantiknya sama seperti --preference di baris perintah. Berikut contohnya:  
```
-- ini komentar
doggie < 2 || >= 5
kitteh > 1 && < 6
```
Tidak apa-apa memiliki berkas lain demi kenyamanan Anda sendiri.  

Tata letak ini berbeda dari repositori lokal yang dijelaskan sebelumnya, dan bukan sekadar karena 00-index.tar.gz dikompresi di sini. Selain itu, ini berbeda dari Hackage: cabal-install memiliki kode khusus untuk mendeteksi URL hackage.haskell.org/packages/archive dan menghitung jalur secara berbeda. Bukankah Anda menyukai inkonsistensi yang tidak perlu?  

Dan berikut baris di .cabal/config untuk menggunakan repositori tersebut. Pertama, Anda harus memilih nama; bebas dan cukup harus unik. Misalnya Anda memilih “catdog”. Maka barisnya adalah:  
`remote-repo: catdog:http://aminal-libs.com/kittehdoggie`  
Anda dapat menggunakan banyak repositori jarak jauh. Cukup tambahkan lebih banyak baris remote-repo dan beri nama. (Sebenarnya, Anda sudah punya satu untuk Hackage.) Dan tidak harus http://, bisa juga file://.  

Anda perlu menjalankan cabal update untuk repositori jarak jauh. Ini mengunduh dan men-cache 00-index.tar.gz. Jelajahi .cabal/packages untuk melihat apa yang di-cache di sana.  

__cabal install ≠ Setup install__  
Banyak orang menggunakan idiom ini di dalam pohon sumber untuk membangun dan memasang:
```
cabal configure
cabal build
cabal install
```
Idiom ini adalah mitos urban, alias kesalahan yang populer. Langkah ke-3, cabal install, mengulang langkah ke-1 dan ke-2, di samping hal lainnya. Kerja berulang ini tampak tidak berbahaya sejauh ini, sampai suatu hari Anda membutuhkan opsi non-bawaan:
```
cabal configure --prefix=/nondefault --flags=debug
cabal build
cabal install
```
Wus! Opsi yang susah payah Anda ketikkan hilang tak berbekas. Langkah ke-3, cabal install tanpa opsi, mengulang cabal configure tanpa opsi. Opsi Anda terhapus.  
Idiom yang benar adalah:  
```
cabal configure --prefix=/nondefault --flags=debug
cabal build
[cabal haddock [--hyperlink-source]]
cabal copy
cabal register
```
atau cukup
`cabal install --prefix=/nondefault --flags=debug [--enable-documentation [--haddock-hyperlink-source]]`  
Ini menutup saran praktisnya. Namun ceritanya tidak berhenti di sini.  
Mitos urban tersebut kemungkinan muncul dari analogi ini:
| Makefile | Setup.hs |
| :--- | :--- |
| `./configure` | `Setup configure` |
| `make` | `Setup build` |
| `make install` | `Setup install` |  

Dan Anda mungkin mengira hal itu akan terbawa ke cabal, bukan? Tidak:  
- Setup install tidak mengulang Setup configure atau Setup build
- Bawaan Setup adalah --global, sedangkan bawaan cabal adalah --user (lihat SICP saya)

Bukankah Anda menyukai inkonsistensi yang tidak perlu?

Jadi mengapa mereka memilih nama cabal install untuk perintah serba-bisa tersebut? Mungkin karena analogi lain:  
| Debian | Cabal |
| :--- | :--- |
| `apt-get update` | `cabal update` |
| `apt-get install that-package` | `cabal install that-package` |
| `apt-get upgrade` | `cabal upgrade` (deprecated) |  

Program cabal berusaha terlalu keras untuk memakai analogi Makefile dan analogi Debian secara bersamaan. Analogi itu seperti narkoba.  

__Pustaka Bersama, Pustaka Bertaut Dinamis__  
Bawaan Cabal soal apakah akan membangun pustaka dinamis adalah cerita yang sangat rumit, bergantung pada versi Cabal, versi GHC, dan OS.  
| | **Cabal ≤ 1.16** | **Cabal ≥ 1.18** |
| :--- | :--- | :--- |
| **GHC ≤ 7.6** | `False` | `False` |
| **GHC ≥ 7.8** | `False` | **Linux:** `True`<br>**Mac OS X:** `True`<br>**Windows:** `False` |  

Hal ini karena:  
- Mulai dari GHC 7.8, interpreter dan Template Haskell memanggil pemuat pustaka dinamis milik OS untuk memuat pustaka. (Sebelumnya, keduanya memakai pemuat buatan sendiri untuk memuat pustaka statis.) Kecuali untuk Windows, yang masih menunggu satu bagian terakhir yang belum selesai.  
- Oleh karena itu, semua pustaka harus memiliki versi dinamis yang dibangun. Cabal baru tahu cara melakukan ini mulai versi 1.18. (Cabal 1.16 tidak mungkin mengetahuinya.)  
Cerita lengkapnya ada di tautan.

Cerita yang rumit ini jelas hanya rasa sakit masa transisi. Lambat laun, tidak ada lagi yang memakai Cabal ≤ 1.16 (sekarang pun sudah banyak yang di 1.20); lambat laun, tidak ada lagi yang memakai Windows—versi Windows juga akan mengaktifkan pustaka dinamis. Ketika hari itu tiba, tidak seorang pun akan menemui masalah.

Rasa sakit masa transisi itu akan berlalu. Sementara itu, masalah ini bisa muncul sebagai pesan galat linker “cannot find” yang misterius, bahkan saat Anda tidak memakai ghci atau Template Haskell. Begini caranya:  
1. Pasang GHC 7.8 saja (yakni bukan sebagai bagian dari Haskell Platform).
2. Masih menggunakan cabal-install 1.16, pasang beberapa pustaka secara langsung maupun tidak langsung. Ini menyebabkan pustaka terpasang tanpa versi dinamis.  
Cara paling berbahaya untuk memasang pustaka secara tidak langsung, di belakang punggung Anda: ` cabal install cabal-install`
Ini menarik masuk: HTTP, mtl, network, parsec, random, stm, text, zlib, versi ke-2 dari Cabal (bagian pustakanya), dan versi ke-2 dari transformer.
3. Lalu dengan cabal-install yang lebih baru, pasang beberapa pustaka yang bergantung pada pustaka yang sudah terpasang di atas. Misalnya pasang async sekarang, yang bergantung pada stm di atas.  
cabal-install yang lebih baru mencoba membangun versi dinamis dari async. Ini memerlukan penautan terhadap versi dinamis stm. Namun versi dinamis stm tidak ada.
`/usr/bin/ld: cannot find -lHSstm-2.4.3-ghc7.8.3`
4. Atau, saat Anda memakai ghci dan mencoba memakai sebuah pustaka:
```
Prelude> import Control.Concurrent.STM

<no location info>:
    Could not find module ‘Control.Concurrent.STM’
    Perhaps you haven't installed the "dyn" libraries for package ‘stm-2.4.3’?
    Use -v to see a list of the files searched for.
```
Anda harus membangun ulang pustaka-pustaka yang tidak memiliki versi dinamis tersebut.  

Satu ons pencegahan lebih baik daripada satu pon pengobatan, bagi mereka yang belajar dari sejarah. Berikut beberapa praktik aman yang telah mencegah masalah di masa lalu, mencegah masalah ini hari ini, dan akan mencegah lebih banyak masalah di masa depan:  
- Tetaplah memakai Haskell Platform. Anda tidak akan pernah punya kesempatan memakai kombinasi yang tidak cocok antara GHC 7.8 dan cabal-install 1.16.  
Upgrade sepotong-sepotong dan troubleshooting yang mengikutinya adalah pekerjaan penuh waktu seorang administrator sistem. Apakah Anda punya waktu untuk pekerjaan penuh waktu seorang administrator sistem?  
- Kapan pun Anda meng-upgrade cabal-install, bangun di dalam sandbox, lalu salin keluar berkas .exe-nya untuk pemakaian sebenarnya. Buang pustaka-pustaka sampingan yang terpasang di belakang punggung Anda; pustaka tersebut sudah memicu masalah lain di masa lalu.
Jika Anda belum punya alat sandbox, Anda bisa melakukannya secara manual—lihat artikel saya.

---
## Attribute

Fokus pada Konfigurasi .cabal/config, constraint versi & modul, repo lokal/jarak jauh, perbedaan cabal install vs Setup install, dan pustaka dinamis

---
## Example
1. Menggabungkan pengaturan bawaan yang direkomendasikan di teks (dengan catatan cabal-install versi ≥ 1.20 untuk blok haddock dan hyperlink-source):
```
library-profiling: True
documentation: True
optimization: 2
constraint: bytestring installed
constraint: containers installed
local-repo: /home/trebla/must-have
remote-repo: catdog:http://aminal-libs.com/kittehdoggie

haddock
  hyperlink-source: True
```
2. Sesuai bagian Default yang Salah dan Kunci Versi Pustaka agar Cabal menghitung satu himpunan dependensi sekaligus tanpa membiarkan duplikasi versi bytestring atau containers:
```
cabal install --haddock-hyperlink-source \
  --constraint="bytestring installed" \
  --constraint="containers installed" \
  lens netwire hxt hxt-http
```
3. Sesuai bagian Haskell 2010 dan Dan Pembatasan Modul (cabal-version >= 1.10, default-language: Haskell2010, alias, dan pembatasan modul di build-depends):
```
name: dummy
version: 1.1
cabal-version: >= 1.10
build-type: Simple

library
  exposed-modules: Dummy
  default-language: Haskell2010
  build-depends:
    base >= 4.8 && < 4.9 with (Data.List as List, System.IO as IO),
    containers >= 0.5 && < 0.6 (Data.Set, Data.Map.Strict as M)
```
4. Sesuai bagian Repositori Lokal dan Repositori Jarak Jauh (format ekspresi rentang versi di berkas preferred-versions):
```
-- ini komentar
doggie < 2 || >= 5
kitteh > 1 && < 6
```
5. Sesuai bagian cabal install ≠ Setup install (hindari menutup cabal configure --prefix=... --flags=... dengan cabal install polos yang mengulang konfigurasi tanpa flag):
```
cabal configure --prefix=/nondefault --flags=debug
cabal build
cabal haddock --hyperlink-source
cabal copy
cabal register
```

---
## Security and Privacy

Tidak ada

---
## Technical Summary  
- Efek samping cabal install: Pada alur lama, cabal install polos bisa mengulang configure tanpa opsi dan menghapus flag non-bawaan (--prefix, --flags).
- Tata letak repo: Repo lokal memakai 00-index.tar (tanpa kompresi) dan local-repo; repo jarak jauh memakai 00-index.tar.gz dan remote-repo.

---
## Spesifications
- Nilai optimization di teks: False, false (warning), 0, True, true (warning), 1, 2.
- Konfigurasi: ~/.cabal/config (library-profiling, documentation, optimization, constraint, local-repo, remote-repo, blok haddock).

---
## Compability  

| Alat / Komponen | Cocok? | Keterangan singkat |
| :--- | :--- | :--- |
| `cabal-install` ≥ 1.20 + `hyperlink-source` | Ya | Sudah bisa diatur lewat config, tidak perlu ketik ulang terus. |
| `cabal install` + flag `configure` terpisah | Kurang | Flag bisa ketimpa kalau `install` dipanggil tanpa opsi ulang. |
| Repo lokal vs remote | Bersyarat | Sama-sama jalan, tapi format arsip indeksnya beda. |
| GHC 7.8 + `cabal-install` 1.16 | Kurang | Rawan bentrok pustaka dinamis dan error linker. |
| `Haskell Platform` (paket bawaan) | Ya | Lebih aman dari tambal-sulam paket terpisah di masa transisi. |

---
## Reference
- Haskell.org. (n.d.). Documentation. https://www.haskell.org/documentation/
