---
date: 2026-12-26T09:00:00+07:00  
title: Penyimpanan dan Identifikasi Paket yang dicabalisasi  
group: 3D   
sorts: 54  
terms: "programing"  
owner: Syah Bandan Nuzi  
description: Description of the Haskell programming language, storage and identification of serialized packages
---

## General 
## 3. __Penyimpanan dan Identifikasi Paket yang dicabalisasi__  

Albert Y. C. Lai, trebla [at] vex [dot] net  

Artikel ini menjelaskan di mana paket pustaka untuk GHC disimpan, bagaimana GHC mengingatnya, dan akibat-akibatnya. Cabal mencoba mengabstraksikan hal ini dari Anda, tetapi abstraksinya bocor. Anda akan menemui masalah. Anda mungkin sudah menemui masalah. Anda akan membutuhkan informasi ini untuk memecahkan masalah. Ketidaktahuan bukan lagi kebahagiaan. Anda akan tahu. Anda dipaksa untuk tahu.

Artikel ini berpusat pada Linux. Kisah Windows dan MacOS akan dibahas di masa mendatang, tetapi satu-satunya perbedaan nyata adalah organisasi direktori.

Judul artikel ini secara sengaja dan nakal dibuat agar menghasilkan akronim SICP.

__Global vs Pengguna__  
Anda memiliki pilihan untuk menginstal paket sebagai global atau pengguna; satu pilihan untuk satu paket. Di sebagian besar lingkungan, global berarti berada di direktori seluruh sistem dan memerlukan hak istimewa yang ditingkatkan untuk menginstal dan menghapus instalasi, dan pengguna berarti berada di bawah direktori home Anda dan memerlukan hak istimewa Anda untuk menginstal dan menghapus instalasi.  

> Pengecualian dimungkinkan melalui pengaturan yang cerdik. Faktanya saya menggunakannya: saya memiliki direktori seluruh sistem yang sesuai, sehingga global memerlukan hak istimewa saya, bukan hak istimewa yang ditingkatkan, untuk menginstal dan menghapus instalasi. Berikut adalah pengecualian lain, meskipun saya tidak menggunakannya: “direktori seluruh sistem” dapat dikonfigurasi, dan Anda dapat mengonfigurasinya agar berada di bawah direktori home Anda.

Pilihan selalu dibuat, bahkan ketika Anda tidak sadar. Pilihan tersebut memengaruhi penyimpanan, identifikasi, dan bahkan apakah paket tersebut diabaikan atau tidak. Anda tidak boleh tidak sadar. Ketika Anda tidak sadar, berikut adalah pilihan otomatis yang umum, bergantung pada cara Anda menginstal:  
| Cara | Pilihan | Catatan |
| :--- | :--- | :--- |
| Bawaan GHC | global | |
| Bawaan Haskell Platform | global | Dapat ditimpa jika dibangun dari sumber |
| `Setup.hs` atau `Setup.lhs` | global | Lihat perbedaannya dengan opsi berikutnya |
| `cabal install` | user | Lihat perbedaannya dengan opsi sebelumnya |
| Distro Linux | global | |
| Menulis `package.conf` sendiri dengan magnet, pisang, lensa, amplop, dan kawat berduri | Artikel singkat ini tidak menawarkan hal baru untukmu | |  

Salah satu poin dari pembedaan antara lingkup global dan lingkup pengguna adalah bahwa paket global tidak boleh bergantung pada paket pengguna. (Sebaliknya, hal tersebut diperbolehkan.) Jadi, sebagai contoh, saat menyusun paket yang akan diinstal secara global, semua paket pengguna untuk sementara diabaikan.  

__Penyimpanan__  
Nama jalur dari file-file sebuah paket diturunkan dari cara paket tersebut dipasang, nama paket, versi, dan untuk versi GHC mana paket tersebut dibangun.  
> Versi GHC diperlukan karena file pustaka sensitif terhadapnya.  

Sebagai contoh, sebuah paket bernama “HUnit”, versi 1.2.2.1, yang dibangun untuk GHC 6.12.3. Misalkan prefix adalah direktori berikut tergantung pada cara Anda memasang sebuah paket:  
| Kasus | prefix = |
| :--- | :--- |
| user | `$HOME/.cabal` |
| global dari distro Linux | `/usr` |
| global dari GHC | Tidak tersedia, lihat di bawah |
| global lainnya | `/usr/local` |  

Maka file-file paket disimpan di:  
| jenis file | direktori |
| :--- | :--- |
| file pustaka (`*.hi`, `*.a`, `*.so`, `*.lib`) | `prefix/lib/HUnit-1.2.2.1/ghc-6.12.3` |
| file data | `prefix/share/HUnit-1.2.2.1` |
| lisensi, dokumentasi | `prefix/share/doc/HUnit-1.2.2.1` |
| berkas dapat dieksekusi | `prefix/bin` |  

Paket-paket yang disertakan bersama GHC, bersama dengan GHC itu sendiri, disimpan sedikit berbeda. Menggunakan GHC 6.12.3, array-0.3.0.1 misalnya:  
| jenis file | direktori |
| :--- | :--- |
| file pustaka (`*.hi`, `*.a`, `*.so`, `*.lib`) | `/usr/local/lib/ghc-6.12.3/array-0.3.0.1` |
| file data | `/usr/local/lib/ghc-6.12.3` |
| lisensi, dokumentasi | `/usr/local/share/doc/ghc/html/libraries/array-0.3.0.1` |
| berkas dapat dieksekusi | `/usr/local/bin` |  

Ubah /usr/local menjadi /usr jika Anda memperoleh GHC dari distro Linux Anda.  

Penyimpangan selalu mungkin terjadi karena ada jutaan kenop konfigurasi. Pada akhirnya, tidak masalah karena GHC menyimpan metadata untuk mencatat nama jalur lengkap, per paket, dan per jenis file. Lihat bagian berikutnya.

__Identifikasi__  
GHC menyimpan metadata untuk mengidentifikasi paket apa saja yang terpasang dan di mana letaknya; GHC tidak menghitung isi direktori untuk menemukan paket, bertentangan dengan kepercayaan umum. Jika metadata tidak mencatat sebuah paket, maka paket tersebut tidak terpasang, titik, keberadaan file tidak relevan. Dan jika metadata mencatat sebuah paket, maka paket tersebut terpasang, menghapus file tidak menjadikannya tidak terpasang.

Selain itu, GHC hanya mengidentifikasi paket yang berisi pustaka, karena GHC hanya membutuhkan pustaka tersebut. Sebagai contoh, `alex` adalah paket yang hanya berisi berkas dapat dieksekusi, dan GHC tidak mengidentifikasinya.

Cabal tidak menyimpan metadata tersebut. Cabal memanggil GHC untuk mengambil dan mengatur metadata. (Anda juga bisa.) Sebagai konsekuensi mudahnya, tidak ada yang melacak paket yang hanya berisi berkas dapat dieksekusi seperti `alex` (kecuali distro Linux Anda melacaknya).

Gunakan perintah `ghc-pkg list` untuk mengetahui ringkasan metadata. Perintah ini menampilkan paket apa saja, versi berapa, yang terpasang. Sebenarnya ini adalah dua daftar: satu untuk yang terpasang secara global, dan satu untuk user.

Gunakan perintah `ghc-pkg describe` untuk melihat catatan rinci dari sebuah paket, misalnya `ghc-pkg describe network` untuk paket “network”. Keluasan metadata tersebut mengesankan. Metadata itu mencakup lokasi file-file penting dari paket tersebut (kecuali berkas dapat dieksekusi). Yang sangat menarik dalam artikel ini adalah:
```
id: network-2.2.1.7-ea4c90e3415be421311952f340195f0d

depends: base-4.2.0.2-5fc3ebcb886ceae9a06b0bab7e8d4680
         parsec-2.1.0.1-ea096577115d95b0cfde0225e2011564
```
Anda juga dapat menggunakan `ghc-pkg field network id` dan `ghc-pkg field network depends` untuk melihat kedua bagian itu saja.

`id` memiliki nama paket, versi, dan deretan angka heksadesimal panjang sejak GHC 6.12.*. (Angka heksadesimal panjang milik Anda mungkin berbeda.) Dependensi juga menggunakan `id` panjang serupa dari paket-paket lain. Angka heksadesimal panjang tersebut adalah hash yang dihitung dari ABI paket tersebut, yang berarti file `*.hi` dari modul yang diekspos; hal ini dijelaskan di bagian berikutnya, tetapi sebagai pratinjau, file tersebut berisi hal-hal yang diekspor, tetapi ada juga yang lain, seperti beberapa hal yang diimpor juga, secara paradoksal.

Terakhir, lokasi metadata juga tercantum dalam `ghc-pkg list`. Biasanya, dengan asumsi versi GHC 6.12.3:

Metadata global berada di salah satu dari (tergantung dari mana Anda mendapatkan GHC):
- /usr/local/lib/ghc-6.12.3/package.conf.d
- /usr/lib/ghc-6.12.3/package.conf.d
- /var/lib/ghc-6.12.3/package.conf.d
- /etc/ghc-6.12.3/package.conf.d

Metadata user berada di $HOME/.ghc/arch-6.12.3/package.conf.d tergantung pada platform komputer Anda, misalnya arch = i386-linux untuk Linux x86 32-bit.

__ABI Hash__  
Sejak GHC 6.12.*, setiap paket yang terpasang diberi angka heksadesimal panjang untuk identifikasi unik di luar nama dan versi; ketiganya bersama-sama membentuk `id` paket tersebut. Angka panjang tersebut adalah hash kriptografi dari file `*.hi` milik modul-modul yang diekspos. File `*.hi` mendefinisikan kompatibilitas pada tingkat biner atau tingkat ABI, sehingga hash tersebut mencerminkannya secara probabilistik.  

Sebagai contoh, jika Anda memiliki dua instans paket X versi 5.0 yang terpasang (satu global, satu user), dan `id` mereka masing-masing adalah
```
X-5.0-12cb3a153b7c612a838aff6c3ebaf767
X-5.0-3c7ab2fe167671b185e18f065db9d369
```
maka keduanya jelas tidak dapat saling menggantikan. Inilah sebabnya ketika paket lain Y bergantung pada X, Cabal hanya memilih satu instans X dan mencatat `id` lengkap dari pilihan yang dibuat, sehingga nantinya GHC dapat menggunakan catatan tersebut untuk pemeriksaan kewajaran.

Sebaliknya, jika kedua instans X tersebut sama-sama
```
X-5.0-12cb3a153b7c612a838aff6c3ebaf767
X-5.0-12cb3a153b7c612a838aff6c3ebaf767
```
maka keduanya sangat mungkin dapat saling menggantikan dan biasanya tidak menimbulkan masalah.  

Pertanyaannya sekarang adalah apa isi file `*.hi` dan mengapa paket yang sama `X-5.0`dengan kode sumber yang persis sama, dan dikompilasi oleh kompilator yang sama pula dapat menghasilkan file `*.hi` dan hash yang berbeda. Hal ini bahkan lebih membingungkan jika Anda sudah mengetahui bahwa file `*.hi` menyatakan apa saja yang diekspor, dan menalar bahwa mengekspor nama serta tipe yang sama seharusnya menghasilkan file `*.hi` dan hash yang identik.

Pemahaman tentang file `*.hi` ini sudah memadai ketika optimasi dimatikan. Namun segalanya menjadi menarik ketika optimasi dinyalakan; memang Cabal menyalakan `-O` secara bawaan, dan beberapa paket lebih jauh menentukan `-O2`.

Inlining kode lintas batas modul dan bahkan lintas batas paket sangat diperlukan untuk memicu optimasi yang sangat dibutuhkan seperti fusion dan deforestation. Paket-paket berperforma tinggi yang terkenal seperti `bytestring` sepenuhnya bergantung padanya (paket ini juga menentukan `-O2`). Bagaimana Anda melakukan inlining kode lintas modul dan tetap memiliki kompilasi terpisah? Dengan memasukkan kode aktual, bukan sekadar nama dan tipe, ke dalam file `*.hi`.

Sekarang karena kode internal modul juga muncul di file `*.hi`, kita memiliki dua lereng licin.

Lereng licin pertama. Misalkan paket X bergantung pada W; maka melalui inlining transitif, sebagian kode internal W muncul di file `*.hi` milik X. Membangun versi X yang sama terhadap versi W yang berbeda berimplikasi pada hash X yang berbeda. Namun ini menjadi lebih menarik. Misalkan paket X bergantung pada W, dan W bergantung pada V; maka bahkan sebagian kode internal V juga dapat muncul di file `*.hi` milik X. Jadi meskipun Anda mengunci versi X dan versi W, hash X masih bisa bervariasi hanya dengan memvariasikan versi V.

Lereng licin kedua. Sekarang karena kode muncul di file `*.hi`, Anda bahkan tidak perlu memvariasikan versi paket. Mengutak-atik flag optimasi tertentu saja sudah mengubah kode yang dihasilkan dan memengaruhi file `*.hi` serta hash.

Berbahaya, ya? Banyak akibat tak terduga yang menyusul dan dijelaskan di bagian-bagian berikutnya.

__Di Luar Global vs User__  
Sejauh ini saya baru membahas dua basis data metadata: global dan user. Basis data tambahan didukung dengan menambahkan opsi baris perintah, dan begitulah cara sandboxing bekerja. Jadi, Anda juga bisa melakukan sandboxing secara manual.

Sebuah basis data dapat berada dalam salah satu dari dua format:
- Sebuah file teks, Anda harus menginisialisasinya dengan
`echo '[]' > /database1  # or equivalent`

Secara umum, file tersebut berisi literal daftar metadata paket.  

- Sebuah direktori, Anda harus menginisialisasinya dengan
`mkdir /database1  # or other ways to make it exist and empty
ghc-pkg --package-db=/database1 recache`

Secara umum, direktori tersebut berisi file-file teks metadata paket dan sebuah file biner package.cache yang men-cache semuanya. Ini adalah format yang digunakan oleh basis data global dan user.

Misalkan Anda memiliki basis data tambahan /database1 (bisa berupa file teks atau direktori, seperti yang disebutkan), maka opsi baris perintah untuk menggunakannya adalah:
| | |
| :--- | :--- |
| `cabal install/configure` | `--package-db=/database1 --prefix=/files1` |
| `ghc/ghci` | `-package-db=/database1` |
| `ghc-pkg` | `--package-db=/database1` atau `--global --user --package-db=/database1` (tergantung apakah Anda ingin menyertakan global dan user, tetapi waspadai bug ini) |  
> Tidak ada salah ketik di tabel tersebut, memang benar satu tanda hubung di satu kasus dan dua tanda hubung di kasus lainnya. Bukankah Anda menyukai inkonsistensi yang tidak perlu? (Lebih baik lagi, pada versi GHC 7.4 dan sebelumnya, namanya package-conf, bukan package-db. Ini berarti ada 3 bentuk untuk diingat karena cabal selalu menggunakan --package-db. Bersyukurlah tidak semua dari 4 kombinasi tersebut digunakan.)

Saat menggunakan basis data tambahan, saya menyarankan menggunakan --prefix khusus yang menyertainya. Tanpa itu, cabal akan menaruh file di $HOME/.cabal, yang kemungkinan besar bukan yang Anda inginkan saat menggunakan basis data tambahan. Tapi itu terserah Anda.

Anda bisa menumpuk lebih banyak basis data tambahan, seperti ini:
|  |  |
| :--- | :--- |
| `cabal install/configure` | `--package-db=/database1 --package-db=/database2 --prefix=/files2` |
| `ghc/ghci` | `-package-db=/database1 -package-db=/database2` |
| `ghc-pkg` | `--package-db=/database1 --package-db=/database2` atau `--global --user --package-db=/database1 --package-db=/database2` |  

Prioritas berjalan mundur: `/database2` memiliki prioritas tertinggi (dan juga tempat `cabal` mendaftarkan paket), lalu `/database1`, lalu secara implisit `user`, lalu secara implisit `global`. (Kecuali bahwa `ghc-pkg` tidak melakukan `user` atau `global` secara implisit seperti yang lain, kecuali terkadang memang begitu. Bukankah Anda menyukai inkonsistensi yang tidak perlu? Jika Anda bingung di sini, itu bukan salah Anda.) Secara umum, yang berada lebih akhir di baris perintah memiliki prioritas lebih tinggi. Beginilah cara tumpang tindih diselesaikan (misalnya, ketika dua basis data memiliki `HUnit-1.1`).  

Jika Anda menginginkan prioritas non-standar, berikut contohnya: `user` tertinggi, lalu `/database1`, lalu `global`:
|  |  |
| :--- | :--- |
| `cabal install/configure` | `--package-db=clear --package-db=global --package-db=/database1 --package-db=user` |
| `ghc/ghci` | `-clear-package-db -global-package-db -package-db=/database1 -user-package-db` |
| `ghc-pkg` | `--global --package-db=/database1 --user` |  

`--package-db=clear` dan `-clear-package-db` keduanya berarti “bersihkan tumpukan, bangun ulang dari opsi-opsi berikutnya”. Dengan begitu kita bisa mengontrol urutan tumpukan secara eksplisit.

Beberapa orang ingin menonaktifkan `user` saat melakukan sandboxing; tampaknya semua penulis sandboxer umum melakukannya, tidak hanya pada diri mereka sendiri tetapi juga pada semua orang. (Saya tidak mengerti mengapa. Mungkin mereka mengasumsikan bahwa semua orang membuat `user` berantakan, oleh karena itu harus dihindari. (Ah tapi, bagaimana mungkin sandbox yang berantakan lebih baik?) Namun saya berasumsi bahwa Anda, setelah membaca artikel ini, bijaksana dengan `user`, sehingga dapat digunakan kembali dan bermanfaat.) Jika Anda ingin menonaktifkannya, berikut contohnya:
|  |  |
| :--- | :--- |
| `cabal install/configure` | `--package-db=clear --package-db=global --package-db=/database1` |
| `ghc/ghci` | `-clear-package-db -global-package-db -package-db=/database1` (ada pintasan: `-no-user-package-db -package-db=/database1`) |
| `ghc-pkg` | `--global --package-db=/database1` |  
> Menonaktifkan `global` dengan cara serupa juga bisa dilakukan, tetapi tidak praktis. Paket-paket dasar GHC berada di sana.  

Semua basis data kustom dan urutan tersebut juga dapat ditentukan ke GHC melalui variabel lingkungan `GHC_PACKAGE_PATH`. Namun, `cabal` dengan keras kepala menolak bekerja sama dengannya.  
Anda dapat membaca lebih lanjut di Panduan Pengguna GHC, bagian ini.  

__Korolari: Menghapus Paket__  
Untuk menghapus sebuah paket, langkah paling penting adalah menggunakan ghc-pkg unregister untuk memperbarui metadata; menghapus file hanyalah perhatian sekunder. Jika sebuah paket sebaiknya belum dihapus karena paket lain bergantung padanya, Anda juga akan diberi tahu dan ditolak oleh ghc-pkg unregister. Jadi sangat penting untuk tidak menghapus file terlebih dahulu.

(Jika paket lain bergantung pada paket yang ingin Anda hapus, Anda punya pilihan untuk menyerah atau menghapus paket-paket lain tersebut. Pilihan kedua mengharuskan Anda menghitung dan mengeksekusi penutupan transitif secara manual.)

Berikut contohnya. Saya menghapus paket bernama “binary-search” versi 0.0. Paket itu dibangun untuk GHC 6.12.3 dan dipasang sebagai user.  
1. `ghc-pkg unregister binary-search-0.0`
Namun waspadai bug ini.
2. `rm -rf $HOME/.cabal/lib/binary-search-0.0/ghc-6.12.3`
3. Mungkin Anda juga berencana untuk  
   `rm -rf $HOME/.cabal/lib/binary-search-0.0`    
   `rm -rf $HOME/.cabal/share/doc/binary-search-0.0`  
Anda boleh melanjutkan jika Anda hanya memiliki satu versi GHC atau versi GHC Anda yang lain tidak mendaftarkan binary-search-0.0.

Terkadang metadata Anda kacau — tetapi syukurlah kekacauan itu terbatas pada paket-paket user — dan Anda ingin menghapus semua paket user untuk memulai ulang secara bersih. Beberapa orang mengira rm -rf $HOME/.cabal sudah cukup. Itu tidak cukup dan tidak perlu: tidak cukup karena gagal menghapus kekacauan metadata, dan tidak perlu karena, jika Anda berencana memasang ulang paket yang sama juga, Anda tidak mengosongkan ruang disk secara permanen. Syarat perlu dan cukupnya adalah  
`rm -rf $HOME/.ghc/arch-ghcversion`  

di mana arch bergantung pada platform komputer Anda dan ghcversion bergantung pada versi GHC Anda; tetapi Anda bisa menggunakan ls sederhana untuk mengetahuinya.

__Korolari: cabal install sebagai root__  
sudo cabal install dan cara lain menjalankan cabal install sebagai root justru melakukan kebalikan dari apa yang banyak orang duga tanpa memeriksa. Untuk melihat hal ini, ingatlah bahwa pilihan global/user adalah user karena Anda tidak menyebutkan --global. User tersebut kebetulan adalah akun bernama “root” dengan $HOME berupa “/root”. Dari situ dapat disimpulkan bahwa:  
| | **anggapan** | **kenyataan** |
| :--- | :--- | :--- |
| **penyimpanan** | `/usr/local/bin`, `/usr/local/lib`, … | `/root/.cabal/bin`, `/root/.cabal/lib`, … |
| **metadata** | daftar global:<br>`/usr/local/lib/ghc-*/package.conf.d` | daftar user:<br>`/root/.ghc/*/package.conf.d` |
| **kesimpulan** | sistem-luas | khusus-root |

Oleh karena itu, cabal install sebagai root cukup tidak berguna dalam praktiknya.

Jika Anda menginginkan pemasangan di seluruh sistem, cara yang diinginkan adalah, sebagai non-root, cabal install --global --root-cmd=sudo (atau ganti sudo dengan perintah eskalasi favorit Anda):  
- jalankan sebagai non-root untuk meminimalkan eskalasi hak akses
- --root-cmd=sudo untuk menyatakan cara menaikkan hak akses saat cabal membutuhkannya
- --global secara eksplisit untuk memilih global

__Korolari: Penipuan Pigeon Drop__  
Bayangkan paket-paket hipotetis conman-1.1, moneyholder-1.1, dan pigeon-1.1 terpasang, di mana pigeon bergantung pada moneyholder, dan moneyholder bergantung pada conman.

Beberapa waktu kemudian, conman-1.2 yang lebih baru dirilis dan Anda menambahkannya (cabal install conman-1.2) karena Anda ceroboh dalam hal “meng-upgrade”. (Karena ketergantungan pada hash ABI, tidak ada “upgrade” yang sesungguhnya, yang ada hanya menumpuk lebih banyak versi dan kebingungan.)

Beberapa saat lagi, karena satu dan lain alasan, Anda memasang ulang moneyholder-1.1. Biasanya ada tiga alasan: Anda merasa ingin melakukannya secara tiba-tiba; Anda melakukannya dengan harapan putus asa (dan sia-sia) untuk menyelesaikan suatu masalah paket; atau lebih normalnya, Anda menambahkan paket swapper (cabal install swapper), dan paket itu bergantung pada conman serta moneyholder.

Lalu cabal-install menalar seperti ini: Anda butuh conman, mari pilih conman-1.2 yang paling baru dan hebat; Anda juga butuh moneyholder-1.1, mari bangun ulang terhadap conman-1.2. Tetapi hasil build baru tersebut adalah perubahan hash ABI! pigeon-1.1 Anda akan rusak parah. Paket itu bergantung pada moneyholder-1.1-oldhash, yang akan lenyap. Anda hanya akan memiliki moneyholder-1.1-newhash di sekitar. Atau moneyholder-1.1-nocash jika Anda menangkap analogi saya (pigeon drop).

Oleh karena itu, cabal-install modern membatalkan seluruh operasi dan memperingatkan Anda bahwa hal itu akan merusak pigeon-1.1. Pengaman ini ditambahkan karena artikel ini menjelaskan masalah tersebut kepada publik. Versi awal cabal-install bersikap ceroboh terhadap pemasangan ulang dan merusak pigeon secara diam-diam.

Jika Anda mengabaikan kerusakan tersebut dan tetap memaksa dengan --force-reinstalls, dalam kebanyakan kasus Anda bisa menggunakan cabal install pigeon untuk memperbaikinya. Kecuali…  
Kecuali ada dua masalah lanjutan dalam beberapa kasus. Masalah pertama adalah perang versi abadi yang dijelaskan dalam artikel Chris Smith berjudul The Butterfly Effect. Masalah kedua adalah terkadang pigeon-1.1 memang tidak bisa dibangun ulang.

Berikut contoh nyatanya, yang melibatkan GHC 6.12.x, array-0.3.0.1, containers-0.3.0.0, ghc-6.12.x (“GHC API”, “GHC as library”), dan QuickCheck>=2.1.0.3.

Karena array-0.3.0.1 dianggap “lama”, Anda secara sembarangan meng-upgrade ke array-0.3.0.2 yang “paling mutakhir” seolah-olah itu perubahan terobosan. (Itu akan menjadi bencana yang mengguncang bumi.) Karena containers bergantung pada array, lain kali Anda melakukan sesuatu yang terkait dengan containers, misalnya cabal install binary yang bergantung pada containers, cabal-install akan membangun ulang containers-0.3.0.0 terhadap array-0.3.0.2. ABI Hash berubah!

Sekarang siapa saja yang rusak parah ketika containers-0.3.0.0 diubah? Jawabannya: Terlalu banyak untuk disebutkan; tetapi yang paling menonjol ghc-6.12.x bergantung pada containers-0.3.0.0, sehingga ia rusak parah dan QuickCheck bergantung pada ghc-6.12.x jika Anda menggunakan GHC 6.12.x, sehingga ia juga rusak parah. (Hal ini tidak terjadi pada GHC 7.) Ketika paket biasa rusak parah, Anda berharap suatu kejadian di masa depan akan memicu pembangunan ulang; tetapi ketika ghc-6.12.x rusak parah, ia tidak bisa dibangun ulang: ia terikat erat dengan GHC, dan bahkan tidak ada di Hackage. Tidak ada yang bisa dilakukan cabal-install mengenai hal itu.

Untuk melihat laporan masalah lengkapnya, gunakan ghc -v (ghc-pkg check tidak menyadari adanya masalah apa pun):  
```
package Cabal-1.8.0.6-0fa5fba8bc5459391e6ec30b2b2ff632 is unusable due to missing or recursive dependencies:
  containers-0.3.0.0-ee442470d8dcc9e45f31677c400c5379
[...]
package ghc-6.12.3-1d98765af6d253e91dfb24129b4e20b4 is unusable due to missing or recursive dependencies:
  Cabal-1.8.0.6-0fa5fba8bc5459391e6ec30b2b2ff632
  bin-package-db-0.0.0.0-0dffb74a73bb78b5dc02ca941bbcbea0
  containers-0.3.0.0-ee442470d8dcc9e45f31677c400c5379
  hpc-0.5.0.5-3f3ed89da2117953d6ef3acc2332a32b
  template-haskell-2.4.0.1-bf08798b1934e4d6a3f903f58e0d5159
[...]
```
Jangan meng-upgrade paket secara sembarangan, jangan sepotong-sepotong. Jika Anda meng-upgrade, upgrade seluruh armada paket tambahan (yang tidak disertakan dalam GHC) secara serempak dalam satu transaksi tunggal, tetapi tetap jangan meng-upgrade paket yang disertakan dalam GHC kecuali jika itu bagian dari meng-upgrade GHC. Saya pribadi hanya meng-upgrade pada titik rilis Haskell Platform.  

__Korolari: Bug GHC 6.12.1__  
Hash ABI diperkenalkan di GHC 6.12.* sebagai langkah pengamanan, sehingga pada kondisi terburuk sebuah paket rusak parah dan GHC menolak menghasilkan berkas dapat dieksekusi, alih-alih setuju menghasilkan berkas dapat dieksekusi yang tidak konsisten yang nantinya akan mogok dan meluncurkan rudal. Kecuali bahwa implementasinya di 6.12.1 memiliki bug yang lucu. Bug ini juga melibatkan global vs user.  

Ketika Anda memiliki dua instans dari paket yang sama dan versi yang sama terpasang, katakanlah X-5, perilaku bawaan yang benar dari GHC memilih instans user dan membayangi instans global. Bug di 6.12.1: memilih instans yang memiliki nilai hash lebih besar. Contoh:
```
xmonad-contrib-0.9.1-4570c2899a5e9e70faf5054ed78d5702
xmonad-contrib-0.9.1-16a4fe3d427a319d7ad3405c264f50f4
```
Instans pertama dipilih karena hash-nya lebih besar, meskipun itu adalah global.

Apa masalahnya? Satu paket saja tidak menunjukkan masalah apa pun; masalah selalu muncul pada kombinasi paket. Di bawah ini adalah kisah nyata dengan hash asli. Korbannya menggunakan cabal install untuk memasang xmonad-contrib sebagai user dan mendapatkan ini:
```
id: xmonad-0.9.1-ef38b1d022aeba8679b59386e2bee835

id: xmonad-contrib-0.9.1-16a4fe3d427a319d7ad3405c264f50f4
depends: xmonad-0.9.1-ef38b1d022aeba8679b59386e2bee835 ...
```
Korbannya juga menggunakan apt-get install untuk mendapatkan xmonad-contrib dari repo Ubuntu 10.10 (mungkin karena penasaran atau bingung), yang menjadi seperti ini sebagai global:  
```
id: xmonad-0.9.1-0eef453625fbb4f7d689ad94e41d456e

id: xmonad-contrib-0.9.1-4570c2899a5e9e70faf5054ed78d5702
depends: xmonad-0.9.1-0eef453625fbb4f7d689ad94e41d456e ...
```
Sekarang GHC 6.12.1 memilih hash yang lebih besar dan mengambil xmonad-user serta xmonad-contrib-global. xmonad-contrib-global membutuhkan xmonad-global tetapi itu terbayangi. Kombinasi pilihan ini tidak dapat digunakan. GHC menyimpulkan dengan menyatakan xmonad-contrib tidak ditemukan. Keluaran ghc -v menjelaskannya:
```
package xmonad-0.9.1-0eef453625fbb4f7d689ad94e41d456e is shadowed by package
xmonad-0.9.1-ef38b1d022aeba8679b59386e2bee835

package xmonad-contrib-0.9.1-16a4fe3d427a319d7ad3405c264f50f4 is shadowed by package
xmonad-contrib-0.9.1-4570c2899a5e9e70faf5054ed78d5702

package xmonad-contrib-0.9.1-4570c2899a5e9e70faf5054ed78d5702 is unusable due to missing or recursive dependencies:
  xmonad-0.9.1-0eef453625fbb4f7d689ad94e41d456e
```
Korbannya menggunakan GHC 6.12.1 karena itu juga ada di repo Ubuntu 10.10, yang sungguh menyedihkan karena Ubuntu 10.10 sudah mutakhir pada saat penulisan (baru dirilis sebulan lalu).

Jika ditilik ke belakang, mungkin banyak masalah paket misterius yang dilaporkan di IRC #haskell pada masa lalu juga berjenis seperti ini, karena juga melibatkan apt-get dari Ubuntu, dan terjadi pada masa Ubuntu 10.04, yang juga menggunakan GHC 6.12.1 (cukup masuk akal dalam kasus ini).

Solusinya adalah beralih ke GHC 6.12.3 dan mengambil pelajaran ini sebagai satu alasan lagi untuk tidak menggunakan GHC beserta paket-paket terkait dari sebagian besar distro Linux. Sayangnya siklus pembaruan sebagian besar distro Linux tertinggal jauh di belakang siklus debug GHC, sehingga bertahan pada distro tidak memberi Anda keandalan apa pun — jauh dari itu, Anda justru mendapatkan ketidakmampuan untuk digunakan.

__Korolari: unsafeInterleaveInstall
Sebuah saran populer menyarankan Anda untuk mencari paket Haskell dari distro Linux Anda terlebih dahulu, dan baru jika tidak ada gunakan cabal install. Itu adalah saran paling berbahaya yang pernah ada. Bahkan tanpa bug di bagian sebelumnya, ada selang-seling pemasangan yang tidak aman antara kedua jenis pemasangan tersebut.

Contoh: Pertama, Anda menginginkan maccatcher, yang tidak ada di distro Linux Anda, dan Anda menggunakan cabal install. Paket ini bergantung pada binary, yang belum Anda miliki, dan cabal install ikut mengambilnya juga. Hasilnya seperti ini di user:
```
id: binary-0.5.0.2-300339c66a688207241e4643a9e17721

id: maccatcher-1.0.0-909ec4708b8344b205cdd15ddd3280f2
depends: binary-0.5.0.2-300339c66a688207241e4643a9e17721 ...
```
Berikutnya, Anda juga menginginkan Agda, dan (mengikuti saran populer yang berbahaya) Anda menemukan serta menggunakan libghc6-agda-dev lewat apt-get install. Sekarang ini juga bergantung pada binary, atau lebih tepatnya libghc6-binary-dev, dan apt-get install dengan senang hati ikut mengambilnya juga. Hasilnya seperti ini di global:
```
id: binary-0.5.0.2-32d59ff8fdfc79aa888e82997612374d

id: Agda-2.2.6-8c324824d5e0f9333c0deb2268ef7952
depends: binary-0.5.0.2-32d59ff8fdfc79aa888e82997612374d ...
```
Hal ini membuat Agda baru Anda yang mengilap tidak dapat digunakan: ia membutuhkan binary-0.5.0.2-global, tetapi setiap kali GHC dimulai, itu diabaikan dan binary-0.5.0.2-user yang dipilih. Keluaran ghc -v menunjukkan:
```
package Agda-2.2.6-8c324824d5e0f9333c0deb2268ef7952 is unusable due to missing or recursive dependencies:
  binary-0.5.0.2-32d59ff8fdfc79aa888e82997612374d

package binary-0.5.0.2-32d59ff8fdfc79aa888e82997612374d is shadowed by package
binary-0.5.0.2-300339c66a688207241e4643a9e17721
```
Inilah bahaya dari saran populer tersebut. Biasanya, keadaannya menjadi lebih parah lagi karena saat Anda mengetahui bahwa Agda tidak berfungsi, Anda panik dan menyelingi lebih banyak cabal install serta apt-get install, memperluas cakupan ke paket-paket lain, menambahkan --reinstall dan --force-reinstalls ke dalam campuran, lalu merajut kekacauan yang lebih rumit.

Masalah yang persis sama muncul jika Anda menyelingi cabal install --user dan cabal install --global, karena sampai titik ini prinsip kerjanya adalah memasang sebuah paket sebagai user terlebih dahulu lalu dipasang lagi sebagai global.

Sebagian orang mencoba menyelamatkan saran yang berbahaya itu dengan beralasan bahwa menyelingi cabal install --global dan apt-get install menghindari masalah tersebut dan menyelamatkan bagian “coba distro dulu”. Secara ideal ini lebih aman — dalam satu-satunya arti bahwa kedua pemasang pada akhirnya memanggil ghc-pkg --global register untuk mengubah metadata paket, yang memiliki pemeriksaan keamanan terhadap beberapa instans paket, sehingga pemasang kedua secara kronologis membatalkan daripada menambah kerusakan. Kecuali…

Paket Fedora, Debian, dan Ubuntu untuk pustaka GHC tidak memanggil ghc-pkg --global register. Mereka mengubah metadata itu sendiri dan sepenuhnya memotong pemeriksaan keamanan tersebut. Jadi Anda tetap bisa mendapatkan dua instans binary-0.5.0.2, dan Anda sama saja rusak parahnya. Yang ini sangat berbahaya.

Tidak ada harapan mencoba mencampur pemasangan distro dengan pemasangan cabal. Pemasang distro mengasumsikan ia memiliki monopoli; cabal mengasumsikan tidak ada monopoli. Keduanya secara fundamental saling bertentangan.

Satu-satunya cara yang aman untuk menggunakan distro dan cabal-install adalah:  
Tetapkan dua titik waktu A, B sedemikian rupa sehingga: sebelum A, dapatkan dari distro secara eksklusif; di antara A dan B, cabal install --global secara eksklusif; setelah B, cabal install --user secara eksklusif. Jangan pernah menyelingi ketiganya.

Ada cara yang aman untuk menyelingi. Kalahkan seluruh tujuan dari pelacakan dependensi otomatis, dan lacak dependensi sendiri. Anda memeriksa daftar paket yang akan dibawa secara transitif secara manual untuk memastikan tidak akan ada duplikasi, dan Anda menyetel paket secara manual jika Anda memperkirakan akan ada duplikasi.

---
## Attribute  

- Fokus pada Lokasi penyimpanan paket GHC/Cabal, metadata package.conf.d, ABI hash (*.hi), basis data kustom, penghapusan paket, dan risiko pencampuran instalasi distro vs Cabal

---
## Example
1. Sesuai bagian Identifikasi untuk melihat daftar global/user, rincian paket, serta id dan depends berbasis hash:
```
ghc-pkg list
ghc-pkg describe network
ghc-pkg field network id
ghc-pkg field network depends
```
2. Sesuai bagian Di Luar Global vs User (format direktori kosong dengan recache atau file kosong []):
```
mkdir /database1
ghc-pkg --package-db=/database1 recache
ghc -package-db=/database1 Main.hs
```
3. Mengatur urutan prioritas stack basis data secara eksplisit
```
# Urutan: user tertinggi -> /database1 -> global
ghc -clear-package-db -global-package-db -package-db=/database1 -user-package-db Main.hs

# Menonaktifkan user saat memakai /database1
cabal configure --package-db=clear --package-db=global --package-db=/database1
```
4. Sesuai bagian Korolari: Menghapus Paket (utamakan unregister dulu sebelum menghapus file, dan reset metadata user lewat direktori .ghc per arsitektur/versi):
```
ghc-pkg unregister binary-search-0.0
rm -rf $HOME/.cabal/lib/binary-search-0.0/ghc-6.12.3
rm -rf $HOME/.cabal/share/doc/binary-search-0.0

# Reset total metadata paket user untuk versi GHC tertentu
ls $HOME/.ghc
rm -rf $HOME/.ghc/arch-ghcversion
```
5. Sesuai bagian Korolari: cabal install sebagai root (hindari sudo cabal install karena menulis ke /root/.cabal dan /root/.ghc, pakai --global + --root-cmd):
```
# Hindari: sudo cabal install

# Lebih aman: pilih global eksplisit dan delegasikan hak akses saat perlu
cabal install --global --root-cmd=sudo
```

---
## Security and Privacy  

tidak ada

---
## Technical Summary  
- Penghapusan aman: Jalankan ghc-pkg unregister dulu sebelum menghapus file; hindari upgrade paket inti GHC secara terpisah.
- ABI hash: ID paket memuat hash dari *.hi modul yang diekspos; inlining lintas modul/paket (saat -O/-O2) serta perubahan flag optimasi bisa mengubah hash meski versi paket sama.

---
## Spesifications  
- Database paket: Format file teks (contoh awal []) atau direktori dengan package.cache (recache).
- Prefix contoh: User $HOME/.cabal, global distro /usr, global lain /usr/local.

---
## Compability

| Alat / Komponen | Cocok? | Keterangan singkat |
| :--- | :--- | :--- |
| GHC + `ghc-pkg` | Ya | Sumber utama metadata dan cek ABI hash paket pustaka. |
| Basis data kustom (`package-db`) | Bersyarat | Bisa ditumpuk, tapi flag dan perilaku `ghc-pkg` vs `cabal` tidak selalu seragam. |
| `cabal install` + paket distro (`apt`/RPM) | Kurang | Rawan bentrok hash, shadowing, dan lewati `ghc-pkg --global register`. |
| `sudo cabal install` | Kurang | Jatuhnya ke root user, bukan instalasi sistem yang diharapkan. |
| `GHC_PACKAGE_PATH` + `cabal` | Kurang | GHC bisa baca variabelnya, tapi `cabal` tidak ikut bekerja sama. |  

---
## Reference
- Haskell.org. (n.d.). Documentation. https://www.haskell.org/documentation/

