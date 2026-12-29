---
date: 2026-12-25T09:00:00+07:00  
title: Panduan Singkat Cabal karya Stephen Diehl
group: 3D 
sorts: 53   
terms: "programing" 
owner: Syah Bandan Nuzi
description: A description of the Haskell programming language, and a brief guide to Cabal by Stephen Diehl
--- 

## General
## 2. Panduan Singkat Cabal karya Stephen Diehl
### Hal-hal yang Kuharap Kuketahui Saat Belajar Haskell Versi 2.5  
__Versi__  
Ini adalah draf utama kelima dari dokumen ini sejak tahun 2009.  
- Versi HTML  
- Layar PDF  

Saya tidak lagi secara aktif mendukung dokumen ini, tetapi saya akan tetap membiarkannya di Github untuk arsip dan catatan sejarah. Kode tersebut kemungkinan besar sudah sangat ketinggalan zaman dibandingkan dengan versi modern GHC dan pustaka yang dibahas.  

__Penulis__  
Teks ini ditulis oleh Stephen Diehl.  
- Situs web: https://www.stephendiehl.com  
- Github: https://github.com/sdiehl

Terima kasih khusus kepada Erik Aker atas bantuan penyuntingan naskah.

__Lisensi__  
Hak cipta © 2009-2025 Stephen Diehl  
Kode yang disertakan dalam teks ini didedikasikan untuk domain publik. Anda dapat menyalin, memodifikasi, mendistribusikan, dan menjalankan kode tersebut, bahkan untuk tujuan komersial, tanpa perlu meminta izin. Anda boleh mendistribusikan teks ini secara utuh dan bebas, tetapi tidak boleh membuat ulang atau memberikan lisensi ulang atas karya ini. Setiap reproduksi bagian utama teks ini harus menyertakan atribusi.
Perangkat lunak ini disediakan "sebagaimana adanya", tanpa jaminan apa pun, baik tersurat maupun tersirat, termasuk namun tidak terbatas pada jaminan kelayakan jual, kesesuaian untuk tujuan tertentu, dan tidak adanya pelanggaran hak cipta. Dalam keadaan apa pun, penulis atau pemegang hak cipta tidak bertanggung jawab atas klaim, kerusakan, atau kewajiban lain apa pun, baik dalam tindakan kontrak, perbuatan melawan hukum, atau lainnya, yang timbul dari, atau terkait dengan perangkat lunak atau penggunaan atau transaksi lain dalam perangkat lunak tersebut.

__Dasar-dasar__  
__Apa itu Haskell?__  
Pada intinya, Haskell adalah bahasa pemrograman fungsional, statis, dan malas (lazy) dengan fitur sistem tipe tingkat lanjut seperti polimorfisme parametrik peringkat tinggi dan jenis tinggi (higher-rank, higher-kinded parametric polymorphism), efek monadik, tipe data aljabar umum, polimorfisme ad-hoc melalui kelas tipe, keluarga tipe terkait, dan banyak lagi. Sebagai bahasa pemrograman, Haskell mendorong batas-batas desain bahasa pemrograman lebih jauh daripada bahasa tujuan umum lainnya, namun tetap praktis untuk penggunaan sehari-hari. Di luar fitur bahasa, Haskell tetap merupakan upaya organik yang digerakkan oleh komunitas, dijalankan oleh basis penggunanya dan bukan oleh pengaruh korporasi. Meskipun ada beberapa perusahaan dan konsultan Haskell, sebagian besar berukuran relatif kecil dan tidak ada yang memiliki pengaruh besar pada pengembangan bahasa tersebut. Hal ini sangat kontras dengan ekosistem seperti Java dan Go di mana Oracle dan Google mendominasi semua pengembangan. Bahkan, komunitas Haskell merupakan sintesis antara berbagai disiplin ilmu komputer akademis dan pengguna industri dari perusahaan besar dan kecil, yang semuanya berkontribusi kembali pada ekosistem bahasa tersebut.  

Awalnya, Haskell lahir dari penelitian akademis. Dirancang sebagai dialek ML, bahasa ini awalnya terinspirasi oleh bahasa yang lebih tua bernama Miranda. Pada awal tahun 90-an, sekelompok akademisi membentuk komite GHC untuk membangun wahana penelitian bagi bahasa pemrograman malas (lazy programming) sebagai pengganti Miranda. Ini adalah topik penelitian yang sangat populer pada saat itu dan sebagai hasilnya komite tersebut menarik berbagai individu berbakat yang memulai pengembangan bahasa tersebut dan pada akhirnya meletakkan dasar bagi Haskell modern. Selama 30 tahun terakhir, Haskell telah berkembang menjadi ekosistem yang matang, dengan kompiler yang sama matangnya. Meskipun demikian, bahasa ini sering kali ditata ulang oleh kontributor yang bersemangat yang mungkin memajukan tujuan penelitian akademis atau hanya berkontribusi karena minat pribadi. Meskipun kemalasan (laziness) awalnya merupakan tujuan penelitian utama, hal ini sebagian besar telah menjadi artefak unik yang umumnya tidak diminati oleh sebagian besar pengguna bahasa tersebut. Di zaman modern, tema-tema utama komunitas Haskell adalah:  
- Sebuah wahana untuk penelitian sistem tipe.
- Eksperimen dalam ruang desain sistem efek bertipe
- Struktur aljabar sebagai metode sintesis program
- Transparansi referensial sebagai fitur inti bahasa.
- Bahasa khusus domain yang tertanam
- Eksperimen menuju tipe dependen praktis
- Pengkodean invarian yang lebih kuat melalui pemrograman tingkat tipe.
- Desain kompiler fungsional yang efisien
- Model alternatif pemrograman paralel dan konkuren
  
Meskipun ini adalah tujuan penelitian utama, Haskell tetap merupakan bahasa pemrograman serbaguna sepenuhnya, dan telah diterapkan dalam berbagai pengaturan yang sangat beragam, mulai dari truk sampah hingga kriptanalisis untuk sektor pertahanan dan segala sesuatu di antaranya. Dengan ekosistem aplikasi industri yang berkembang pesat dalam pengembangan web, desain kompiler, pembelajaran mesin, layanan keuangan, pengembangan FPGA, perdagangan algoritmik, komputasi numerik, penelitian kriptografi, dan keamanan siber, bahasa ini memiliki banyak hal untuk ditawarkan kepada bidang atau praktisi perangkat lunak mana pun. Haskell sebagai sebuah ekosistem adalah ekosistem yang sepenuhnya organik, membutuhkan waktu puluhan tahun untuk berevolusi, membuat kesalahan, dan tidak didorong oleh ideologi atau keyakinan tertentu tentang tujuan pemrograman fungsional. Hal ini membuat pemrograman Haskell sekaligus membuat frustrasi dan mengasyikkan; dan di situlah letak kesenangan yang telah menjadi daya tarik intelektual yang telah memikat banyak programmer berbakat untuk mencoba bahasa yang indah ini di beberapa titik dalam hidup mereka.  

Lihat:
- Sejarah Haskell
- Mengenakan Baju Kasar: Sebuah Retrospektif tentang Haskell

__Cara Membaca__  
Ini adalah panduan untuk para insinyur perangkat lunak yang tertarik dengan Haskell tetapi belum menguasainya. Saya berasumsi Anda sudah mengetahui beberapa dasar tentang cara kerja sistem operasi Anda, shell, dan beberapa dasar bahasa pemrograman imperatif lainnya. Jika Anda seorang insinyur perangkat lunak Python atau Java tanpa pengalaman Haskell, ini adalah ringkasan eksekutif teori dan praktik Haskell untuk Anda. Kita akan membahas sedikit teori seperlunya untuk menjelaskan konsep, tetapi tidak lebih dari yang diperlukan. Jika Anda mencari tutorial pengantar murni, ini mungkin bukan awal yang tepat untuk Anda, namun ini dapat dibaca sebagai pelengkap teks pengantar lainnya. Panduan ini tidak memiliki urutan tertentu, kecuali bab pertama yang menjelaskan cara memulai dengan Haskell dan menggunakan alat kompilasi dan penyuntingan dasar. Setelah itu, Anda bebas menjelajahi bab-bab selanjutnya dalam urutan apa pun. Sebagian besar bab dibagi menjadi beberapa bagian yang menguraikan berbagai konsep, fitur bahasa, atau pustaka. Namun, alur umum panduan ini cenderung ke arah topik yang lebih kompleks di bab-bab selanjutnya. Karena tidak ada urutan setelah bab pertama, saya akan merujuk pada konsep secara umum tanpa memperkenalkannya terlebih dahulu. Jika ada sesuatu yang tidak masuk akal, lewati saja dan lanjutkan. Saya sangat menganjurkan Anda untuk mencoba-coba modul kode sumber sendiri. Haskell tidak dapat dipelajari hanya dengan duduk santai; sebaliknya, hanya dapat dikuasai dengan menulis banyak kode sendiri. GHC mungkin awalnya tampak seperti pengajar yang kejam, tetapi seiring waktu kebanyakan orang akan melihatnya sebagai teman mereka.  

__GHC__  
GHC adalah singkatan dari Glorious Glasgow Haskell Compiler. Awalnya ditulis pada tahun 1989, GHC sekarang menjadi standar de facto untuk kompiler Haskell. Beberapa kompiler lain telah ada sebelumnya, tetapi mereka cukup terbatas atau telah mengalami kemunduran selama bertahun-tahun. Saat ini, GHC adalah kompiler yang sangat besar dan mendukung berbagai macam ekstensi. Ini juga satu-satunya implementasi referensi untuk bahasa Haskell dan karenanya, ia mendefinisikan apa itu bahasa Haskell melalui implementasinya.  

GHC dijalankan melalui baris perintah dengan perintah `ghc.`  
```
$ ghc --version
The Glorious Glasgow Haskell Compilation System, version 8.8.1  

$ ghc Example.hs -o example
$ ghc --make Example.hs
```  
Runtime GHC ditulis dalam bahasa C dan menggunakan mekanisme dari infrastruktur GCC untuk generator kode asli dan juga dapat menggunakan LLVM untuk pembangkitan kode asli. GHC didukung pada arsitektur berikut:  

- Linux x86
- Linux x86_64NetBSD x86
- Linux PowerPC
- NetBSD x86
- OpenBSD x86
- FreeBSD x86
- MacOS X Intel
- MacOS X PowerPC
- Windows x86_64  

GHC sendiri bergantung pada paket-paket Linux berikut.  

- build-essential
- libgmp-dev
- libffi-dev
- libncurses-dev
- libtinfo5

__ghcup__  
Ada dua paket utama yang perlu diinstal untuk menggunakan Haskell:
- ghc
- cabal-install  

GHC dapat diinstal di Linux dan Mac dengan ghcup dengan menjalankan perintah berikut:  
` $ curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh `  

Untuk memulai antarmuka pengguna interaktif, jalankan:  
`$ ghcup tui`  

Alternatifnya, untuk menggunakan CLI guna menginstal beberapa versi GHC, gunakan `install` perintah berikut.  
```
$ ghcup install ghc 8.6.5    
$ ghcup install ghc 8.4.4
```
Untuk memilih versi GHC mana yang tersedia di PATH, gunakan setperintah berikut.  
`$ ghcup set ghc 8.8.1`  

Ini juga dapat digunakan untuk memasang cabal.  
`$ ghcup install cabal`  

Untuk memodifikasi shell Anda agar menyertakan ghc dan cabal.  
`$ source ~/.ghcup/env`  

Atau Anda dapat menambahkan secara permanen hal berikut ke file `.bashrc Anda .zshrc:`  
`export PATH="~/.ghcup/bin:$PATH"`  

__Manajer Paket__  
Ada dua alat pengemasan Haskell utama: Cabal dan Stack . Keduanya memiliki pandangan berbeda tentang skema pembuatan versi, tetapi kurang lebih dapat beroperasi bersama di tingkat paket. Jadi, mengapa ada dua pengelola paket yang berbeda?  

Penjelasan paling sederhana adalah bahwa Haskell merupakan ekosistem organik tanpa otoritas pusat, dan karenanya berbagai kelompok orang dengan ide dan kepentingan ekonomi yang berbeda tentang pengemasan optimal membangun solusi mereka sendiri di sekitar dua model yang berbeda. Kepentingan komunitas organik tidak selalu menghasilkan konvergensi sumber terbuka; namun, ekosistem tersebut telah menyaksikan kedua pengelola paket mencapai tingkat stabilitas yang jauh lebih tinggi sebagai hasil kolaborasi. Dalam artikel ini, saya tidak akan menawarkan preferensi sistem mana yang harus digunakan: terserah kepada pembaca untuk bereksperimen dan menggunakan sistem yang paling sesuai dengan kebutuhan Anda atau perusahaan Anda.  

__Struktur Proyek__  
Sebuah proyek Haskell tipikal yang dihosting di Github atau Gitlab akan memiliki beberapa komponen yang dapat dieksekusi , pengujian , dan pustaka di beberapa subdirektori. Setiap file ini akan sesuai dengan entri dalam file Cabal.  
```
├── app                          # Executable entry-point
│   └── Main.hs                  # main-is file
├── src                          # Library entry-point
│   └── Lib.hs                   # Exposed module
├── test                         # Test entry-point
│   └── Spec.hs                  # Main-is file
├── ChangeLog.md                 # extra-source-files
├── LICENSE                      # extra-source-files
├── README.md                    # extra-source-files
├── package.yaml                 # hpack configuration
├── Setup.hs
├── simple.cabal                 # cabal configuration generated from hpack
├── stack.yaml                   # stack configuration
├── .hlint.yaml                  # hlint configuration
└── .ghci                        # ghci configuration
```  
Proyek yang lebih kompleks yang terdiri dari beberapa modul akan mencakup beberapa direktori proyek seperti yang disebutkan di atas, tetapi direktori-direktori ini akan tersusun dalam subfolder dengan `cabal.project` atau `stack.yaml`di akar repositori.  
```
├── lib-one             # component1
├── lib-two             # component2
├── lib-three           # component3
├── stack.yaml          # stack project configuration
└── cabal.project       # cabal project configuration
```  
Contoh berkas proyek Cabal, yang diberi nama `cabal.project`di atas, repositori pustaka multi-komponen ini akan mencakup baris-baris berikut.  
```
packages: ./lib-one
          ./lib-two
          ./lib-three

packages: ./packages/*
          ./tools/*

packages: ./core-types
          ./api-server

source-repository-package
  type: git
  location: https://github.com/example/haskell-utils.git
  tag: v0.4.1

packages: ./lexer
          ./typechecker
          ./codegen-llvm
          ./lsp-server

constraints: aeson >= 2.1,
             text >= 2.0

package codegen-llvm
  optimization: 2

packages: ./cli-main
          ./parser-lib
          ./formatter-lib
          ./integration-tests

allow-newer: base, template-haskell
tests: True
```  
Sebaliknya, contoh proyek Stack `stack.yaml`untuk repositori pustaka multi-komponen di atas adalah:
```
resolver: lts-14.20
packages:
- 'lib-one'
- 'lib-two'
- 'lib-three'

extra-package-dbs: []

resolver: lts-22.28
packages:
  - ingestion
  - transform
  - storage-postgres
  - scheduler
extra-deps:
  - rel8-1.5.0.0
extra-package-dbs: []

resolver: lts-21.25
packages:
  - ./core-types
  - ./api-server
  - ./web-client
  - ./worker-jobs
extra-package-dbs: []

resolver: lts-22.28
packages:
  - cli-main
  - parser-lib
  - formatter-lib
  - git: https://github.com/example/shared-cli.git
    commit: 9f8e7d6c5b4a3f2e1d0c9b8a7f6e5d4c3b2a1f0e
extra-package-dbs: []

resolver: lts-23.0
packages:
  - lexer
  - typechecker
  - codegen-llvm
  - lsp-server
flags:
  lsp-server:
    embed-static: true
allow-newer: true
extra-package-dbs: []
```  

__Cabal__   
Cabal adalah sistem build untuk Haskell. Cabal juga merupakan alat build standar untuk kode sumber Haskell yang didukung oleh GHC. Cabal dapat digunakan secara bersamaan dengan Stack atau secara mandiri dengan perintah `cabal new-build`.  
Untuk memperbarui indeks paket dari Hackage, jalankan:  
`$ cabal update`  

Untuk memulai proyek Haskell baru, jalankan:  
```
$ cabal init
$ cabal configure
```  
Ini akan menghasilkan `.cabalfile` yang berisi opsi konfigurasi untuk proyek baru kita.  
Cabal juga dapat membangun dependensi secara paralel dengan memberikan parameter `-j<n>`di mana `n`adalah jumlah pembangunan bersamaan.  
`$ cabal install -j4 --only-dependencies`  

Mari kita lihat sebuah contoh `.cabal`file. Ada dua titik masuk utama yang dapat disediakan oleh setiap paket: sebuah `library`dan sebuah `executable`. Beberapa executable dapat didefinisikan, tetapi hanya satu library. Selain itu, ada bentuk khusus dari titik masuk executable `Test-Suite`, yang mendefinisikan sebuah antarmuka untuk memanggil unit test dari `cabal`.

Untuk sebuah pustaka , `exposed-modules`kolom dalam `.cabal`file tersebut menunjukkan modul mana dalam struktur paket yang akan terlihat secara publik saat paket diinstal. Modul-modul ini adalah API yang berinteraksi langsung dengan pengguna yang ingin kita ekspos kepada konsumen hilir.

Untuk sebuah file yang dapat dieksekusi , `main-is`kolom tersebut menunjukkan modul yang mengekspor fungsi `main`yang bertanggung jawab untuk menjalankan logika eksekusi aplikasi. Setiap modul dalam paket harus tercantum dalam salah satu kolom `other-modules`, `exposed-modules`atau `.main-is`  
```
name:               mylibrary
version:            0.1
cabal-version:      >= 1.10
author:             Paul Atreides
license:            MIT
license-file:       LICENSE
synopsis:           My example library.
category:           Math
tested-with:        GHC
build-type:         Simple

library
    exposed-modules:
      Library.ExampleModule1
      Library.ExampleModule2

    build-depends:
      base >= 4 && < 5

    default-language: Haskell2010

    ghc-options: -O2 -Wall -fwarn-tabs

executable "example"
    build-depends:
        base >= 4 && < 5,
        mylibrary == 0.1
    default-language: Haskell2010
    main-is: Main.hs

Test-Suite test
  type: exitcode-stdio-1.0
  main-is: Test.hs
  default-language: Haskell2010
  build-depends:
      base >= 4 && < 5,
      mylibrary == 0.1
```  
Untuk menjalankan file yang dapat `cabal`dieksekusi, jalankan perintah berikut:  
```
$ cabal run
$ cabal run <name> # when there are several executables in a project
```  

Untuk memuat “library” ke dalam shell GHCi`cabal` , jalankan perintah berikut:
```
$ cabal repl
$ cabal repl <name>
```
Metavariabel tersebut `<name>`bisa berupa deklarasi executable atau library dalam `.cabal`file dan secara opsional dapat dibedakan dengan awalan `exe:<name`>atau `lib:<name>`masing-masing.  

Untuk membangun paket secara lokal ke dalam `./dist/buildfolder`, jalankan `build`perintah berikut:  
`$ cabal build`  

Untuk menjalankan pengujian, paket kita sendiri harus dikonfigurasi ulang dengan `--enable-testsflag` dan `build-dependsopsi` tersebut. Paket tersebut `Test-Suite`harus diinstal secara manual, jika belum ada.
```
$ cabal install --only-dependencies --enable-tests
$ cabal configure --enable-tests
$ cabal test
$ cabal test <name>
```
Selain itu, perintah shell apa pun dapat dipanggil dengan variabel lingkungan GHC . Cukup umum untuk menjalankan shell bash baru dengan perintah ini sehingga perintah `ghc`dan `ghci`menggunakan lingkungan paket. Ini juga dapat menjalankan executable sistem apa pun dengan `GHC_PACKAGE_PATH`variabel yang diatur ke basis data paket pustaka .  
```
$ cabal exec
$ cabal exec bash
```  
Dokumentasi haddock dapat dihasilkan untuk proyek lokal dengan menjalankan `haddock`perintah tersebut. Dokumentasi akan dibuat ke dalam `./dist`folder tersebut.  
`$ cabal haddock`  

Setelah kita siap mengunggah ke Hackage (dengan asumsi kita sudah memiliki akun Hackage), kita dapat membuat file tarball dan mengunggahnya dengan perintah berikut:
```
$ cabal sdist
$ cabal upload dist/mylibrary-0.1.tar.gz
```
Status terkini dari sebuah build lokal dapat dibekukan dengan mencantumkan semua batasan paket yang ada:  
`$ cabal freeze`  

Ini akan membuat file `cabal.config`dengan kumpulan batasan.
```
constraints: mtl ==2.2.1,
             text ==1.1.1.3,
             transformers ==0.4.1.0
```  
Konfigurasi tersebut `cabal`tersimpan `$HOME/.cabal/config`dan berisi berbagai opsi, termasuk informasi kredensial untuk unggahan ke Hackage.  

Sebuah pustaka juga dapat dikompilasi dengan informasi pembuatan profil saat runtime diaktifkan. Lebih lanjut tentang hal ini dibahas di bagian tentang Konkurensi dan Pembuatan Profil .  

`library-profiling: True`  

Opsi umum lain yang perlu diaktifkan adalah `documentation`yang memaksa pembuatan dokumentasi Haddock secara lokal, yang dapat berguna untuk referensi offline. Pada sistem file Linux, dokumentasi ini dibuat ke `/usr/share/doc/ghc-doc/html/libraries/`direktori tersebut.  
`documentation: True`  

Cabal juga dapat digunakan untuk menginstal paket secara global ke PATH sistem. Misalnya, untuk menginstal paket parsec ke sistem Anda dari Hackage , sumber utama paket Haskell, jalankan `install`perintah berikut:  
`$ cabal install parsec --installdir=~/.local/bin  # latest version`  

Untuk mengunduh kode sumber suatu paket, kita dapat menggunakan getperintah untuk mengambil kode sumber dari Hackage.
```
$ cabal get parsec    # fetch source
$ cd parsec-3.1.5

$ cabal configure
$ cabal build
$ cabal install
```
__Cabal New-Build__  
Antarmuka Cabal telah mengalami perombakan dalam beberapa tahun terakhir dan telah lebih mendekati gaya Nix dalam hal pembuatan paket lokal. Di bawah sistem baru ini, paket dipisahkan ke dalam beberapa kategori:  
- Paket Lokal - Paket dibuat dari file konfigurasi yang menentukan jalur ke direktori yang berisi file cabal. Ini bisa berupa proyek yang sedang berjalan serta semua dependensi transien lokalnya.
- Paket Eksternal - Paket eksternal adalah paket yang diambil dari repositori Hackage publik atau repositori Hackage pribadi. Paket-paket ini di-hash dan disimpan secara lokal ~/.cabal/storeuntuk digunakan kembali di berbagai build.

Sejak Cabal 3.0, perintah new-build menjadi operasi default untuk proses build. Jadi, jika Anda mengetik cabal buildmenggunakan Cabal 3.0, Anda sudah menggunakan sistem new-build.  

Secara historis, perintah-perintah ini dipisahkan menjadi dua namespace perintah yang berbeda dengan awalan v1-dan v2-, di mana v1 menunjukkan sistem build sandbox lama dan v2 menunjukkan sistem build baru.  

Perintah build baru tercantum di bawah ini:  
```
new-build          Compile targets within the project.
new-configure      Add extra project configuration
new-repl           Open an interactive session for the given component.
new-run            Run an executable.
new-test           Run test-suites
new-bench          Run benchmarks
new-freeze         Freeze dependencies.
new-haddock        Build Haddock documentation
new-exec           Give a command access to the store.
new-update         Updates list of known packages.
new-install        Install packages.
new-clean          Clean the package store and remove temporary files.
new-sdist          Generate a source distribution file (.tar.gz).  
```  

Cabal juga menyimpan semua artefak hasil kompilasi di dalam sebuah dist-newstylefolder yang tersimpan di direktori kerja proyek. Artefak kompilasi tersebut terbagi dalam beberapa kategori.
- `.hi`- Modul antarmuka Haskell yang menjelaskan informasi tipe, ekspor publik, tabel simbol, dan bagian dalam modul lainnya dari modul Haskell yang telah dikompilasi.
- `.hie`- Berkas antarmuka yang diperluas berisi data simbol modul.
- `.hspp`- Sebuah file praprosesor Haskell.
- `.o`- File objek yang telah dikompilasi untuk setiap modul. File-file ini dihasilkan oleh assembler generator kode asli.
- `.s`- Berkas sumber bahasa assembly.
- `.bc`- Berkas bytecode LLVM yang telah dikompilasi.
- `.ll`- Sebuah file sumber LLVM.
- `cabal_macros.h`- Berisi semua definisi preprosesor yang dapat diakses saat menggunakan ekstensi CPP .
- `cache`- Berisi semua artefak yang dihasilkan dengan menyelesaikan batasan paket untuk menyiapkan rencana pembangunan. Ini juga berisi repositori hash dari semua paket eksternal.
- `packagedb`- Basis data metadata cabal dari semua paket eksternal dan lokal yang dibutuhkan untuk membangun proyek. Lihat Basis Data Paket .

Semua ini disimpan di bawah dist-newstylestruktur folder yang disusun secara hierarkis berdasarkan arsitektur CPU tertentu, versi kompiler GHC, dan terakhir versi paket.  
```
dist-newstyle
├── build
│   └── x86_64-linux
│       └── ghc-8.6.5
│           └── mypackage-0.1.0
│               ├── build
│               │   ├── autogen
│               │   │   ├── cabal_macros.h
│               │   │   └── Paths_mypackage.hs
│               │   ├── libHSmypackage-0.1.0-inplace.a
│               │   ├── libHSmypackage-0.1.0-inplace-ghc8.6.5.so
│               │   ├── MyPackage
│               │   │   ├── Example.dyn_hi
│               │   │   ├── Example.dyn_o
│               │   │   ├── Example.hi
│               │   │   ├── Example.o
│               │   ├── MyPackage.dyn_hi
│               │   ├── MyPackage.dyn_o
│               │   ├── MyPackage.hi
│               │   └── MyPackage.o
│               ├── cache
│               │   ├── build
│               │   ├── config
│               │   └── registration
│               ├── package.conf.inplace
│               │   ├── package.cache
│               │   └── package.cache.lock
│               └── setup-config
├── cache
│   ├── compiler
│   ├── config
│   ├── elaborated-plan
│   ├── improved-plan
│   ├── plan.json
│   ├── solver-plan
│   ├── source-hashes
│   └── up-to-date
├── packagedb
│   └── ghc-8.6.5
│       ├── package.cache
│       ├── package.cache.lock
│       └── mypackage-0.1.0-inplace.conf
└── tmp
```

__Paket Lokal__  
Baik Stack maupun Cabal dapat menangani paket lokal yang dibuat dari sistem file lokal, dari tarball jarak jauh, atau dari repositori Git jarak jauh.  
Di dalam perintah tersebut, `stack.yaml`cukup tentukan remote repositori Git dan hash yang akan ditarik.  
```
resolver: lts-14.20
packages:
  # From Git
  - git: https://github.com/sdiehl/protolude.git
    commit: f5c2bf64b147716472b039d30652846069f2fc70
```  

Di Cabal, untuk menambahkan remote, buat `cabal.project`file dan tambahkan remote Anda di `source-repository-package`bagian tersebut.
```
packages: .

source-repository-package
    type: git
    location: https://github.com/hvr/HsYAML.git
    tag: e70cf0c171c9a586b62b3f75d72f1591e4e6aaa1
```

__Batasan Versi__  
Semua paket Haskell diberi versi dan kuantitas numerik dalam versi tersebut seharusnya mengikuti Kebijakan Pembuatan Versi Paket.  
Seiring berjalannya waktu, saat paket perangkat lunak berevolusi, ada tiga angka yang meningkat secara monoton tergantung pada perubahan yang terjadi pada paket tersebut.  

- Nomor versi utama
- Nomor versi minor
- Nomor versi patch
```
-- PVP summary:      +-+------- breaking API changes
--                   | | +----- non-breaking API additions
--                   | | | +--- code changes with no API change
version:             0.1.0.0
```  
Setiap file cabal pustaka akan memiliki bagian dependensi paket yang akan menentukan paket eksternal yang dibutuhkan pustaka tersebut. Bagian ini juga akan berisi versi yang diizinkan yang diketahui dapat digunakan untuk membangun pustaka `build-depends`. Konvensinya adalah menetapkan batas atas ke versi utama yang belum dirilis berikutnya dan batas bawah ke versi yang saat ini digunakan.
```
build-depends:       
  base                >= 4.6  && <4.14,
  async               >= 2.0  && <2.3,
  deepseq             >= 1.3  && <1.5,
  containers          >= 0.5  && <0.7,
  hashable            >= 1.2  && <1.4,
  transformers        >= 0.2  && <0.6,
  text                >= 1.2  && <1.3,
  bytestring          >= 0.10 && <0.11,
  mtl                 >= 2.1  && <2.3
```
Setiap baris dalam spesifikasi versi dapat bergantung pada variabel lain dalam file cabal.  
```
if !impl(ghc >= 8.0)
  Build-Depends: fail >= 4.9 && <4.10
```
Batasan versi dalam file cabal dapat dikelola secara otomatis dengan alat `cabal-bounds`yang dapat secara otomatis menghasilkan, memperbarui, dan memformat file cabal.  

`$ cabal-bounds update`  
Lihat:  
- Kebijakan Pembuatan Versi Paket

__Tumpukan__  
Stack adalah pendekatan alternatif terhadap struktur paket Haskell yang muncul pada tahun 2015. Alih-alih menggunakan build bergulir seperti Cabal , Stack memecah kumpulan paket menjadi blok rilis yang menjamin kompatibilitas internal antar kumpulan paket. Pemecah paket untuk Stack menggunakan strategi yang berbeda untuk menyelesaikan dependensi daripada yang secara historis digunakan oleh cabal-install, dan Stack menggabungkan ini dengan server build terpusat yang disebut Stackage yang terus menerus menguji kumpulan paket dalam sebuah resolver untuk memastikan paket-paket tersebut dapat dibangun satu sama lain.

__Instal__  
Untuk menginstal stackdi Linux atau Mac, jalankan:  

`curl -sSL https://get.haskellstack.org/ | sh`  
Untuk sistem operasi lain, lihat petunjuk instalasi resmi .

__Penggunaan__  
Setelah `stack`terinstal, Anda dapat menyiapkan lingkungan pengembangan di atas file proyek yang sudah ada `cabal`dengan menjalankan perintah berikut:
`stack init`  

Contoh `stack.yaml`file untuk GHC 8.8.1 akan terlihat seperti ini:  
```
resolver: lts-14.20
flags: {}
extra-package-dbs: []
packages: []
extra-deps: []
```  
Sebagian besar pustaka umum yang digunakan dalam pengembangan sehari-hari sudah ada di repositori Stackage . extra-depsKolom ini dapat digunakan untuk menambahkan dependensi Hackage yang tidak ada di repositori Stackage. Dependensi tersebut ditentukan oleh paket dan kunci versi. Misalnya, `zenc`paket dapat ditambahkan `stack build`dengan cara berikut:  
```
extra-deps:
- zenc-0.1.1
```
Perintah ini `stack`dapat digunakan untuk menginstal paket dan file yang dapat dieksekusi ke dalam lingkungan build saat ini atau lingkungan global. Misalnya, perintah berikut menginstal file yang dapat dieksekusi untuk hlint, sebuah alat linting populer untuk Haskell , dan menempatkannya di PATH:
`$ stack install hlint`  
Untuk memeriksa kumpulan dependensi, jalankan:  
`$ stack ls dependencies`  

Sama seperti pada `cabal`, proses pembuatan dan debugging dapat diatur menggunakan `stack`perintah:
```
$ stack build                 # Build a cabal target
$ stack repl                  # Launch ghci
$ stack ghc                   # Invoke the standalone compiler in stack environment
$ stack exec bash             # Execute a shell command with the stack GHC environment variables
$ stack build --file-watch    # Build on every filesystem change
```
Untuk memvisualisasikan grafik ketergantungan, gunakan perintah `dot` yang pertama kali dialirkan ke `graphviz`, lalu dialirkan lagi ke penampil gambar favorit Anda:  
`$ stack dot --external | dot -Tpng | feh -`

__Hpack__  
Hpack adalah bahasa deskripsi paket alternatif yang menggunakan format YAML terstruktur untuk menghasilkan file Cabal. Hpack berhasil menerapkan prinsip DRY (Don't Repeat Yourself) pada beberapa bagian file cabal yang seringkali cukup berulang di berbagai proyek besar. Hpack menggunakan package.yamlfile yang digunakan oleh alat baris perintah hpack. Hpack dapat diintegrasikan ke dalam Stack dan akan menghasilkan file cabal setiap kali stack builddipanggil pada proyek yang menggunakan package.yamlfile tersebut. File cabal keluaran berisi hash dari file yaml masukan untuk pemeriksaan konsistensi.  

Sebuah file kecil `package.yaml`mungkin terlihat seperti berikut:  
```
name        : example
version     : 0.1.0
synopsis    : My fabulous library
description : My fabulous library
maintainer  : John Doe
github      : john/example
category    : Development

ghc-options: -Wall

dependencies:
  - base >= 4.9 && < 5
  - protolude
  - deepseq
  - directory
  - filepath
  - text
  - containers
  - unordered-containers
  - aeson
  - pretty-simple

library:
  source-dirs: src
  exposed-modules:
    - Example

executable:
  main: Main.hs
  source-dirs: exe
  dependencies:
    - example

tests:
  spec:
    main: Test.hs
    source-dirs:
      - test
      - src
    dependencies:
      - example
      - tasty
      - tasty-hunit
```

__Dasar__  
GHC sendiri dilengkapi dengan berbagai pustaka inti yang dimuat ke dalam semua proyek Haskell. Yang paling mendasar di antaranya adalah baseyang menjadi dasar bagi semua kode Haskell. Pustaka dasar ini dibagi menjadi beberapa modul.  

- Pendahuluan - Namespace default yang diimpor di setiap modul.
- Data - Struktur data sederhana yang terintegrasi ke dalam bahasa pemrograman.
- Kontrol - Fungsi aliran kontrol
- Antarmuka fungsi asing - asing
- Numerik - Menara numerik dan operasi aritmatika
- Sistem - Operasi sistem untuk Linux/Mac/Windows
- Teks - Tipe String Dasar .
- Tipe - Operasi tingkat tipe
- GHC - Bagian Dalam GHC
- Debug - Fungsi debug
- Tidak aman - Operasi "pintu belakang" yang tidak aman

Selama bertahun-tahun, telah terjadi beberapa perubahan besar pada Base yang mengakibatkan perubahan yang merusak kompatibilitas, sehingga versi Base yang lebih lama tidak lagi kompatibel dengan versi yang lebih baru.  
- Proposal Aplikasi Monad (AMP)
- Proposal MonadFail (MFP)
- Proposal Monoid Semigrup (SMP)

__Pendahuluan__  
Prelude adalah modul standar bawaan. Prelude diimpor secara default ke semua modul Haskell kecuali jika ada pernyataan impor eksplisit untuknya, atau ekstensi NoImplicitPrelude diaktifkan.  

Prelude mengekspor beberapa ratus simbol yang merupakan tipe data dan fungsi default untuk pustaka yang menggunakan prelude yang dikeluarkan oleh GHC. Meskipun Prelude adalah impor default, banyak pustaka saat ini tidak menggunakan prelude standar, melainkan memilih untuk membuat prelude khusus berdasarkan proyek atau menggunakan prelude siap pakai dari Hackage. Prelude berisi tipe data dan kelas umum seperti List , Monad , Maybe , dan sebagian besar fungsi terkait untuk memanipulasi struktur ini. Ini adalah konstruksi pemrograman paling mendasar dalam Haskell.    

__Haskell Modern__  
Terdapat dua standar bahasa resmi:  
- Haskell98
- Haskell2010

Kemudian ada yang secara umum disebut sebagai Haskell Modern, yang bukan merupakan standar bahasa resmi, tetapi istilah ambigu untuk menunjukkan cara yang sedang berkembang yang digunakan sebagian besar programmer Haskell dengan versi GHC yang baru. Fitur bahasa yang biasanya termasuk dalam Haskell modern tidak didefinisikan dengan baik dan akan bervariasi antar programmer. Misalnya, beberapa programmer lebih suka tetap dekat dengan standar Haskell2010 dan hanya menyertakan beberapa ekstensi, sementara beberapa lainnya berupaya maksimal dan mencoba menerapkan tipe dependen penuh di Haskell.  

Sebaliknya, jenis pemrograman yang dijelaskan oleh frasa Modern Haskell biasanya menggunakan beberapa pemrograman tingkat tipe, serta kelas tipe yang fleksibel, dan sejumlah Ekstensi Bahasa.

__Bendera__  
GHC memiliki beragam flag yang dapat digunakan untuk mengkonfigurasi perilaku berbeda pada kompiler. Mengaktifkan flag kompiler GHC memberi pengguna lebih banyak kendali dalam mendeteksi kesalahan kode umum. Flag yang paling sering digunakan adalah:  

| Bendera | Deskripsi |
| :--- | :--- |
| `-fwarn-tabs` | Tampilkan peringatan berupa tab, bukan spasi, dalam kode sumber. |
| `-fwarn-unused-imports` | Beri peringatan tentang pustaka yang diimpor tanpa digunakan. |
| `-fwarn-name-shadowing` | Beri peringatan jika terdapat nama duplikat dalam binding bersarang. |
| `-fwarn-incomplete-uni-patterns` | Keluarkan peringatan untuk pola yang tidak lengkap dalam lambda atau pengikatan pola. |
| `-fwarn-incomplete-patterns` | Peringatan tentang pola yang tidak lengkap |
| `-fwarn-overlapping-patterns` | Beri peringatan pada cabang pencocokan pola yang tumpang tindih. |
| `-fwarn-incomplete-record-updates` | Beri peringatan jika data tidak diinisialisasi dengan semua kolom. |
| `-fdefer-type-errors` | Ubah kesalahan tipe menjadi peringatan |
| `-fwarn-missing-signatures` | Beri peringatan tentang tanda tangan tipe tingkat atas yang hilang |
| `-fwarn-monomorphism-restriction` | Beri peringatan ketika pembatasan monomorfisme diterapkan secara implisit. |
| `-fwarn-orphans` | Beri peringatan pada instance typeclass yatim piatu |
| `-fforce-recomp` | Paksa kompilasi ulang tanpa memperhatikan stempel waktu. |
| `-fno-code` | Lewati pembuatan kode, cukup uraikan dan periksa tipe datanya. |
| `-fobject-code` | Hasilkan kode objek |  

Seperti kebanyakan kompiler, GHC menerima `-Wallflag` untuk mengaktifkan semua peringatan. Namun, beberapa peringatan yang diaktifkan sangat bertele-tele. Misalnya, `-fwarn-unused-do-bind`dan `-fwarn-unused-matches`biasanya tidak akan sesuai dengan kesalahan atau kegagalan.  

Salah satu flag ini dapat ditambahkan ke ghc-optionsbagian file proyek .cabal. Misalnya:  
```
  ghc-options:
    -fwarn-tabs
    -fwarn-unused-imports
    -fwarn-missing-signatures
    -fwarn-name-shadowing
    -fwarn-incomplete-patterns
```
Bendera-bendera yang dijelaskan di atas hanyalah yang paling berguna. Lihat referensi resmi untuk daftar lengkap bendera yang didukung oleh GHC.  
Untuk informasi tentang debugging internal GHC, lihat komentar tentang internal GHC.  

__Hackage__  
Hackage adalah sumber utama paket Haskell sumber terbuka. Dengan evolusi Haskell yang berkelanjutan, Hackage telah menjadi banyak hal bagi para pengembang, tetapi tampaknya ada dua filosofi dominan terkait pustaka yang diunggah.  

Repositori untuk Pustaka Produksi  

Dalam filosofi pertama, pustaka berfungsi sebagai blok bangunan yang andal dan didukung komunitas untuk membangun fungsionalitas tingkat yang lebih tinggi di atas fondasi umum yang stabil. Dalam komunitas pengembangan di mana metode ini merupakan filosofi dominan, para penulis pustaka telah menulisnya sebagai sarana untuk mengemas pemahaman mereka tentang domain masalah sehingga orang lain dapat membangun berdasarkan pemahaman dan keahlian mereka.  

Taman Bermain Eksperimental  

Berbeda dengan metode pengemasan sebelumnya, filosofi umum dalam komunitas Haskell adalah bahwa Hackage merupakan tempat untuk mengunggah pustaka eksperimental sebagai sarana untuk mendapatkan umpan balik dari komunitas dan membuat kode tersebut tersedia untuk umum. Para penulis pustaka sering kali membenarkan pengunggahan pustaka semacam ini tanpa dokumentasi, seringkali tanpa indikasi tentang apa yang sebenarnya dilakukan pustaka tersebut atau bagaimana cara kerjanya. Sayangnya, ini berarti banyak ruang nama Hackage telah tercemari oleh kode yang buntu dan membusuk. Terkadang paket juga diunggah murni untuk penggunaan internal dalam suatu organisasi, atau untuk menyertai makalah akademis. Paket-paket ini seringkali juga tidak didokumentasikan.  

Bagi para pengembang yang datang ke Haskell dari ekosistem bahasa lain yang lebih menyukai filosofi sebelumnya (misalnya, Python, JavaScript, Ruby), melihat ribuan pustaka tanpa sedikit pun dokumentasi atau deskripsi tujuan dapat membuat mereka gelisah. Masih menjadi pertanyaan terbuka apakah kondisi budaya Hackage saat ini berkelanjutan mengingat perbedaan filosofis ini.  

Tak perlu dikatakan lagi, ada banyak sekali kode dan dokumentasi Haskell berkualitas sangat rendah di luar sana saat ini, jadi bersikap konservatif dalam penilaian pustaka adalah keterampilan yang diperlukan. Meskipun demikian, ada juga cukup banyak pustaka fenomenal di Hackage yang dikelola dengan sangat baik oleh banyak orang. Sebagai aturan umum, jika dokumentasi Haddock untuk pustaka tersebut tidak memiliki contoh kerja minimal , biasanya aman untuk berasumsi bahwa itu adalah pustaka bergaya RFC dan mungkin sebaiknya dihindari untuk kode produksi.  

Ada beberapa heuristik yang dapat Anda gunakan untuk menjawab pertanyaan Haruskah Saya Menggunakan Pustaka Hackage Ini ?  
- Periksa bagian "Diunggah" untuk melihat apakah penulis telah memperbaruinya dalam lima tahun terakhir.  
- Periksa alamat email pengelola ; jika penulis memiliki alamat email akademis dan belum mengunggah paket dalam dua tahun atau lebih, dapat diasumsikan bahwa ini adalah proyek tesis dan mungkin tidak seharusnya digunakan secara industri.  
- Periksa Modul untuk melihat apakah penulis telah menyertakan docstring Haddock tingkat atas. Jika penulis tidak menyertakan dokumentasi apa pun, maka pustaka tersebut kemungkinan berkualitas rendah dan tidak boleh digunakan secara industri.  
- Periksa dependensi untuk paket yang terikat base. Jika tidak menyertakan basis terbaru yang disertakan dengan versi GHC terbaru, maka kode tersebut kemungkinan besar tidak lagi dipelihara secara aktif.  
- Periksa pencarian Hackage terbalik untuk melihat apakah paket tersebut digunakan oleh pustaka lain dalam ekosistem. Misalnya: https://packdeps.haskellers.com/reverse/QuickCheck  

Contoh paket yang mengalami kerusakan bit:  
https://hackage.haskell.org/package/numeric-quest    

Contoh paket yang terawat dengan baik:  
https://hackage.haskell.org/package/QuickCheck  

__Stackage__  
Stackage adalah repositori pengemasan alternatif yang bersifat opsional dan mencerminkan sebagian dari Hackage. Paket-paket yang disertakan dalam Stackage dibangun melalui proses integrasi berkelanjutan yang masif, yang memeriksa apakah versi-versi tertentu berhasil terhubung satu sama lain. Hal ini dapat memberikan tingkat kepastian yang lebih tinggi bahwa batasan dari resolver tertentu menjamin kompatibilitas.  

Rilis Stackage dibuat setiap malam dan ada juga rilis stabil jangka panjang (LTS). Resolver harian memiliki konvensi tanggal, sedangkan rilis LTS memiliki versi mayor dan minor. Misalnya:  
- `lts-14.22`
- `nightly-2020-01-30`  

Lihat:  
- Stackage  
- FAQ Stackage

__GHCi__
GHCi adalah shell interaktif untuk kompiler GHC. GHCi adalah tempat kita akan menghabiskan sebagian besar waktu kita dalam pengembangan sehari-hari. Berikut adalah tabel perintah GHCi yang berguna.  
| Perintah | Pintasan | Aksi |
| :--- | :--- | :--- |
| `:reload` | `:r` | Muat ulang kode |
| `:type` | `:t` | Inspeksi tipe |
| `:kind` | `:k` | Mohon diperiksa |
| `:info` | `:i` | Informasi |
| `:print` | `:p` | Cetak ekspresi |
| `:edit` | `:e` | Muat file di editor sistem |
| `:load` | `:l` | Tetapkan modul Utama yang aktif di REPL |
| `:module` | `:m` | Tambahkan modul ke impor |
| `:add` | `:ad` | Muat file ke dalam namespace REPL |
| `:instances` | `:in` | Menampilkan contoh dari suatu typeclass |
| `:browse` | `:bro` | Telusuri semua simbol yang tersedia di namespace REPL. |  

Perintah introspeksi merupakan bagian penting dari proses debugging dan berinteraksi dengan kode Haskell:  
```
λ: :type 3
3 :: Num a => a
λ: :kind Either
Either :: * -> * -> *
λ: :info Functor
class Functor f where
  fmap :: (a -> b) -> f a -> f b
  (<$) :: a -> f b -> f a
        -- Defined in `GHC.Base'
  ...
λ: :i (:)
data [] a = ... | a : [a]       -- Defined in `GHC.Types'
infixr 5 :
```
Meng querying status terkini lingkungan global di shell juga dimungkinkan. Misalnya, untuk melihat binding dan tipe tingkat modul di GHCi, jalankan:  
```
λ: :browse
λ: :show bindings
```
Untuk memeriksa impor tingkat modul, jalankan perintah berikut:  
```
λ: :show imports
import Prelude -- implicit
import Data.Eq
import Control.Monad
```
Ekstensi bahasa dapat diatur di REPL.  
```
:set -XNoImplicitPrelude
:set -XFlexibleContexts
:set -XFlexibleInstances
:set -XOverloadedStrings
```
Untuk melihat flag dan pragma tingkat kompiler, gunakan:
```
λ: :set
options currently set: none.
base language is: Haskell2010
with the following modifiers:
  -XNoDatatypeContexts
  -XNondecreasingIndentation
GHCi-specific dynamic flag settings:
other dynamic, non-language, flag settings:
  -fimplicit-import-qualified
warning settings:

λ: :showi language
base language is: Haskell2010
with the following modifiers:
  -XNoDatatypeContexts
  -XNondecreasingIndentation
  -XExtendedDefaultRules
```
Ekstensi bahasa dan pragma kompiler dapat diatur pada prompt. Lihat Referensi Flag untuk koleksi opsi flag kompiler yang sangat banyak.  

Beberapa perintah untuk shell interaktif memiliki pintasan:
|        | Fungsi |
| :--- | :--- |
| `+t` | Tampilkan jenis ekspresi yang dievaluasi |
| `+s` | Tampilkan waktu dan penggunaan memori. |
| `+m` | Aktifkan ekspresi multi-baris yang dibatasi oleh `:{` dan `:}`. |
```
λ: :set +t
λ: []
[]
it :: [a]

λ: :set +s
λ: foldr (+) 0 [1..25]
325
it :: Prelude.Integer
(0.02 secs, 4900952 bytes)

λ: :set +m
λ: :{
λ:| let foo = do
λ:|           putStrLn "hello ghci"
λ:| :}
λ: foo
"hello ghci"
```
__.ghci.conf__    
Shell GHCi dapat dikustomisasi secara global dengan mendefinisikan file konfigurasi `ghci.confdi $HOME/.ghc/`atau di direktori kerja saat ini sebagai `./.ghci.conf.`  

Sebagai contoh, kita dapat menambahkan perintah untuk menggunakan pencarian tipe Hoogle dari dalam GHCi. Pertama, instal hoogle:
```
 # run one of these command
$ cabal install hoogle
$ stack install hoogle
```
Kemudian, kita dapat mengaktifkan fungsi pencarian dengan menambahkan perintah ke `ghci.conf`:  
```
:set prompt "λ: "

:def hlint const . return $ ":! hlint \"src\""
:def hoogle \s -> return $ ":! hoogle --count=15 \"" ++ s ++ "\""
λ: :hoogle (a -> b) -> f a -> f b
Data.Traversable fmapDefault :: Traversable t => (a -> b) -> t a -> t b
Prelude fmap :: Functor f => (a -> b) -> f a -> f b
```
Merupakan tradisi umum di komunitas untuk menetapkan warna sebagai tema jawaban λ:  
`:set prompt "\ESC[38;5;208m\STXλ>\ESC[m\STX "`  

GHC juga dapat dipaksa untuk memberikan pesan kesalahan yang sedikit lebih baik:  
```
-- Better errors
:set -ferror-spans -freverse-errors -fprint-expanded-synonyms
``` 
GHCi juga dapat menggunakan pustaka pretty printing untuk memformat semua output, yang seringkali jauh lebih mudah dibaca. Misalnya, jika proyek Anda sudah menggunakan pretty-simplepustaka amazing, cukup sertakan baris berikut dalam konfigurasi ghci Anda.
```
:set -ignore-package pretty-simple -package pretty-simple
:def! pretty \ _ -> pure ":set -interactive-print Text.Pretty.Simple.pPrint"
:pretty
```
Dan intro bawaan juga dapat dinonaktifkan dan diganti dengan sesuatu yang lebih masuk akal:  
```
:seti -XNoImplicitPrelude
:seti -XFlexibleContexts
:seti -XFlexibleInstances
:seti -XOverloadedStrings
import Protolude -- or any other preferred prelude
```
__Kinerja GHCi__  
Untuk proyek besar, GHCi dengan flag default dapat menggunakan cukup banyak memori dan membutuhkan waktu lama untuk kompilasi. Untuk mempercepat kompilasi dengan tetap menyimpan artefak untuk modul yang telah dikompilasi, kita dapat mengaktifkan kompilasi kode objek alih-alih bytecode.  
`:set -fobject-code`  

Mengaktifkan kompilasi kode objek dapat mempersulit inferensi tipe, karena informasi tipe yang diberikan ke shell terkadang kurang informatif dibandingkan kode yang dimuat dari sumber. Kurangnya spesifikasi ini dapat menyebabkan kerusakan pada beberapa ekstensi bahasa. Dalam hal ini, Anda dapat untuk sementara mengaktifkan kembali kompilasi bytecode per modul dengan menggunakan `-fbyte-code`flag tersebut.
```
:set -fbyte-code
:load MyModule.hs
``` 
Jika yang Anda butuhkan hanyalah pemeriksaan tipe kode Anda di shell interaktif, maka menonaktifkan pembuatan kode sepenuhnya akan membuat pemuatan ulang kode hampir seketika:  
`:set -fno-code`  

__Integrasi Editor__  
Haskell memiliki berbagai alat editor yang dapat digunakan untuk memberikan umpan balik dan fungsionalitas pengembangan interaktif seperti menanyakan tipe subekspresi, linting, pengecekan tipe, dan penyelesaian kode. Sebagian besar fitur ini disediakan oleh haskell-ide-engine yang berfungsi sebagai backend agnostik editor yang berinteraksi dengan GHC dan Cabal untuk menanyakan kode.  

Vim
- haskell-ide-engine
- haskell-vim
- vim-ormolu

Emacs
- haskell-mode
- haskell-ide-engine
- ormolu.el  

VSCode
- haskell-ide-engine - Plugin penyelesaian tab
- language-haskell - Plugin penyorotan sintaksis
- ghcid - Plugin pelaporan kesalahan interaktif
- hie-server - Plugin untuk melompat ke definisi dan penanganan tag
- hlint - Plugin untuk memeriksa linting dan gaya penulisan kode.
- ghcide - Plugin penyelesaian interaktif
- ormolu-vscode - Plugin pemformatan kode

__Paket Linux__  
Terdapat beberapa paket upstream untuk Linux yang dirilis oleh pengembangan GHC. Paket-paket utama yang perlu diperhatikan untuk Linux adalah:  
- Paket Debian
- Debian PPA
  
Untuk skrip dan alat operasi, biasanya disertakan perintah untuk menambahkan repositori apt berikut, dan kemudian menggunakannya untuk menginstal biner GHC dan cabal-install yang telah ditandatangani (jika menggunakan Cabal sebagai sistem pembangunan utama).  
```
$ sudo add-apt-repository -y ppa:hvr/ghc
$ sudo apt-get update
$ sudo apt-get install -y cabal-install-3.0 ghc-8.8.1
```
Tidak disarankan menggunakan pengelola paket sistem Linux untuk mengelola dependensi Haskell. Meskipun hal ini dapat dilakukan, dalam praktiknya lebih baik menggunakan Cabal atau Stack untuk membuat build yang terisolasi secara lokal guna menghindari ketidakkompatibilitas.  

__Nama__
Nama dalam Haskell berada dalam namespace tertentu. Nama tersebut bisa berupa nama tanpa kualifikasi atau berbentuk:  
`nub`  

Atau dikualifikasi berdasarkan modul tempat mereka berasal, seperti:  
`Data.List.nub`  

Namespace utama dijelaskan di bawah ini beserta konvensi penamaannya.
| Ruang nama | Konvensi |
| :--- | :--- |
| Modul | Huruf Kapital |
| Fungsi | Huruf kecil |
| Variabel | Huruf kecil |
| Tipe Variabel | Huruf kecil |
| Tipe data | Huruf Kapital |
| Konstruktor | Huruf Kapital |
| Typeclasses | Huruf Kapital |
| Sinonim | Huruf Kapital |
| Keluarga Tipe | Huruf Kapital |  

__Modul__  
Suatu modul terdiri dari sekumpulan impor dan ekspor, dan ketika dikompilasi akan menghasilkan sebuah antarmuka yang dihubungkan dengan modul Haskell lainnya. Suatu modul dapat mengekspor ulang simbol dari modul lain.  
```
-- A module starts with its export declarations of symbols declared in this file.
module MyModule (myExport1, myExport2) where

-- Followed by a set of imports of symbols from other files
import OtherModule (myImport1, myImport2)

-- Rest of the logic and definitions in the module follow
-- ...
```
Grafik ketergantungan modul secara opsional dapat bersifat siklik (yaitu, mereka mengimpor simbol dari satu sama lain) melalui penggunaan file boot, tetapi hal ini seringkali sebaiknya dihindari jika memungkinkan.  
Terdapat berbagai strategi impor modul. Misalnya, kita dapat:  

Impor semua simbol ke dalam namespace lokal.  
`import Data.List`  

Impor simbol terpilih ke dalam namespace lokal:  
`import Data.List (nub, sort)`   

Impor ke dalam namespace global dengan menyembunyikan sebuah simbol:  
`import Data.List hiding (nub)`  

Impor simbol yang memenuhi syarat di bawah Data.Mapnamespace ke dalam namespace lokal.  
`import qualified Data.Map`    

Simbol impor yang memenuhi syarat dan ditetapkan ulang ke namespace khusus ( M, dalam contoh di bawah ini):  
`import qualified Data.Map as M`  

Anda juga dapat memasukkan beberapa modul ke dalam namespace yang sama selama simbol-simbolnya tidak saling bertentangan:  
```
import qualified Data.Map as M  
import qualified Data.Map.Strict as M
```
Modul utama adalah modul khusus yang memesan nama Maindan memiliki ekspor tipe wajib IO ()yang dipanggil saat program yang dapat dieksekusi dijalankan. Ini adalah titik masuk dari sistem ke dalam program Haskell.  
```
module Main where
main = print "Hello World!"
```

___Fungsi__  
Fungsi adalah konstruksi utama dalam Haskell. Sebuah fungsi fdengan dua argumen xdapat ydidefinisikan dalam satu baris sebagai sisi kiri dan sisi kanan dari sebuah persamaan:  
`f x y = x + y`  

Baris ini mendefinisikan sebuah fungsi bernama fdengan dua argumen, yang di sisi kanan menambahkan dan menghasilkan hasilnya. Inti dari gagasan pemrograman fungsional adalah bahwa fungsi komputasi harus berperilaku seperti fungsi matematika. Misalnya, pertimbangkan definisi matematika dari fungsi Haskell di atas, yang, selain tanda kurung, terlihat sama:   
`f ( x ,  y ) =  x  +  y`

Dalam Haskell, sebuah fungsi dengan dua argumen tidak harus diterapkan pada dua argumen. Hasil dari penerapan hanya argumen pertama adalah menghasilkan fungsi lain yang nantinya dapat diterapkan argumen kedua. Misalnya, kita dapat mendefinisikan sebuah addfungsi dan kemudian fungsi dengan satu argumen inc, hanya dengan menerapkan argumen pertama terlebih dahulu 1ke fungsi tersebut add:
```
add x y = x + y
inc = add 1
λ: inc 4
5
```
Selain fungsi bernama, Haskell juga memiliki fungsi lambda anonim yang ditandai dengan garis miring terbalik. Misalnya, fungsi identitas:  
`id x = x`  

Identik dengan:  
`id = \x -> x`  

Fungsi dapat memanggil dirinya sendiri atau fungsi lain sebagai argumen; fitur ini dikenal sebagai fungsi tingkat tinggi . Misalnya, fungsi berikut menerapkan argumen tertentu f, yang juga merupakan fungsi, ke suatu nilai x dua kali.  
`applyTwice f x = f (f x)`

__Jenis__  
Pemrograman fungsional bertipe sangat penting bagi paradigma Haskell modern. Tetapi apa sebenarnya tipe itu?  
Sintaks suatu bahasa pemrograman dijelaskan oleh konstruksi yang mendefinisikan tipe-tipenya, dan semantiknya dijelaskan oleh interaksi antar konstruksi tersebut. Sistem tipe menambahkan struktur tambahan di atas sintaks yang memberikan batasan pada pembentukan ekspresi berdasarkan konteks di mana ekspresi tersebut muncul .  

Bahasa pemrograman dinamis mengaitkan tipe dengan nilai pada saat evaluasi , sedangkan bahasa pemrograman bertipe statis mengaitkan tipe dengan ekspresi sebelum evaluasi . Bahasa dinamis dalam arti tertentu sama statisnya dengan bahasa statis, namun memiliki sistem tipe yang terdegenerasi dengan hanya satu tipe. Filosofi dominan dalam pemrograman fungsional adalah untuk "membuat keadaan yang tidak valid tidak dapat direpresentasikan" pada waktu kompilasi, daripada melakukan sejumlah besar pemeriksaan pada waktu eksekusi. Untuk tujuan ini, Haskell telah mengembangkan sistem tipe yang kaya yang didasarkan pada kalkulus lambda bertipe yang dikenal sebagai Sistem-F Girard (Lihat Tipe Rank-N ) dan secara bertahap menambahkan ekstensi untuk mendukung pemrograman tingkat tipe yang lebih banyak selama bertahun-tahun.  

Jenis-jenis tanah berikut ini cukup umum:  
- `()`- Jenis unit
- `Char`- Satu karakter Unicode (“titik kode”)
- `Text`- String Unicode
- `Bool`- Nilai Boolean
- `Int`- Bilangan bulat mesin
- `Integer`- Bilangan bulat presisi sembarang GMP
- `Float`- Nilai titik mengambang mesin
- `Double`- Mesin nilai floating point ganda

Tipe berparameter terdiri dari sebuah tipe dan beberapa parameter tipe yang ditunjukkan sebagai variabel tipe huruf kecil . Variabel-variabel ini dikaitkan dengan struktur data umum seperti daftar dan tupel.  
- `[a]`– Daftar homogen dengan elemen bertipea
- `(a,b)`– Tuple dengan dua elemen bertipe a dan b
- `(a,b,c)`– Tuple dengan tiga elemen bertipe a, b, dan c
  
Sistem tipe berkembang cukup pesat dari sini, tetapi ini adalah tipe dasar yang akan Anda temui pertama kali. Lihat bab-bab selanjutnya untuk semua tipe fitur lanjutan yang dapat diaktifkan secara opsional. Tutorial ini hanya akan membahas sebagian kecil dari teori sistem tipe. Untuk pembahasan yang lebih mendalam, terdapat dua teks utama yang menjadi acuan:  
- Pierce, BC, & Benjamin, C. (2002). Tipe dan Bahasa Pemrograman . MIT Press.
- Harper, R. (2016). Landasan Praktis untuk Bahasa Pemrograman . Cambridge University Press.

__Ketik Tanda Tangan__  
Fungsi tingkat atas Haskell terdiri dari dua baris. Definisi tingkat nilai yang berupa nama fungsi, diikuti oleh argumennya di sisi kiri tanda sama dengan, dan kemudian isi fungsi yang menghitung nilai yang dihasilkannya di sisi kanan:
```
myFunction x y = x ^ 2 + y ^ 2
--   ^     ^ ^   ^^^^^^^^^^^^^
--   |     | |   |
--   |     | |   +-- function body
--   |     | +------ second argument
--   |     +-------- first argument 
--   +-------------- function
```
Definisi tingkat tipe adalah nama fungsi diikuti oleh tipe argumennya yang dipisahkan oleh tanda panah, dan istilah terakhir adalah tipe dari seluruh isi fungsi, yang berarti tipe nilai yang dihasilkan oleh fungsi itu sendiri.  
```
myFunction :: Int -> Int -> Int
--   ^          ^     ^    ^^^^^
--   |          |     |    |
--   |          |     |    +- return type
--   |          |     +------ second argument
--   |          +------------ first argument 
--   +----------------------- function
```
Berikut adalah contoh sederhana dari sebuah fungsi yang menjumlahkan dua bilangan bulat.  
```
add :: Integer -> Integer -> Integer
add x y = x + y
```
Fungsi juga mampu memanggil fungsi lain di dalam badan fungsinya:  
```
inc :: Integer -> Integer
inc = add 1
```
Fungsi paling sederhana, yang disebut fungsi identitas , adalah fungsi yang menerima satu nilai dan langsung mengembalikannya. Ini adalah contoh fungsi polimorfik karena dapat menangani nilai dari tipe apa pun . Fungsi identitas bekerja sama baiknya pada string maupun bilangan bulat.
```
id :: a -> a
id x = x
```
Alternatifnya, ini dapat ditulis dalam bentuk fungsi lambda anonim yang berupa garis miring terbalik diikuti oleh daftar argumen yang dipisahkan spasi, kemudian diikuti oleh isi fungsi.
```
id :: a -> a
id = \x -> x
```
Salah satu ide besar dalam pemrograman fungsional adalah bahwa fungsi itu sendiri merupakan nilai kelas satu yang dapat diteruskan ke fungsi lain sebagai argumen. Misalnya, applyTwicefungsi tersebut mengambil argumen fyang bertipe ( a -> a) dan menerapkan fungsi tersebut pada nilai yang diberikan xdua kali dan menghasilkan hasilnya. applyTwiceadalah fungsi tingkat tinggi yang akan mengubah satu fungsi menjadi fungsi lain.
```
applyTwice :: (a -> a) -> a -> a
applyTwice f x = f (f x)
```
Seringkali di sebelah kiri tanda tangan tipe, Anda akan melihat panah besar =>yang menunjukkan serangkaian batasan atas tanda tangan tipe tersebut. Setiap batasan ini akan ditulis dengan huruf besar dan biasanya menyebutkan setidaknya satu variabel tipe di sisi kanan panah. Batasan ini dapat berarti banyak hal, tetapi dalam bentuk paling sederhana, batasan tersebut menunjukkan bahwa variabel tipe harus memiliki implementasi dari kelas tipe . addFungsi di bawah ini beroperasi pada dua nilai serupa x, dan y, tetapi nilai-nilai ini harus memiliki antarmuka numerik untuk menjumlahkannya.
```
add :: (Num a) => a -> a -> a
add x y = x + y
```
Tanda tangan tipe juga dapat muncul pada tingkat nilai dalam bentuk tanda tangan tipe eksplisit yang ditunjukkan dalam tanda kurung.
```
add1 :: Int -> Int
add1 x = x + (1 :: Int)
```
Hal ini terkadang diperlukan untuk memberikan petunjuk tambahan kepada pemeriksa tipe ketika istilah-istilah tertentu ambigu bagi pemeriksa tipe, atau ketika ekstensi bahasa tambahan telah diaktifkan yang tidak memiliki metode inferensi yang tepat untuk menyimpulkan semua variabel tipe.

__Currying__  
Dalam bahasa pemrograman lain, fungsi biasanya memiliki aritas yang menentukan jumlah argumen yang dapat diterima oleh suatu fungsi. Beberapa bahasa memiliki aritas tetap (seperti Fortran), sementara yang lain memiliki aritas fleksibel (seperti Python) di mana jumlah argumen dapat bervariasi. Haskell mengikuti aturan yang sangat sederhana: semua fungsi di Haskell hanya menerima satu argumen. Untuk fungsi multi-argumen (beberapa di antaranya telah kita lihat), argumen akan diterapkan satu per satu hingga fungsi tersebut jenuh dan isi fungsi dievaluasi.  

Sebagai contoh, fungsi tambah di atas dapat diterapkan sebagian untuk menghasilkan fungsi tambah1:  
```
add :: Int -> Int -> Int
add x y = x + y

add1 :: Int -> Int
add1 = add 1
```
Uncurrying adalah proses mengubah fungsi yang menerima dua argumen menjadi fungsi yang menerima tupel argumen. Prelude Haskell menyertakan fungsi curry dan uncurry untuk mengubah fungsi yang menerima tupel argumen menjadi fungsi yang menerima banyak argumen, dan sebaliknya:
```
curry :: ((a, b) -> c) -> a -> b -> c
uncurry :: (a -> b -> c) -> (a, b) -> c
```
Sebagai contoh, uncurry yang diterapkan pada fungsi add akan menghasilkan fungsi yang menerima tuple bilangan bulat:
```
uncurryAdd :: (Int, Int) -> Int
uncurryAdd = uncurry add

example :: Int
example = uncurryAdd (1,2)
```

__Tipe Data Aljabar__  
Tipe data kustom di Haskell didefinisikan dengan datakata kunci `sum` diikuti oleh nama tipe, parameternya, dan kemudian serangkaian konstruktor . Konstruktor yang mungkin adalah tipe penjumlahan atau tipe perkalian . Semua tipe data di Haskell dapat dinyatakan sebagai penjumlahan dari perkalian. Tipe penjumlahan adalah serangkaian opsi yang dipisahkan oleh tanda pipa (|).  

Suatu tipe data hanya dapat diisi oleh satu nilai dari tipe penjumlahan dan secara intuitif memodelkan serangkaian "opsi" yang dapat diambil oleh suatu nilai. Sementara tipe produk merupakan kombinasi dari serangkaian nilai bertipe, yang berpotensi dinamai berdasarkan kolom rekaman. Misalnya, berikut adalah dua definisi tipe produk Point, yang terakhir dengan dua kolom xdan y.  
```
data Point = Point Int Int
data Point = Point { x :: Int, y :: Int }
```
Sebagai contoh lain: Setumpuk kartu remi biasa dapat dimodelkan oleh himpunan tipe perkalian dan penjumlahan berikut:
```
data Suit = Clubs | Diamonds | Hearts | Spades
data Color = Red | Black
data Value 
  = Two
  | Three
  | Four
  | Five
  | Six
  | Seven
  | Eight
  | Nine
  | Ten 
  | Jack
  | Queen
  | King
  | Ace
  deriving (Eq, Ord)
```
Suatu tipe data rekaman dapat menggunakan tipe data kustom ini untuk mendefinisikan semua parameter yang menentukan sebuah kartu bermain individual.
```
data Card = Card
  { suit  :: Suit
  , color :: Color
  , value :: Value
  }
```
Beberapa contoh nilai:
```
queenDiamonds :: Card
queenDiamonds = Card Diamonds Red Queen

-- Alternatively 
queenDiamonds :: Card
queenDiamonds = Card { suit = Diamonds, color = Red, value = Queen }
```
Masalah dengan definisi tipe data ini adalah bahwa ia menerima beberapa nilai yang salah format. Misalnya, dimungkinkan untuk membuat instance Carddengan suit Heartstetapi dengan warna Blackyang merupakan nilai yang tidak valid. Konvensi untuk mencegah nilai-nilai semacam ini di Haskell adalah dengan membatasi ekspor konstruktor dalam sebuah modul dan hanya menyediakan sejumlah fungsi terbatas yang diekspor modul tersebut, yang dapat menegakkan batasan ini. Ini adalah konstruktor cerdas dan pola yang sangat umum dalam desain pustaka Haskell. Misalnya, kita dapat mengekspor fungsi untuk membangun kartu suit tertentu yang menegakkan invariant warna.
```
module Cards (Card, diamond, spade, heart, club) where

diamond :: Value -> Card
diamond = Card Diamonds Red

spade :: Value -> Card
spade = Card Spades Black

heart :: Value -> Card
heart = Card Hearts Red

club :: Value -> Card
club = Card Clubs Black
```
Tipe data juga dapat bersifat rekursif , dalam arti bahwa tipe data tersebut dapat memuat dirinya sendiri sebagai field. Contoh yang paling umum adalah linked list yang dapat didefinisikan secara rekursif sebagai list kosong atau nilai yang ditautkan ke versi dirinya sendiri yang berpotensi bersarang.  
`data List a = Nil | List a (List a)`  

Contoh nilainya akan terlihat seperti ini:
```
list :: List Integer
list = List 1 (List 2 (List 3 Nil))
```
Konstruktor untuk tipe data juga dapat didefinisikan sebagai simbol infiks. Ini agak jarang, tetapi terkadang digunakan dalam pustaka yang lebih banyak menggunakan matematika. Misalnya, konstruktor untuk tipe daftar kita dapat didefinisikan sebagai operator infiks :+:. Ketika nilai dicetak menggunakan instance Show, operator akan dicetak dalam bentuk infiks.  
`data List a = Nil | a :+: (List a)`

__Daftar__  
Linked list atau cons list adalah struktur data fundamental dalam pemrograman fungsional. GHC memiliki sintaksis bawaan berupa sintaksis list yang memungkinkan kita untuk menulis list yang dapat diperluas menjadi pemanggilan eksplisit operator cons .(:) Operator ini bersifat asosiatif kanan dan contohnya ditunjukkan di bawah ini:
```
[1,2,3] = 1 : 2 : 3 : []      
[1,2,3] = 1 : (2 : (3 : [])) -- with explicit parens
```
Sintaks ini juga meluas ke tingkat tipe di mana daftar direpresentasikan sebagai tanda kurung di sekitar tipe nilai yang dikandungnya.
```
myList1 :: [Int]
myList1 = [1,2,3]

myList2 :: [Bool]
myList2 = [True, True, False]
```
Operator cons sendiri memiliki tanda tangan tipe yang mengambil elemen kepala sebagai argumen pertamanya dan argumen ekor sebagai argumen keduanya.  
`(:) :: a -> [a] -> [a]`  

Modul Data.Listdari standar Prelude mendefinisikan berbagai fungsi utilitas untuk operasi pada linked list. Misalnya, lengthfungsi tersebut mengembalikan panjang integral dari jumlah elemen dalam linked list.  
`length :: [a] -> Int`  

Sementara takefungsi tersebut mengekstrak sejumlah elemen tetap dari daftar.  
`take :: Int -> [a] -> [a]`  

Kedua fungsi ini murni dan mengembalikan daftar baru tanpa memodifikasi daftar yang mendasarinya yang diteruskan sebagai argumen.  

Fungsi lain iterateadalah contoh fungsi yang mengembalikan daftar tak terbatas . Fungsi ini mengambil sebuah fungsi sebagai argumen pertamanya, kemudian berulang kali menerapkan fungsi tersebut untuk menghasilkan elemen baru dari daftar berantai.  `iterate :: (a -> a) -> a -> [a]`  

Penggunaan daftar tak terbatas ini dapat dimanfaatkan sebagai konstruksi alur kontrol untuk membuat perulangan. Misalnya, alih-alih menulis perulangan eksplisit, seperti yang kita lakukan dalam bahasa pemrograman lain, kita malah membuat fungsi yang menghasilkan elemen daftar. Contohnya, menghasilkan daftar yang menghasilkan pangkat dua secara berurutan:  
`powersOfTwo = iterate (2*) 1`  

Kita kemudian dapat menggunakan fungsi tersebut untuk mengevaluasi aliran data yang tertundatake ini hingga kedalaman yang diinginkan.  
```
λ: take 15 powersOfTwo
[1,2,4,8,16,32,64,128,256,512,1024,2048,4096,8192,16384]
```
Perulangan yang setara dalam bahasa imperatif akan terlihat seperti berikut.
```
def powersOfTwo(n):
    square_list = [1]
    for i in range(1,n+1):
        square_list.append(2 ** i)
    return square_list

print(powersOfTwo(15))
```

__Pencocokan Pola__  
Untuk membongkar tipe data aljabar dan mengekstrak field-fieldnya, kita akan menggunakan konstruksi bahasa bawaan yang dikenal sebagai pencocokan pola . Ini dilambangkan dengan casesintaks dan meneliti nilai tertentu. Ekspresi case kemudian akan diikuti oleh serangkaian kecocokan yang terdiri dari pola di sebelah kiri dan ekspresi sembarang di sebelah kanan. Pola di sebelah kiri semuanya akan terdiri dari konstruktor untuk tipe nilai yang diteliti dan harus mencantumkan semua konstruktor yang mungkin. Untuk pola tipe produk yang diteliti, serangkaian variabel akan mengikat field yang terkait dengan lokasi posisinya dalam konstruktor. Tipe semua ekspresi di sisi kanan kecocokan harus identik.  

Pencocokan pola dapat ditulis dalam pernyataan case eksplisit atau dalam deklarasi fungsional tingkat atas. Yang terakhir hanyalah perluasan dari yang pertama dalam fase desugaring pada kompiler.  
```
data Example = Example Int Int Int

example1 :: Example -> Int
example1 x = case x of 
  Example a b c -> a + b + c

example2 :: Example -> Int
example2 (Example a b c) = a + b +c
```
Melanjutkan contoh kartu bermain di bagian sebelumnya, kita dapat menggunakan pola untuk menghasilkan fungsi yang menghitung nilai nominal kartu bermain.  
```
value :: Value -> Integer
value card = case card of
  Two    -> 2
  Three  -> 3
  Four   -> 4
  Five   -> 5
  Six    -> 6
  Seven  -> 7
  Eight  -> 8
  Nine   -> 9
  Ten    -> 10
  Jack   -> 10
  Queen  -> 10
  King   -> 10
  Ace    -> 1
```  
Dan kita dapat menggunakan pencocokan pola ganda untuk menghasilkan fungsi yang menentukan jenis kartu mana yang mengalahkan jenis kartu lainnya. Misalnya, kita dapat memperkenalkan urutan jenis kartu di mana peringkat kartu berurutan (Klub, Berlian, Hati, Spasi). _Garis bawah yang digunakan di dalam pola menunjukkan pola wildcard dan cocok dengan konstruktor apa pun yang diberikan. Ini harus menjadi pola terakhir yang digunakan dalam daftar pencocokan.  
```
suitBeats :: Suit -> Suit -> Bool
suitBeats Clubs    Diamonds  = True
suitBeats Clubs    Hearts    = True
suitBeats Clubs    Spaces    = True
suitBeats Diamonds Hearts    = True
suitBeats Diamonds Spades    = True
suitBeats Hearts   Spades    = True
suitBeats _        _         = False
```  
Dan akhirnya kita dapat menulis sebuah fungsi yang menentukan apakah kartu lain mengalahkan kartu lain berdasarkan dua fungsi pencocokan pola di atas. Pencocokan pola berikut membawa nilai-nilai rekaman ke dalam lingkup badan fungsi dan menetapkannya ke nama-nama yang ditentukan dalam sintaks pola.
```
beats :: Card -> Card -> Bool
beats (Card suit1 color1 value1) (Card suit2 color2 value2) = 
  (suitBeats suit1 suit2) && (value1 > value2)
```
Fungsi juga dapat memanggil dirinya sendiri. Ini dikenal sebagai rekursi . Hal ini cukup umum dalam definisi pencocokan pola yang secara rekursif membongkar atau membangun struktur data. Pola semacam ini adalah salah satu mode utama pemrograman fungsional.  
Dua pencocokan pola rekursif berikut ini adalah bentuk desusuasi satu sama lain:
```
fib :: Integer -> Integer
fib 0 = 0
fib 1 = 1
fib n = fib (n-1) + fib (n-2)
fib :: Integer -> Integer
fib m = case m of
  0 -> 0
  1 -> 1
  n -> fib (n-1) + fib(n-2)
```  
Pencocokan pola pada daftar juga merupakan pola yang sangat umum. Ia memiliki sintaks pola khusus dan variabel ekor biasanya berbentuk jamak. Dalam contoh berikut x, menunjukkan variabel kepala dan xs menunjukkan ekor. Misalnya, fungsi berikut menelusuri daftar bilangan bulat dan menambahkan (+1)ke setiap nilai.  
```
addOne :: [Int] -> [Int]
addOne (x : xs) = (x+1) : (addOne xs)
addOne [] = []
```

__Penjaga__  
Pernyataan penjaga (guard statements) adalah ekspresi yang menghasilkan nilai boolean yang dapat digunakan untuk membatasi pencocokan pola. Pernyataan ini muncul dalam pernyataan pencocokan pola di tingkat atas dengan sintaks pipa di sebelah kiri yang menunjukkan kondisi penjaga. Kondisi khusus otherwisehanyalah penggantian nama nilai boolean Trueyang diekspor dari Prelude.  
```
absolute :: Int -> Int
absolute n 
  | n < 0     = (-n)
  | otherwise = n
```
Guard juga dapat muncul dalam ekspresi kasus pola.
```
absoluteJust :: Maybe Int -> Maybe Int
absoluteJust n = case n of
  Nothing -> Nothing
  Just n
    | n < 0     -> Just (-n)
    | otherwise -> Just n
```

__Operator dan Bagian__  
Operator adalah fungsi yang dapat diterapkan menggunakan sintaks infiks atau diterapkan sebagian menggunakan bagian. Operator dapat didefinisikan untuk menggunakan kombinasi apa pun dari simbol ASCII khusus atau simbol Unicode apa pun.  
`! # % & * + . / < = > ? @ \ ^ | - ~ :`  

Berikut ini adalah sintaks yang dicadangkan dan tidak dapat ditimpa:  
`.. : :: = \ | <- -> @ ~ =>`  

Operator termasuk dalam salah satu dari tiga kelas fiksasi.  
- Sisipan - Tempat di antara ungkapan
- Awalan - Ditempatkan sebelum ungkapan
- Postfix - Ditempatkan setelah ekspresi. Lihat Operator Postfix.  
Ekspresi yang melibatkan operator infiks dibedakan berdasarkan ketetapan dan prioritas operator tersebut. Operator infiks bersifat asosiatif kiri atau kanan. Asosiativitas menentukan bagaimana operator dengan prioritas yang sama dikelompokkan jika tidak ada tanda kurung.  
```
a + b + c + d   =   ((a + b) + c) + d    -- left associative
a + b + c + d   =   a + (b + (c + d))    -- right associative
```
Prioritas dan asosiatifitas ditunjukkan oleh deklarasi ketetapan untuk operator menggunakan salah satu dari infixr infixlkeduanya infix. Operator standar yang didefinisikan dalam Prelude memiliki tabel prioritas berikut.  
```
infixr 9  .
infixr 8  ^, ^^, **
infixl 7  *, /, `quot`, `rem`, `div`, `mod`
infixl 6  +, -
infixr 5  ++
infix  4  ==, /=, <, <=, >=, >
infixr 3  &&
infixr 2  ||
infixr 1  >>, >>=
infixr 0  $, `seq`
```  
Bagian ditulis sebagai ( op e )atau ( e op ). Misalnya:  
```
(+1) 3
(1+) 3
```  
Operator yang ditulis di dalam tanda kurung diterapkan seperti fungsi tradisional. Misalnya, berikut ini adalah operator yang setara:  
`(+) x y   =   x + y`

__Tuple__  
Tuple adalah struktur heterogen yang berisi sejumlah nilai tetap. Beberapa contoh sederhana ditunjukkan di bawah ini:  
```
-- 2-tuple
tuple2 :: (Integer, String)
tuple2 = (1, "foo")

-- 3-tuple
tuple3 :: (Integer, Integer, Integer)
tuple3 = (10, 20, 30)
```  
Untuk pasangan dua elemen (two-tuple), terdapat dua fungsi fstyang sndmasing-masing mengekstrak nilai kiri dan kanan.  
```
fst :: (a,b) -> a
snd :: (a,b) -> b
```
GHC mendukung tuple hingga ukuran 62.  

__Klausul Di Mana & Sewa__  
Sintaks Haskell berisi dua jenis sintaks deklarasi yang berbeda: ` letlet` dan ` wherelet`. Sebuah binding `let` adalah sebuah ekspresi dan mengikat di mana saja di dalam badannya. Misalnya, binding `let` berikut mendeklarasikan `let` xdan y`let` di dalam ekspresi `let` x+y.  
`f = let x = 1; y = 2 in (x+y)`  

Pengikatan (binding) adalah konstruksi sintaks tingkat atas (yaitu bukan ekspresi) yang mengikat variabel di akhir suatu fungsi. Misalnya, berikut ini mengikat xdan ydi dalam badan fungsi yang fmana adalah x+y.  
`f = x+y where x=1; y=1`  

Klausul where mengikuti aturan tata letak Haskell di mana definisi dapat dicantumkan pada baris baru selama definisi tersebut memiliki indentasi yang lebih besar daripada definisi tingkat atas pertama yang terikat padanya.  
```
f = x+y 
  where
    x = 1
    y = 1
```

__Kondisional__  
Haskell memiliki sintaks bawaan untuk memeriksa ekspresi boolean. Ini adalah ekspresi kelas satu yang dikenal sebagai ifpernyataan. Pernyataan if berbentuk if cond then trueCond else falseCond. Baik pernyataan Truedan Falseharus ada.  
```
absolute :: Int -> Int
absolute n = 
  if (n < 0) 
    then (-n) 
    else n
```  
Pernyataan if hanyalah sintaksis tambahan untuk caseekspresi atas nilai boolean. Contoh berikut setara dengan contoh di atas.
```
absolute :: Int -> Int
absolute n = case (n < 0) of 
  True  -> (-n)
  False -> n
```

__Komposisi Fungsi__  
Fungsi jelas merupakan inti dari pemrograman fungsional. Dalam matematika, komposisi fungsi adalah operasi yang mengambil dua fungsi dan menghasilkan fungsi lain dengan hasil dari fungsi argumen pertama yang diterapkan pada hasil fungsi kedua. Ini ditulis dalam notasi matematika sebagai:  
`g  ∘  f`  

Kedua fungsi tersebut beroperasi pada suatu domain. Misalnya X , Y , dan Z.  
`f  :  X  →  Y     g  :  Y  →  Z`  

Atau dalam notasi Haskell:
```
f :: X -> Y
g :: Y -> Z
```
Operasi komposisi menghasilkan fungsi baru:  
`g  ∘  f  :  X  →  Z`  

Dalam Haskell, operator ini diberi operator infiks khusus agar tampak mirip dengan notasi matematika. Secara intuitif, operator ini mengambil dua fungsi bertipe b -> cdan a -> bdan menggabungkannya untuk menghasilkan fungsi baru. Ini adalah contoh kanonik dari fungsi tingkat tinggi.  
```
(.) :: (b -> c) -> (a -> b) -> a -> c
f . g = \x -> f (g x)
```  
Kode Haskell akan banyak menggunakan operator ini untuk menyusun rangkaian fungsi. Misalnya, berikut ini menyusun rangkaian fungsi pemrosesan daftar sort, filterdan map:
```
example :: [Integer] -> [Integer]
example =
    sort
  . filter (<100)
  . map (*10)
```  
Fungsi tingkat tinggi umum lainnya adalah flipfungsi yang mengambil fungsi dengan dua argumen sebagai argumen pertamanya, dan membalik urutan kedua argumen tersebut untuk mengembalikan fungsi baru.  
`flip :: (a -> b -> c) -> b -> a -> c`

Operator yang paling umum di seluruh Haskell adalah operator aplikasi fungsi $. Fungsi ini bersifat asosiatif kanan dan mengambil seluruh ekspresi di sisi kanan operator dan menerapkannya ke fungsi di sisi kiri.  
```
infixr 0 $
($) :: (a -> b) -> a -> b
```
Ini cukup sering digunakan dalam pola di mana sisi kiri merupakan komposisi fungsi lain yang diterapkan pada satu argumen. Hal ini umum dalam gaya pemrograman point-free yang berupaya meminimalkan jumlah argumen input demi komposisi fungsi tingkat tinggi murni. Bentuk kebalikan dari fungsi ini melakukan hal yang berlawanan dan bersifat asosiatif kiri, serta menerapkan seluruh ekspresi sisi kiri ke fungsi yang diberikan pada argumen kedua fungsi tersebut.
```
infixl 1 &
(&) :: a -> (a -> b) -> b 
```
Sebagai perbandingan, perhatikan penggunaan koma $(,) &dan tanda kurung eksplisit.
```
ex1 = f1 . f2 . f3 . f4 $ input -- with ($)
ex1 = input & f1 . f2 . f3 . f4 -- with (&)
ex1 = (f1 . f2 . f3 . f4) input -- with explicit parens
```
Fungsi ini onmenerima sebuah fungsi bdan menghasilkan hasil dari penerapan fungsi unary upada dua argumen xdan y. Ini adalah fungsi tingkat tinggi yang mengubah dua input dan menggabungkan outputnya.  
`on :: (b -> b -> c) -> (a -> b) -> a -> a -> c`  

Ini sering digunakan dalam fungsi pengurutan. Misalnya, kita dapat menulis fungsi pengurutan khusus yang mengurutkan daftar berisi daftar berdasarkan panjangnya.
```
λ: import Data.List
λ: sortSize = sortBy (compare `on` length)
λ: sortSize [[1,2], [1,2,3], [1]]
[[1],[1,2],[1,2,3]]
```

__List Comprehensions__  
List comprehension adalah konstruksi sintaksis yang pertama kali berasal dari bahasa Haskell dan kini telah menyebar ke bahasa pemrograman lain. List comprehension menyediakan cara sederhana untuk bekerja dengan daftar dan urutan nilai yang mengikuti pola. Sintaks list comprehension terdiri dari tiga komponen:  
- Generator - Ekspresi yang mengevaluasi daftar nilai yang secara iteratif ditambahkan ke hasilnya.  
- Binding let - Ekspresi yang menghasilkan nilai konstan yang cakupannya sama pada setiap iterasi.  
- Guard - Ekspresi yang menghasilkan ekspresi boolean yang menentukan apakah iterasi ditambahkan ke hasil.

Generator paling sederhana hanyalah sebuah daftar itu sendiri. Contoh berikut menghasilkan daftar nilai bilangan bulat, di mana setiap elemen dikalikan dengan dua.
```
λ: [2*x | x <- [1,2,3,4,5]]
--        ^^^^^^^^^^^^^^^^
--            Generator
[2,4,6,8,10]
```
Kita dapat memperluas ini dengan menambahkan pernyataan `let` yang menggeneralisasi pengali pada setiap langkah dan mengikatnya ke sebuah variabel n.  
```
λ: [n*x | x <- [1,2,3,4,5], let n = 3]
--                          ^^^^^^^^^
--                          Let binding
[3,6,9,12,15]
```  
Dan kita juga dapat membatasi himpunan nilai yang dihasilkan hanya pada subset nilai yang xmemenuhi suatu kondisi. Dalam hal ini, kita membatasi hanya pada nilai-nilai yang xmerupakan bilangan ganjil.
```
λ: [n*x | x <- [1,2,3,4,5], let n = 3, odd x]
--                                     ^^^^^
--                                     Guard
[3,9,15]
```
Komprehensi dengan beberapa generator akan menggabungkan setiap generator secara berpasangan untuk menghasilkan produk Kartesius dari semua hasilnya.
```
λ: [(x,y) | x <- [1,2,3], y <- [10,20,30]]
[(1,10),(1,20),(1,30),(2,10),(2,20),(2,30),(3,10),(3,20),(3,30)]

λ: [(x,y,z) | x <- [1,2], y <- [10,20], z <- [100,200]]
[(1,10,100),(1,10,200),(1,20,100),(1,20,200),(2,10,100),(2,10,200),(2,20,100),(2,20,200)]
```
Haskell memiliki sintaks pemahaman bawaan yang merupakan sintaksis ringkas untuk metode-metode spesifik dari Enumtypeclass tersebut.
| Syntax Sugar | Metode Kelas Enum |
| :--- | :--- |
| `[ e1.. ]` | `enumFrom e1` |
| `[ e1,e2.. ]` | `enumFromThen e1 e2` |
| `[ e1..e3 ]` | `enumFromTo e1 e3` |
| `[ e1,e2..e3 ]` | `enumFromThenTo e1 e2 e3` |  
Terdapat sebuah Enuminstance untuk Integer kedua Chartipe tersebut, sehingga kita dapat menulis list comprehension untuk keduanya, yang menghasilkan rentang nilai.  
```
λ: [1 .. 15]
[1,2,3,4,5,6,7,8,9,10,11,12,13,14,15]

λ: ['a' .. 'z']
"abcdefghijklmnopqrstuvwxyz"

λ: [1,3 .. 15]
[1,3,5,7,9,11,13,15]

λ: [0,50..500]
[0,50,100,150,200,250,300,350,400,450,500]
```  
Pemahaman ini dapat digunakan di dalam definisi fungsi dan merujuk pada variabel yang terikat secara lokal. Misalnya, factorialfungsi (ditulis sebagai n ! ) didefinisikan sebagai hasil perkalian semua bilangan bulat positif hingga nilai tertentu.  
```
factorial :: Integer -> Integer
factorial n = product [1..n]
```
Sebagai contoh yang lebih kompleks, pertimbangkan saringan bilangan prima sederhana:
```
primes :: [Integer]
primes = sieve [2..] 
  where
    sieve (p:xs) = p : sieve [ n | n <- xs, n `mod` p > 0 ]
```  
Dan contoh yang lebih kompleks, pertimbangkan pertanyaan wawancara klasik FizzBuzz. Pertanyaan ini menggunakan iterasi dan pernyataan pengaman (guard statements).
```
fizzbuzz :: [String]
fizzbuzz = [fb x| x <- [1..100]]
    where fb y
        | y `mod` 15 == 0 = "FizzBuzz"
        | y `mod` 3  == 0 = "Fizz"
        | y `mod` 5  == 0 = "Buzz"
        | otherwise  = show y
```

__Komentar__  
Komentar satu baris dimulai dengan tanda hubung ganda --:  
`-- Everything should be built top-down, except the first time.`  

Komentar multi-baris dimulai dengan {-dan diakhiri dengan -}.  
```
{-
The goal of computation is the emulation of our synthetic abilities, not the
understanding of our analytic ones.
-}
```
Komentar juga dapat menambahkan struktur tambahan dalam bentuk docstring Haddock . Komentar ini akan diawali dengan tanda pipa (|).  
```
{-|
  Great ambition without contribution is without significance.
-}
```  
Modul juga dapat memiliki konvensi komentar yang menjelaskan masing-masing penulis, hak cipta, dan informasi stabilitas dalam bentuk berikut:  
```
{-|
Module      : MyEnterpriseModule
Description : Make it so.
Copyright   : (c) Jean Luc Picard
License     : MIT
Maintainer  : jl@enterprise.com
Stability   : experimental
Portability : POSIX

Description of module structure in Haddock markup style.
-}
```  

__Typeclasses__  
Typeclass adalah salah satu abstraksi inti dalam Haskell. Sama seperti kita menulis fungsi polimorfik di atas yang beroperasi pada semua tipe yang diberikan ( idfungsi tersebut adalah salah satu contohnya), kita dapat menggunakan typeclass untuk menyediakan bentuk polimorfisme terbatas yang membatasi variabel tipe pada subset dari tipe-tipe yang mengimplementasikan kelas tertentu.  

Sebagai contoh, kita dapat mendefinisikan kelas kesamaan yang memungkinkan kita untuk mendefinisikan konsep kesamaan yang lebih luas tergantung pada struktur data yang diberikan.  
```
class Equal a where
  equal :: a -> a -> Bool
```  
Kemudian kita dapat mendefinisikan typeclass ini di atas beberapa tipe yang berbeda. Definisi ini disebut instance typeclass . Misalnya, untuk Booltipe kesamaan, typeclass akan didefinisikan sebagai:  
```
instance Equal Bool where
  equal True True   = True
  equal False False = True
  equal True False  = False
  equal False True  = False
```
Pada tipe unit, di mana hanya ada satu nilai, contohnya sangat sederhana:  
```
instance Equal () where
  equal () () = True
```
Untuk tipe Pemesanan, didefinisikan sebagai:  
`data Ordering = LT | EQ | GT`  

Kita akan memiliki contoh Equal berikut:
```
instance Equal Ordering where
  equal LT LT = True
  equal EQ EQ = True
  equal GT GT = True
  equal _ _   = False
```  
Instance Equal untuk struktur data yang lebih kompleks seperti tipe list bergantung pada fakta bahwa tipe elemen dalam list juga harus memiliki konsep kesamaan, jadi kami menyertakan ini sebagai batasan dalam konteks typeclass, yang ditulis di sebelah kiri tanda panah tebal =>. Dengan batasan ini, kita dapat menulis instance ini secara rekursif dengan mencocokkan pola elemen list dan memeriksa kesamaan di sepanjang struktur list:  
```
instance (Equal a) => Equal [a] where
  equal [] [] = True   -- Empty lists are equal
  equal [] ys = False  -- Lists of unequal size are not equal
  equal xs [] = False
  -- equal x y is only allowed here due to the constraint (Equal a)
  equal (x:xs) (y:ys) = equal x y && equal xs ys
```
Dalam definisi di atas, kita tahu bahwa kita dapat memeriksa kesamaan antara elemen-elemen daftar individual jika elemen-elemen daftar tersebut memenuhi batasan Kesamaan. Dengan mengetahui bahwa elemen-elemen tersebut memenuhi batasan tersebut, kita kemudian dapat memeriksa kesamaan antara dua daftar lengkap.  

Untuk tuple, kita juga akan menyertakan batasan Equal untuk elemen-elemennya, dan kita kemudian dapat memeriksa kesamaan setiap elemen secara terpisah. Perhatikan bahwa contoh ini mencakup dua batasan dalam konteks typeclass, yang mengharuskan kedua variabel tipe a dan bjuga harus memiliki contoh Equal.  
```
instance (Equal a, Equal b) => Equal (a,b) where
  equal (x0, x1) (y0, y1) = equal x0 y0 && equal x1 y1
```  
Prelude bawaan dilengkapi dengan berbagai typeclass yang sering digunakan dan didefinisikan di banyak tipe prelude:  
- Num - Menyediakan antarmuka numerik dasar untuk nilai-nilai dengan penjumlahan, perkalian, pengurangan, dan negasi.
- Eq - Menyediakan antarmuka untuk nilai-nilai yang dapat diuji kesamaannya.
- Ord - Menyediakan antarmuka untuk nilai-nilai yang memiliki urutan total.
- Read - Menyediakan antarmuka untuk nilai-nilai yang dapat dibaca dari sebuah string.
- Tampilkan - Menyediakan antarmuka untuk nilai-nilai yang dapat dicetak ke dalam string.
- Enum - Menyediakan antarmuka untuk nilai-nilai yang dapat dihitung menjadi bilangan bulat.
- Semigroup - Menyediakan antarmuka semigrup aljabar.
- Functor - Menyediakan antarmuka functor aljabar. Lihat Functors .
- Monad - Menyediakan antarmuka monad aljabar. Lihat Monads .
- Kategori - Menyediakan antarmuka kategori aljabar. Lihat Kategori .
- Bounded - Menyediakan antarmuka untuk nilai-nilai yang dapat dihitung dengan batasan.
- Integral - Menyediakan antarmuka untuk besaran-besaran yang menyerupai integral.
- Real - Menyediakan antarmuka untuk besaran yang menyerupai bilangan riil.
- Fraksional - Menyediakan antarmuka untuk besaran yang menyerupai bilangan rasional.
- Floating - Menyediakan antarmuka untuk mendefinisikan fungsi transendental atas nilai riil.
- RealFrac - Menyediakan antarmuka untuk pembulatan nilai riil.
- RealFloat - Menyediakan antarmuka untuk bekerja dengan operasi IEE754.

Untuk melihat implementasi dari setiap typeclass ini, Anda dapat menjalankan perintah GHCi info untuk melihat metode dan semua instance dalam cakupan. Misalnya:  
```
λ: :info Num
 class (Eq a, Show a) => Num a where
   (+) :: a -> a -> a
   (*) :: a -> a -> a
   (-) :: a -> a -> a
   negate :: a -> a
   abs :: a -> a
   signum :: a -> a
   fromInteger :: Integer -> a
         -- Imported from GHC.Num
 instance Num Float      -- Imported from GHC.Float
 instance Num Double     -- Imported from GHC.Float
 instance Num Integer    -- Imported from GHC.Num
 instance Num Int        -- Imported from GHC.Num
 ```
Banyak kelas bawaan memiliki instance yang dapat diturunkan secara otomatis. Setelah definisi tipe data, Anda dapat menambahkan derivingklausa yang akan menghasilkan instance untuk tipe data ini secara otomatis. Ini tidak berfungsi secara universal, tetapi untuk banyak instance yang memiliki definisi boilerplate, GHC cukup cerdas dan dapat menghemat banyak penulisan kode secara manual.  

Sebagai contoh, untuk tipe daftar kustom.
```
data List a
  = Cons a (List a)
  | Nil
  deriving (Eq, Ord, Show)
```

__Efek Samping__  
Bertentangan dengan kesalahpahaman umum, efek samping merupakan bagian integral dari pemrograman Haskell. Mungkin hal yang paling menarik tentang pendekatan Haskell terhadap efek samping adalah bahwa efek tersebut dikodekan dalam sistem tipe. Ini tentu merupakan pendekatan yang berbeda dari pemrograman yang memiliki efek samping, dan bahasa ini memiliki berbagai model untuk memodelkan efek ini dalam sistem tipe. Model-model ini berkisar dari penggunaan Monad hingga membangun model aljabar efek yang menarik garis yang jelas antara kode yang memiliki efek samping dan kode murni. Gagasan untuk bernalar tentang di mana efek dapat dan tidak dapat ada adalah salah satu gagasan kunci Haskell, tetapi ini tentu tidak berarti mencoba untuk menghindari efek samping sama sekali!  

Memang, program Hello World dalam Haskell cukup sederhana:  
```
main :: IO ()
main = print "Hello World"
```  
Efek samping lainnya dapat mencakup membaca dari terminal dan meminta input dari pengguna, seperti pada program lengkap di bawah ini:  
```
main :: IO ()
main = do
  print "Enter a number"
  n <- getLine
  print ("You entered: " ++ n)
```

__Rekaman__  
Rekor dalam Haskell pada dasarnya rusak karena beberapa alasan:  
1. Sintaksnya tidak lazim.

Sebagian besar bahasa pemrograman menggunakan sintaks titik atau panah untuk pengakses bidang seperti berikut:  
```
person.name
person->name
```  
Namun, Haskell menggunakan sintaks aplikasi fungsi karena pengakses record hanyalah sebuah fungsi. Alih-alih membuat kelas nama dan sintaks istimewa untuk pengakses field, Haskell memilih untuk mengimplementasikan model paling sederhana dan memperluas pengakses menjadi fungsi selama kompilasi.
```
name person
person {name="foo"}
```  
2. Pencocokan pola yang tidak lengkap secara implisit dihasilkan untuk jumlah hasil perkalian.

`data Example = Ex1 { a :: Int } | Ex2 { b :: Int }`  
Fungsi yang dihasilkan untuk aatau bdalam kedua kasus ini bersifat parsial. Lihat Pemeriksaan kelengkapan.  

3. Kurangnya Namespace  

Dengan dua record yang didefinisikan dalam modul yang sama (atau diimpor), GHC secara default tidak dapat membedakan field accessor mana yang akan ditetapkan pada callsite yang menggunakan a.  
```
data Example1 = Ex1 { a :: Int }
data Example2 = Ex2 { a :: Int }
```
Hal ini dapat diatasi dengan ekstensi bahasa DisambiguateRecordFields, tetapi hanya sampai batas tertentu. Jika kita ingin menulis fungsi yang sangat polimorfik yang beroperasi pada record sembarang yang memiliki field a, maka sistem tipe GHC tidak mampu mengekspresikan hal ini tanpa beberapa trik tingkat tinggi.  

__Pragmas__  
Di awal sebuah modul terdapat sintaks khusus untuk pragma yang mengarahkan kompiler untuk mengkompilasi modul saat ini dengan cara tertentu. Yang paling umum adalah pragma ekstensi bahasa yang dilambangkan seperti berikut:  
`{-# LANGUAGE FlexibleInstances #-}`  

Bendera-bendera ini mengubah semantik dan sintaksis modul dalam berbagai cara. Lihat Ekstensi Bahasa untuk detail lebih lanjut tentang semua opsi ini.  
Selain itu, kita dapat memberikan flag GHC spesifik yang mengubah perilaku kompilasi, mengaktifkan atau menonaktifkan fitur khusus sesuai kebutuhan kita. Ini termasuk peringatan kompiler, flag optimasi, dan flag ekstensi.  
`{-# OPTIONS_GHC -fwarn-incomplete-patterns #-}`  

Bendera peringatan memungkinkan Anda memberi tahu pengguna pada saat kompilasi dengan pesan kesalahan khusus. Selain itu, Anda dapat menandai modul sebagai usang dengan pesan pengganti tertentu.  
```
module Widget {-# DEPRECATED "This module is deprecated." #-}
module Widget {-# WARNING "This module is dangerous." #-}
```

__Newtypes__  
Newtype adalah bentuk abstraksi tanpa biaya yang memungkinkan pengembang untuk menentukan nama pada waktu kompilasi untuk tipe yang ingin diekspos antarmuka yang lebih ketat. Disebut tanpa biaya karena newtype ini pada akhirnya memiliki representasi dasar yang sama dengan hal-hal yang dibedakannya. Hal ini memungkinkan kompiler untuk membedakan antara berbagai tipe yang secara representasional identik tetapi secara semantik berbeda.  

Sebagai contoh, kecepatan dapat direpresentasikan sebagai besaran skalar yang dinyatakan sebagai tipe data double, tetapi pengguna mungkin tidak ingin mencampur tipe data double dengan besaran vektor lainnya. Newtype memungkinkan kita untuk membedakan antara skalar dan vektor pada saat kompilasi sehingga tidak terjadi perhitungan yang tidak disengaja.  
`newtype Velocity = Velocity Double`  

Yang terpenting, tipe-tipe baru ini akan hilang selama kompilasi dan tipe velocity akan direpresentasikan sebagai double mesin biasa tanpa overhead.  
Lihat juga bagian tentang Newtype Deriving untuk pembahasan lebih lanjut mengenai trik-trik yang terkait dengan penanganan newtype.  

__Bagian bawah__  
Bottom adalah nilai tunggal yang terdapat pada setiap tipe data. Ketika nilai ini dievaluasi, semantik Haskell tidak lagi menghasilkan nilai yang bermakna. Dengan kata lain, operasi lebih lanjut pada nilai tersebut tidak dapat didefinisikan dalam Haskell. Nilai bottom biasanya ditulis sebagai simbol ⊥ (yaitu, kompiler memberi isyarat tidak setuju). Ada beberapa cara untuk mengekspresikan bottom dalam kode Haskell.  

Sebagai contoh, undefinedadalah contoh nilai bawah yang mudah dipanggil. Fungsi ini memiliki tipe atetapi tidak memiliki batasan tipe apa pun dalam tanda tangan tipenya. Dengan demikian, undefineddapat menggantikan tipe apa pun dalam badan fungsi, memungkinkan pemeriksaan tipe berhasil, bahkan jika fungsi tersebut tidak lengkap atau sama sekali tidak memiliki definisi. undefinedFungsi ini sangat praktis untuk debugging atau untuk mengakomodasi penulisan program yang tidak lengkap.  
```
undefined :: a


mean :: Num a => Vector a -> a
mean nums = (total / count) where            -- Partially defined function
              total = undefined
              count = undefined

addThreeNums :: Num a => a -> a -> a -> a
addThreeNums n m j = undefined               -- No function body declared at all

f :: a -> Complicated Type
f = undefined                                -- Write tomorrow, typecheck today!
                                             -- Arbitrarily complicated types
                                             -- welcome!
```  
Contoh lain dari nilai dasar berasal dari evaluasi fungsi error, yang mengambil nilai a Stringdan mengembalikan sesuatu yang dapat berupa tipe apa pun. Properti ini cukup mirip dengan undefined, yang juga dapat mewakili tipe apa pun.  

Memanggil errorfungsi tersebut menyebabkan kompiler melempar pengecualian, menghentikan program, dan mencetak pesan kesalahan yang ditentukan.  
```
error :: String -> a                       -- Takes an error message of type
                                           -- String and returns whatever type
                                           -- is needed
```  
Dalam divByYfungsi di bawah ini, meneruskan fungsi 0sebagai pembagi mengakibatkan fungsi ini mengembalikan pengecualian seperti itu.
```
-- Annotated code that features use of the error function.

divByY:: (Num a, Eq a, Fractional a) => a -> a -> a
divByY _ 0 = error "Divide by zero error"      -- Dividing by 0 causes an error
divByY dividend divisor = dividend / divisor   -- Handles defined division
```  
Cara ketiga untuk menyatakan suatu nilai bawah adalah dengan menggunakan istilah yang berulang tanpa batas:
```
f :: a
f = let x = x in x
```
Contoh kode Haskell sebenarnya yang menggunakan sintaks perulangan ini terdapat dalam kode sumber modul GHC.Prim . Fungsi-fungsi dasar ini ada karena operasi-operasi tersebut tidak dapat didefinisikan dalam Haskell asli . Operasi-operasi tersebut sudah terintegrasi ke dalam kompiler pada tingkat yang sangat rendah. Namun, modul ini ada agar Haddock dapat menghasilkan dokumentasi untuk operasi-operasi primitif ini, sementara sintaks perulangan berfungsi sebagai tempat penampung untuk implementasi sebenarnya dari operasi primitif tersebut.  

Mungkin pengenalan yang paling umum terhadap bottoms adalah menulis fungsi parsial yang tidak memiliki pencocokan pola yang lengkap . Misalnya, kode berikut memiliki pencocokan pola yang tidak lengkap karena caseekspresi tersebut tidak memiliki definisi tentang apa yang harus dilakukan dengan B:  
```
data F = A | B

case x of
  A -> ()
```
Cuplikan kode di atas diterjemahkan ke dalam keluaran GHC Core berikut di mana kompiler akan menyisipkan pengecualian untuk memperhitungkan pola yang tidak lengkap:
```
case x of _ {
  A -> ();
  B -> patError "<interactive>:3:11-31|case"
}
```
GHC dapat dibuat lebih vokal tentang pola yang tidak lengkap menggunakan flag -fwarn-incomplete-patternsdan -fwarn-incomplete-uni-patterns.  
Situasi serupa dapat terjadi pada data. Meskipun membuat data dengan kolom yang hilang jarang bermanfaat, hal itu tetap mungkin dilakukan.  
```
data Foo = Foo { example1 :: Int }
f = Foo {}     -- Record defined with a missing field
```
Ketika pengembang menghilangkan definisi suatu field, kompiler akan menyisipkan pengecualian dalam representasi GHC Core:  
`Foo (recConError "<interactive>:4:9-12|a")`

Untungnya, GHC akan secara otomatis memperingatkan kita tentang kolom data yang hilang.  
Celana panjang digunakan secara luas di seluruh Prelude , meskipun fakta ini mungkin tidak langsung terlihat. Alasan untuk menyertakan celana panjang bersifat praktis atau historis.  

Contoh kanonik adalah headfungsi yang memiliki tipe [a] -> a. Fungsi ini tidak dapat memiliki tipe yang benar tanpa bagian bawahnya.
```
-- | Extract the first element of a list, which must be non-empty.
head                    :: [a] -> a
head (x:_)              =  x
head []                 =  error "Prelude.head: empty list"
```
Beberapa contoh bawahan lainnya:
```
import GHC.Err
import Prelude hiding (head, (!!), undefined)

-- degenerate functions

undefined :: a
undefined =  error "Prelude.undefined"

head :: [a] -> a
head (x:_) =  x
head []    =  error "Prelude.head: empty list"

(!!) :: [a] -> Int -> a
xs     !! n | n < 0 =  error "Prelude.!!: negative index"
[]     !! _         =  error "Prelude.!!: index too large"
(x:_)  !! 0         =  x
(_:xs) !! n         =  xs !! (n-1)
```  
Jarang sekali kita melihat fungsi parsial ini digunakan sembarangan dalam kode produksi karena dapat menyebabkan program berhenti. Metode yang lebih disukai untuk menangani pengecualian adalah dengan menggabungkan penggunaan varian aman yang disediakan Data.Maybedengan fungsi maybedan either.  

Metode lain adalah dengan menggunakan pencocokan pola, seperti yang ditunjukkan pada gambar listToMaybe, versi yang lebih aman dari headyang dijelaskan di bawah ini:
```
listToMaybe :: [a] -> Maybe a
listToMaybe []     =  Nothing    -- An empty list returns Nothing
listToMaybe (a:_)  =  Just a     -- A non-empty list returns the first element
                                 -- wrapped in the Just context.
```
Memanggil fungsi bottom yang didefinisikan dalam istilah tertentu errorbiasanya tidak akan menghasilkan informasi posisi apa pun. Namun, assertfungsi yang digunakan untuk memberikan pernyataan, dapat di-short-circuit untuk menghasilkan informasi posisi sebagai pengganti panggilan undefinedatau .error  
```
import GHC.Base

foo :: a
foo = undefined
-- *** Exception: Prelude.undefined

bar :: a
bar = assert False undefined
-- *** Exception: src/fail.hs:8:7-12: Assertion failed
```  
Lihat: Menghindari Fungsi Parsial  

__Kelengkapan__  
Pencocokan pola di Haskell memungkinkan kemungkinan pola yang tidak lengkap. Misalnya, memberikan nilai Nothing ke fungsi tersebut unsafeakan menyebabkan program mengalami crash saat dijalankan. Namun, fungsi ini merupakan program yang valid dan telah diperiksa tipenya.  
```
unsafe :: Num a => Maybe a -> Maybe a
unsafe (Just x) = Just $ x + 1
```  
Karena unsafefungsi tersebut menerima Maybe anilai sebagai argumennya, maka dua nilai yang mungkin merupakan input yang valid Nothingadalah dan Just a. Karena kasus a Nothingtidak didefinisikan dalam unsafe, kita katakan bahwa pencocokan pola dalam fungsi tersebut tidak menyeluruh . Dengan kata lain, fungsi tersebut tidak menerapkan penanganan yang tepat untuk semua input yang valid. Alih-alih menghasilkan nilai, fungsi tersebut akan berhenti karena pencocokan yang tidak lengkap.  

Fungsi parsial dari non-eksklusivitas merupakan subjek yang kontroversial, dan penggunaan pola non-eksklusif yang sering dianggap sebagai indikasi kode yang berbahaya. Namun, penghapusan total pola non-eksklusif dari bahasa pemrograman itu sendiri akan terlalu membatasi dan melarang terlalu banyak program yang valid.  

Terdapat beberapa flag yang dapat kita berikan kepada compiler untuk memperingatkan kita tentang pola-pola tersebut atau melarangnya sepenuhnya, baik secara lokal maupun global.  
```
$ ghc -c -Wall -Werror A.hs
A.hs:3:1:
    Warning: Pattern match(es) are non-exhaustive
             In an equation for `unsafe': Patterns not matched: Nothing
```
Bendera -Wall`or` -fwarn-incomplete-patternsjuga dapat ditambahkan per modul dengan menggunakan OPTIONS_GHC pragma `.
```
{-# OPTIONS_GHC -Wall #-}
{-# OPTIONS_GHC -fwarn-incomplete-patterns #-}
```  
Contoh yang lebih halus dari ketidaklengkapan adalah penggunaan pencocokan pola implisit dengan satu pola tunggal dalam ekspresi lambda. Dengan cara yang mirip dengan unsafefungsi di atas, pola tunggal tidak dapat menangani semua jenis input yang valid. Misalnya, fungsi tersebut boomakan gagal jika diberikan Nothing, meskipun tipe argumen ekspresi lambda adalah Maybe a.  
`boom = \(Just a) -> something`  

Ketidaklengkapan yang timbul dari pola tunggal dalam ekspresi lambda sering terjadi di blok letatau dosetelah desugaring, karena kode tersebut diterjemahkan ke dalam ekspresi lambda yang mirip dengan boom.  
```
boom2 = let
  Just a = something

boom3 = do
  Just a <- something
```  
GHC dapat memberikan peringatan tentang kasus-kasus ketidaklengkapan ini dengan menggunakan -fwarn-incomplete-uni-patternsflag.  
Secara umum, setiap program yang tidak sederhana akan menggunakan sejumlah fungsi parsial. Itu adalah fakta. Dengan demikian, ada kewajiban bagi programmer yang tidak dapat diwujudkan dalam sistem tipe Haskell.  

__Debugger__  
Sejak GHC versi 6.8.1, debugger bawaan telah tersedia, meskipun penggunaannya agak jarang. Debugging pengecualian yang tidak tertangkap memiliki gaya yang mirip dengan debugging segfault dengan gdb. Breakpoint dapat diatur dengan :breakdan tumpukan panggilan dapat ditelusuri langkah demi langkah dengan :forwarddan :back.  
```
λ: :set -fbreak-on-exception  -- Sets option for evaluation to stop on exception
λ: :break 2 15                -- Sets a break point at line 2, column 15
λ: :trace main                -- Run a function to generate a sequence of evaluation steps
λ: :hist                      -- Step back from a breakpoint through previous evaluation steps
λ: :back                      -- Step backwards a single step at a time through the history
λ: :forward                   -- Step forward a single step at a time through the history
```

__Jejak Tumpukan__  
Dengan mengaktifkan profil runtime , GHC juga dapat mencetak jejak tumpukan (stack trace) ketika istilah bawah yang menyimpang (error, undefined) ditemukan. Namun, tindakan ini memerlukan flag khusus dan pengaktifan profil, yang keduanya dinonaktifkan secara default. Jadi, misalnya:  
```
import Control.Exception

f x = g x

g x = error (show x)

main = try (evaluate (f ())) :: IO (Either SomeException ())
$ ghc -O0 -rtsopts=all -prof -auto-all --make stacktrace.hs
./stacktrace +RTS -xc
```  
Dan memang, runtime memberi tahu kita bahwa pengecualian terjadi di dalam fungsi gdan menc枚举kan tumpukan panggilan.  
```
*** Exception (reporting due to +RTS -xc): (THUNK_2_0), stack trace:
  Main.g,
  called from Main.f,
  called from Main.main,
  called from Main.CAF
  --> evaluated by: Main.main,
  called from Main.CAF
```  
Sebaiknya jalankan kode ini tanpa menerapkan optimasi -O0agar tumpukan panggilan asli seperti yang ada di kode sumber tetap terjaga. Dengan optimasi yang diterapkan, GHC akan mengatur ulang program dengan cara yang cukup drastis, sehingga menghasilkan tumpukan panggilan yang mungkin sama sekali berbeda.  

__Penelusuran Printf__  
Karena Haskell adalah bahasa murni, ia memiliki sifat unik bahwa sebagian besar kode dapat diintrospeksi sendiri. Dengan demikian, menggunakan printf untuk menampilkan status program pada saat-saat kritis selama eksekusi seringkali tidak perlu karena kita cukup membuka GHCi dan menguji fungsinya. Meskipun demikian, Haskell memiliki tracefungsi unsafe yang dapat digunakan untuk melakukan pernyataan print sembarangan di luar monad IO. Anda dapat menempatkan pernyataan ini di mana pun Anda suka dalam kode Anda tanpa batasan IO.  
```
import Debug.Trace

example1 :: Int
example1 = trace "impure print" 1

example2 :: Int
example2 = traceShow "tracing" 2

example3 :: [Int]
example3 = [trace "will not be called" 3]

main :: IO ()
main = do
  print example1
  print example2
  print $ length example3
-- impure print
-- 1
-- "tracing"
-- 2
-- 1
```
Trace digunakan unsafePerformIOsecara internal dan tidak boleh digunakan dalam kode produksi.  

Selain tracefungsi tersebut, beberapa varian monadik tracecukup umum ditemukan.  
```
import Text.Printf
import Debug.Trace

traceM :: (Monad m) => String -> m ()
traceM string = trace string $ return ()

traceShowM :: (Show a, Monad m) => a -> m ()
traceShowM = traceM . show

tracePrintfM :: (Monad m, PrintfArg a) => String -> a -> m ()
tracePrintfM s = traceM . printf s
```

__Inferensi Tipe__  
Meskipun inferensi di Haskell biasanya lengkap, ada kasus di mana tipe utama tidak dapat diinferensikan. Tiga kasus umum tersebut adalah:  
- Polimorfisme berkurang karena kelompok pengikatan rekursif timbal balik.
- Ketidakpastian akibat rekursi polimorfik
- Polimorfisme berkurang karena adanya pembatasan monomorfisme.

Dalam setiap kasus ini, Haskell membutuhkan petunjuk dari programmer, yang dapat diberikan dengan menambahkan tanda tangan tipe eksplisit.  

__Grup Pengikatan Rekursif Bersama__  
```
f x = const x g
g y = f 'A'
```  
Dalam kasus ini, tanda tangan tipe yang disimpulkan sudah benar dalam penggunaannya, tetapi tanda tangan tersebut tidak mewakili tanda tangan yang paling umum. Ketika GHC menganalisis modul, ia menganalisis ketergantungan ekspresi satu sama lain, mengelompokkannya, dan menerapkan substitusi dari penyatuan di seluruh kelompok yang didefinisikan bersama. Dengan demikian, tipe yang disimpulkan mungkin bukan tipe yang paling umum, dan tanda tangan eksplisit mungkin diperlukan.  
```
-- Inferred types
f :: Char -> Char
g :: t -> Char

-- Most general types
f :: a -> a
g :: a -> Char
```  

__Rekursi polimorfik__
```
data Tree a = Leaf | Bin a (Tree (a, a))

size Leaf = 0
size (Bin _ t) = 1 + 2 * size t
```
Pada kasus kedua, rekursi bersifat polimorfik karena variabel tipe yang disimpulkan amencakup sizedua tipe yang mungkin ( adan (a,a)). Kedua tipe ini tidak akan lolos pemeriksaan kemunculan pada pemeriksa tipe dan menghasilkan tipe yang disimpulkan secara tidak benar:  
```
    Occurs check: cannot construct the infinite type: t0 = (t0, t0)
    Expected type: Tree t0
      Actual type: Tree (t0, t0)
    In the first argument of `size', namely `t'
    In the second argument of `(*)', namely `size t'
    In the second argument of `(+)', namely `2 * size t'
```
Menambahkan tanda tangan tipe eksplisit saja sudah cukup untuk memperbaikinya. Inferensi tipe menggunakan rekursi polimorfik tidak dapat diputuskan dalam kasus umum.  
```
size :: Tree a -> Int
size Leaf = 0
size (Bin _ t) = 1 + 2 * size t
```  
Lihat: Semantik Statis Pengikatan Fungsi dan Pola  

__Pembatasan Monomorfisme__  
Terakhir, pembatasan monomorfisme adalah aturan pengetikan bawaan. Secara default, aturan ini diaktifkan saat kompilasi dan dinonaktifkan di GHCi. Efek praktis dari aturan ini adalah tipe yang disimpulkan untuk fungsi tanpa tanda tangan tipe eksplisit mungkin lebih spesifik daripada yang diharapkan. Ini karena GHC terkadang akan mereduksi tipe umum, seperti Nummenjadi tipe default, seperti Double. Hal ini dapat dilihat pada contoh berikut di GHCi:  
```
λ: :set +t

λ: 3
3
it :: Num a => a

λ: default (Double)

λ: 3
3.0
it :: Num a => a
```
Aturan ini dapat dinonaktifkan dengan NoMonomorphicRestrictionekstensi, lihat di bawah.  

Lihat:  
- Pembatasan Monomorfisme

__Jenis Lubang__  
Sejak dirilisnya GHC 7.8, type holes memungkinkan garis bawah sebagai pengganti nilai sebenarnya. Garis bawah dapat digunakan baik dalam deklarasi maupun dalam tanda tangan tipe.  

Lubang tipe (type hole) berguna dalam men-debug program yang belum lengkap. Dengan menempatkan garis bawah pada nilai apa pun di sisi kanan deklarasi, GHC akan mengeluarkan kesalahan selama pemeriksaan tipe. Pesan kesalahan tersebut menjelaskan nilai mana yang secara sah dapat mengisi lubang tipe tersebut.  
```
head' = head _
typedhole.hs:3:14: error:
    • Found hole: _ :: [a]
      Where: ‘a’ is a rigid type variable bound by
               the inferred type of head' :: a at typedhole.hs:3:1
    • In the first argument of ‘head’, namely ‘_’
      In the expression: head _
      In an equation for ‘head'’: head' = head _
    • Relevant bindings include head' :: a (bound at typedhole.hs:3:1)
```  
GHC dengan tepat menyarankan bahwa ekspresi yang dibutuhkan untuk menyelesaikan program ini adalah xs :: [a].  

Teknik lubang yang sama dapat diterapkan di tingkat atas untuk tanda tangan:  
```
const' :: _
const' x y = x
typedhole.hs:5:11: error:
    • Found type wildcard ‘_’ standing for ‘t -> t1 -> t’
      Where: ‘t1’ is a rigid type variable bound by
               the inferred type of const' :: t -> t1 -> t at typedhole.hs:6:1
             ‘t’ is a rigid type variable bound by
               the inferred type of const' :: t -> t1 -> t at typedhole.hs:6:1
      To use the inferred type, enable PartialTypeSignatures
    • In the type signature:
        const' :: _
    • Relevant bindings include
        const' :: t -> t1 -> t (bound at typedhole.hs:6:1)
```  
Karakter pengganti pola juga dapat diberi nama eksplisit sehingga GHC akan menggunakan nama tersebut saat melaporkan tipe yang disimpulkan dalam pesan yang dihasilkan.  
```  
foo :: _a -> _a
foo _ = False
typedhole.hs:9:9: error:
    • Couldn't match expected type ‘_a’ with actual type ‘Bool’
      ‘_a’ is a rigid type variable bound by
        the type signature for:
          foo :: forall _a. _a -> _a
        at typedhole.hs:8:8
    • In the expression: False
      In an equation for ‘foo’: foo _ = False
    • Relevant bindings include
        foo :: _a -> _a (bound at typedhole.hs:9:1)
```
Karakter wildcard yang sama dapat digunakan dalam konteks tipe untuk menampilkan batasan kelas tipe yang disimpulkan:  
```
succ' :: _ => a -> a
succ' x = x + 1
typedhole.hs:11:10: error:
    Found constraint wildcard ‘_’ standing for ‘Num a’
    To use the inferred type, enable PartialTypeSignatures
    In the type signature:
      succ' :: _ => a -> a
```
Ketika flag `-XPartialTypeSignatures`diteruskan ke GHC dan tipe yang disimpulkan tidak ambigu, GHC akan membiarkan kita membiarkan celah tersebut tetap ada dan kompilasi akan dilanjutkan dengan peringatan, bukan kesalahan.  
```
typedhole.hs:3:10: Warning:
    Found hole ‘_’ with type: w_
    Where: ‘w_’ is a rigid type variable bound by
                the inferred type of succ' :: w_ -> w_1 -> w_ at foo.hs:4:1
    In the type signature for ‘succ'’: _ -> _ -> _
```

__Kesalahan Tipe Tertunda__  
Sejak rilis versi 7.8, GHC mendukung opsi untuk memperlakukan kesalahan tipe sebagai kesalahan runtime. Dengan opsi ini diaktifkan, program akan berjalan, tetapi akan gagal ketika ekspresi yang salah ketik dievaluasi. Fitur ini diaktifkan dengan flag -fdefer-type-errorsdalam tiga cara: pada tingkat modul, saat dikompilasi dari baris perintah, atau di dalam sesi interaktif GHCi.  

Sebagai contoh, program di bawah ini akan berhasil dikompilasi:  
```
{-# OPTIONS_GHC -fdefer-type-errors #-} -- Enable deferred type
                                        -- errors at module level

x :: ()
x = print 3

y :: Char
y = 0

z :: Int
z = 0 + "foo"

main :: IO ()
main = do
  print x
```
Namun, ketika istilah patologis dievaluasi saat runtime, kita akan melihat pesan seperti ini:  
```
defer: defer.hs:4:5:
    Couldn't match expected type ‘()’ with actual type ‘IO ()’
    In the expression: print 3
    In an equation for ‘x’: x = print 3
(deferred type error)
```  
Kesalahan ini memberi tahu kita bahwa meskipun xmemiliki tipe yang dideklarasikan sebagai (), isi fungsi tersebut print 3memiliki tipe IO (). Namun, jika istilah tersebut tidak pernah dievaluasi, GHC tidak akan melempar pengecualian.  

__Konvensi Penamaan__  
Haskell menggunakan nama variabel pendek sebagai konvensi. Awalnya ini mungkin terasa kurang nyaman, tetapi setelah cukup banyak membaca kode Haskell, hal itu tidak lagi menjadi masalah. Selain itu, ada beberapa konvensi ad-hoc yang biasanya diadopsi.  
| Variabel | Konvensi |
| :--- | :--- |
| `a,b,c..` | Variabel tingkat tipe |
| `x,y,z..` | Variabel nilai |
| `f,g,h..` | Nilai fungsi orde tinggi |
| `x,y` | Daftar nilai head |
| `xs,ys` | Daftar nilai ekor |
| `m` | Variabel tipe monadik |
| `t` | Variabel transformer Monad |
| `e` | Nilai pengecualian |
| `s` | Nilai status Monad |
| `r` | Nilai pembaca Monad |
| `t` | Variabel tipe lipat atau dapat digeser |
| `f` | Variabel tipe functor atau aplikatif |
| `mX` | Mungkin variabel |
Fungsi yang diakhiri dengan tanda centang (seperti fold') biasanya merupakan varian ketat dari fungsi malas (lazy function) standar.  
`foldl' :: (b -> a -> b) -> b -> t a -> b`  

Fungsi yang diakhiri dengan _ (seperti map_) biasanya merupakan varian dari fungsi yang mengabaikan output dan mengembalikan nilai void.  
`mapM_ :: (Foldable t, Monad m) => (a -> m b) -> t a -> m ()`  

`xs`Variabel yang dijamakkan ysbiasanya merujuk pada bagian akhir daftar.  
```
(++) []     ys = ys
(++) (x:xs) ys = x : xs ++ ys
```
Rekaman yang tidak mengekspor aksesorinya terkadang akan menambahkan garis bawah di depannya. Ini terkadang diinterpretasikan oleh logika Template Haskell untuk menghasilkan aksesori bidang turunan.  
```
data Point = Point
  { _x :: Int
  , _y :: Int
  }
```
Predikat sering kali diawali dengan tanda koma (,) pada nama fungsinya is, seperti pada contoh berikut isPositive.  
`isPositive = (>0)`  

Fungsi yang menghasilkan tipe Applicative atau Monad sering kali menambahkan akhiran A untuk Applicative atau M untuk Monad pada namanya. Misalnya:  
```
liftM :: Monad m => (a -> r) -> m a -> m r
liftA :: Applicative f => (a -> b) -> f a -> f b
```  
Fungsi yang memiliki kiralitas dalam menelusuri struktur data (yaitu dari kiri ke kanan atau dari kanan ke kiri) sering kali menambahkan akhiran L atau R pada namanya untuk pola iterasinya. Hal ini berguna karena seringkali tanda tangan tipe ini identik.  
```
mapAccumL :: Traversable t => (a -> b -> (a, c)) -> a -> t b -> (a, t c)
mapAccumR :: Traversable t => (a -> b -> (a, c)) -> a -> t b -> (a, t c)
```  
Fungsi yang bekerja dengan struktur yang dapat diubah atau keadaan monadik sering kali mengadopsi konvensi penamaan berikut:  
```
newX      -- Create a new mutable X structure
writeX    -- Write to an existing mutable X structure
setX      -- Set the value of an existing mutable X structure
modifyX   -- Apply a function over existing mutable X structure
```  
Fungsi yang diawali dengan withbiasanya mengambil nilai sebagai argumen pertama dan fungsi sebagai argumen kedua, mengembalikan nilai tersebut dengan fungsi yang diterapkan pada beberapa substruktur sebagai hasilnya.  
`withBool :: String -> (Bool -> Parser a) -> Value -> Parser a`  

__ghcid__  
ghcid adalah hook IDE ringan yang memungkinkan umpan balik berkelanjutan setiap kali kode diperbarui. ghcid dapat dijalankan dari baris perintah di direktori root proyek cabaldengan menentukan perintah yang akan dijalankan (misalnya  ghci, cabal repl, atau stack repl).  
```
ghcid --command="cabal repl"   # Run cabal repl under ghcid
ghcid --command="stack repl"   # Run stack repl under ghcid
ghcid --command="ghci baz.hs"  # Open baz.hs under ghcid
```
Saat modul Haskell dimuat ke dalam ghcid, kode tersebut dievaluasi untuk memberikan pengguna informasi tentang kesalahan atau peringatan yang mungkin terjadi pada saat kompilasi. Ketika pengembang mengedit dan menyimpan kode yang dimuat ke dalam ghcid, program secara otomatis memuat ulang dan mengevaluasi kode tersebut untuk mencari kesalahan dan peringatan.  

__HLint__  
HLint adalah linter kode sumber untuk Haskell yang menyediakan berbagai petunjuk untuk perbaikan kode. HLint dapat dikustomisasi dan dikonfigurasi dengan aturan khusus, berdasarkan setiap proyek. HLint dikonfigurasi melalui hlint.yamlfile yang ditempatkan di root proyek. Untuk menghasilkan konfigurasi default, jalankan:  
`hlint --default > .hlint.yaml`  

Kesalahan khusus dapat ditambahkan ke file ini untuk mencocokkan dan menyarankan perubahan kode khusus dari pencocokan sisi kiri ke penggantian sisi kanan:  
`error: {lhs: "foo x", rhs: bar x}`  

Secara default, HLint akan memberikan peringatan pada semua kemungkinan kegagalan. Peringatan ini dapat dinonaktifkan secara global dengan menambahkan pragma ignore.  
`ignore: {name: Use let}`

Atau di dalam modul tertentu dengan menentukan withinopsi tersebut.  
`ignore: {name: Use let, within: MyModule}`  

Lihat:  
- HLint Github  
  
__Gambar Docker__   
Haskell memiliki image Docker yang stabil dan banyak digunakan untuk deployment di lingkungan Kubernetes dan Docker. Dua repositori Dockerhub yang perlu diperhatikan adalah:  
- Gambar Resmi Haskell  
- Gambar Stack LTS  
   
Untuk mengimpor image Haskell resmi ghcdan cabal-installmenyertakan preamble berikut di Dockerfile Anda dengan versi GHC yang Anda inginkan.  
`FROM haskell:8.8.1`  

Untuk mengimpor image stack, sertakan bagian pembuka berikut di Dockerfile Anda dengan mengganti resolver Stack yang Anda inginkan.  
`FROM fpco/stack-build:lts-14.0`  

__Integrasi Berkelanjutan__  
Saat ini, penggunaan sistem integrasi berkelanjutan berbasis cloud untuk menguji kode dari sistem kontrol versi sudah cukup umum. Terdapat banyak skrip build yang dikontribusikan oleh komunitas untuk berbagai penyedia layanan, termasuk yang berikut ini:  
- Travis CI untuk Cabal
- Travis CI untuk Stack
- Circle CI untuk Cabal & Stack
- GitHub Actions untuk Cabal & Stack  
  
Lihat juga repositori CI resmi:  
- haskell-ci
  
__Ormolu__  
Ormolu adalah pemformat kode sumber Haskell yang memiliki pendapat tertentu dan menghasilkan cara kanonik untuk merender pohon sintaks abstrak Haskell ke dalam teks. Ini memastikan bahwa kode yang dibagikan antar tim dan dimasukkan ke dalam kontrol versi sesuai dengan satu standar universal untuk spasi dan penempatan leksim. Ini mirip dengan alat-alat di bahasa lain seperti go fmt.  

Sebagai contoh, berjalan `ormolu example.hs --inplace`pada modul berikut:  
```
module Unformatted
  (a,b)
where

a :: Int
a =  42

b :: Int
b = a+ a
```
Akan merender ulang file sebagai:
```
module Unformatted
  ( a,
    b,
  )
where

a :: Int
a = 42

b :: Int
b = a + a
```
Ormolu dapat dipasang melalui berbagai mekanisme.  
```
$ stack install ormolu --resolver=lts-14.14   # via stack
$ cabal new-install ormolu --installdir=/home/user/.local/bin # via cabal
$ nix-build -A ormolu   # via nix
```  
Lihat:  
- ormolu  
  
__Haddock__  
Haddock adalah alat pembuatan dokumentasi otomatis untuk kode sumber Haskell, dan terintegrasi dengan cabaltoolchain yang umum digunakan. Pada bagian ini, kita akan mengeksplorasi cara mendokumentasikan kode agar Haddock dapat menghasilkan dokumentasi dengan sukses.  

Beberapa pola komentar umum digunakan untuk mendokumentasikan kode Haddock. Metode pertama digunakan -- |untuk menandai awal komentar:  
```
-- | Documentation for f
f :: a -> a
f = ...
```  
Komentar multi-baris juga dimungkinkan:  
```
-- | Multiline documentation for the function
-- f with multiple arguments.
fmap :: Functor f
     => (a -> b)  -- ^ function
     -> f a       -- ^ input
     -> f b       -- ^ output
```  
`-- ^`Digunakan untuk mengomentari Konstruktor atau kolom Record:  
```
data T a b
  = A a -- ^ Documentation for A
  | B b -- ^ Documentation for B

data R a b = R
  { f1 :: a -- ^ Documentation for the field f1
  , f2 :: b -- ^ Documentation for the field f2
  }
```  
Elemen-elemen di dalam sebuah modul (misalnya nilai, tipe, kelas) dapat dihubungkan melalui hyperlink dengan mengapit pengidentifikasi dalam tanda kutip tunggal:  
```
data T a b
  = A a -- ^ Documentation for 'A'
  | B b -- ^ Documentation for 'B'
```  
Modul itu sendiri dapat dirujuk dengan mengapitnya dalam tanda kutip ganda:  
```
-- | Here we use the "Data.Text" library and import
-- the 'Data.Text.pack' function.
```
haddock juga memungkinkan pengguna untuk menyertakan blok kode di dalam dokumentasi yang dihasilkan. Terdapat dua metode untuk membatasi blok kode di haddock. Misalnya, membungkus cuplikan kode dalam @simbol menandainya sebagai blok kode:  
```
-- | An example of a code block.
--
-- @
--    f x = f (f x)
-- @
```
Demikian pula, dimungkinkan untuk menggunakan tanda burung ( >) dalam baris komentar untuk memisahkan blok kode.  
```
-- | A similar code block example that uses bird tracks (i.e. '>')
-- > f x = f (f x)
```
Cuplikan sesi shell interaktif juga dapat disertakan dalam haddockdokumentasi. Untuk menandai awal kode yang akan dijalankan di REPL, >>>simbol berikut digunakan:  
```
-- | Example of an interactive shell session embedded within documentation
--
-- >>> factorial 5
-- 120
```
Header untuk blok tertentu dapat ditambahkan dengan menambahkan tanda titik dua (:) di depan komentar dalam blok modul *.  
```
module Foo (
  -- * My Header
  example1,
  example2
)
```  
Bagian-bagian juga dapat dibatasi oleh $blok yang berkaitan dengan referensi dalam isi modul:  
```
module Foo (
  -- $section1
  example1,
  example2
)

-- $section1
-- Here is the documentation section that describes the symbols
-- 'example1' and 'example2'.
```
Tautan dapat ditambahkan dengan sintaks berikut:  
`<url text>`  

Gambar juga dapat disertakan, asalkan jalurnya absolut atau relatif terhadap direktori tempat haddockprogram dijalankan.  
`<<diagram.png title>>`  

haddockOpsi juga dapat ditentukan dengan pragmas di kode sumber, baik di tingkat modul maupun proyek.  
`{-# OPTIONS_HADDOCK show-extensions, ignore-exports #-}`  
| Opsi | Deskripsi |
| :--- | :--- |
| abaikan ekspor | Mengabaikan daftar ekspor dan menyertakan semua tanda tangan yang termasuk dalam cakupan. |
| bukan beranda | Modul ini tidak akan dipertimbangkan dalam dokumentasi utama. |
| tampilkan ekstensi | Menambahkan anotasi pada dokumentasi dengan ekstensi bahasa yang digunakan. |
| sembunyikan | Memaksa modul tersebut untuk disembunyikan dari Haddock. |
| pangkas | Menghilangkan definisi tanpa anotasi. |

__Fungsi Tidak Aman__  
Seperti yang akhirnya diketahui semua orang, ada beberapa fungsi dalam implementasi GHC (bukan bahasa Haskell) yang dapat digunakan untuk merusak sistem tipe; fungsi-fungsi ini ditandai dengan awalan `unsafe` unsafe. Fungsi `unsafe` hanya ada ketika seseorang dapat membuktikan kebenaran suatu ekspresi secara manual tetapi tidak dapat mengekspresikan properti ini dalam sistem tipe, atau eksternalitas terhadap Haskell.  
```
unsafeCoerce :: a -> b         -- Unsafely coerce anything into anything
unsafePerformIO :: IO a -> a   -- Unsafely run IO action outside of IO
```  
Menggunakan fungsi-fungsi ini untuk merusak sistem tipe Haskell akan menyebabkan berbagai macam perilaku yang tidak terdefinisi dengan rasa sakit dan penderitaan yang tak terbayangkan, sehingga sangat tidak disarankan . Saat pertama kali memulai dengan Haskell, tidak ada alasan yang sah untuk menggunakan fungsi-fungsi ini sama sekali.  

__Monad__  
Monad merupakan salah satu komponen inti dalam membangun program Haskell. Dalam bentuknya yang paling umum, monad adalah blok bangunan aljabar yang dapat menghasilkan cara-cara untuk menyusun alur kontrol, menangani struktur data, dan mengatur logika. Monad adalah cara aljabar yang sangat umum untuk menyusun kode dan memiliki reputasi tertentu sebagai sesuatu yang membingungkan. Namun, kekuatan dan fleksibilitasnya telah menjadi dasar bagi cara program Haskell modern disusun.  
Ada satu kebenaran tunggal yang perlu diingat ketika mempelajari monad.  

> Monad hanyalah hukum-hukum aljabarnya. Tidak lebih, tidak kurang.

__Jalan Delapan Langkah Menuju Monad Satori__  
Banyak sekali tulisan yang membahas secara berlebihan tentang keistimewaan monad. Sebaliknya, saya menyarankan jalan menuju pencerahan:  
- Jangan membaca tutorial monad.
- Tidak, sungguh, jangan baca tutorial monad.
- Pelajari tentang sistem tipe Haskell.
- Pelajari apa itu typeclass.
- Baca Typeclassopedia .
- Bacalah definisi monad.
- Gunakan monad dalam kode nyata.
- Jangan menulis tutorial analogi monad.

Dengan kata lain, satu-satunya jalan untuk memahami monad adalah dengan membaca kode sumbernya secara detail, menjalankan GHC, dan menulis beberapa kode. Analogi dan metafora tidak akan mengarah pada pemahaman.  

__Mitos Monad__  
Berikut ini semuanya salah :  
- Monad tidak murni
- Monad berkaitan dengan efek.
- Monad berkaitan dengan keadaan.
- Monad berkaitan dengan pengurutan imperatif.
- Monad berkaitan dengan input/output (IO).
- Monad bergantung pada kemalasan.
- Monad adalah "jalan pintas" dalam bahasa pemrograman untuk melakukan efek samping.
- Monad adalah bahasa imperatif terintegrasi di dalam Haskell.
- Monad membutuhkan pengetahuan tentang matematika abstrak.
- Monad adalah konsep unik yang hanya ada di Haskell.
  
__Metode Monad__  
Monad tidaklah rumit. Monad diimplementasikan sebagai sebuah typeclass dengan dua metode, returndan (>>=)(dibaca “bind”). Untuk mengimplementasikan sebuah instance Monad, kedua fungsi ini harus didefinisikan:  
```
class Monad m where
  return :: a -> m a    -- N.B. 'm' refers to a type constructor
                        -- (e.g., Maybe, Either, etc.) that
                        -- implements the Monad typeclass

  (>>=)  :: m a -> (a -> m b) -> m b
```  
Tanda tangan tipe pertama dalam definisi kelas Monad adalah untuk return. Segala prasangka yang mungkin dimiliki seseorang terhadap kata "return" harus dibuang. Kata ini memiliki arti yang sama sekali berbeda dalam konteks Haskell dan bertindak sangat berbeda dibandingkan dengan bahasa seperti C, Python, atau Java. Alih-alih menjadi penentu akhir nilai yang dihasilkan suatu fungsi, returndi Haskell menyuntikkan nilai bertipe ake dalam konteks monadik (misalnya, Maybe, Either, dll.), yang dilambangkan sebagai m a.  

Fungsi penting lainnya untuk mengimplementasikan sebuah instance Monad adalah `bind` (>>=). Fungsi infiks ini menerima dua argumen. Di sisi kirinya terdapat nilai dengan tipe `value` m a, sedangkan di sisi kanannya terdapat fungsi dengan tipe `function` (a -> m b). Operasi `bind` menghasilkan nilai akhir dengan tipe `value` m b.  

Fungsi bantu ketiga ( (>>)) didefinisikan dalam hal operasi pengikatan yang membuang argumennya.  
```
(>>) :: Monad m => m a -> m b -> m b
m >> k = m >>= \_ -> k
```
Definisi ini menyatakan bahwa (>>) memiliki argumen kiri dan kanan yang bersifat monadik dengan tipe m adan m bmasing-masing, sedangkan fungsi infiks menghasilkan nilai bertipe m b. Implementasi sebenarnya dari (>>) menyatakan bahwa ketika mdilewatkan ke (>>)dengan kdi sebelah kanan, nilai kakan selalu dihasilkan.  

__Hukum Monad__  
Selain implementasi spesifik dari (>>=)dan return, semua contoh monad harus memenuhi tiga hukum.  

Hukum 1  
Hukum pertama menyatakan bahwa ketika return a dilewatkan (>>=)ke dalam suatu fungsi f, ekspresi ini persis sama dengan f a.  
`return a >>= f ≡ f a    -- N.B. 'a' refers to a value, not a type`  

Dalam membahas dua hukum selanjutnya, kita akan merujuk pada sebuah nilai m. Notasi ini merupakan singkatan untuk nilai yang terbungkus dalam konteks monadik. Nilai tersebut memiliki tipe m a, dan dapat direpresentasikan secara lebih konkret oleh nilai-nilai seperti Nothing, Just x, atau Right x. Penting untuk dicatat bahwa beberapa instansiasi konkret dari nilai ini mmemiliki banyak komponen. Dalam membahas hukum monad kedua dan ketiga, kita akan melihat beberapa contoh bagaimana hal ini terjadi.  

Hukum 2  
Hukum kedua menyatakan bahwa nilai monadik myang diteruskan (>>=)ke suatu fungsi returnsama persis dengan dirinya sendiri. Dengan kata lain, menggunakan `bind` untuk meneruskan nilai monadik ke fungsi tersebut returntidak mengubah nilai awalnya.  
`m >>= return ≡ m        -- 'm' here refers to a value that has type 'm a'`  

Terdapat cara yang lebih eksplisit untuk menulis hukum Monad kedua. Dalam contoh kode berikut, ekspresi pertama menunjukkan bagaimana hukum kedua berlaku untuk nilai yang direpresentasikan oleh konstruktor tipe non-nullary . Cuplikan kedua menunjukkan bagaimana nilai yang direpresentasikan oleh konstruktor tipe nullary bekerja dalam konteks hukum kedua.  
```
(SomeMonad val) >>= return ≡ SomeMonad val  -- 'SomeMonad val' has type 'm a' just
                                            -- like 'm' from the first example of the
                                            -- second law

NullaryMonadType >>= return ≡ NullaryMonadType
```  
Hukum 3  
Meskipun dua hukum pertama relatif jelas, hukum ketiga mungkin lebih sulit dipahami. Hukum ini menyatakan bahwa ketika nilai monadik mditeruskan (>>=)ke fungsi fdan kemudian hasil dari ekspresi tersebut diteruskan ke >>= g, seluruh ekspresi tersebut persis sama dengan meneruskan mke ekspresi lambda yang mengambil satu parameter xdan menghasilkan fungsi fyang diterapkan pada x. Berdasarkan definisi bind, f x harus mengembalikan nilai yang dibungkus dalam monad yang sama . Karena sifat ini, nilai hasil dari ekspresi tersebut dapat diteruskan (>>=)ke fungsi g, yang juga mengembalikan nilai monadik.  
```
(m >>= f) >>= g ≡ m >>= (\x -> f x >>= g)  -- Like in the last law, 'm' has
                                           -- has type 'm a'. The functions 'f'
                                           -- and 'g' have types '(a -> m b)'
                                           -- and '(b -> m c)' respectively
```  
Sekali lagi, dimungkinkan untuk menulis hukum ini dengan kode yang lebih eksplisit. Seperti pada contoh eksplisit untuk hukum 2, mtelah diganti dengan SomeMonad valagar jelas bahwa dapat ada beberapa komponen pada nilai monadik. Meskipun sedikit yang berubah dalam kode, lebih mudah untuk melihat bahwa nilai –yaitu, val– sesuai dengan xdalam ekspresi lambda. Setelah SomeMonad valdilewatkan (>>=)ke f, fungsi fberoperasi pada valdan mengembalikan hasil yang masih terbungkus dalam SomeMonad konstruktor tipe. Kita dapat menyebut nilai baru ini SomeMonad newVal. Karena masih terbungkus dalam konteks monadik, SomeMonad newValmaka dapat dilewatkan melalui operasi bind ke dalam fungsi g.  
`((SomeMonad val) >>= f) >>= g ≡ (SomeMonad val) >>= (\x -> f x >>= g)`  

Ringkasan hukum Monad: Hukum 1 dan 2 adalah hukum identitas (identitas kiri dan kanan masing-masing) dan hukum 3 adalah hukum asosiatif. Bersama-sama, hukum-hukum ini memastikan bahwa Monad dapat disusun dan 'melakukan hal yang benar'.  

Lihat:  
- Hukum Monad

__Notasi Do__  
Sintaks monadik di Haskell ditulis dalam bentuk yang disederhanakan, yang dikenal sebagai donotasi. Keuntungan dari sintaks khusus ini adalah lebih mudah ditulis dan seringkali lebih mudah dibaca, dan sepenuhnya setara dengan hanya menerapkan operasi monad. Proses penyederhanaan didefinisikan secara rekursif oleh aturan-aturan berikut:  
```
do { a <- f ; m } ≡ f >>= \a -> do { m }  -- bind 'f' to a, proceed to desugar
                                          -- 'm'

do { f ; m } ≡ f >> do { m }              -- evaluate 'f', then proceed to
                                          -- desugar  m

do { m } ≡ m
```
Dengan demikian, melalui penerapan aturan desugaring, ekspresi-ekspresi berikut ini setara:  
```
do
  a <- f                               -- f, g, and h are bound to the names a,
  b <- g                               -- b, and c. These names are then passed
  c <- h                               -- to 'return' to ensure that all values
  return (a, b, c)                     -- are wrapped in the appropriate monadic
                                       -- context

do {                                   -- N.B. '{}'  and ';' characters are
  a <- f;                              --  rarely used in do-notation
  b <- g;
  c <- h;
  return (a, b, c)
  }

f >>= \a ->
  g >>= \b ->
    h >>= \c ->
      return (a, b, c)
```
Jika operator bind ditulis sebagai fungsi yang tidak dikurikan (yang bukan cara Haskell menggunakannya), maka proses desugaring yang sama mungkin akan terlihat seperti rangkaian bind bersarang dengan lambda berikut ini.  
```
bindMonad(f, lambda a:
  bindMonad(g, lambda b:
    bindMonad(h, lambda c:
      returnMonad (a,b,c))))
```
Dalam notasi do, hukum monad di atas dituliskan secara setara sebagai berikut:  

Hukum 1
```
  do y <- return x
     f y

= do f x
```
Hukum 2
```
  do x <- m
     return x

= do m
```
Hukum 3
```
  do b <- do a <- m
             f a
     g b

= do a <- m
     b <- f a
     g b

= do a <- m
     do b <- f a
        g b
```
Lihat:  
- Haskell 2010: Ekspresi Do

__Mungkin Monad__  
Monad Maybe adalah contoh pertama monad yang paling sederhana. Monad Maybe memodelkan komputasi yang mungkin gagal menghasilkan nilai pada titik mana pun selama komputasi.  

Tipe Maybe memiliki dua konstruktor nilai. Yang pertama, Just, adalah konstruktor unary yang mewakili komputasi yang berhasil, sedangkan yang kedua, Nothing, adalah konstruktor nullary yang mewakili kegagalan.  
`data Maybe a = Nothing | Just a`  

Instans monad menjelaskan implementasi dari (>>=)`for` Maybedengan mencocokkan pola pada kemungkinan input yang dapat diteruskan ke operasi `bind` (yaitu, Nothing`or` Just x). Deklarasi instans juga menyediakan implementasi dari return`,` yang dalam hal ini hanyalah ` Just.`.  
```
instance Monad Maybe where
  (Just x) >>= k = k x            -- 'k' is a function with type  (a -> Maybe b)
  Nothing  >>= k = Nothing

  return = Just                   -- Just's type signature is (a -> Maybe a), in
                                  -- other words, extremely similar to the
                                  -- type of 'return' in the typeclass
                                  -- declaration above
```
Kode berikut menunjukkan beberapa operasi sederhana yang dapat dilakukan di dalam monad Maybe.
```
(Just 3) >>= (\x -> return (x + 1))
-- Just 4
```
Dalam contoh di atas, nilai Just 3diteruskan melalui (>>=)ke fungsi lambda \x -> return (x + 1). xmengacu pada Intbagian dari Just 3, dan kita dapat menggunakan xdi bagian kedua dari ekspresi lambda, return (x + 1)yang dievaluasi menjadi Just 4, menunjukkan komputasi yang berhasil.  

Pada contoh kedua, nilai Nothingditeruskan (>>=)ke fungsi lambda yang sama seperti pada contoh sebelumnya. Namun, menurut Maybeinstance Monad, setiap kali Nothingterikat pada suatu fungsi, hasil ekspresinya akan menjadi Nothing.  
```
Nothing >>= (\x -> return (x + 1))
-- Nothing
```
Di sini, returnditerapkan pada 4dan menghasilkan Just 4.  
```
return 4 :: Maybe Int
-- Just 4
```
Contoh kode selanjutnya menunjukkan penggunaan donotasi dalam monad Maybe untuk melakukan penjumlahan yang mungkin gagal. Contoh yang telah diurai juga disertakan.  
```
example1 :: Maybe Int
example1 = do
  a <- Just 3 -- Bind 3 to name a
  b <- Just 4 -- Bind 4 to name b
  return $ a + b -- Evaluate (a + b), then use 'return' to ensure
      -- the result is in the Maybe monad in order to
      -- satisfy the type signature
      -- Just 7

desugared1 :: Maybe Int
desugared1 = Just 3 >>= \a -> -- This example is the desugared
  Just 4 >>= \b -> -- equivalent to example1
    return $ a + b

-- Just 7

example2 :: Maybe Int
example2 = do
  a <- Just 3 -- Bind 3 to name a
  b <- Nothing -- Bind Nothing to name b
  return $ a + b

-- Nothing

-- This result might be somewhat surprising, since
-- addition within the Maybe monad can actually
-- return 'Nothing'. This result occurs because one
-- of the values, Nothing, indicates computational
-- failure. Since the computation failed at one
-- step within the process, the whole computation
-- fails, leaving us with 'Nothing' as the final
-- result.

desugared2 :: Maybe Int
desugared2 = Just 3 >>= \a -> -- This example is the desugared
  Nothing >>= \b -> -- equivalent to example2
    return $ a + b
-- Nothing
```

__Monad Daftar__  
Monad List adalah contoh paling sederhana kedua dari sebuah instance monad. Seperti biasa, monad ini mengimplementasikan keduanya (>>=)dan return.  
```
instance Monad [] where
  m >>= f   =  concat (map f m)          -- 'm' is a list
  return x  =  [x]
```  
Definisi bind menyatakan bahwa ketika sebuah list mdiikat ke sebuah fungsi f, hasilnya adalah penggabungan (concatenation) dari map flist tersebut m. returnMetode ini hanya mengambil satu nilai xdan memasukkannya ke dalam sebuah list tunggal (singleton list) [x].

Untuk mendemonstrasikan Listmetode monad, kita akan mendefinisikan dua nilai: mdan f. madalah daftar sederhana, sedangkan fadalah fungsi yang menerima satu elemen Intdan mengembalikan daftar dua elemen [1, 0].
```
m :: [Int]
m = [1,2,3,4]

f :: Int -> [Int]
f = \x -> [1,0]               -- 'f' always returns [1, 0]
```
Saat diterapkan untuk mengikat, evaluasi berlangsung sebagai berikut:  
```
m >>= f
==> [1,2,3,4] >>= \x -> [1,0]
==> concat (map (\x -> [1,0]) [1,2,3,4])
==> concat ([[1,0],[1,0],[1,0],[1,0]])
==> [1,0,1,0,1,0,1,0]
```
Sintaks list comprehension di Haskell dapat diimplementasikan dalam bentuk monad list. List comprehension dapat dianggap sebagai sintaksis tambahan (syntactic sugar) untuk implementasi monadik yang lebih jelas. Contoh-contoh aakan bmengilustrasikan kasus penggunaan ini.  

Contoh pertama ( a) mengilustrasikan cara menulis list comprehension. Meskipun sintaksnya tampak aneh pada awalnya, ada beberapa elemen yang mungkin tampak familiar. Misalnya, penggunaan <-sama seperti bind dalam donotasi: Ini mengikat elemen daftar ke sebuah nama. Namun, satu perbedaan utama terlihat jelas: atampaknya tidak memiliki panggilan ke return. Tapi jangan khawatir, []mengisi peran ini. Sintaks ini dapat dengan mudah diuraikan oleh kompiler menjadi pemanggilan eksplisit return. Selain itu, ini berfungsi untuk mengingatkan pengguna bahwa komputasi berlangsung di monad List.  
```
a = [
      f x y |        -- Corresponds to 'f x y' in example b
      x <- xs,
      y <- ys,
      x == y         -- Corresponds to 'guard $ x == y' in example b
    ]
```
Contoh kedua ( b) menunjukkan list comprehension di atas yang ditulis ulang dengan donotasi:  
```
-- Identical to `a`
b = do
  x <- xs
  y <- ys
  guard $ x == y     -- Corresponds to 'x == y' in example a
  return $ f x y     -- Corresponds to the '[]' and 'f x y' in example a
```  
Contoh terakhir adalah ilustrasi lebih lanjut dari monad List. Fungsi-fungsi di bawah ini masing-masing mengembalikan daftar 3-tuple yang berisi kemungkinan kombinasi dari tiga daftar yang terikat pada nama a, b, dan c. Catatan: Hanya nilai dalam daftar yang terikat pada ayang dapat digunakan pada aposisi tuple; hal yang sama berlaku untuk daftar yang terikat pada bdan c.  
```
example :: [(Int, Int, Int)]
example = do
  a <- [1,2]
  b <- [10,20]
  c <- [100,200]
  return (a,b,c)
-- [(1,10,100),(1,10,200),(1,20,100),(1,20,200),(2,10,100),(2,10,200),(2,20,100),(2,20,200)]

desugared :: [(Int, Int, Int)]
desugared = [1, 2] >>= \a ->
              [10, 20] >>= \b ->
                [100, 200] >>= \c ->
                  return (a, b, c)
-- [(1,10,100),(1,10,200),(1,20,100),(1,20,200),(2,10,100),(2,10,200),(2,20,100),(2,20,200)]
```

__Monad IO__  
Mungkin contoh yang paling (tidak) terkenal di Haskell tentang tipe yang membentuk monad adalah `std::vector` IO. Nilai dari tipe `std::vector` IO aadalah komputasi yang, ketika dijalankan, melakukan beberapa I/O sebelum mengembalikan nilai dari tipe `std:: vector` a. Komputasi ini disebut aksi . Aksi I/O yang dieksekusi di `std::vector` mainadalah cara program dapat beroperasi pada atau mengakses informasi dari dunia luar. Aksi I/O memungkinkan program untuk melakukan banyak hal, termasuk, tetapi tidak terbatas pada:  
- Cetak huruf 'a' Stringke terminal.
- Membaca dan mengurai input dari terminal.
- Membaca atau menulis ke file pada sistem.
- Buat sshkoneksi ke komputer jarak jauh
- Mengambil input dari antena radio untuk pemrosesan sinyal.
- Luncurkan rudal

Mengkonseptualisasikan I/O sebagai monad memungkinkan pengembang untuk mengakses informasi dari luar program, tetapi juga untuk menggunakan fungsi murni untuk mengoperasikan informasi tersebut sebagai data. Contoh-contoh berikut akan menunjukkan bagaimana kita dapat menggunakan aksi dan IOnilai I/O untuk menerima input dari stdin dan mencetak ke stdout.  

Mungkin fungsi yang paling berguna untuk melakukan I/O di Haskell adalah ` putStrLn. Fungsi ini menerima ` Stringdan mengembalikan ` IO (). Memanggilnya dari mainakan menghasilkan Stringpencetakan ke stdout diikuti oleh karakter baris baru.  
`putStrLn :: String -> IO ()`  

Berikut adalah beberapa kode yang mencetak beberapa baris ke terminal. Pemanggilan pertama putStrLndieksekusi, menyebabkan Stringdicetak ke stdout. Hasilnya diikat ke ekspresi lambda yang mengabaikan argumennya, dan kemudian yang berikutnya putStrLndieksekusi.
```
main :: IO ()
main = putStrLn "Vesihiisi sihisi hississäään." >>=
         \_ -> putStrLn "Or in English: 'The water devil was hissing in her elevator'."

-- Sugared code, written with do notation
main :: IO ()
main = do putStrLn "Vesihiisi sihisi hississäään."
          putStrLn "Or in English: 'The water devil was hissing in her elevator'."
```
Fungsi berguna lainnya adalah getLineyang bertipe IO String. Fungsi ini menerima satu baris input dari stdin. Pengembang kemudian dapat mengikat baris ini ke sebuah nama untuk mengoperasikan nilai tersebut di dalam program.  
`getLine :: IO String`  

Kode di bawah ini mendemonstrasikan kombinasi sederhana dari kedua fungsi ini serta IOkode desugaring. Pertama, putStrLnmencetak Stringke stdout untuk meminta pengguna memasukkan nama mereka, dengan hasilnya diikat ke lambda yang mengabaikan argumennya. Kemudian, getLinedieksekusi, memberikan prompt kepada pengguna untuk memasukkan nama mereka. Selanjutnya, hasilnya IO Stringdiikat ke namedan diteruskan ke putStrLn. Terakhir, program mencetak nama ke terminal.
```
main :: IO ()
main = do putStrLn "What is your name: "
          name <- getLine
          putStrLn name
```  
Blok kode berikutnya adalah versi yang disederhanakan dari contoh sebelumnya di mana penggunaan (>>=)dijelaskan secara eksplisit.  
```
main :: IO ()
main = putStrLn "What is your name:" >>=
       \_    -> getLine >>=
       \name -> putStrLn name
```
Contoh terakhir kita dieksekusi dengan cara yang sama seperti dua contoh sebelumnya. Namun, contoh ini menggunakan (>>) operator khusus untuk menggantikan pengikatan hasil ke lambda yang mengabaikan argumennya.
```
main :: IO ()
main = putStrLn "What is your name: " >> (getLine >>= (\name -> putStrLn name))
```
Lihat:  
- Haskell 2010: Basic/Input Output

__Apa gunanya?__  
Meskipun sulit, jika bukan tidak mungkin, untuk menyentuh, melihat, atau berinteraksi secara fisik dengan monad, konstruksi ini memiliki beberapa implikasi yang sangat menarik bagi para programmer. Misalnya, pertimbangkan fakta yang tidak intuitif bahwa kita sekarang memiliki antarmuka yang seragam untuk membicarakan tiga ide yang sangat berbeda, tetapi mendasar untuk pemrograman: Kegagalan , Koleksi, dan Efek.  

Mari kita tuliskan fungsi baru yang disebut sequenceyang melipat sebuah fungsi mconsdi atas daftar komputasi monadik. Kita dapat menganggapnya mconsanalog dengan konstruktor daftar (yaitu  (a : b : [])) kecuali ia mengambil dua elemen daftar dari dua nilai monadik ( p, q) melalui bind. Nilai terikat kemudian digabungkan dengan konstruktor daftar :, sebelum akhirnya dibungkus kembali dalam konteks monadik yang sesuai dengan return.  
```
sequence :: Monad m => [m a] -> m [a]
sequence = foldr mcons (return [])

mcons :: Monad m => m t -> m [t] -> m [t]
mcons p q = do
  x <- p          -- 'x' refers to a singleton value
  y <- q          -- 'y' refers to a list. Because of this fact, 'x' can be
  return (x:y)    --  prepended to it
```
Apa arti fungsi ini dalam konteks masing-masing monad yang dibahas di atas?  

__Mungkin__  
Untuk monad Maybe, mengurutkan daftar nilai dalam Maybe konteks memungkinkan kita untuk mengumpulkan hasil dari serangkaian komputasi yang mungkin gagal. Namun, fungsi ini sequence hanya menghasilkan nilai agregat jika setiap komputasi berhasil. Dengan kata lain, jika salah satu Maybenilai dalam daftar awal yang diberikan ke fungsi tersebut sequenceadalah Nothing, maka hasil evaluasi sequence untuk seluruh daftar juga akan menjadi Nothing.  
```
sequence :: [Maybe a] -> Maybe [a]
sequence [Just 3, Just 4]
-- Just [3,4]

sequence [Just 3, Just 4, Nothing]     -- Since one of the results is Nothing,
-- Nothing                             -- the whole computation fails
```
__Daftar__  
Operasi pengikatan untuk monad daftar membentuk daftar berpasangan dari elemen-elemen dari kedua operand. Dengan demikian, melipat pengikatan yang terkandung di mconsatas daftar berisi daftar dengan sequencemengimplementasikan produk Kartesius umum untuk sejumlah daftar yang sembarang.
```
sequence :: [[a]] -> [[a]]
sequence [[1,2,3],[10,20,30]]
-- [[1,10],[1,20],[1,30],[2,10],[2,20],[2,30],[3,10],[3,20],[3,30]]
```
__IO__  
Penerapan sequencedalam konteks IO menghasilkan hasil yang berbeda. Fungsi ini menerima daftar tindakan IO, menjalankannya secara berurutan, dan kemudian mengembalikan daftar nilai hasil dalam urutan yang diurutkan.
```
sequence :: [IO a] -> IO [a]
sequence [getLine, getLine, getLine]
-- a                                  -- a, b, and 9 are the inputs given by the
-- b                                  -- user at the prompt
-- 9
-- ["a", "b", "9"]                    -- All inputs are returned in a list as
                                      -- an IO [String].
```  
Jadi begitulah, tiga konsep fundamental komputasi yang biasanya didefinisikan secara independen satu sama lain sebenarnya memiliki struktur yang serupa. Pola pemersatu ini dapat diabstraksikan dan digunakan kembali untuk membangun abstraksi yang lebih tinggi yang berfungsi untuk semua implementasi saat ini dan di masa mendatang. Jika Anda menginginkan alasan yang memotivasi untuk memahami monad, inilah alasannya! Wawasan ini adalah intisari dari apa yang saya harap saya ketahui tentang monad jika melihat ke belakang.  

Lihat:  
- Control.Monad

__Reader Monad__  
Monad pembaca memungkinkan kita mengakses keadaan tetap bersama dalam konteks monadik.  
```
ask :: Reader r r
asks :: (r -> a) -> Reader r a
local :: (r -> r) -> Reader r a -> Reader r a
runReader :: Reader r a -> r -> a
import Control.Monad.Reader

data MyContext = MyContext
  { foo :: String
  , bar :: Int
  } deriving (Show)

computation :: Reader MyContext (Maybe String)
computation = do
  n <- asks bar
  x <- asks foo
  if n > 0
    then return (Just x)
    else return Nothing

ex1 :: Maybe String
ex1 = runReader computation $ MyContext "hello" 1

ex2 :: Maybe String
ex2 = runReader computation $ MyContext "haskell" 0
```
Implementasi sederhana dari monad Reader:  
```
newtype Reader r a = Reader { runReader :: r -> a }

instance Monad (Reader r) where
  return a = Reader $ \_ -> a
  m >>= k  = Reader $ \r -> runReader (k (runReader m r)) r

ask :: Reader a a
ask = Reader id

asks :: (r -> a) -> Reader r a
asks f = Reader f

local :: (r -> r) -> Reader r a -> Reader r a
local f m = Reader $ runReader m . f
```
__Writer Monad__  
Monad penulis memungkinkan kita untuk memancarkan aliran nilai yang lambat dari dalam konteks monadik.  
```
tell :: w -> Writer w ()
execWriter :: Writer w a -> w
runWriter :: Writer w a -> (a, w)
```
```
import Control.Monad.Writer

type MyWriter = Writer [Int] String

example :: MyWriter
example  = do
  tell [1..3]
  tell [3..5]
  return "foo"

output :: (String, [Int])
output = runWriter example
-- ("foo", [1, 2, 3, 3, 4, 5])
```
Implementasi sederhana dari monad Writer:  
```
import Data.Monoid

newtype Writer w a = Writer { runWriter :: (a, w) }

instance Monoid w => Monad (Writer w) where
  return a = Writer (a, mempty)
  m >>= k  = Writer $ let
      (a, w)  = runWriter m
      (b, w') = runWriter (k a)
      in (b, w `mappend` w')

execWriter :: Writer w a -> w
execWriter m = snd (runWriter m)

tell :: w -> Writer w ()
tell w = Writer ((), w)
```
Implementasi ini bersifat malas (lazy), jadi perlu diperhatikan bahwa kita benar-benar hanya ingin menghasilkan aliran thunk. Seringkali penulis malas (lazy writer) tidak cocok untuk digunakan, sebagai gantinya implementasikan struktur yang setara dengan menyematkan beberapa objek monomial di dalam monad StateT, atau menggunakan versi ketat (strict version).  
`import Control.Monad.Writer.Strict`  

__Monad Negara__  
Monad state memungkinkan fungsi-fungsi dalam konteks monadik stateful untuk mengakses dan memodifikasi state bersama.  
```
runState  :: State s a -> s -> (a, s)
evalState :: State s a -> s -> a
execState :: State s a -> s -> s
import Control.Monad.State

test :: State Int Int
test = do
  put 3
  modify (+1)
  get

main :: IO ()
main = print $ execState test 0
```
Monad state seringkali disalahartikan sebagai tidak murni, tetapi sebenarnya monad ini sepenuhnya murni dan efek yang sama dapat dicapai dengan secara eksplisit meneruskan state. Implementasi sederhana dari monad State hanya membutuhkan beberapa baris kode:  
```
newtype State s a = State { runState :: s -> (a,s) }

instance Monad (State s) where
  return a = State $ \s -> (a, s)

  State act >>= k = State $ \s ->
    let (a, s') = act s
    in runState (k a) s'

get :: State s s
get = State $ \s -> (s, s)

put :: s -> State s ()
put s = State $ \_ -> ((), s)

modify :: (s -> s) -> State s ()
modify f = get >>= \x -> put (f x)

evalState :: State s a -> s -> a
evalState act = fst . runState act

execState :: State s a -> s -> s
execState act = snd . runState act
```

__Mengapa monad membingungkan?__  
Begitu banyak tutorial monad yang telah ditulis sehingga muncul pertanyaan: apa yang membuat monad begitu sulit saat pertama kali belajar Haskell? Saya berhipotesis ada tiga aspek mengapa hal ini demikian:  

1. Ada beberapa tingkatan indirection dalam proses desugaring.

Sebagian besar kode Haskell yang kami tulis diatur ulang dan diubah secara radikal menjadi bentuk yang sama sekali baru di balik layar.  

Sebagian besar tutorial monad tidak akan secara manual memperluas fungsi `do-sugar`. Hal ini membuat pemula berpikir bahwa monad adalah cara untuk memasukkan bahasa pseudo-imperatif ke dalam kode murni dan semakin memperkuat kesalahpahaman bahwa contoh spesifik seperti IO menggambarkan monad secara umum . Padahal, monad IO hanyalah salah satu dari banyak contoh.  
```
main = do
  x <- getLine
  putStrLn x
  return ()
```
Kemampuan untuk menghilangkan gula secara manual sangat penting untuk dipahami.  
```
main =
  getLine >>= \x ->
    putStrLn x >>= \_ ->
      return ()
```
2. Operator infiks untuk fungsi tingkat tinggi tidak umum di bahasa pemrograman lain.  
`(>>=) :: Monad m => m a -> (a -> m b) -> m b`

Di sisi kiri operator terdapat sebuah m adan di sisi kanan terdapat a -> m b. Dengan demikian, operator ini bersifat asimetris, menggunakan nilai monadik di sebelah kiri dan fungsi tingkat tinggi di sebelah kanan. Meskipun beberapa bahasa memiliki operator infiks yang merupakan fungsi tingkat tinggi itu sendiri, hal ini masih merupakan kejadian yang cukup jarang.  

Dengan demikian, ketika sebuah fungsi di-desugaring, bisa jadi membingungkan bahwa (>>=)operator tersebut sebenarnya sedang membangun fungsi yang jauh lebih besar dengan menggabungkan beberapa fungsi.  
```
main =
  getLine >>= \x ->
    putStrLn x >>= \_ ->
      return ()
```  
Jika ditulis dalam bentuk awalan, kalimat tersebut menjadi sedikit lebih mudah dipahami.
```
main =
  (>>=) getLine (\x ->
    (>>=) (putStrLn x) (\_ ->
          return ()
    )
  )
```
Mungkin bahkan menghapus operator sepenuhnya akan lebih intuitif bagi mereka yang terbiasa dengan bahasa pemrograman lain.  
```
main = bind getLine (\x -> bind (putStrLn x) (\_ -> return ()))
  where
    bind x y = x >>= y
```  
3. Polimorfisme ad-hoc bukanlah hal yang umum dalam bahasa lain.
   
Implementasi overloading di Haskell bisa jadi tidak intuitif jika seseorang tidak terbiasa dengan inferensi tipe. Memang, pendatang baru di Haskell sering percaya bahwa mereka dapat memperoleh intuisi tentang monad dengan cara yang akan menyatukan pemahaman mereka tentang semua monad . Namun, ini adalah kekeliruan, karena setiap instance monad tertentu hanyalah instansiasi dari fungsi-fungsi typeclass monad yang diimplementasikan untuk tipe tertentu tersebut.  

Semua ini disembunyikan dari pengguna, tetapi fungsi (>>=)or bindsebenarnya adalah fungsi dengan 3 argumen dengan argumen kamus typeclass tambahan ( $dMonad) yang secara implisit diikutsertakan.  
`main $dMonad = bind $dMonad getLine (\x -> bind $dMonad (putStrLn x) (\_ -> return $dMonad ()))`  

Secara umum, ini berlaku untuk semua typeclass di Haskell dan juga berlaku di sini, kecuali dalam kasus di mana parameter kelas monad disatukan (melalui inferensi) dengan instance kelas konkret.  

Sekarang, semua transformasi ini sepele setelah kita memahaminya, hanya saja biasanya tidak dibahas. Menurut pendapat saya, kesalahan mendasar dari tutorial monad bukanlah bahwa intuisi untuk monad sulit disampaikan (dan metafora tidak diperlukan!), tetapi bahwa pemula sering kali datang ke monad dengan pemahaman yang tidak lengkap tentang poin (1), (2), dan (3) dan kemudian tersandung pada fakta sederhana bahwa monad adalah contoh pertama dari konstruksi Haskell yang merupakan perpaduan dari ketiganya.  
Dengan demikian, kita membuat monad menjadi lebih rumit daripada yang seharusnya. Pada akhirnya, monad hanyalah makhluk aljabar sederhana.  

__Transformator Monad__  
__mtl / transformers__  
Deskripsi Monad di bab sebelumnya agak menyesatkan. Pustaka monad Haskell modern biasanya menggunakan bentuk yang lebih umum, yang ditulis dalam bentuk monad transformer yang memungkinkan kita untuk menggabungkan monad untuk membentuk monad komposit .  

Bayangkan jika Anda memiliki aplikasi yang ingin menangani monad Maybe yang terbungkus dalam monad State, semuanya terbungkus dalam monad IO. Inilah masalah yang dipecahkan oleh monad transformer, masalah menggabungkan monad yang berbeda. Pada intinya, monad transformer memungkinkan kita untuk menyusun komputasi monadik dalam tumpukan dengan antarmuka untuk bertukar nilai antar level, yang disebut lift:  `lift :: (Monad m, MonadTrans t) => m a -> t m a`  

Dalam kode produksi, monad yang disebutkan sebelumnya mungkin sebenarnya adalah bentuk transformernya yang lebih umum yang dikombinasikan dengan Identitymonad tersebut.  
```
type State  s = StateT  s Identity
type Writer w = WriterT w Identity
type Reader r = ReaderT r Identity
```
Tabel berikut menunjukkan hubungan antara bentuk-bentuk ini:  
| Monad | Transformator | Tipe | Tipe yang Ditransformasikan |
| :--- | :--- | :--- | :--- |
| Mungkin | `MaybeT` | `Maybe a` | `m (Maybe a)` |
| Pembaca | `ReaderT` | `r -> a` | `r -> m a` |
| Penulis | `WriterT` | `(a,w)` | `m (a,w)` |
| Negara | `StateT` | `s -> (a,s)` | `s -> m (a,s)` |  
Sama seperti kelas monad dasar yang memiliki hukum, transformator monad juga memiliki beberapa hukum:  

Hukum #1  
`lift . return = return`  

Hukum #2  
`lift (m >>= f) = lift m >>= (lift . f)`  

Atau dengan kata lain:  
Hukum #1
```
  lift (return x)

= return x
```
Hukum #2  
```
  do x <- lift m
     lift (f x)

= lift $ do x <- m
            f x
```
Penting untuk diingat bahwa transformator disusun dari luar ke dalam tetapi dibuka dari dalam ke luar.  

__Transformator__  
Definisi lift yang diberikan di atas berasal dari transformerspustaka beserta bentuk khusus IO yang disebut liftIO:  
```
lift :: (Monad m, MonadTrans t) => m a -> t m a
liftIO :: MonadIO m => IO a -> m a
```
Definisi-definisi ini bergantung pada definisi typeclass berikut, yang menggambarkan penggabungan satu monad dengan monad lain (huruf “t” adalah monad kedua yang telah ditransformasikan):  
```
class MonadTrans t where
    lift :: Monad m => m a -> t m a

class (Monad m) => MonadIO m where
    liftIO :: IO a -> m a

instance MonadIO IO where
    liftIO = id
```

__Dasar-dasar__  
Penggunaan paling dasar mengharuskan kita untuk menggunakan varian T untuk setiap transformator monad di lapisan luar dan secara eksplisit liftmenambahkan returnnilai di antara lapisan-lapisan tersebut. Monad memiliki jenis (* -> *), sehingga transformator monad yang mengambil monad ke monad memiliki ((* -> *) -> * -> *):  
```
Monad (m :: * -> *)
MonadTrans (t :: (* -> *) -> * -> *)
```
Misalnya, jika kita ingin membentuk komputasi komposit menggunakan monad Reader dan Maybe, MonadTranskita dapat menggunakan Maybe di dalam sebuah ReaderTuntuk membentuk ReaderT t Maybe a.  
```
import Control.Monad.Reader

type Env = [(String, Int)]
type Eval a = ReaderT Env Maybe a

data Expr
  = Val Int
  | Add Expr Expr
  | Var String
  deriving (Show)

eval :: Expr -> Eval Int
eval ex = case ex of

  Val n -> return n

  Add x y -> do
    a <- eval x
    b <- eval y
    return (a+b)

  Var x -> do
    env <- ask
    val <- lift (lookup x env)
    return val

env :: Env
env = [("x", 2), ("y", 5)]

ex1 :: Eval Int
ex1 = eval (Add (Val 2) (Add (Val 1) (Var "x")))

example1, example2 :: Maybe Int
example1 = runReaderT ex1 env
example2 = runReaderT ex1 []
```
Keterbatasan mendasar dari pendekatan ini adalah kita seringkali melakukan lift.lift.lifthal yang sama return.return.returnberulang kali.  

__mtl__  
Pustaka mtl adalah antarmuka yang paling umum digunakan untuk transformator monad ini, tetapi mtl bergantung pada pustaka transformers yang darinya ia menggeneralisasi monad "dasar" yang dijelaskan di atas menjadi transformator yang lebih umum, seperti berikut ini:  
```
instance Monad m => MonadState s (StateT s m)
instance Monad m => MonadReader r (ReaderT r m)
instance (Monoid w, Monad m) => MonadWriter w (WriterT w m)
```
Ini memecahkan masalah “angkat.angkat.angkat” yang ditimbulkan oleh transformator.  

__ReaderT__  
Sebagai contoh, terdapat tiga bentuk monad Reader yang mungkin. Yang pertama adalah versi primitif yang sudah tidak ada lagi, tetapi berguna untuk memahami ide-ide yang mendasarinya. Dua lainnya adalah transformer dan varian mtl .

Pembaca  
```
newtype Reader r a = Reader { runReader :: r -> a }

instance MonadReader r (Reader r) where
  ask       = Reader id
  local f m = Reader (runReader m . f)
```
ReaderT
```
newtype ReaderT r m a = ReaderT { runReaderT :: r -> m a }

instance (Monad m) => Monad (ReaderT r m) where
  return a = ReaderT $ \_ -> return a
  m >>= k  = ReaderT $ \r -> do
      a <- runReaderT m r
      runReaderT (k a) r

instance MonadTrans (ReaderT r) where
    lift m = ReaderT $ \_ -> m
```
MonadReader
```
class (Monad m) => MonadReader r m | m -> r where
  ask   :: m r
  local :: (r -> r) -> m a -> m a

instance (Monad m) => MonadReader r (ReaderT r m) where
  ask       = ReaderT return
  local f m = ReaderT $ \r -> runReaderT m (f r)
```
Jadi, secara hipotetis, tiga varian dari kata "ask" adalah:
```
ask :: Reader r r
ask :: Monad m => ReaderT r m r
ask :: MonadReader r m => m r
```
Dalam praktiknya, mtlvarian ini adalah yang umum digunakan dalam Haskell Modern.  

__Newtype Deriving__  
Newtype deriving adalah teknik umum yang digunakan bersamaan dengan mtllibrary, dan oleh karena itu kita akan membahas penggunaannya untuk transformer di bagian ini.  

Seperti yang dibahas di bagian newtypes , newtypes memungkinkan kita untuk merujuk tipe data dengan satu konstruktor sebagai tipe baru yang berbeda, tanpa overhead runtime dari boxing, tidak seperti tipe data aljabar dengan satu konstruktor. Pembungkus newtype di sekitar string dan tipe numerik seringkali dapat mengurangi kesalahan yang tidak disengaja secara drastis.  

Pertimbangkan kasus penggunaan newtype untuk membedakan antara dua blob teks berbeda dengan semantik yang berbeda. Keduanya memiliki representasi runtime yang sama sebagai objek teks, tetapi dibedakan secara statis, sehingga teks biasa tidak dapat secara tidak sengaja tertukar dengan teks terenkripsi.  
```
newtype Plaintext = Plaintext Text
newtype Cryptotext = Cryptotext Text

encrypt :: Key -> Plaintext -> Cryptotext
decrypt :: Key -> Cryptotext -> Plaintext
```
Ini adalah alat yang sangat ampuh karena kompiler Haskell akan menolak untuk mengkompilasi fungsi apa pun yang memperlakukan Cryptotext sebagai Plaintext atau sebaliknya!  

Kasus penggunaan umum lainnya adalah menggunakan newtype untuk menurunkan logika guna menurunkan monad transformer kustom dalam logika bisnis kita. Dengan menggunakan newtype, -XGeneralizedNewtypeDerivingkita dapat memulihkan fungsionalitas instance dari tipe-tipe yang mendasarinya yang tersusun dalam tumpukan transformer kita.  
```
{-# LANGUAGE GeneralizedNewtypeDeriving #-}

newtype Quantity v a = Quantity a
  deriving (Eq, Ord, Num, Show)

data Haskeller
type Haskellers = Quantity Haskeller Int

a = Quantity 2 :: Haskellers
b = Quantity 6 :: Haskellers

totalHaskellers :: Haskellers
totalHaskellers = a + b

newtype Velocity = Velocity { unVelocity :: Double }
  deriving (Eq, Ord)

v :: Velocity
v = Velocity 2.718

x :: Double
x = 2.718

-- Type error is caught at compile time even though
-- they are the same value at runtime!
err = v + x
```
```
Couldn't match type `Double' with `Velocity'
Expected type: Velocity
  Actual type: Double
In the second argument of `(+)', namely `x'
In the expression: v + x
```
Dengan menggunakan deriving newtype dengan typeclass pustaka mtl, kita dapat menghasilkan tipe transformer yang diratakan yang tidak memerlukan pengangkatan eksplisit di tumpukan transformasi. Misalnya, berikut adalah mesin tumpukan kecil yang melibatkan monad Reader, Writer, dan State.  
```
{-# LANGUAGE GeneralizedNewtypeDeriving #-}

import Control.Monad.Reader
import Control.Monad.Writer
import Control.Monad.State

type Stack   = [Int]
type Output  = [Int]
type Program = [Instr]

type VM a = ReaderT Program (WriterT Output (State Stack)) a

newtype Comp a = Comp { unComp :: VM a }
  deriving (Functor, Applicative, Monad, MonadReader Program, MonadWriter Output, MonadState Stack)

data Instr = Push Int | Pop | Puts

evalInstr :: Instr -> Comp ()
evalInstr instr = case instr of
  Pop    -> modify tail
  Push n -> modify (n:)
  Puts   -> do
    tos <- gets head
    tell [tos]

eval :: Comp ()
eval = do
  instr <- ask
  case instr of
    []     -> return ()
    (i:is) -> evalInstr i >> local (const is) eval

execVM :: Program -> Output
execVM = flip evalState [] . execWriterT . runReaderT (unComp eval)

program :: Program
program = [
     Push 42,
     Push 27,
     Puts,
     Pop,
     Puts,
     Pop
  ]

main :: IO ()
main = mapM_ print $ execVM program
```
Pencocokan pola pada konstruktor newtype tidak menghasilkan apa pun saat kompilasi. Misalnya, extractBfungsi di bawah ini tidak memeriksa MkBkonstruktor seperti extractAyang dilakukan, karena MkBtidak ada saat runtime; itu murni konstruksi saat kompilasi.  
```
data A = MkA Int
newtype B = MkB Int

extractA :: A -> Int
extractA (MkA x) = x

extractB :: B -> Int
extractB (MkB x) = x
```

__Efisiensi__  
Hukum transformator monad kedua menjamin bahwa pengurutan operasi pengangkatan berurutan secara semantik setara dengan mengangkat hasilnya ke monad luar.  
```
do x <- lift m  ==  lift $ do x <- m
   lift (f x)                 f x
```
Meskipun dijamin menghasilkan hasil yang sama, operasi pengangkatan hasil antar level monad bukannya tanpa biaya dan sering muncul saat bekerja dengan traversal monad dan fungsi perulangan. Misalnya, ketiga fungsi di sebelah kiri di bawah ini kurang efisien dibandingkan sisi kanan yang melakukan pengikatan di monad dasar alih-alih mengangkat pada setiap iterasi.  
```
-- Less Efficient      More Efficient
forever (lift m)    == lift (forever m)
mapM_ (lift . f) xs == lift (mapM_ f xs)
forM_ xs (lift . f) == lift (forM_ xs f)
```  

__Morfisme Monad__  
Meskipun paket monad transformer dasar menyediakan MonadTranskelas untuk melakukan lifting ke monad lain:  
`lift :: Monad m => m a -> t m a`  

Namun, seringkali kita perlu bekerja dengan dan memanipulasi tumpukan transformer monad kita untuk menghasilkan transformer baru, memodifikasi yang sudah ada, atau memperluas pustaka hulu dengan lapisan baru. mmorphPustaka ini menyediakan kemampuan untuk menyusun transformasi morfisme monad secara langsung pada tumpukan transformer. Hal ini terutama dicapai dengan menggunakan hoistfungsi yang memetakan fungsi dari monad dasar ke fungsi pada monad yang telah ditransformasikan.  
`hoist :: Monad m => (forall a. m a -> n a) -> t m b -> t n b`  

Hoist mengambil sebuah monad morphism (pemetaan dari a m ake a n a) dan menerapkannya pada monad nilai dalam dari tumpukan transformer, mengubah nilai di bawah lapisan luar.  

Morfisme monad generalize mengubah monad Identitas menjadi monad lain mana pun m.  
`generalize :: Monad m => Identity a -> m a`  

Misalnya, hal ini digeneralisasikan State s a(yaitu StateT s Identity a) menjadi StateT s m a.  
Jadi kita dapat menggeneralisasi transformer yang sudah ada untuk menambahkan lapisan IO ke dalamnya.  
```
import Control.Monad.State
import Control.Monad.Morph

type Eval a = State [Int] a

runEval :: [Int] -> Eval a -> a
runEval = flip evalState

pop :: Eval Int
pop = do
  top <- gets head
  modify tail
  return top

push :: Int -> Eval ()
push x = modify (x:)

ev1 :: Eval Int
ev1 = do
  push 3
  push 4
  pop
  pop

ev2  :: StateT [Int] IO ()
ev2 = do
  result <- hoist generalize ev1
  liftIO $ putStrLn $ "Result: " ++ show result
```
Lihat:  
- mmorph

__Sistem Efek__  
Model mtl memiliki beberapa sifat yang membuatnya kurang optimal dari perspektif teoretis. Meskipun banyak digunakan dalam produksi Haskell, kita akan membahas kekurangannya dan beberapa model masa depan yang disebut sistem efek .  

__Ekstensibilitas__  
Saat Anda menambahkan transformer kustom baru di dalam logika bisnis kami, biasanya kami harus menurunkan sejumlah besar instance boilerplate untuk menyusunnya di dalam tumpukan transformer mtl yang ada. Misalnya, menambahkan MonadReaderinstance untuk sejumlah n instance yang tidak dapat diputuskan yang tidak melakukan apa pun selain mengangkat data. Anda dapat melihat boilerplate besar ini di seluruh desain pustaka mtldan dependensi transisinya.  
```
instance MonadReader r m => MonadReader r (ExceptT e m) where
    ask   = lift ask
    local = mapExceptT . local
    reader = lift . reader

instance MonadReader r m => MonadReader r (IdentityT m) where
    ask   = lift ask
    local = mapIdentityT . local
    reader = lift . reader

-- Same for ListT, MaybeT, ...

...
```
Ini disebut masalah instance n² atau masalah boilerplate instance dan tetap menjadi masalah yang belum terselesaikan di mtl.  

__Menggabungkan Transformator__  
Dari perspektif teoretis, efek umumnya tidak saling komutatif, dan oleh karena itu komposisi monad transformer pada umumnya tidak komutatif. Misalnya, penumpukan (stacking) Statedan Excepttidak komutatif:
```
stateExcept :: StateT s (Except e) a -> s -> Either e (a, s)
stateExcept m s = runExcept (runStateT m s)

exceptState :: ExceptT e (State s) a -> s -> (Either e a, s)
exceptState m s = runState (runExceptT m) s
```
Selain itu, metode standar untuk mendapatkan kelas mtl untuk tumpukan transformer tidak berfungsi dengan baik ketika menggunakan tumpukan transformer dengan monad yang sama pada lapisan yang berbeda dalam tumpukan tersebut. Misalnya, menumpuk beberapa Statetransformer adalah pola yang cukup sering muncul.  
```
newtype Example = StateT Int (State String)
  deriving (MonadState Int)
```
Untuk mengatasi hal ini, Anda harus menulis secara manual instance untuk tumpukan transformer ini dan melakukan lift secara manual setiap kali Anda melakukan tindakan State. Ini adalah desain yang kurang optimal dan sulit untuk diatasi tanpa kode berulang yang sangat banyak.  

Meskipun masalah-masalah ini ada, sebagian besar pengguna mtl sama sekali tidak mengimplementasikan transformer baru dan dapat mengatasinya. Namun, dalam beberapa tahun terakhir telah banyak dibuat pustaka lain yang mengeksplorasi ruang desain sistem pemodelan efek alternatif. Sistem-sistem ini masih tergolong baru dibandingkan dengan mtl mtl, tetapi beberapa di antaranya mampu menghindari beberapa kekurangan mtl mtldan lebih memilih model aljabar efek yang lebih baru. Dua pustaka yang paling umum digunakan adalah:  
- polysemy
- fused-effects

__Polisemi__  
Polysemy adalah pustaka sistem efek baru yang didasarkan pada pendekatan monad bebas untuk memodelkan efek. Pustaka ini menggunakan fitur sistem tipe modern untuk memodelkan efek di atas Semmonad. Monad tersebut akan memiliki tipe batasan anggota yang membatasi parameter rdengan daftar efek tingkat tipe dalam unit komputasi yang diberikan.  
`Members [ .. effects .. ] => Sem r a`  
Sebagai contoh, kita dapat dengan mudah menggabungkan penanganan kesalahan, pelacakan, dan pembaruan status dalam satu komputasi tanpa perlu membuat monad berlapis. Contohnya akan terlihat seperti berikut:  
`Members '[Trace, State Example, Error MyError] r => Sem r ()`  

Efek-efek ini kemudian dapat dievaluasi menggunakan fungsi interpreter yang menguraikan dan berpotensi mengevaluasi efek dari Semmonad bebas. Beberapa interpreter untuk pelacakan, status, dan kesalahan ini mirip dengan evaluasi untuk transformer monad tetapi mengevaluasi satu lapisan daftar tingkat tipe dari tumpukan efek .  
```
runError :: Sem (Error e ': r) a -> Sem r (Either e a)
runState :: s -> Sem (State s ': r) a -> Sem r (s, a)
runTraceList :: Sem (Trace ': r) a -> Sem r ([String], a)
```  
Monad yang dihasilkan Semdengan satu field kemudian dapat direduksi menjadi satu monad hasil tunggal seperti IO atau Either.  
```
runFinal :: Monad m => Sem '[Final m] a -> m a
embedToFinal :: (Member (Final m) r, Functor m) => Sem (Embed m ': r) a -> Sem r a
```
Pustaka ini menyediakan serangkaian efek yang kaya yang dapat menggantikan banyak penggunaan monad transformer.  
- Polysemy.Async- Komputasi asinkron
- Polysemy.AtomicState- Operasi atomik
- Polysemy.Error- Penanganan kesalahan
- Polysemy.Fail- Perhitungan yang gagal
- Polysemy.IO- Monadic IO
- Polysemy.Input- Efek input
- Polysemy.Output- Efek keluaran
- Polysemy.NonDet- Efek nondeterminisme
- Polysemy.Reader- Keadaan kontekstual a la monad Pembaca
- Polysemy.Resource- Sumber daya dengan finalis
- Polysemy.State- Efek stateful
- Polysemy.Trace- Efek penelusuran
- Polysemy.Writer- Efek akumulasi ala monad Penulis

Sebagai contoh, untuk komputasi sederhana yang memiliki status dan hanya memiliki satu efek.  
```
data Example = Example { x :: Int, y :: Int }
  deriving (Show)

-- Stateful update to Example datastructure.
example1 :: Member (State Example) r => Sem r ()
example1 = do
  modify $ \s -> s {x = 1}
  pure ()

runExample1 :: IO ()
runExample1 = do
  (result, _) <-
    runFinal
      $ embedToFinal @IO
      $ runState (Example 0 0) example1
  print result
```
Dan contoh yang lebih kompleks yang menggabungkan beberapa efek:
```
import Polysemy
import Polysemy.Error
import Polysemy.State
import Polysemy.Trace

data MyError = MyError
  deriving (Show)

-- Stateful update to Example datastructure, with errors and tracing.
example2 :: Members '[Trace, State Example, Error MyError] r => Sem r ()
example2 = do
  modify $ \s -> s {x = 1, y = 2}
  trace "foo"
  throw MyError
  pure ()

runExample2 :: IO ()
runExample2 = do
  result <-
    runFinal
      $ embedToFinal @IO
      $ errorToIOFinal @MyError
      $ runState (Example 0 0)
      $ traceToIO example2
  print result
```
Polisemi akan memerlukan perluasan bahasa berikut agar dapat berfungsi:
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE FlexibleContexts #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE GADTs #-}
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE TypeApplications #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE TypeOperators #-}
```
Penggunaan monad bebas bukannya tanpa biaya, dan ada plugin GHC eksperimental yang dapat mengabstraksi beberapa overhead dari tumpukan efek. Kode yang menggunakan polisemi harus mengaktifkan flag GHC berikut untuk mengaktifkan spesialisasi typeclass yang agresif:  
```
-flate-specialise
-fspecialise-aggressively
```

__Efek Gabungan__  
Fused-effects adalah pendekatan alternatif untuk sistem efek berdasarkan model efek aljabar. Tidak seperti polisemi, fused-effects tidak menggunakan monad bebas sebagai bentuk perantara. Fused-effects memiliki kinerja yang kompetitif dibandingkan dengan mtl dan tidak memerlukan plugin GHC tambahan atau aturan fusi kompiler ekstensi untuk mengoptimalkan overhead abstraksi.  

Pustaka ini fused-effectsmengekspos jenis batasan yang disebut Hasyang memberi anotasi pada tanda tangan tipe yang berisi logika efek. Dalam tanda tangan ini, mdisebut pembawa untuk sig tanda tangan efek yang berisi effefek tersebut.  
`type Has eff sig m = (Members eff sig, Algebra sig m)`  

Sebagai contoh, efek State tradisional dimodelkan oleh tipe data berikut dengan tiga parameter. sParameter pertama adalah objek state, dan parameter kedua madalah parameter effect. Ini mengekspos antarmuka yang sama seperti sebelumnya, Control.Monad.Statekecuali untuk Hasbatasan (constraint) yang ada.  
```
data State s m k
  = Get (s -> m k)
  | Put s (m k)
  deriving (Functor)

get :: Has (State s) sig m => m s
put :: Has (State s) sig m => s -> m ()
```
Efek Carrier untuk State didefinisikan sebagai StateCdan evaluator untuk pembawa state didefinisikan dalam antarmuka yang sama mtlkecuali mereka mengevaluasi ke hasil yang berisi parameter efek m.  
```
newtype StateC s m a = StateC (s -> m (s, a))
  deriving (Functor)

runState :: s -> StateC s m a -> m (s, a)
```
Para evaluator untuk efek tersebut mengangkat tindakan monadik dari komputasi yang memiliki efek.
```
runM :: LiftC m a -> m a
run :: Identity a -> a
```
Fused-effects memerlukan ekstensi bahasa berikut agar dapat beroperasi.
```
{-# LANGUAGE ConstraintKinds #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}
{-# LANGUAGE UndecidableInstances #-}
```
__Contoh Minimal__  

Contoh minimal penggunaan State efek untuk melacak pembaruan status pada satu nilai integral.  
```
example1 :: Has (State Integer) sig m => m Integer
example1 = do
  modify (+ 1)
  modify (* 10)
  get
```
Evaluasi blok keadaan monadik ini menghasilkan sebuah m Integerdengan konteks Aljabar dan Efek. Ini kemudian dapat dievaluasi menjadi Identityatau IOmenggunakan run.  
```
ex1 :: (Algebra sig m, Effect sig) => m Integer
ex1 = evalState (1 :: Integer) example1

run1 :: Identity Integer
run1 = runM ex1

run2 :: IO Integer
run2 = runM ex1
```
__Efek Komposit__  
Pertimbangkan contoh yang lebih kompleks yang menggabungkan pengecualian dengan Throwefek State. Penting untuk dicatat bahwa fungsi runThrowdan evalStatetidak dapat menyimpulkan tipe status hanya dari tanda tangan saja dan karenanya memerlukan anotasi tambahan. Ini berbeda dari mtlyang biasanya memiliki inferensi yang lebih optimal.  
```
example2 ::
  ( Has (State (Double, Double)) sig m,
    Has (Throw ArithException) sig m
  ) =>
  m Double
example2 = do
  (a, b) <- get
  if b == 0
    then throwError DivideByZero
    else pure (a / b)

ex2 :: (Algebra sig m, Effect sig) => m (Either ArithException Double)
ex2 = runThrow $ evalState (1 :: Double, 2 :: Double) example2

ex3 :: (Algebra sig m, Effect sig) => m (Either ArithException Double)
ex3 = evalState (1 :: Double, 0 :: Double) (runThrow example2)
```

__Ekstensi Bahasa__  
__Filsafat__  
Haskell mengambil pendekatan yang sangat berbeda terhadap desain bahasa dibandingkan kebanyakan bahasa lain karena merupakan sintesis dari masukan pengguna industri dan akademis. GHC memungkinkan bahasa inti itu sendiri untuk diperluas dengan berbagai macam flag opsional yang mengubah semantik bahasa berdasarkan per modul atau per proyek. Meskipun hal ini menambah banyak kompleksitas pada awalnya, hal ini juga menambah tingkat kekuatan dan fleksibilitas bagi bahasa untuk berkembang dengan kecepatan yang tak tertandingi dalam ruang lingkup desain bahasa pemrograman yang lebih luas.  

__Kelas__  
Penting untuk membedakan antara berbagai kelas ekstensi bahasa GHC: umum dan khusus.  Masalah mendasar dalam mengklasifikasikan ekstensi ke dalam kategori umum dan khusus adalah bahwa klasifikasi tersebut bersifat subjektif. Para pemrogram Haskell yang melakukan penelitian pembuktian teorema akan memiliki interpretasi yang sangat berbeda tentang Haskell dibandingkan dengan orang-orang yang melakukan pemrograman web. Oleh karena itu, kita akan menggunakan klasifikasi berikut:  
- Istilah "jinak" menyiratkan bahwa mengimpor ekstensi tidak akan mengubah semantik modul jika tidak digunakan dan bahwa mengaktifkannya tidak akan mempermudah Anda untuk melakukan kesalahan fatal.  
- Secara historis, ini berarti ekstensi ini sebaiknya tidak digunakan, karena hanya ada di GHC untuk kompatibilitas mundur. Terkadang, mengaktifkan ekstensi ini justru berbahaya.  
- Steals syntax berarti bahwa mengaktifkan ekstensi ini menyebabkan kode tertentu, yang valid di Haskell versi standar, tidak lagi diterima. Misalnya, f $(a)sama seperti f $ (a)di Haskell98, tetapi TemplateHaskellakan diinterpretasikan $(a)sebagai splice.
| Ekstensi | Tidak berbahaya | Historis | Mencuri Sintaksis | Penggunaan | Kategori | Referensi GHC | Referensi |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| `AllowAmbiguousTypes` | | | | Khusus | Pemrograman Tingkat Tipe | Referensi | |
| Panah (`Arrows`) | | | ✓ | Khusus | Ekstensi Sintaksis | Referensi | Panah |
| `AutoDeriveTypeable` | ✓ | | | Khusus | Mendapatkan | Referensi | |
| `BangPatterns` | ✓ | | ✓ | Umum | Anotasi Keketatan | Referensi | Anotasi Ketelitian |
| `ApplicativeDo` | | | | Khusus | FFI | Referensi | Aplikasi Do |
| `CApiFFI` | | | | Khusus | FFI | Referensi | |
| `ConstrainedClassMethods` | ✓ | | | Khusus | Pemrograman Tingkat Tipe | Referensi | |
| `ConstraintKinds` | ✓ | | | Khusus | Pemrograman Tingkat Tipe | Referensi | Jenis Batasan |
| `CPP` | | | ✓ | Umum | Praprosesor | Referensi | Cpp |
| `DataKinds` | ✓ | | | Khusus | Pemrograman Tingkat Tipe | Referensi | Jenis Data |
| Tipe data konteks (`DatatypeContexts`) | | ✓ | | Usang | Usang | Referensi | |
| Tanda Tangan Default (`DefaultSignatures`) | ✓ | | | Khusus | Pemrograman Generik | Referensi | Umum |
| `DeriveAnyClass` | ✓ | | | Umum | Mendapatkan | Referensi | |
| `DeriveDataTypeable` | ✓ | | | Umum | Mendapatkan | Referensi | Dapat diketik |
| `DeriveFoldable` | ✓ | | | Umum | Mendapatkan | Referensi | Dapat dilipat / Dapat digeser |
| `DeriveFunctor` | ✓ | | | Umum | Mendapatkan | Referensi | |
| `DeriveGeneric` | ✓ | | | Umum | Mendapatkan | Referensi | Umum |
| `DeriveLift` | ✓ | | | Umum | Mendapatkan | Referensi | Template Haskell |
| `DeriveTraversable` | ✓ | | | Umum | Mendapatkan | Referensi | |
| `DisambiguateRecordFields` | ✓ | | ✓ | Khusus | Ekstensi Sintaksis | Referensi | |
| `DuplicateRecordFields` | ✓ | | ✓ | Khusus | Ekstensi Sintaksis | Referensi | DuplicateRecordFields |
| `DoRec` | | ✓ | ✓ | Khusus | Ekstensi Sintaksis | Referensi | Rekursif Do |
| `EmptyCase` | ✓ | | | Khusus | Ekstensi Sintaksis | Referensi | EmptyCase |
| `EmptyDataDecls` | ✓ | | | Umum | Ekstensi Sintaksis | Referensi | Kosong |
| Kuantifikasi Eksistensial (`ExistentialQuantification`) | ✓ | | | Khusus | Pemrograman Tingkat Tipe | Referensi | Kuantifikasi Eksistensial |
| `ExplicitForAll` | | | | Khusus | Pemrograman Tingkat Tipe | Referensi | Kuantifikasi Universal |
| `ExplicitNamespaces` | ✓ | | ✓ | Khusus | Disambiguasi Sintaksis | Referensi | |
| `ExtendedDefaultRules` | | | | Khusus | Disambiguasi Tipe | Referensi | |
| Konteks Fleksibel (`FlexibleContexts`) | ✓ | | | Umum | Ekstensi Typeclass | Referensi | Konteks Fleksibel |
| Instance Fleksibel (`FlexibleInstances`) | ✓ | | | Umum | Ekstensi Typeclass | Referensi | Instans Fleksibel |
| `ForeignFunctionInterface` | | | ✓ | Umum | FFI | Referensi | FFI |
| Ketergantungan Fungsional (`FunctionalDependencies`) | ✓ | | | Umum | Ekstensi Typeclass | Referensi | Typeclass Multiparameter |
| `GADTs` | ✓ | | | Umum | Pemrograman Tingkat Tipe | Referensi | GADTs |
| Sintaks GADTS (`GADTSyntax`) | ✓ | | | Umum | Ekstensi Sintaksis | Referensi | GADTs |
| `GeneralizedNewtypeDeriving` | ✓ | | | Umum | Ekstensi Typeclass | Referensi | Newtype Deriving |
| `GHCForeignImportPrim` | | | | Khusus | FFI | Referensi | Cmm |
| `ImplicitParams` | ✓ | | | Khusus | Pemrograman Tingkat Tipe | Referensi | |
| `ImpredicativeTypes` | | ✓ | | Khusus | Pemrograman Tingkat Tipe | Referensi | Tipe Impredikatif |
| Instance yang Tidak Koheren (`IncoherentInstances`) | | | | Khusus | Pemrograman Tingkat Tipe | Referensi | Contoh yang Tidak Koheren |
| `InstanceSigs` | ✓ | | | Khusus | Pemrograman Tingkat Tipe | Referensi | |
| `InterruptibleFFI` | | | | Khusus | FFI | Referensi | FFI |
| `KindSignatures` | ✓ | | | Khusus |
Sumber informasi utama dan terpercaya untuk ekstensi bahasa adalah panduan pengguna resmi GHC yang berisi banyak sekali informasi tentang detail ekstensi-ekstensi ini.  

Lihat: Referensi Ekstensi GHC  

__Ketergantungan Ekstensi__  
Beberapa ekstensi bahasa secara implisit akan mengaktifkan ekstensi bahasa lain agar dapat beroperasi. Tabel di bawah ini menunjukkan ketergantungan antara berbagai ekstensi dan himpunan mana yang tersirat.  
| Ekstensi | Menyiratkan |
| :--- | :--- |
| `TypeFamilyDependencies` | `TypeFamilies` |
| `TypeInType` | `PolyKinds`, `DataKinds`, `KindSignatures` |
| `PolyKinds` | `KindSignatures` |
| Variabel Tipe Cakupan (`ScopedTypeVariables`) | `ExplicitForAll` |
| `RankNTypes` | `ExplicitForAll` |
| `ImpredicativeTypes` | `RankNTypes` |
| `TemplateHaskell` | `TemplateHaskellQuotes` |
| Ketat (`Strict`) | `StrictData` |
| `RebindableSyntax` | `NoImplicitPrelude` |
| Operator Tipe (`TypeOperators`) | `ExplicitNamespaces` |
| Sinonim Tipe Liberal (`LiberalTypeSynonyms`) | `ExplicitForAll` |
| Kuantifikasi Eksistensial (`ExistentialQuantification`) | `ExplicitForAll` |
| `GADTs` | `MonoLocalBinds`, `GADTSyntax` |
| `DuplicateRecordFields` | `DisambiguateRecordFields` |
| `RecordWildCards` | `DisambiguateRecordFields` |
| `DeriveTraversable` | `DeriveFoldable`, `DeriveFunctor` |
| `MultiParamTypeClasses` | `ConstrainedClassMethods` |
| `DerivingVia` | Strategi Turunan (`DerivingStrategies`) |
| Ketergantungan Fungsional (`FunctionalDependencies`) | `MultiParamTypeClasses` |
| Instance Fleksibel (`FlexibleInstances`) | `TypeSynonymInstances` |
| `TypeFamilies` | `MonoLocalBinds`, `KindSignatures`, `ExplicitNamespaces` |
| Instance yang Tidak Koheren (`IncoherentInstances`) | Instance yang Tumpang Tindih (`OverlappingInstances`) |  

__Yang Jinak__  
Tidak jelas ekstensi mana yang paling umum, tetapi cukup aman untuk mengatakan bahwa ekstensi ini tidak berbahaya dan digunakan secara luas dengan aman:  
- NoImplicitPrelude
- OverloadedStrings
- LambdaCase
- Konteks Fleksibel
- Instance Fleksibel
- GeneralizedNewtypeDeriving
- TypeSynonymInstances
- MultiParamTypeClasses
- Ketergantungan Fungsional
- Pembatasan Tanpa Monomorfisme
- GADTs
- BangPatterns
- DeriveGeneric
- DeriveAnyClass
- Strategi Turunan
- Variabel Tipe Cakupan  

__Tingkat Lanjut__  
Ekstensi ini biasanya digunakan oleh proyek-proyek tingkat lanjut yang mendorong batasan kemampuan Haskell untuk menerapkan invariant yang kompleks dan API yang sangat aman dari segi tipe data.  
- PolyKinds
- DataKinds
- DerivingVia
- GADTs
- RankNTypes
- Kuantifikasi Eksistensial
- TypeFamilies
- Operator Tipe
- TypeApplications
- Instance yang Tidak Dapat Diputuskan

__Tingkat Rendah__  
Ekstensi ini biasanya digunakan oleh pustaka tingkat rendah yang berupaya mencapai kinerja optimal atau perlu berintegrasi dengan fungsi eksternal dan kode asli. Sebagian besar digunakan untuk memanipulasi tipe mesin dasar dan berinteraksi langsung dengan representasi byte tingkat rendah dari struktur data.  
- CPP
- BangPatterns
- CApiFFI
- Ketat
- StrictData
- RoleAnnotations
- ForeignFunctionInterface
- InterruptibleFFI
- UnliftedFFITypes
- MagicHash
- UnboxedSums
- UnboxedTuples

__Yang Berbahaya__  
Pemeriksa tipe GHC terkadang secara sembarangan menyarankan kita untuk mengaktifkan ekstensi bahasa ketika tidak dapat menyelesaikan masalah tertentu. Kecuali Anda tahu apa yang Anda lakukan, ekstensi ini hampir selalu menunjukkan cacat desain dan tidak boleh diaktifkan untuk memperbaiki kesalahan yang ada, meskipun GHC mungkin menyarankan sebaliknya!  
- AllowAmbiguousTypes
- Tipe data konteks
- Instance yang Tumpang Tindih
- Instance yang Tidak Koheren
- ImpredicativeTypes

__Pembatasan Tanpa Monomorfisme__  
Opsi NoMonomorphismRestriction memungkinkan kita untuk menonaktifkan aturan pengetikan pembatasan monomorfisme yang digunakan GHC secara default. Lihat pembatasan monomorfisme .  
Sebagai contoh, jika kita memuat modul berikut ke dalam GHCi  
```
module Bad (foo,bar) where
foo x y = x + y
bar = foo 1
```
Lalu ketika kita mencoba memanggil fungsi tersebut bardengan tipe data Double, kita mendapatkan kesalahan tipe data:  
```
λ: bar 1.1
<interactive>:2:5: error:
    • No instance for (Fractional Integer)
      arising from the literal ‘1.1’
    • In the first argument of ‘bar’, namely ‘1.1’
      In the expression: bar 1.1
      In an equation for ‘it’: it = bar 1.1
```
Masalahnya adalah GHC telah menyimpulkan tipe yang terlalu spesifik:  
```
λ: :t bar
bar :: Integer -> Integer
```
Kita dapat mencegah GHC melakukan spesialisasi tipe dengan ekstensi ini:  
```
{-# LANGUAGE NoMonomorphismRestriction #-}

module Good (foo,bar) where
foo x y = x + y
bar = foo 1
```
Sekarang semuanya akan berfungsi seperti yang diharapkan:  
```
λ: :t bar
bar :: Num a => a -> a
```

__ExtendedDefaultRules__  
Jika tidak ada tanda tangan tipe eksplisit, Haskell biasanya menyelesaikan literal ambigu menggunakan beberapa aturan default. Ketika literal ambigu diperiksa tipenya, jika setidaknya salah satu batasan kelas tipenya berupa angka dan semua kelasnya adalah kelas pustaka standar, daftar default modul akan diperiksa, dan tipe pertama dari daftar yang akan memenuhi konteks variabel tipe akan diinstansiasi. Misalnya, dengan aturan default berikut ini  
`default (C1 a,...,Cn a)`  
Serangkaian heuristik berikut digunakan untuk menentukan apa yang akan diinstansiasi ke variabel tipe ambigu tersebut.  
- Variabel tipe atidak muncul dalam batasan lain.
- Semua kelasnya Cistandar.
- Setidaknya salah satu kelasnya Ciadalah kelas numerik.

Definisi standar default secara implisit didefinisikan sebagai(Integer, Double)  
Ini biasanya tidak masalah, tetapi terkadang kita menginginkan kontrol yang lebih rinci atas pengaturan default. Ini -XExtendedDefaultRulesmelonggarkan batasan yang membatasi kita dalam bekerja dengan typeclass Numerik dan batasan bahwa kita hanya dapat bekerja dengan kelas pustaka standar. Misalnya, jika kita ingin literal string kita (menggunakan -XOverloadedStrings) secara otomatis menggunakan Textimplementasi yang lebih efisien daripada , Stringkita dapat mengubah flag tersebut dan GHC akan melakukan substitusi yang tepat tanpa perlu anotasi eksplisit pada setiap literal string.  
```
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE ExtendedDefaultRules #-}

import qualified Data.Text as T

default (T.Text)

example = "foo"
```
Untuk kode yang diketik pada prompt GHCi, -XExtendedDefaultRulesflag tersebut selalu aktif dan tidak dapat dimatikan.  
Lihat: Pembatasan Monomorfisme  

__Safe Haskell__  
Ekstensi bahasa Safe Haskell memungkinkan kita untuk membatasi penggunaan fitur bahasa yang tidak aman, -XSafeyang membatasi impor modul yang ditandai sebagai Safe. Ekstensi ini juga melarang penggunaan ekstensi bahasa tertentu ( -XTemplateHaskell) yang dapat digunakan untuk menghasilkan kode yang tidak aman. Penggunaan utama ekstensi ini adalah untuk audit keamanan basis kode demi tujuan kepatuhan.  
```
{-# LANGUAGE Safe #-}
{-# LANGUAGE Trustworthy #-}
{-# LANGUAGE Safe #-}

import Unsafe.Coerce
import System.IO.Unsafe

bad1 :: String
bad1 = unsafePerformIO getLine

bad2 :: a
bad2 = unsafeCoerce 3.14 ()
Unsafe.Coerce: Can't be safely imported!
The module itself isn't safe.
```
Lihat: Haskell Aman  

__PartialTypeSignatures__  
Biasanya sebuah fungsi diberikan tanda tangan tipe eksplisit lengkap atau tidak sama sekali. Ekstensi tanda tangan tipe parsial memungkinkan sesuatu di antaranya.  
Tipe parsial dapat digunakan untuk menghindari penulisan bagian tanda tangan yang tidak menarik, yang dapat memudahkan dalam pengembangan:  
```
{-# LANGUAGE PartialTypeSignatures #-}

triple :: Int -> _
triple i = (i,i,i)
```
Jika -Wpartial-type-signaturesopsi GHC diaktifkan, tipe parsial tetap akan memicu peringatan.  

Lihat:  
- Tanda Tangan Tipe Parsial  

__RecursiveDo__  
Notasi rekursif do memungkinkan penggunaan ekspresi referensi diri di kedua sisi ikatan monadik. Misalnya, contoh berikut menggunakan evaluasi tunda untuk menghasilkan daftar tak terbatas. Ini terkadang digunakan untuk menginstansiasi tipe data siklik di dalam konteks monadik di mana tipe data tersebut perlu menyimpan referensi ke dirinya sendiri.  
```
{-# LANGUAGE RecursiveDo #-}

justOnes :: Maybe [Int]
justOnes = do
  rec xs <- Just (1:xs)
  return (map negate xs)
```
Lihat: Notasi Do Rekursif  

__ApplicativeDo__  
Secara default, GHC menghilangkan notasi "do" untuk menggunakan pemanggilan implisit dari `bind` dan `return`. Dengan monad sugar standar, berikut ini…  
```
test :: Monad m => m (a, b, c)
test = do
  a <- f
  b <- g
  c <- h
  return (a, b, c)
```
… diuraikan menjadi:
```
test :: Monad m => m (a, b, c)
test =
f >>= \a ->
  g >>= \b ->
    h >>= \c ->
      return (a, b, c)
```
Dengan ApplicativeDo demikian, hal ini justru mengarah pada penggunaan kombinator aplikatif dan batasan aplikatif yang lebih longgar.
```
test :: Applicative m => m (a, b, c)
test = do
  a <- f
  b <- g
  c <- h
  return (a, b, c)
```
Yang setara dengan notasi tradisional.  
```
test :: Applicative m => m (a, b, c)
test = (,,) <$> f <*> g <*> h
```
__PatternGuards__  
Pattern guard merupakan perluasan dari sintaks pencocokan pola. Dengan diberikan <-kualifikasi pola, sisi kanan dievaluasi dan dicocokkan dengan pola di sisi kiri. Jika pencocokan gagal, maka seluruh guard gagal dan persamaan berikutnya dicoba. Jika berhasil, maka pengikatan yang sesuai dilakukan, dan kualifikasi berikutnya dicocokkan.  
```
{-# LANGUAGE PatternGuards #-}

combine env x y
   | Just a <- lookup x env
   , Just b <- lookup y env
   = Just $ a + b

   | otherwise = Nothing
```  

__ViewPatterns__  
View patterns mirip dengan pattern guards yang dapat disarang di dalam pattern lain. Ini adalah cara mudah untuk mencocokkan pola dengan nilai-nilai tipe data aljabar.
```
{-# LANGUAGE ViewPatterns #-}
{-# LANGUAGE NoMonomorphismRestriction #-}

import Safe

lookupDefault :: Eq a => a -> b -> [(a,b)] -> b
lookupDefault k _ (lookup k -> Just s) = s
lookupDefault _ d _ = d

headTup :: (a, [t]) -> [t]
headTup (headMay . snd -> Just n) = [n]
headTup _ = []

headNil :: [a] -> [a]
headNil (headMay -> Just x) = [x]
headNil _ = []
```

__TupleSections__  
Ekstensi sintaks TupleSections memungkinkan tuple dibangun mirip dengan cara bagian operator. Dengan ekstensi ini diaktifkan, tuple dengan ukuran sembarang dapat ditentukan "sebagian" dengan koma dan nilai yang diberikan untuk posisi tertentu dalam tuple. Misalnya untuk tuple 2 elemen:  
```
{-# LANGUAGE TupleSections #-}

first :: a -> (a, Bool)
first = (,True)

second :: a -> (Bool, a)
second = (True,)
```
Contoh tuple 7 elemen di mana tiga nilai ditentukan di bagian tersebut.  
```
f :: t -> t1 -> t2 -> t3 -> (t, (), t1, (), (), t2, t3)
f = (,(),,(),(),,)
```

__Operator Postfix__
Ekstensi operator postfix memungkinkan operator yang ditentukan pengguna yang ditempatkan setelah ekspresi. Misalnya, dengan menggunakan ekstensi ini, kita dapat mendefinisikan fungsi faktorial postfix.  
```
{-# LANGUAGE PostfixOperators #-}

(!) :: Integer -> Integer
(!) n = product [1..n]

example :: Integer
example = (52!)
```

__MultiWayIf__  
Pernyataan if multi-arah memperluas pernyataan if tradisional untuk memungkinkan kondisi pencocokan pola yang setara dengan rangkaian pernyataan if-then-else. Ini memungkinkan kita untuk menulis "predikat pencocokan pola" pada suatu nilai. Hal ini mengubah sintaks bahasa Haskell.  
```
{-# LANGUAGE MultiWayIf #-}

bmiTell :: Float -> Text
bmiTell bmi = if
  | bmi <= 18.5 -> "Underweight."
  | bmi <= 25.0 -> "Average weight."
  | bmi <= 30.0 -> "Overweight."
  | otherwise   -> "Clinically overweight."
```  

__EmptyCase__  
GHC biasanya mensyaratkan setidaknya satu percabangan pola dalam pernyataan case; batasan ini dapat dilonggarkan dengan EmptyCaseekstensi bahasa. Pernyataan case kemudian langsung menghasilkan Non-exhaustive patterns in caseif yang dievaluasi. Misalnya, berikut ini akan dikompilasi menggunakan pragma bahasa ini:  
`test = case of`  

__LambdaCase__  
Untuk pernyataan case, ekstensi bahasa LambdaCasememungkinkan penghapusan variabel bebas redundan yang diperkenalkan semata-mata untuk kasus pencocokan pola.  
Tanpa LambdaCase :
```
\temp -> case temp of
  p1 -> 32
  p2 -> 32
```
Dengan LambdaCase :  
```
\case
  p1 -> 32
  p2 -> 32
```
```
{-# LANGUAGE LambdaCase #-}

data Exp a
  = Lam a (Exp a)
  | Var a
  | App (Exp a) (Exp a)

example :: Exp a -> a
example = \case
  Lam a b -> a
  Var a   -> a
  App a b -> example a
```
__NumDecimals__  
Ekstensi ini NumDecimalsmemungkinkan penggunaan notasi eksponensial untuk literal integral yang tidak harus berupa bilangan pecahan. Tanpa ekstensi ini, penggunaan notasi eksponensial apa pun akan menimbulkan batasan kelas Pecahan.  
```
googol :: Fractional a => a
googol = 1e100
```
```
{-# LANGUAGE NumDecimals #-}
googol :: Num a => a
googol = 1e100
```

__PackageImports__  
Ekstensi bahasa sintaks PackageImportsmemungkinkan kita untuk membedakan nama paket hierarkis berdasarkan kunci paketnya masing-masing. Ini berguna jika Anda memiliki dua paket impor yang mengekspos modul yang sama. Dalam praktiknya, sebagian besar pustaka umum telah berupaya menghindari konflik dalam namespace dan ini biasanya bukan masalah di sebagian besar Haskell modern.  
Sebagai contoh, kita dapat secara eksplisit meminta GHC untuk menentukan Control.Monad.Errorpaket mana yang akan diambil dari mtlpustaka tersebut.  
```
import qualified "mtl" Control.Monad.Error as Error
import qualified "mtl" Control.Monad.State as State
import qualified "mtl" Control.Monad.Reader as Reader
```

__RecordWildCards__  
Wildcard record memungkinkan kita untuk memperluas nama-nama record sebagai variabel yang dicakup sebagai label record secara implisit. Ekstensi ini dapat digunakan untuk mengekstrak nama variabel ke dalam cakupan dan/atau untuk menetapkan nilai ke variabel dalam gambar record ( ? ), menyelaraskan label record dengan variabel dalam cakupan untuk penugasan. Sintaks yang diperkenalkan adalah {..}pemilih pola seperti pada contoh berikut:  
```
{-# LANGUAGE RecordWildCards #-}
{-# LANGUAGE OverloadedStrings #-}

import Data.Text

data  Example = Example
  { e1 :: Int
  , e2 :: Text
  , e3 :: Text
  } deriving (Show)

-- Extracting from a record using wildcards.
scope :: Example -> (Int, Text, Text)
scope Example {..} = (e1, e2, e3)

-- Assign to a record using wildcards.
assign :: Example
assign = Example {..}
  where
    (e1, e2, e3) = (1, "Kirk", "Picard")
```

__NamedFieldPuns__  
NamedFieldPunsmenyediakan sintaks alternatif untuk mengakses kolom rekaman dalam pencocokan pola.
```
data D = D {a :: Int, b :: Int}

f :: D -> Int
f D {a, b} = a - b

-- Order doesn't matter
g :: D -> Int
g D {b, a} = a - b
```  

__Sinonim Pola__  
Misalkan kita sedang menulis pemeriksa tipe, dan kita perlu mengurai tanda tangan tipe. Salah satu solusi umum adalah menyertakan TArrpencocokan pola pada tanda tangan fungsi tipe. Meskipun, secara teknis itu bisa ditulis dalam bentuk penerapan konstruktor yang lebih mendasar (->).  
```
data Type
  = TVar TVar
  | TCon TyCon
  | TApp Type Type
  | TArr Type Type
  deriving (Show, Eq, Ord)
```
Dengan sinonim pola, kita dapat menghilangkan konstruktor yang tidak perlu tanpa kehilangan kemudahan pencocokan pola pada tipe panah. Kami memperkenalkan pola baru menggunakan patternkata kunci tersebut.  
```
{-# LANGUAGE PatternSynonyms #-}

pattern TArr t1 t2 = TApp (TApp (TCon "(->)") t1) t2
```
Jadi sekarang kita dapat menulis dekonstruktor dan konstruktor untuk tipe panah dengan sangat alami.  
```
{-# LANGUAGE PatternSynonyms #-}

import Data.List (foldl1')

type Name  = String
type TVar  = String
type TyCon = String

data Type
  = TVar TVar
  | TCon TyCon
  | TApp Type Type
  deriving (Show, Eq, Ord)


pattern TArr t1 t2 = TApp (TApp (TCon "(->)") t1) t2

tapp :: TyCon -> [Type] -> Type
tapp tcon args = foldl TApp (TCon tcon) args

arr :: [Type] -> Type
arr ts = foldl1' (\t1 t2 -> tapp "(->)" [t1, t2]) ts

elimTArr :: Type -> [Type]
elimTArr (TArr (TArr t1 t2) t3) = t1 : t2 : elimTArr t3
elimTArr (TArr t1 t2) = t1 : elimTArr t2
elimTArr t = [t]

-- (->) a ((->) b a)
-- a -> b -> a
to :: Type
to = arr [TVar "a", TVar "b", TVar "a"]

from :: [Type]
from = elimTArr to
```
Sinonim pola dapat diekspor dari modul seperti definisi lainnya dengan menambahkan awalan pattern.
```
module MyModule (
  pattern Elt
) where

pattern Elt = [a]
```
- Sinonim Pola dalam GHC 8

__DeriveFunctor__  
Banyak contoh functor pada tipe data dengan parameter dan konstruktor trivial merupakan hasil dari penerapan fungsi secara trivial pada argumen tunggal konstruktor tersebut. GHC dapat menurunkan boilerplate ini secara otomatis dalam klausa deriving jika DeriveFunctordiaktifkan.  
```
{-# LANGUAGE DeriveFunctor #-}

data Tree a = Node a [Tree a]
  deriving (Show, Functor)

tree :: Tree Int
tree = fmap (+1) (Node 1 [Node 2 [], Node 3 []])
``` 

__DeriveFoldable__  
Mirip dengan bagaimana Functor dapat diturunkan secara otomatis, banyak contoh Foldable untuk tipe kind * -> *memiliki contoh yang menurunkan fungsi-fungsi tersebut:  
- foldMap
- foldr
- null

Sebagai contoh, jika kita memiliki implementasi pohon mawar dan pohon biner khusus, kita dapat secara otomatis menurunkan fungsi lipatan (fold function) untuk tipe data ini secara otomatis untuk kita.
```
{-# LANGUAGE DeriveFoldable #-}

data RoseTree a
  = RoseTree a [RoseTree a]
  deriving (Foldable)

data Tree a
  = Leaf a
  | Branch (Tree a) (Tree a)
  deriving (Foldable)
```
Ini akan menghasilkan contoh-contoh berikut:
```
instance Foldable RoseTree where
  foldr f z (RoseTree a1 a2)
    = f a1 ((\ b3 b4 -> foldr (\ b1 b2 -> foldr f b2 b1) b4 b3) a2 z)
  foldMap f (RoseTree a1 a2)
    = mappend (f a1) (foldMap (foldMap f) a2)
  null (RoseTree _ _) = False

instance Foldable Tree where
  foldr f z (Leaf a1) = f a1 z
  foldr f z (Branch a1 a2)
    = (\ b1 b2 -> foldr f b2 b1) a1 ((\ b3 b4 -> foldr f b4 b3) a2 z)
  foldMap f (Leaf a1) = f a1
  foldMap f (Branch a1 a2) = mappend (foldMap f a1) (foldMap f a2)
  null (Leaf _) = False
  null (Branch a1 a2) = (&&) (null a1) (null a2)
```
__DeriveTraversable__  
Sama seperti Functor dan Foldable, banyak Traversablecontoh tipe data parameter tunggal dari jenis ini * -> *memiliki implementasi traversefungsi yang sederhana yang juga dapat diturunkan secara otomatis. Dengan mengaktifkan fitur ini, DeriveTraversablekita dapat menggunakan penurunan standar untuk menurunkan contoh-contoh ini untuk kita.  
```
{-# LANGUAGE DeriveTraversable #-}
{-# LANGUAGE PartialTypeSignatures #-}


data Tree a = Node a [Tree a]
  deriving (Show, Functor, Foldable, Traversable)

tree :: Maybe [Int]
tree = foldMap go (Node [1] [Node [2] [], Node [3,4] []])
  where
    go [] = Nothing
    go xs = Just xs
```

__DeriveGeneric__  
Tipe data di Haskell dapat diturunkan oleh GHC dengan ekstensi DeriveGenerics yang mampu mendefinisikan seluruh struktur instance Generic dan keluarga tipe terkait. Lihat Generics untuk detail lebih lanjut tentang arti tipe-tipe ini.  
Sebagai contoh, tipe List kustom sederhana yang berasal dari Generic:  
```
{-# LANGUAGE DeriveGeneric #-}

import GHC.Generics

data List a
  = Cons a (List a)
  | Nil deriving
  (Generic)
```
Akan menghasilkan instance berikut Generic:
```
instance Generic (List a) where
  type
    Rep (List a) =
      D1
        ('MetaData "List" "Ghci3" "MyModule" 'False)
        ( C1
            ('MetaCons "Cons" 'PrefixI 'False)
            ( S1
                ( 'MetaSel
                    'Nothing
                    'NoSourceUnpackedness
                    'NoSourceStrictness
                    'DecidedLazy
                )
                (Rec0 a)
                :*: S1
                      ( 'MetaSel
                          'Nothing
                          'NoSourceUnpackedness
                          'NoSourceStrictness
                          'DecidedLazy
                      )
                      (Rec0 (List a))
            )
            :+: C1 ('MetaCons "Nil" 'PrefixI 'False) U1
        )
  from x = M1
      ( case x of
          Cons g1 g2 -> L1 (M1 ((:*:) (M1 (K1 g1)) (M1 (K1 g2))))
          Nil -> R1 (M1 U1)
      )
  to (M1 x) = case x of
      (L1 (M1 ((:*:) (M1 (K1 g1)) (M1 (K1 g2))))) -> Cons g1 g2
      (R1 (M1 U1)) -> Nil
```

__DeriveAnyClass__  
Dengan ini, -XDeriveAnyClasskita dapat menurunkan kelas apa pun. Logika penurunan menghasilkan deklarasi instance untuk tipe tersebut tanpa metode yang didefinisikan secara eksplisit atau dengan semua instance memiliki implementasi default tertentu yang diberikan. Ini digunakan secara luas dengan Generics ketika instance menyediakan Anotasi Minimal kosong yang semuanya diturunkan dari logika generik.  
Contoh yang dibuat-buat dari sebuah kelas dengan himpunan minimal yang kosong mungkin adalah sebagai berikut:  
```
{-# LANGUAGE DefaultSignatures #-}
{-# LANGUAGE DeriveAnyClass #-}

class MinimalClass a where
  const1 :: a -> Int
  default const1 :: a -> Int
  const1 _ = 1

  const2 :: a -> Int
  default const2 :: a -> Int
  const2 _ = 2

data Example = Example
  deriving (MinimalClass)

main :: IO ()
main = do
  print (const1 Example)
  print (const2 Example)
```  

__DuplicateRecordFields__  
GHC 8.0 memperkenalkan DuplicateRecordFieldsekstensi yang melonggarkan batasan GHC pada record dalam modul yang sama dengan accessor yang identik. Tipe pasti yang diproyeksikan sekarang ditunda ke callsite.  
```
{-# LANGUAGE DuplicateRecordFields #-}

data Person = Person { id :: Int }
data Animal = Animal { id :: Int }
data Vegetable = Vegetable { id :: Int }

test :: (Person, Animal, Vegetable)
test = (Person {id = 1}, Animal {id = 2}, Vegetable {id = 3})
```
Dengan hanya menggunakan koma DuplicateRecordFields, proyeksi masih belum didukung sehingga hal berikut tidak akan berfungsi.
```
test :: (Int, Int, Int)
test = (id (Person 1), id (Animal 2), id (Animal 3))
```

__OverloadedLabels__  
GHC 8.0 juga memperkenalkan OverloadedLabelsekstensi yang memungkinkan bentuk polimorfisme terbatas pada label yang memiliki nama yang sama.  
Untuk bekerja dengan tipe label yang kelebihan beban, kita juga perlu mengaktifkan beberapa ekstensi bahasa yang memungkinkan kita untuk menggunakan string yang dipromosikan dan kelas tipe multiparameter yang mendasari implementasinya.  
```
extract :: IsLabel "id" t => t
extract = #id
```
```
{-# LANGUAGE OverloadedLabels #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}
{-# LANGUAGE DuplicateRecordFields #-}
{-# LANGUAGE ExistentialQuantification #-}

import GHC.Records (HasField(..))  -- Since base 4.10.0.0
import GHC.OverloadedLabels (IsLabel(..))

data S = MkS { foo :: Int }
data T x y z = forall b . MkT { foo :: y, bar :: b }

instance HasField x r a => IsLabel x (r -> a) where
  fromLabel = getField

main :: IO ()
main = do
  print (#foo (MkS 42))
  print (#foo (MkT True False))
```
Ini digunakan dalam pustaka yang lebih canggih seperti Selda yang melakukan pemetaan relasional objek antara bidang tipe data Haskell dan kolom basis data.  

Lihat:  
- OverloadedRecordFields dihidupkan kembali
  
__CPP__  
Preprosesor C++ adalah solusi cadangan ketika kita benar-benar perlu memisahkan logika yang harus mencakup beberapa versi GHC dan perubahan bahasa sambil tetap mempertahankan kompatibilitas mundur. Preprosesor ini dapat menentukan versi GHC yang digunakan untuk mengkompilasi sebuah modul.  
```  
{-# LANGUAGE CPP #-}

#if (__GLASGOW_HASKELL__ > 710)
-- Imports for GHC 7.10.x
#else
-- Imports for other GHC
#endif
```
Hal ini juga dapat membatasi kode berdasarkan sistem operasi tempat kode tersebut dikompilasi.
```
{-# LANGUAGE CPP #-}

#ifdef OS_Linux
  -- Linux specific logic
#else
# ifdef OS_Win32
  -- Windows specific logic
# else
# ifdef OS_Mac
  -- Mac specific logic
# else
  -- Other operating systems
# endif
# endif
#endif
```
Sebagai contoh lain, ia dapat membedakan versi pustaka dasar yang digunakan.
```
#if !MIN_VERSION_base(4,6,0)
  -- Base specific logic
#endif
```
Kita juga dapat menggunakan ekstensi CPP untuk menghasilkan kode sumber Haskell pada saat kompilasi. Ini digunakan di beberapa pustaka yang memiliki kewajiban kode berulang yang sangat besar. Tentu saja, ini dapat disalahgunakan dengan cukup mudah dan melakukan manipulasi string pada saat kompilasi semacam ini seharusnya menjadi pilihan terakhir.  

__TypeApplications__  
Ekstensi sistem tipe TypeApplicationsmemungkinkan Anda menggunakan anotasi eksplisit untuk subekspresi. Misalnya, jika Anda memiliki subekspresi yang memiliki tipe yang disimpulkan, a -> b -> aAnda dapat menyebutkan tipe adan bdengan secara eksplisit menyatakan @Int @Booluntuk menetapkan ake Intdan bke Bool. Ini sangat berguna saat bekerja dengan typeclass di mana inferensi tipe tidak dapat menyimpulkan tipe semua subekspresi dari tanda tangan tingkat atas dan menghasilkan nilai default yang terlalu spesifik. Ini cukup umum saat bekerja dengan roundtrip dari readdan show. Misalnya:  
```
{-# LANGUAGE TypeApplications #-}

import Data.Proxy

a :: Proxy Int
a = Proxy @Int

b :: String
b = show (read @Int "42")
```

__DerivingVia__  
DerivingViaDerivingVia merupakan perluasan dari GeneralizedNewtypeDerivingDerivingVia. Sama seperti deriving newtype memungkinkan kita untuk menurunkan instance berdasarkan instance untuk representasi dasar dari newtype tersebut, DerivingVia memungkinkan penurunan instance dengan menentukan tipe kustom yang memiliki representasi runtime yang sama dengan perilaku yang diinginkan yang kita turunkan instance-nya. Instance yang diturunkan kemudian dapat coercedberperilaku seolah-olah beroperasi pada tipe yang diberikan. Ini adalah mekanisme baru yang ampuh yang memungkinkan kita untuk menurunkan banyak typeclass berdasarkan typeclass lainnya.  
```
{-# LANGUAGE DeriveFunctor #-}
{-# LANGUAGE DerivingVia #-}
{-# LANGUAGE GeneralizedNewtypeDeriving #-}
{-# LANGUAGE KindSignatures #-}

import Control.Applicative
import Data.Functor.Const (Const (..))
import GHC.Exts (Any)

-- Deriving Eq in terms of Const functor
newtype Age = MkAge Int
  deriving
    (Eq)
    via Const Int Any

-- Deriving Num across a nested functor
newtype FNum f a = FNum (f a)
  deriving stock (Functor)
  deriving newtype (Applicative)

instance (Applicative f, Num a) => Num (FNum f a) where
  (+) = liftA2 (+)
  (-) = liftA2 (-)
  (*) = liftA2 (*)
  abs = fmap abs
  signum = fmap signum
  fromInteger = FNum . pure . fromInteger

newtype Example a b = Example (Either a b)
  deriving stock (Show, Functor)
  deriving newtype (Applicative)
  deriving (Num) via FNum (Either a) b

a :: Example Integer Integer
a = Example (Left 1)

b :: Example Integer Integer
b = Example (Right 1)

example :: IO ()
example = do
  print (a + a)
  print (a + b)
  print (b + b)
```

__Strategi Turunan__  
Derivasi telah terbukti sebagai mekanisme yang ampuh untuk menambahkan instance typeclass, dan karenanya terdapat berbagai macam bifurkasi dalam penggunaannya. Sejak GHC 8.2, kini terdapat empat algoritma berbeda yang dapat digunakan untuk menurunkan instance typeclass. Algoritma-algoritma ini diaktifkan oleh ekstensi yang berbeda dan kini memiliki sintaks khusus untuk memanggil setiap algoritma secara spesifik. Mengaktifkan opsi ini DerivingStrategiesmemungkinkan Anda untuk membedakan algoritma mana yang harus digunakan GHC untuk setiap derivasi kelas.  
- stock- Derivasi bawaan GHC standar (yaitu  Eq, Ord, Show)
- anyclass- Mendapatkan kelas turunan melalui anotasi minimal dengan DeriveAnyClass .
- newtype- Mendapatkan turunan dengan [GeneralizedNewtypeDeriving].
- via- Mendapatkan turunan dengan DerivingVia .

Ini dapat ditumpuk dan digabungkan di atas deklarasi data atau newtype.
```
newtype Example = Example Int
  deriving stock    (Read, Show)
  deriving newtype  (Num, Floating)
  deriving anyclass (ToJSON, FromJSON, ToSQL, FromSQL)
  deriving (Eq) via (Const Int Any)
```  

__Ekstensi Historis__  
Beberapa ekstensi bahasa telah diserap ke dalam bahasa inti atau menjadi usang dan digantikan oleh yang lain. Yang lainnya hanya dianggap sebagai fitur yang tidak sesuai.  
- Rank2Types- Rank2Types telah digabungkan ke dalamRankNTypes
- XPolymorphicComponents- Merupakan detail implementasi dari polimorfisme peringkat lebih tinggi yang sudah tidak ada lagi.
- NPlusKPatterns- Hal ini sebagian besar dianggap sebagai kasus khusus yang kurang baik dalam bahasa pencocokan pola yang sebaiknya dihilangkan.
- TraditionalRecordSyntax- Sintaks record tradisional merupakan perluasan dari spesifikasi Haskell 98 untuk apa yang sekarang kita anggap sebagai sintaks record standar.
- OverlappingInstances- Tercakup dalam OVERLAPPINGpragma eksplisit.
- IncoherentInstances- Tercakup dalam INCOHERENTpragma eksplisit.
- NullaryTypeClasses- Tercakup dalam Typeclass Multiparameter eksplisit tanpa parameter.
- TypeInType- Tidak digunakan lagi dan digantikan oleh kombinasi PolyKindsdan DataKindsekstensi pada sistem tipe GHC setelah GHC 8.0.

__Ekstensi Kelas Tipe__  
Typeclass adalah inti dari abstraksi di Haskell, dan bahkan secara bawaan di Haskell 98, typeclass sudah cukup ampuh. Namun, kelas telah mengalami banyak perluasan, sintaks tambahan, dan peningkatan selama bertahun-tahun untuk menambah kegunaannya.
```
--        +-----+------------------ Typeclass Context
--        |     |           +------ Typeclass Head
--        |     |           |
--    ^^^^^^^^^^^^^^^     ^^^^^^^^^^^
class (Ctx1 a, Ctx2 b) => MyClass a b where
  method1 :: a -> b
--        |
--        +------------------------ Typeclass Method
```

__Hierarki Standar__  
Dalam proses penulisan kode Haskell, terdapat tujuh contoh inti yang akan Anda gunakan dan turunkan paling sering. Masing-masing merupakan kelas yang sah dengan beberapa persamaan yang terkait dengan metode-metodenya.  
- Semigroup
- Monoid
- Functor
- Applicative
- Monad
- Foldable
- Traversable

__Pencarian Instans__  
Setiap kali metode typeclass dipanggil di suatu callsite, GHC akan melakukan pencarian instance di semua instance yang tersedia yang didefinisikan untuk typeclass yang terkait dengan metode tersebut. Pencarian instance ini cukup mirip dengan backward chaining dalam bahasa pemrograman logika. Pencarian dilakukan selama kompilasi setelah semua tipe di semua modul diketahui dan dilakukan secara global di semua modul dan semua paket yang tersedia untuk dihubungkan. Pencarian instance dapat menghasilkan tidak ada instance, satu instance, atau beberapa instance yang memenuhi kondisi callsite.  

__Instans Yatim__  
Biasanya definisi typeclass dibatasi untuk didefinisikan di salah satu dari dua tempat:  
- Dalam modul yang sama dengan deklarasi tipe data di kepala instance.
- Dalam modul yang sama dengan deklarasi kelas.

Kedua batasan ini membatasi ruang pencarian instance pada sistem di mana solusi (jika ada) selalu dapat ditemukan. Jika kita mengizinkan instance didefinisikan di modul mana pun, maka kita berpotensi memiliki beberapa instance kelas yang didefinisikan di beberapa modul dan pencarian akan menjadi ambigu.  
Namun, pembatasan ini dapat dinonaktifkan dengan menggunakan -fno-warn-orphansflag tersebut.
`{-# OPTIONS_GHC -fno-warn-orphans #-}`  

Ini memungkinkan Anda untuk mendefinisikan instance yatim piatu di modul saat ini. Namun, perlu diingat bahwa ini akan membuat pencarian instance bergantung pada daftar impor Anda dan dapat mengakibatkan bentrokan dalam basis kode Anda di mana linker akan gagal karena ada beberapa modul yang mendefinisikan kepala instance yang sama.  
Jika digunakan dengan tepat, ini bisa menjadi cara untuk mengatasi fakta bahwa modul hulu mungkin mendefinisikan tipe data yang Anda gunakan, tetapi mereka belum mendefinisikan instance untuk pustaka hilir lain yang juga Anda gunakan. Anda kemudian dapat menulis instance ini untuk basis kode Anda tanpa memodifikasi pustaka hulu mana pun.  

__Anotasi Minimal__  
Dengan adanya implementasi default untuk metode typeclass, mungkin ada beberapa cara untuk mengimplementasikan sebuah typeclass. Misalnya, Eq sepenuhnya didefinisikan dengan menentukan kapan dua nilai sama atau tidak sama dengan menyiratkan pengambilan negasi dari nilai lainnya. Kita dapat mendefinisikan kesamaan dalam hal ketidaksamaan dan sebaliknya.  
```
class Eq a where
  (==), (/=) :: a -> a -> Bool
  x == y = not (x /= y)
  x /= y = not (x == y)
```
Sebelum versi 7.6.1, tidak ada cara untuk menentukan definisi "minimal" yang diperlukan untuk mengimplementasikan sebuah typeclass.  
```
class Eq a where
  (==), (/=) :: a -> a -> Bool
  x == y = not (x /= y)
  x /= y = not (x == y)
  {-# MINIMAL (==) #-}
  {-# MINIMAL (/=) #-}
```
Pragma minimal adalah ekspresi boolean. Misalnya, dengan |sebagai logika OR, salah satu definisi dari fungsi di atas harus didefinisikan. Koma menunjukkan logika ANDdi mana kedua definisi harus didefinisikan.  
```
{-# MINIMAL (==) | (/=) #-} -- Either (==) or (/=)
{-# MINIMAL (==) , (/=) #-} -- Both (==) and (/=)
```
Proses kompilasi -Wmissing-methodsakan memberikan peringatan ketika sebuah instance yang didefinisikan tidak memenuhi kriteria minimal.  

__TypeSynonymInstances__  
Biasanya definisi kelas tipe dibatasi hanya untuk didefinisikan pada tipe yang diperluas sepenuhnya dengan semua pengalihan sinonim tipe dihilangkan. Sinonim tipe memperkenalkan "pengalihan penamaan" yang dapat disertakan dalam pencarian instance untuk memungkinkan Anda menulis instance sinonim untuk beberapa sinonim yang diperluas menjadi tipe konkret.  

Ini cukup sering digunakan dalam Haskell modern.  
```
{-# LANGUAGE TypeSynonymInstances #-}
{-# LANGUAGE FlexibleInstances #-}

type IntList = [Int]

class MyClass a

-- Without type synonym instances, we're forced to manually expand out type
-- synonyms in the typeclass head.
instance MyClass [Int]

-- With it GHC will do this for us automatically. Type synonyms still need to
-- be fully applied.
instance MyClass IntList
```

__Instance Fleksibel__  
Biasanya, kepala dari sebuah instance typeclass hanya boleh berisi konstruktor tipe yang diterapkan pada sejumlah variabel tipe. Tidak boleh ada penestingan konstruktor lain atau variabel non-tipe di dalam kepala. FlexibleInstancesEkstensi ini melonggarkan batasan ini untuk memungkinkan penestingan arbitrer dan penyebutan variabel non-tipe dalam definisi kepala. Ekstensi ini juga secara implisit memungkinkan TypeSynonymInstances.  
```
{-# LANGUAGE FlexibleInstances #-}

class MyClass a

-- Without flexible instances, all instance heads must be type variable. The
-- following would be legal.
instance MyClass (Maybe a)

-- With flexible instances, typeclass heads can be arbitrary nested types. The
-- following would be forbidden without it.
instance MyClass (Maybe Int)
```

__Konteks Fleksibel__  
Sama seperti pada instance, konteks biasanya juga dibatasi untuk seluruhnya terdiri dari batasan di mana sebuah kelas hanya diterapkan pada variabel tipe. FlexibleContextsEkstensi ini menghilangkan batasan tersebut dan memungkinkan semua jenis variabel tipe dan penestingan terjadi di kepala batasan kelas. Namun, masih ada batasan global bahwa semua hierarki kelas tidak boleh mengandung siklus.  
```
{-# LANGUAGE FlexibleContexts #-}

class MyClass a

-- Without flexible contexts, all contexts must be type variable. The
-- following would be legal.
instance (MyClass a) => MyClass (Either a b)

-- With flexible contexts, typeclass contexts can be arbitrary nested types. The
-- following would be forbidden without it.
instance (MyClass (Maybe a)) => MyClass (Either a b)
```

__Instance yang Tumpang Tindih__  
Typeclass biasanya koheren secara global, hanya ada satu instance yang dapat diselesaikan untuk suatu tipe secara tidak ambigu di setiap lokasi pemanggilan dalam program. Namun, ada ekstensi untuk melonggarkan batasan ini dan melakukan pengarahan pencarian instance secara lebih manual.  

Keberadaan beberapa contoh yang tumpang tindih melonggarkan kondisi koherensi (bisa ada beberapa contoh) tetapi memperkenalkan kriteria bahwa hal itu akan mengarah pada contoh yang paling spesifik.  
```
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE OverlappingInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}

class MyClass a b where
  fn :: (a,b)

instance MyClass Int b where
  fn = error "b"

instance MyClass a Int where
  fn = error "a"

instance MyClass Int Int where
  fn = error "c"

example :: (Int, Int)
example = fn
```
Secara historis, mengaktifkan fitur ini di tingkat modul bukanlah ide terbaik, karena umumnya kita mendefinisikan beberapa kelas dalam sebuah modul, dan hanya sebagian kecil yang mungkin tidak koheren. Mulai GHC 7.10, kita sekarang memiliki kemampuan untuk hanya memberi anotasi pada instance dengan pragma OVERLAPPINGinline INCOHERENT.
```
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}

class MyClass a b where
  fn :: (a,b)

instance {-# OVERLAPPING #-} MyClass Int b where
  fn = error "b"

instance {-# OVERLAPPING #-} MyClass a Int where
  fn = error "a"

instance {-# OVERLAPPING #-} MyClass Int Int where
  fn = error "c"

example :: (Int, Int)
example = fn
```

__Instance yang Tidak Koheren__  
Penggunaan instance yang tidak koheren melonggarkan batasan bahwa hanya boleh ada satu instance spesifik; instance tersebut akan dipilih berdasarkan prosedur pencarian yang lebih kompleks yang mencoba mengidentifikasi instance utama berdasarkan informasi yang tergabung dari OVERLAPPINGpragma pada instance dalam pohon pencarian. Kecuali jika seseorang melakukan pemrograman tingkat tipe yang sangat canggih menggunakan batasan kelas, ini biasanya merupakan keputusan desain yang buruk dan pertanda untuk memikirkan kembali hierarki kelas.  
```
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE IncoherentInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}

class MyClass a b where
  fn :: (a,b)

instance MyClass Int b where
  fn = error "a"

instance MyClass a Int where
  fn = error "b"

example :: (Int, Int)
example = fn
```
Contoh dengan INCOHERENTanotasi:
```
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}

class MyClass a b where
  fn :: (a,b)

instance {-# INCOHERENT #-} MyClass a Int where
  fn = error "general"

instance {-# INCOHERENT #-} MyClass Int Int where
  fn = error "specific"

example :: (Int, Int)
example = fn
```

__Kemalasan__  
Haskell adalah bahasa unik yang mengeksplorasi model evaluasi alternatif yang disebut evaluasi tunda (lazy evaluation) . Evaluasi tunda berarti bahwa ekspresi hanya akan dievaluasi ketika dibutuhkan. Bahkan, evaluasi ini dapat ditunda tanpa batas waktu. Pertimbangkan contoh dalam Haskell tentang mendefinisikan daftar tak terbatas:  
```
λ> mkInfinite n = n : mkInfinite n
λ> take 5 $ mkInfinite 4
[4,4,4,4,4]
```
Keuntungan utama dari evaluasi tunda (lazy evaluation) secara umum adalah bahwa algoritma yang beroperasi pada struktur data tak terbatas dan terbatas dapat memiliki tanda tangan tipe yang sama dan dapat disusun tanpa perlu restrukturisasi logika tambahan atau memaksakan komputasi perantara.  

Namun, penting untuk menyadari bahwa ini adalah subjek lain yang telah banyak dibahas. Bahkan, ada diskusi yang sedang berlangsung di dunia Haskell tentang kompromi antara evaluasi malas (lazy evaluation) dan evaluasi ketat (strict evaluation), dan ada argumen yang bernuansa untuk menjadikan salah satu paradigma tersebut sebagai standar.  

Haskell mengambil pendekatan hibrida di mana ia mengizinkan evaluasi ketat bila diperlukan sementara secara default menggunakan kemalasan (lazy evaluation). Tentu saja, kita selalu dapat menemukan contoh di mana evaluasi ketat menunjukkan perilaku yang lebih buruk daripada evaluasi malas (lazy evaluation) dan sebaliknya. Saat ini Haskell dapat bersifat malas (lazy) atau ketat (strict) sesuai keinginan Anda, memberi Anda pilihan sesuai preferensi pemrograman Anda.  

Bahasa pemrograman yang mencoba menggabungkan prinsip malas (lazy) dengan model evaluasi yang ketat sering kali membagi kelas algoritma menjadi dua, yaitu algoritma yang disesuaikan secara manual untuk mengonsumsi struktur tak terbatas dan algoritma yang beroperasi pada struktur terbatas. Dalam bahasa pemrograman yang ketat, pencampuran dan pencocokan antara pemrosesan malas (lazy) dan pemrosesan ketat sering kali memerlukan perwujudan struktur perantara yang besar dalam memori, padahal komposisi semacam itu akan "langsung berfungsi" dalam bahasa pemrograman yang malas.  

Karena Haskell adalah satu-satunya bahasa yang benar-benar mengeksplorasi poin ini dalam ruang desain, pengetahuan tentang evaluasi tunda (lazy evaluation) tidak banyak diserap ke dalam kesadaran kolektif programmer dan seringkali tidak intuitif bagi pemula. Seringkali dibutuhkan waktu untuk sepenuhnya memahami cara kerja evaluasi tunda.  

__Ketegasan__  
Untuk definisi keketatan yang lebih ketat, pertimbangkan bahwa ada beberapa model evaluasi untuk kalkulus lambda:  
- Evaluasi ketat dikatakan jika semua argumen dievaluasi sebelum badan fungsi.
- Evaluasi tidak ketat - Evaluasi bersifat tidak ketat jika argumen tidak harus dievaluasi sebelum masuk ke dalam badan fungsi.

Ide-ide ini memunculkan beberapa model, Haskell sendiri menggunakan model call-by-need 
| Model | Ketegasan | Deskripsi |
| :--- | :--- | :--- |
| Pemanggilan berdasarkan nilai | Ketat | Argumen dievaluasi sebelum fungsi dimulai |
| Panggil berdasarkan nama | Tidak ketat | Argumen yang dilewatkan tidak dievaluasi |
| Sesuai kebutuhan | Tidak ketat | Argumen dilewatkan tanpa dievaluasi, tetapi sebuah ekspresi hanya dievaluasi sekali. |

__Seq dan WHNF__  
Mengenai kemalasan dan evaluasi, kita memiliki istilah untuk seberapa lengkap suatu ekspresi dievaluasi. Suatu istilah dikatakan berada dalam bentuk normal kepala lemah jika konstruktor atau ekspresi lambda terluar tidak dapat direduksi lebih lanjut. Suatu istilah dikatakan berada dalam bentuk normal jika dievaluasi sepenuhnya dan semua sub-ekspresi dan thunk yang terkandung di dalamnya dievaluasi.  
```
-- In Normal Form
42
(2, "foo")
\x -> x + 1

-- Not in Normal Form
1 + 2
(\x -> x + 1) 2
"foo" ++ "bar"
(1 + 1, "foo")

-- In Weak Head Normal Form
(1 + 1, "foo")
\x -> 2 + 2
'f' : ("oo" ++ "bar")

-- Not In Weak Head Normal Form
1 + 1
(\x -> x + 1) 2
"foo" ++ "bar"
```  
Dalam Haskell, evaluasi normal hanya terjadi pada konstruktor terluar dari pernyataan case di Core. Jika kita melakukan pencocokan pola pada sebuah daftar, kita tidak secara implisit memaksakan semua nilai dalam daftar tersebut. Sebuah elemen dalam struktur data hanya dievaluasi hingga konstruktor terluar. Misalnya, untuk mengevaluasi panjang sebuah daftar, kita hanya perlu memeriksa konstruktor Cons terluar tanpa memperhatikan nilai-nilai di dalamnya:  
```
λ: length [undefined, 1]
2

λ: head [undefined, 1]
Prelude.undefined

λ: snd (undefined, 1)
1

λ: fst (undefined, 1)
Prelude.undefined
```
Sebagai contoh, dalam bahasa pemrograman yang malas (lazy language), program berikut akan berhenti meskipun mengandung istilah yang divergen.
```
ignore :: a -> Int
ignore x = 0

loop :: a
loop = loop

main :: IO ()
main = print $ ignore loop
```
Dalam bahasa pemrograman yang ketat seperti OCaml (dengan mengabaikan penangguhan aturannya untuk sementara waktu), program yang sama akan mengalami divergensi.
```
let ignore x = 0;; 
let rec loop a = loop a;;

print_int (ignore (loop ()));
```  

__Thunks__  
Dalam Haskell, thunk dibuat untuk mewakili komputasi yang belum dievaluasi. Evaluasi thunk disebut memaksa thunk. Hasilnya adalah pembaruan , efek yang transparan secara referensial, yang menggantikan representasi memori thunk dengan nilai yang dihitung. Ide dasarnya adalah bahwa thunk hanya diperbarui sekali (meskipun dapat dipaksa secara bersamaan dalam lingkungan multi-threaded) dan nilai hasilnya dibagikan ketika dirujuk kemudian.  

Perintah GHCi :sprintdapat digunakan untuk memeriksa status thunk yang belum dievaluasi di dalam sebuah ekspresi tanpa memaksa evaluasi. Misalnya: 
```
λ: let a = [1..] :: [Integer]
λ: let b = map (+ 1) a

λ: :sprint a
a = _
λ: :sprint b
b = _
λ: a !! 4
5
λ: :sprint a
a = 1 : 2 : 3 : 4 : 5 : _
λ: b !! 10
12
λ: :sprint a
a = 1 : 2 : 3 : 4 : 5 : 6 : 7 : 8 : 9 : 10 : 11 : _
λ: :sprint b
b = _ : _ : _ : _ : _ : _ : _ : _ : _ : _ : 12 : _
```
Saat sebuah thunk sedang dihitung, representasi memorinya diganti dengan bentuk khusus yang dikenal sebagai blackhole , yang menunjukkan bahwa komputasi sedang berlangsung dan memungkinkan terjadinya korsleting ketika sebuah komputasi mungkin bergantung pada dirinya sendiri untuk diselesaikan.  

Fungsi ini seqmemperkenalkan ketergantungan buatan pada evaluasi orde dua suku dengan mensyaratkan bahwa argumen pertama dievaluasi ke WHNF sebelum evaluasi argumen kedua. Implementasi fungsi ini seqmerupakan detail implementasi dari GHC.  
```
seq :: a -> b -> b

⊥ `seq` a = ⊥
a `seq` b = b
```
Sebagai contoh di mana kemalasan dapat merugikan, foldl yang terkenal sering mengalami kebocoran ruang penyimpanan jika digunakan secara sembarangan dan tanpa menerapkan beberapa optimasi kompiler. Varian 'foldl' yang ketat menggunakan seq untuk mengatasi hal ini.
```
foldl :: (a -> b -> a) -> a -> [b] -> a
foldl f z [] = z
foldl f z (x:xs) = foldl f (f z x) xs
```
```
foldl' :: (a -> b -> a) -> a -> [b] -> a
foldl' _ z [] = z
foldl' f z (x:xs) = let z' = f z x in z' `seq` foldl' f z' xs
```
Dalam praktiknya, kombinasi antara penganalisis keketatan dan inliner -O2akan memastikan bahwa varian ketat foldldigunakan setiap kali fungsi tersebut dapat di-inline pada tempat pemanggilan, sehingga penggunaan secara manual foldl'paling sering tidak diperlukan.  

Hal penting yang perlu diperhatikan adalah bahwa GHCi berjalan tanpa optimasi apa pun, sehingga program yang berkinerja buruk di GHCi mungkin tidak memiliki karakteristik kinerja yang sama ketika dikompilasi dengan GHC.  

__BangPatterns__  
Ekstensi ini BangPatternsmemungkinkan sintaks alternatif untuk memaksa argumen fungsi dibungkus dalam `seq`. Operator `bang` pada argumen memaksa evaluasinya ke bentuk normal kepala lemah sebelum melakukan pencocokan pola. Ini dapat digunakan untuk menjaga agar argumen tertentu dievaluasi sepanjang rekursi, alih-alih membuat rantai thunk yang sangat panjang.  
```
{-# LANGUAGE BangPatterns #-}

sum :: Num a => [a] -> a
sum = go 0
  where
    go !acc (x:xs) = go (acc + x) xs
    go  acc []     = acc
```
Ini jika diuraikan menjadi kode yang pada dasarnya setara dengan berikut ini:
```
sum :: Num a => [a] -> a
sum = go 0
  where
    go acc _ | acc `seq` False = undefined
    go acc (x:xs)              = go (acc + x) xs
    go acc []                  = acc
```
Penerapan fungsi pada argumen berurutan cukup umum sehingga memiliki operator khusus.
```
($!) :: (a -> b) -> a -> b
f $! x  = let !vx = x in f vx
```

__StrictData__  
Mulai GHC 8.0, anotasi keketatan dapat diterapkan secara otomatis ke semua definisi dalam sebuah modul. Pada versi sebelumnya, untuk membuat definisi menjadi ketat, perlu menggunakan anotasi sintaksis eksplisit pada lokasi pemanggilan.  

Mengaktifkan StrictData membuat field konstruktor menjadi ketat secara default pada modul mana pun yang mengaktifkan pragma tersebut:  
```
{-# LANGUAGE StrictData #-}

data Employee = Employee
  { name :: T.Text
  , age :: Int
  }
```
Setara dengan:
```
data Employee = Employee
  { name :: !T.Text
  , age :: !Int
  }
```

__Ketat__  
Kata kunci `strict` menyiratkan -XStrictDatadan memperluas anotasi keketatan ke semua argumen fungsi.  
`f x y = x + y`  

Setara dengan deklarasi fungsi berikut dengan pola tanda seru (#) eksplisit:  
`f !x !y = x + y`  

Pada tingkat modul, hal ini secara efektif menjadikan Haskell sebagai bahasa call-by-value dengan beberapa catatan. Semua argumen fungsi sekarang dievaluasi secara eksplisit dan semua data dalam konstruktor di dalam modul ini berada dalam bentuk normal head berdasarkan konstruksi.  

__Deepseq__  
Seringkali, demi alasan performa, kita perlu mengevaluasi struktur data secara mendalam ke bentuk normal tanpa meninggalkan satu pun istilah yang tidak dievaluasi. deepseqPustaka ini melakukan tugas tersebut.  

Typeclass NFData(Normal Form Data) memungkinkan kita untuk mengurutkan semua elemen suatu struktur di seluruh subtipe apa pun yang mengimplementasikan NFData.  
```
class NFData a where
  rnf :: a -> ()
  rnf a = a `seq` ()

deepseq :: NFData a => a -> b -> b
($!!) :: (NFData a) => (a -> b) -> a -> b
```
```
instance NFData Int
instance NFData (a -> b)

instance NFData a => NFData (Maybe a) where
    rnf Nothing  = ()
    rnf (Just x) = rnf x

instance NFData a => NFData [a] where
    rnf [] = ()
    rnf (x:xs) = rnf x `seq` rnf xs
```
```
[1, undefined] `seq` ()
-- ()

[1, undefined] `deepseq` ()
-- Prelude.undefined
```
Untuk memaksa struktur data itu sendiri dievaluasi sepenuhnya, kita menggunakan argumen yang sama di kedua posisi deepseq.
```
force :: NFData a => a -> a
force x = x `deepseq` x
```

__Pola yang Tak Terbantahkan__  
Pola malas (lazy pattern) tidak memerlukan kecocokan pada konstruktor luar, melainkan secara malas memanggil pengakses nilai sesuai kebutuhan. Dengan adanya bottom, kita gagal pada tempat penggunaan, bukan pada kecocokan pola luar.  
```
f :: (a, b) -> Int
f (a,b) = const 1 a

g :: (a, b) -> Int
g ~(a,b) = const 1 a

-- λ: f undefined
-- *** Exception: Prelude.undefined
-- λ: g undefined
-- 1

j :: Maybe t -> t
j ~(Just x) = x

k :: Maybe t -> t
k (Just x) = x

-- λ: j Nothing
-- *** Exception: src/05-laziness/lazy_patterns.hs:15:1-15: Irrefutable pattern failed for pattern (Just x)
--
-- λ: k Nothing
-- *** Exception: src/05-laziness/lazy_patterns.hs:18:1-14: Non-exhaustive patterns in function k
```

__Debat__  
Kemalasan (laziness) adalah keputusan desain yang kontroversial di Haskell. Sulit untuk menulis kode Haskell produksi yang beroperasi dalam memori konstan tanpa wawasan tentang model evaluasi dan runtime. Banyak basis kode industri memiliki kebijakan untuk menandai semua konstruktor sebagai ketat secara default atau mengaktifkan StrictData untuk mencegah kebocoran ruang. Jika Haskell dirancang dari awal, kemungkinan besar tidak akan memilih kemalasan sebagai model default. Implementasi kompiler Haskell di masa mendatang tidak akan memilih titik ini dalam ruang desain jika diberi pilihan untuk melanggar spesifikasi bahasa.  

Ada banyak ketakutan, ketidakpastian, dan keraguan yang tersebar tentang evaluasi malas yang sayangnya mengabaikan gambaran besar dan mengabaikan 30 tahun penelitian tingkat lanjut tentang sistem tipe. Dalam pemrograman industri, banyak perangkat lunak dijual berdasarkan anggapan bahwa perangkat lunak itu cepat, bukan benar , dan evaluasi malas adalah poin pembicaraan yang mudah secara intelektual tentang prioritas yang terbalik ini. Meskipun demikian, persepsi umum bahwa kemalasan itu "jahat" adalah anggapan yang akan terus berlanjut terlepas dari realitas yang mendasarinya karena perangkat lunak pada dasarnya adalah proses sosial.  

__Pendahuluan__  
__Apa yang Harus Dihindari?__  
Haskell, sebagai bahasa pemrograman berusia 30 tahun, telah menyaksikan beberapa revolusi dalam cara kita menyusun dan membuat program fungsional. Namun, sebagai hasilnya, beberapa bagian dari Prelude masih mencerminkan pemikiran lama yang tidak dapat dihilangkan tanpa merusak bagian-bagian penting dari ekosistemnya.  

Saat ini, sebenarnya hanya ada dalam cerita rakyat bagian mana yang harus digunakan dan bagian mana yang tidak, meskipun ini adalah topik yang hampir tidak disebutkan oleh semua buku pengantar dan malah banyak menggunakan Prelude demi kesederhanaan.  
Berikut adalah versi singkat dari saran pada Pendahuluan:  
- Hindari String
- Gunakan fmapsebagai pengganti map.
- Gunakan Foldable dan Traversable sebagai pengganti Control.Monad dan Data.List versi traversal.
- Hindari fungsi parsial seperti headdan readatau gunakan varian lengkapnya.
- Hindari pengecualian, gunakan ExceptT atau Either sebagai gantinya.
- Hindari fungsi buta boolean.

Instansi Foldable untuk tipe list sering kali bertentangan dengan versi monomorfik di Prelude yang dibiarkan karena alasan historis. Jadi, seringkali diinginkan untuk secara eksplisit menyembunyikan fungsi-fungsi ini dari impor implisit dan memaksa penggunaan Foldable dan Traversable sebagai gantinya.  

Tentu saja, seringkali seseorang hanya ingin menggunakan Prelude secara eksplisit dan dapat mengimpornya secara eksplisit dengan kualifikasi tertentu serta menggunakan bagian-bagiannya sesuai keinginan tanpa mengimpor seluruh namespace secara implisit.  
`import qualified Prelude as P`  

__Apa yang Seharusnya Ada di Pendahuluan__  
Untuk menyelesaikan pekerjaan pada proyek-proyek industri, Anda mungkin memerlukan pustaka-pustaka berikut:  
- text
- containers
- unordered-containers
- mtl
- transformers
- vector
- filepath
- directory
- process
- bytestring
- optparse-applicative
- unix
- aeson

__Pendahuluan Kustom__  
Prelude bawaan dapat dinonaktifkan sepenuhnya dengan mengubah -XNoImplicitPreludeflag yang memungkinkan kita untuk mengganti impor bawaan sepenuhnya dengan prelude kustom. Banyak proyek industri akan membuat modul sendiri Prologue.hsyang menggantikan prelude lama.  
`{-# LANGUAGE NoImplicitPrelude #-}`  

Sebagai contoh, jika kita ingin membuat pendahuluan proyek kustom, kita dapat membuat modul Prolog dan memasukkan namespace yang relevan ke basedalam daftar ekspor kustom kita. Menggunakan fitur ekspor ulang modul memungkinkan kita untuk membuat Exportsnamespace yang berisi simbol-simbol Pendahuluan kita. Setiap modul selanjutnya dalam proyek kita kemudian akan memiliki import Prologueimpor pertama.  
```
module Prologue (
  module Exports,
) where

import Data.Int as Exports
import Data.Tuple as Exports
import Data.Maybe as Exports
import Data.String as Exports
import Data.Foldable as Exports
import Data.Traversable as Exports

import Control.Monad.Trans.Except
  as Exports
  (ExceptT(ExceptT), Except, except, runExcept, runExceptT,
   mapExcept, mapExceptT, withExcept, withExceptT)
```  

__Pendahuluan__  
Ada banyak pendekatan untuk membuat prelude kustom. Pendekatan yang paling banyak digunakan semuanya tersedia di Hackage.  
- base-prelude
- rio
- protokol
- relude
- fondasi
- rebase
- classy-prelude
- pendahuluan dasar  

Berbagai pendahuluan mengambil pendekatan yang berbeda dalam mendefinisikan seperti apa seharusnya pustaka standar Haskell. Beberapa dapat berinteraksi dengan kode yang sudah ada, sementara yang lain memerlukan pendekatan "menyeluruh" yang menciptakan ekosistem di sekitarnya. Beberapa proyek lebih merupakan upaya komunitas, sementara yang lain dikembangkan oleh perusahaan konsultan atau pengguna industri yang ingin menstandarisasi kode komersial mereka.  

Dalam Haskell modern, terdapat banyak perspektif berbeda mengenai desain Prelude dan sejauh mana ide-ide yang lebih canggih harus digunakan. Mana yang tepat untuk Anda adalah masalah preferensi pribadi dan batasan di perusahaan Anda.  

__Protolude__  
Protolude adalah Prelude minimalis yang menyediakan banyak pengaturan default yang masuk akal untuk menulis Haskell modern dan kompatibel dengan kode yang sudah ada.  
```
{-# LANGUAGE NoImplicitPrelude #-}

import Protolude
```
Protolude adalah salah satu prelude yang lebih konservatif dan dikembangkan oleh penulis dokumen ini.  
Lihat:  

- Protolude Hackage
- Protolude Github

__Fungsi Parsial__  
Fungsi parsial adalah fungsi yang tidak berakhir dan menghasilkan nilai untuk semua input yang diberikan. Sebaliknya, fungsi total berakhir dan selalu terdefinisi untuk semua input. Seperti yang disebutkan sebelumnya, bagian-bagian historis tertentu dari Prelude penuh dengan fungsi parsial.  

Perbedaan antara fungsi parsial dan fungsi total adalah bahwa kompiler tidak dapat menalar tentang keamanan runtime fungsi parsial hanya dari informasi yang ditentukan dalam bahasa tersebut, dan dengan demikian bukti keamanannya diserahkan kepada pengguna untuk menjaminnya. Fungsi parsial aman digunakan jika pengguna dapat menjamin bahwa input yang tidak valid tidak dapat terjadi, tetapi seperti properti yang tidak diperiksa lainnya, keamanan atau ketidakamanannya akan bergantung pada ketelitian programmer. Hal ini sangat bertentangan dengan filosofi keseluruhan Haskell dan karena itu penggunaannya tidak dianjurkan jika tidak diperlukan.  

```
head :: [a] -> a
read :: Read a => String -> a
(!!) :: [a] -> Int -> a
```
Daftar fungsi parsial dalam prelude default:  

__Sebagian untuk semua masukan__  
- error
- undefined
- fail– UntukMonad IO

__Sebagian untuk daftar kosong__  
- head
- init
- tail
- last
- foldr1
- foldl1
- cycle
- maximum
- inimum

__Sebagian untuk Tidak Ada__  
- fromJust
  
__Sebagian untuk daftar string yang tidak valid__
- read
  
__Sebagian untuk daftar tak terbatas__ 
- sum
- product
- reverse

__Sebagian untuk bilangan negatif atau tak terbatas__  
- (!)
- (!!)
- toEnum
- genericIndex

__Mengganti Parsialitas__  
Prelude memiliki varian lengkap dari fungsi parsial historis (misalnya  Text.Read.readMaybe) dalam beberapa kasus, tetapi seringkali ini ditemukan dalam berbagai prelude pengganti.  

Versi lengkap yang disediakan terbagi dalam tiga kategori:  
- May- Mengembalikan Nothing ketika fungsi tidak didefinisikan untuk input.
- Def- memberikan nilai default ketika fungsi tidak didefinisikan untuk input
- Note- Panggil errordengan pesan kesalahan khusus ketika fungsi tidak didefinisikan untuk input. Ini tidak aman, tetapi sedikit lebih mudah untuk di-debug!
```
-- Total
headMay :: [a] -> Maybe a
readMay :: Read a => String -> Maybe a
atMay :: [a] -> Int -> Maybe a

-- Total
headDef :: a -> [a] -> a
readDef :: Read a => a -> String -> a
atDef   :: a -> [a] -> Int -> a

-- Partial
headNote :: String -> [a] -> a
readNote :: Read a => String -> String -> a
atNote   :: String -> [a] -> Int -> a
```

__Buta Boolean__  
Boolean blindness adalah masalah umum yang ditemukan di banyak bahasa pemrograman. Perhatikan dua definisi berikut yang menguraikan nilai Maybe menjadi boolean. Apakah ada yang salah dengan definisi di bawah ini dan mengapa hal ini tidak terdeteksi dalam sistem tipe?  
```
data Bool = True | False

isNotJust :: Maybe a -> Bool
isNotJust (Just x) = True -- ???
isNotJust Nothing = False

isJust :: Maybe a -> Bool
isJust (Just x) = True
isJust Nothing  = False
```  
Masalah dengan Booltipe data ini adalah bahwa pada tingkat tipe data sebenarnya tidak ada perbedaan antara True dan False. Sebuah proposisi yang mengambil nilai Boolean akan mengambil informasi apa pun yang diberikan dan menghancurkannya. Untuk memahami perilakunya, kita harus menelusuri asal usul proposisi yang memberikan jawaban Boolean tersebut, dan ini menimbulkan banyak kemungkinan salah tafsir. Dalam kasus terburuk, satu-satunya cara untuk memahami penggunaan fungsi yang aman dan tidak aman adalah dengan mempercayai bahwa nama leksikal predikat mencerminkan asal usulnya!  

Sebagai contoh, menguji suatu proposisi terhadap nilai Boolean yang mewakili apakah cabang tersebut dapat melakukan komputasi dengan aman jika terdapat nilai null dapat menyebabkan pertukaran yang tidak disengaja. Pertimbangkan bahwa dalam bahasa seperti C atau Python, pengujian apakah suatu nilai adalah null tidak dapat dibedakan oleh bahasa tersebut dari pengujian apakah nilai tersebut bukan null . Manakah dari program-program ini yang mengkodekan penggunaan yang aman dan manakah yang menyebabkan kesalahan segmentasi (segfault)?  
```
# This one?
if p(x):
    # use x
elif not p(x):
    # don't use x

# Or this one?
if p(x):
    # don't use x
elif not p(x):
    # use x
```  
Dari pengamatan, kita tidak bisa mengetahui tanpa mengetahui bagaimana p didefinisikan, kompiler juga tidak dapat membedakan keduanya, dan dengan demikian bahasa pemrograman tidak akan menyelamatkan kita jika kita secara tidak sengaja mencampuradukkan keduanya. Alih-alih membuat keadaan yang tidak valid tidak dapat direpresentasikan, kita malah membuat keadaan yang tidak valid tidak dapat dibedakan dari keadaan yang valid!  

Praktik yang lebih disarankan adalah mencocokkan berdasarkan istilah yang secara eksplisit membuktikan proposisi tersebut sebagai sebuah tipe (seringkali dalam tipe penjumlahan) dan tidak akan lolos pemeriksaan tipe jika tidak demikian.  
```
case x of
  Just a  -> use x
  Nothing -> don't use x

-- not ideal
case p x of
  True  -> use x
  False -> don't use x

-- not ideal
if p x
  then use x
  else don't use x
```
Namun, perlu diakui bahwa banyak bahasa pemrograman populer sama sekali tidak memiliki konsep tipe penjumlahan (yang menurut saya merupakan sumber banyak masalah) dan hanya memiliki tipe perkalian, sehingga penalaran semacam ini terkadang tidak memiliki padanan langsung bagi mereka yang tidak terbiasa dengan bahasa-bahasa keluarga ML.  

Dalam Haskell, Prelude menyediakan fungsi-fungsi seperti isJustdan fromJustyang keduanya dapat digunakan untuk menggagalkan penalaran semacam ini dan memudahkan munculnya bug, sehingga seringkali harus dihindari.  

__Dapat dilipat / Dapat digeser__  
Jika Anda berasal dari latar belakang imperatif, melatih diri untuk berpikir tentang iterasi atas daftar dalam hal pemetaan, pelipatan, dan pemindaian dapat menjadi tantangan.  
```
Prelude.foldl :: (a -> b -> a) -> a -> [b] -> a
Prelude.foldr :: (a -> b -> b) -> b -> [a] -> b

-- pseudocode
foldr f z [a...] = f a (f b ( ... (f y z) ... ))
foldl f z [a...] = f ... (f (f z a) b) ... y
```
Sebagai contoh konkret, perhatikan barisan aritmatika sederhana pada operator biner (+):
```
-- foldr (+) 1 [2..]
(2 + (3 + (4 + (5 + ...))))
-- foldl (+) 1 [2..]
((((1 + 2) + 3) + 4) + ...)
```
Foldable dan Traversable adalah antarmuka umum untuk semua penelusuran dan pelipatan struktur data apa pun yang diparameterisasi berdasarkan tipe elemennya (List, Map, Set, Maybe, …). Kedua kelas ini digunakan di mana-mana dalam Haskell modern dan sangat penting.  
```
class Foldable t where
  fold    :: Monoid m => t m -> m
  foldMap :: Monoid m => (a -> m) -> t a -> m
  foldr   :: (a -> b -> b) -> b -> t a -> b
  foldr'  :: (a -> b -> b) -> b -> t a -> b
  foldl   :: (b -> a -> b) -> b -> t a -> b
  foldl'  :: (b -> a -> b) -> b -> t a -> b
  foldr1  :: (a -> a -> a) -> t a -> a
  foldl1  :: (a -> a -> a) -> t a -> a
  toList  :: t a -> [a]
  null    :: t a -> Bool
  length  :: t a -> Int
  elem    :: Eq a => a -> t a -> Bool
  maximum :: Ord a => t a -> a
  minimum :: Ord a => t a -> a
  sum     :: Num a => t a -> a
  product :: Num a => t a -> a
```
Instance yang dapat dilipat memungkinkan kita untuk menerapkan fungsi pada tipe data nilai monoidal yang meruntuhkan struktur menggunakan beberapa logika di atasnya mappend.  
Instance yang dapat dilalui memungkinkan kita untuk menerapkan fungsi pada tipe data yang menelusuri struktur dari kiri ke kanan dalam konteks aplikatif.  
```
class (Functor f, Foldable f) => Traversable f where
  traverse :: Applicative g => (a -> g b) -> f a -> g (f b)

class Foldable f where
  foldMap :: Monoid m => (a -> m) -> f a -> m
```
Fungsi ini foldMapsangat umum dan secara tidak intuitif banyak lipatan daftar monomorfik dapat dituliskan dalam bentuk fungsi polimorfik tunggal ini.  
foldMap mengambil sebuah fungsi nilai ke suatu kuantitas monoidal, sebuah funktor atas nilai-nilai tersebut, dan mereduksi funktor tersebut menjadi monoid. Misalnya, untuk monoid Sum yang trivial:  
```
λ: foldMap Sum [1..10]
Sum {getSum = 55}
```  
Sebagai contoh, jika kita ingin memetakan daftar beberapa tipe elemen abstrak ke dalam tabel hash elemen berdasarkan pencocokan pola, kita dapat menggunakannya.  
```
import Data.Foldable
import qualified Data.Map as Map

data Elt
  = Elt Int Double
  | Nil

foo :: [Elt] -> Map.Map Int Double
foo = foldMap go
  where
    go (Elt x y) = Map.singleton x y
    go Nil = Map.empty
```
Kelas Foldable lengkap (dengan semua implementasi default) berisi berbagai fungsi turunan yang dapat ditulis dalam bentuk foldMapdan Endo.  
```
newtype Endo a = Endo {appEndo :: a -> a}

instance Monoid (Endo a) where
  mempty = Endo id
  Endo f `mappend` Endo g = Endo (f . g)
```
Misalnya:
```
foldr :: (a -> b -> b) -> b -> t a -> b
foldr f z t = appEndo (foldMap (Endo . f) t) z
```
Sebagian besar operasi pada daftar dapat digeneralisasikan dalam bentuk kombinasi Foldable dan Traversable untuk mendapatkan fungsi yang lebih umum yang bekerja pada semua struktur data yang mengimplementasikan Foldable.  
```
Data.Foldable.elem    :: (Eq a, Foldable t) => a -> t a -> Bool
Data.Foldable.sum     :: (Num a, Foldable t) => t a -> a
Data.Foldable.minimum :: (Ord a, Foldable t) => t a -> a
Data.Traversable.mapM :: (Monad m, Traversable t) => (a -> m b) -> t a -> m (t b)
```
Sayangnya, karena alasan historis, nama-nama yang diekspor oleh Foldable sering kali bertentangan dengan nama-nama yang didefinisikan dalam Prelude. Sebaiknya impor nama-nama tersebut dengan kualifikasi atau nonaktifkan saja Prelude. Operasi-operasi dalam kelas Foldable semuanya dikhususkan untuk hal yang sama dan berperilaku sama seperti operasi-operasi dalam Prelude untuk tipe List.  
```
import Control.Applicative
import Control.Monad.Identity (runIdentity)
import Data.Foldable
import Data.Monoid
import Data.Traversable
import Prelude hiding (foldr, mapM_)

-- Rose Tree
data Tree a = Node a [Tree a] deriving (Show)

instance Functor Tree where
  fmap f (Node x ts) = Node (f x) (fmap (fmap f) ts)

instance Traversable Tree where
  traverse f (Node x ts) = Node <$> f x <*> traverse (traverse f) ts

instance Foldable Tree where
  foldMap f (Node x ts) = f x `mappend` foldMap (foldMap f) ts

tree :: Tree Integer
tree = Node 1 [Node 1 [], Node 2 [], Node 3 []]

example1 :: IO ()
example1 = mapM_ print tree

example2 :: Integer
example2 = foldr (+) 0 tree

example3 :: Maybe (Tree Integer)
example3 = traverse (\x -> if x > 2 then Just x else Nothing) tree

example4 :: Tree Integer
example4 = runIdentity $ traverse (\x -> pure (x + 1)) tree
```
Contoh-contoh yang telah kita definisikan di atas juga dapat secara otomatis dihasilkan oleh GHC menggunakan beberapa ekstensi bahasa. Contoh-contoh otomatis tersebut identik dengan versi yang ditulis tangan di atas.
```
{-# LANGUAGE DeriveFunctor #-}
{-# LANGUAGE DeriveFoldable #-}
{-# LANGUAGE DeriveTraversable #-}

data Tree a = Node a [Tree a]
  deriving (Show, Functor, Foldable, Traversable)
```

__String__  
Situasi string di Haskell sangat menyedihkan. Tipe String default didefinisikan sebagai linked list dari pointer ke karakter, yang merupakan cara yang sangat patologis dan tidak efisien untuk merepresentasikan data tekstual. Sayangnya, karena alasan historis, sebagian besar GHC dan Base bergantung pada String.  

Masalah String pada dasarnya terkait dengan fakta bahwa GHC Prelude bawaan menyediakan serangkaian nilai default yang bermasalah dan sulit diubah karena GHC dan seluruh ekosistemnya secara historis bergantung padanya. Namun, ada pustaka string berkinerja tinggi yang dapat menggantikan Stringtipe yang bermasalah tersebut, dan kita akan membahas beberapa cara untuk bekerja dengan pengganti yang berkinerja tinggi dan efisien dalam penggunaan memori.  

__String__  
Tipe string default Haskell diimplementasikan sebagai daftar berantai karakter yang sederhana, ini sangat buruk untuk sebagian besar keperluan tetapi tidak ada yang tahu bagaimana memperbaikinya tanpa menulis ulang sebagian besar kode yang ada, dan tidak ada yang mau meluangkan waktu untuk memperbaikinya. Jadi, itu tetap rusak, kemungkinan selamanya.  
`type String = [Char]`  

Namun, jangan khawatir karena ada dua pustaka pengganti untuk memproses data tekstual: textdan bytestring.  
- text- Digunakan untuk menangani data Unicode.
- bytestring- Digunakan untuk menangani data ASCII yang perlu dipertukarkan dengan kode C atau protokol jaringan.  

Untuk masing-masingnya, terdapat dua varian untuk teks dan string byte.  
- lazy - Objek teks lazy dikodekan sebagai daftar lazy dari potongan byte yang ketat.
- strict - Vektor byte dikodekan sebagai array byte atau titik kode Word8 yang ketat.
  
Menghasilkan hasil perkalian Kartesius dari empat tipe string umum:  
| Varian | Modul |
| :--- | :--- |
| teks ketat | `Data.Text` |
| teks malas | `Data.Text.Lazy` |
| string byte ketat | `Data.ByteString` |
| lazy bytestring | `Data.ByteString.Lazy` |

__Konversi String__  
Konversi antar tipe string dilakukan dengan beberapa fungsi di seluruh pustaka bytestring dan text. Pemetaan antara text dan bytestring pada dasarnya bersifat lossy (mengalami kehilangan data), sehingga ada beberapa kebebasan dalam memilih pengkodean. Untuk mempermudah, kita hanya akan mempertimbangkan utf-8.  
| | `Data.Teks` | `Data.Teks.Malas` | `Data.ByteString` | `Data.ByteString.Lazy` |
| :--- | :---: | :---: | :---: | :---: |
| `Data.Teks` | `id` | `dariStrict` | `encodeUtf8` | `encodeUtf8` |
| `Data.Teks.Malas` | `toStrict` | `id` | `encodeUtf8` | `encodeUtf8` |
| `Data.ByteString` | `decodeUtf8` | `decodeUtf8` | `id` | `dariStrict` |
| `Data.ByteString.Lazy` | `decodeUtf8` | `decodeUtf8` | `toStrict` | `id` |  

Berhati-hatilah dengan fungsi-fungsi ( decodeUtf8, decodeUtf16LE, dll.) karena fungsi-fungsi tersebut bersifat parsial dan akan menimbulkan kesalahan jika larik byte yang diberikan tidak berisi titik kode Unicode. Sebagai gantinya, gunakan salah satu fungsi berikut yang memungkinkan Anda untuk menangani kasus kesalahan secara eksplisit:  
```
decodeUtf8' :: ByteString -> Either UnicodeException Text
decodeUtf8With :: OnDecodeError -> ByteString -> Text
```

__OverloadedStrings__  
Dengan -XOverloadedStringsekstensi ini, literal string dapat di-overload tanpa perlu pengemasan eksplisit dan dapat ditulis sebagai literal string dalam kode sumber Haskell dan di-overload melalui typeclass IsString. Terkadang hal ini diinginkan.  
```
class IsString a where
  fromString :: String -> a
```
Misalnya:  
```
λ: :type "foo"
"foo" :: [Char]

λ: :set -XOverloadedStrings

λ: :type "foo"
"foo" :: IsString a => a
```
Kita juga dapat menurunkan IsString untuk newtype menggunakan GeneralizedNewtypeDeriving, meskipun sebagian besar keamanan newtype akan hilang jika digunakan secara bergantian dengan string lain.
```
newtype Cat = Cat Text
  deriving (IsString)

fluffy :: Cat
fluffy = "Fluffy"
```

__Konvensi Impor__  
Karena terdapat banyak modul yang menyediakan tipe data string, dan modul-modul ini digunakan secara luas, beberapa konvensi sering diadopsi untuk mengimpor modul-modul ini sebagai nama-nama berkualifikasi spesifik yang telah disepakati. Dalam banyak proyek Haskell, Anda akan melihat konvensi sosial berikut yang digunakan untuk membedakan tipe teks.  

Untuk tipe data:
```
import qualified Data.Text as T
import qualified Data.Text.Lazy as TL
import qualified Data.ByteString as BS
import qualified Data.ByteString.Lazy as BL
import qualified Data.ByteString.Char8 as C
import qualified Data.ByteString.Lazy.Char8 as CL
```
Untuk operasi I/O:
```
import qualified Data.Text.IO as TIO
import qualified Data.Text.Lazy.IO as TLIO
```
Untuk operasi pengkodean:
```
import qualified Data.Text.Encoding as TE
import qualified Data.Text.Lazy.Encoding as TLE
```
Selain itu, banyak pustaka dan pendahuluan alternatif akan mendefinisikan sinonim tipe berikut:
```
type LText = TL.Text
type LByteString = BL.ByteString
```

__Teks__  
Tipe datanya Text adalah gumpalan karakter Unicode yang dipadatkan.  
```
pack :: String -> Text
unpack :: Text -> String
{-# LANGUAGE OverloadedStrings #-}

import qualified Data.Text as T

-- From pack
myTStr1 :: T.Text
myTStr1 = T.pack ("foo" :: String)

-- From overloaded string literal.
myTStr2 :: T.Text
myTStr2 = "bar"
```
Lihat: Teks  

__Text.Builder__  
```
toLazyText :: Builder -> Data.Text.Lazy.Internal.Text
fromLazyText :: Data.Text.Lazy.Internal.Text -> Builder
```
Text.Builder memungkinkan konstruksi monoidal yang efisien dari tipe Text yang bersifat lazy tanpa harus melalui bentuk-bentuk yang tidak efisien seperti tipe String atau List sebagai perantara.
```
{-# LANGUAGE OverloadedStrings #-}

import Data.Monoid (mconcat, (<>))

import Data.Text.Lazy.Builder (Builder, toLazyText)
import Data.Text.Lazy.Builder.Int (decimal)
import qualified Data.Text.Lazy.IO as L

beer :: Int -> Builder
beer n = decimal n <> " bottles of beer on the wall.\n"

wall :: Builder
wall = mconcat $ fmap beer [1..1000]

main :: IO ()
main = L.putStrLn $ toLazyText wall
```
__ByteString__  
ByteStrings adalah array karakter yang tidak dikemas dengan evaluasi ketat atau tunda.
```
pack :: String -> ByteString
unpack :: ByteString -> String
{-# LANGUAGE OverloadedStrings #-}

import qualified Data.ByteString as S
import qualified Data.ByteString.Char8 as S8

-- From pack
bstr1 :: S.ByteString
bstr1 = S.pack [102, 111, 111] -- ascii encoding of foo as [Word8]

-- From overloaded string literal.
bstr2 :: S.ByteString
bstr2 = "bar"
```

__Printf__  
Haskell juga memiliki fungsi variadik printfseperti pada bahasa C.  
```
import Data.Text
import Text.Printf

a :: Int
a = 3

b :: Double
b = 3.14159

c :: String
c = "haskell"

example :: String
example = printf "(%i, %f, %s)" a b c
-- "(3, 3.14159, haskell)"
```

__Daftar yang Kelebihan Beban__  
Pustaka struktur data umumnya mengekspos toListfungsi fromListuntuk membangun berbagai struktur dari daftar. Mulai GHC 7.8, kita sekarang memiliki kemampuan untuk melakukan overloading sintaks daftar dalam bahasa permukaan dengan typeclass IsList.
```
class IsList l where
  type Item l
  fromList  :: [Item l] -> l
  fromListN :: Int -> [Item l] -> l
  toList    :: l -> [Item l]

instance IsList [a] where
  type Item [a] = a
  fromList = id
  toList   = id
```
```
λ: :seti -XOverloadedLists
λ: :type [1,2,3]
[1,2,3] :: (Num (GHC.Exts.Item l), GHC.Exts.IsList l) => l
```
Sebagai contoh, kita dapat menulis instance daftar yang kelebihan beban (overloaded list) untuk tabel hash yang cukup mengonversi ke tabel hash menggunakan fromList. Beberapa pustaka matematika yang menggunakan struktur mirip vektor akan menggunakan daftar yang kelebihan beban dengan cara ini.
```
{-# LANGUAGE OverloadedLists #-}
{-# LANGUAGE TypeFamilies #-}

import qualified Data.Map as Map
import GHC.Exts (IsList (..))

instance (Ord k) => IsList (Map.Map k v) where
  type Item (Map.Map k v) = (k, v)
  fromList = Map.fromList
  toList = Map.toList

example1 :: Map.Map String Int
example1 = [("a", 1), ("b", 2)]
```

__Regex__  
regex-tdfaMengimplementasikan ekspresi reguler diperluas POSIX. Ekspresi ini dapat beroperasi pada semua tipe string utama dan dengan OverloadedStrings diaktifkan memungkinkan Anda untuk menulis ekspresi regex yang bertipe baik sebagai string.  
```
{-# LANGUAGE OverloadedStrings #-}

import Data.Text
import Text.Regex.TDFA

-- | Verify url address
url :: Text -> Bool
url input = input =~ urlRegex
  where
    urlRegex :: Text
    urlRegex = "https?:\\/\\/(www\\.)?[-a-zA-Z0-9@:%._\\+~#=]{1,256}\\.[a-zA-Z0-9()]{1,6}\\b([-a-zA-Z0-9()@:%_\\+.~#?&//=]*)"

-- | Verify email address
email :: Text -> Bool
email input = input =~ emailRegex
  where
    emailRegex :: Text
    emailRegex = "[a-zA-Z0-9+._-]+@[a-zA-Z-]+\\.[a-z]+"
```

__Teks yang Di-escape__  
Haskell menggunakan kode escape satu karakter ala C.  
| Escape | Unicode | Karakter |
| :--- | :--- | :--- |
| `\n` | `U+000A` | baris baru |
| `\0` | `U+0000` | karakter kosong |
| `\&` | t/a | string kosong |
| `\'` | `U+0027` | tanda kutip tunggal |
| `\\` | `U+005C` | garis miring terbalik |
| `\a` | `U+0007` | peringatan |
| `\b` | `U+0008` | backspace |
| `\f` | `U+000C` | umpan formulir |
| `\r` | `U+000D` | baris baru |
| `\t` | `U+0009` | tab horizontal |
| `\v` | `U+000B` | tab vertikal |
| `\"` | `U+0022` | tanda kutip ganda |

__Pemisahan String__  
Paket split menyediakan berbagai fungsi yang sebelumnya tidak ada untuk memisahkan tipe data list dan string.  
```
import Data.List.Split

example1 :: [String]
example1 = splitOn "." "foo.bar.baz"
-- ["foo","bar","baz"]

example2 :: [String]
example2 = chunksOf 10 "To be or not to be that is the question."
-- ["To be or n","ot to be t","hat is the"," question."]
```

__Aplikasi__  
Seperti monad, aplikatif adalah struktur abstrak untuk kelas komputasi yang luas yang berada di antara funktor dan monad dalam hal generalitas.
```
pure :: Applicative f => a -> f a
(<$>) :: Functor f => (a -> b) -> f a -> f b
(<*>) :: f (a -> b) -> f a -> f b
```
Berdasarkan GHC 7.6, Aplikatif didefinisikan sebagai:
```
class Functor f => Applicative f where
  pure :: a -> f a
  (<*>) :: f (a -> b) -> f a -> f b

(<$>) :: Functor f => (a -> b) -> f a -> f b
(<$>) = fmap
```
Dengan hukum-hukum berikut:
```
pure id <*> v = v
pure f <*> pure x = pure (f x)
u <*> pure y = pure ($ y) <*> u
u <*> (v <*> w) = pure (.) <*> u <*> v <*> w
```
Sebagai contoh, perhatikan kasus untuk Maybe:
```
instance Applicative Maybe where
  pure              = Just
  Nothing <*> _     = Nothing
  _ <*> Nothing     = Nothing
  Just f <*> Just x = Just (f x)
```
Sebagai aturan umum, kapan pun kita akan menggunakan m >>= return . fsesuatu, kemungkinan besar yang kita inginkan adalah sebuah functor aplikatif, dan bukan monad.
```
import Control.Applicative ((<$>), (<*>))
import Network.HTTP

example1 :: Maybe Integer
example1 = (+) <$> m1 <*> m2
  where
    m1 = Just 3
    m2 = Nothing

-- Nothing

example2 :: [(Int, Int, Int)]
example2 = (,,) <$> m1 <*> m2 <*> m3
  where
    m1 = [1, 2]
    m2 = [10, 20]
    m3 = [100, 200]

-- [(1,10,100),(1,10,200),(1,20,100),(1,20,200),(2,10,100),(2,10,200),(2,20,100),(2,20,200)]

example3 :: IO String
example3 = (++) <$> fetch1 <*> fetch2
  where
    fetch1 = simpleHTTP (getRequest "http://www.python.org/") >>= getResponseBody
    fetch2 = simpleHTTP (getRequest "http://www.haskell.org/") >>= getResponseBody
```
Pola ini f <$> a <*> b ...muncul begitu sering sehingga ada keluarga fungsi untuk mengangkat aplikatif dengan jumlah argumen tetap. Pola ini juga sering muncul dengan monad ( liftM, liftM2, liftM3).
```
liftA :: Applicative f => (a -> b) -> f a -> f b
liftA f a = pure f <*> a

liftA2 :: Applicative f => (a -> b -> c) -> f a -> f b -> f c
liftA2 f a b = f <$> a <*> b

liftA3 :: Applicative f => (a -> b -> c -> d) -> f a -> f b -> f c -> f d
liftA3 f a b c = f <$> a <*> b <*> c
```
Operator applicative juga memiliki fungsi *>yang <*mengurutkan tindakan applicative sambil mengabaikan nilai salah satu argumen. Operator *>mengabaikan argumen kiri sedangkan <*mengabaikan argumen kanan. Misalnya, dalam pustaka kombinator parser monadik, operator *>akan mengurai dengan argumen parser pertama tetapi mengembalikan argumen kedua.  
Fungsi aplikatif digeneralisasikan oleh dan <$>untuk monad.<*>liftMap
```
import Control.Monad
import Control.Applicative

data C a b = C a b

mnd :: Monad m => m a -> m b -> m (C a b)
mnd a b = C `liftM` a `ap` b

apl :: Applicative f => f a -> f b -> f (C a b)
apl a b = C <$> a <*> b
```
Lihat: Pemrograman Aplikasi dengan Efek  

__Alternatif__  
Alternative adalah perluasan dari kelas Applicative dengan elemen nol dan operasi biner asosiatif yang menghormati nilai nol.  
```
class Applicative f => Alternative f where
  -- | The identity of '<|>'
  empty :: f a
  -- | An associative binary operation
  (<|>) :: f a -> f a -> f a
  -- | One or more.
  some :: f a -> f [a]
  -- | Zero or more.
  many :: f a -> f [a]

optional :: Alternative f => f a -> f (Maybe a)

when :: (Alternative f) => Bool -> f () -> f ()
when p s = if p then s else return ()

guard :: (Alternative f) => Bool -> f ()
guard True  = pure ()
guard False = mzero
instance Alternative Maybe where
    empty = Nothing
    Nothing <|> r = r
    l       <|> _ = l

instance Alternative [] where
    empty = []
    (<|>) = (++)
λ: foldl1 (<|>) [Nothing, Just 5, Just 3]
Just 5
```
Kasus-kasus ini sering muncul dalam parser di mana operator alternatif dapat memodelkan cabang parse alternatif.  

__Panah__  
Kategori adalah struktur aljabar yang mencakup gagasan identitas dan operasi komposisi yang asosiatif dan mempertahankan identitas. Dalam praktiknya, panah jarang digunakan dalam Haskell modern dan sering dianggap sebagai indikasi kode yang buruk.  
```
class Category cat where
  id :: cat a a
  (.) :: cat b c -> cat a b -> cat a c
instance Category (->) where
  id = Prelude.id
  (.) = (Prelude..)
(<<<) :: Category cat => cat b c -> cat a b -> cat a c
(<<<) = (.)

(>>>) :: Category cat => cat a b -> cat b c -> cat a c
f >>> g = g . f
```
Panah merupakan perluasan kategori dengan konsep produk.
```
class Category a => Arrow a where
  arr :: (b -> c) -> a b c
  first :: a b c -> a (b,d) (c,d)
  second :: a b c -> a (d,b) (d,c)
  (***) :: a b c -> a b' c' -> a (b,b') (c,c')
  (&&&) :: a b c -> a b c' -> a b (c,c')
```
Contoh kanonik adalah untuk fungsi.
```
instance Arrow (->) where
  arr f = f
  first f = f *** id
  second f = id *** f
  (***) f g ~(x,y) = (f x, g y)
```
Dalam bentuk ini, fungsi dengan banyak argumen dapat diintegrasikan menggunakan kombinator panah dalam bentuk yang jauh lebih mudah dipahami. Misalnya, fungsi histogram memiliki satu baris kode yang bagus.
```
import Data.List (group, sort)

histogram :: Ord a => [a] -> [(a, Int)]
histogram = map (head &&& length) . group . sort
λ: histogram "Hello world"
[(' ',1),('H',1),('d',1),('e',1),('l',3),('o',2),('r',1),('w',1)]
```

__Notasi panah__  

GHC memiliki sintaks bawaan untuk menyusun panah menggunakan procnotasi. Berikut ini adalah yang setara setelah proses desugaring:  
```
{-# LANGUAGE Arrows #-}

addA :: Arrow a => a b Int -> a b Int -> a b Int
addA f g = proc x -> do
                y <- f -< x
                z <- g -< x
                returnA -< y + z
addA f g = arr (\ x -> (x, x)) >>>
           first f >>> arr (\ (y, x) -> (x, y)) >>>
           first g >>> arr (\ (z, y) -> y + z)
addA f g = f &&& g >>> arr (\ (y, z) -> y + z)
```
Dalam praktiknya, notasi ini jarang digunakan dan mungkin akan ditinggalkan di masa mendatang.  

Lihat: Notasi Panah  

__Bifunktor__  
Bifunctor adalah generalisasi dari functor yang mencakup tipe yang diparameterisasi oleh dua parameter dan mencakup dua fungsi peta untuk setiap parameter.  
```
class Bifunctor p where
  bimap :: (a -> b) -> (c -> d) -> p a c -> p b d
  first :: (a -> b) -> p a c -> p b c
  second :: (b -> c) -> p a b -> p a c
```
Hukum bifunktor merupakan generalisasi alami dari hukum funktor biasa. Artinya, hukum bifunktor menghormati identitas dan komposisi dengan cara yang biasa:  
```
bimap id id ≡ id
first id ≡ id
second id ≡ id
bimap f g ≡ first f . second g
```
Contoh kanonik adalah untuk 2-tuple.
```
λ: first (+1) (1,2)
(2,2)
λ: second (+1) (1,2)
(1,3)
λ: bimap (+1) (+1) (1,2)
(2,3)

λ: first (+1) (Left 3)
Left 4
λ: second (+1) (Left 3)
Left 3
λ: second (+1) (Right 3)
Right 4
```

__Fungsi Polivariadik__  
Salah satu aplikasi typeclass yang mengejutkan adalah kemampuan untuk membuat fungsi yang menerima sejumlah argumen sembarang dengan mendefinisikan instance di atas tipe fungsi. Argumen tersebut dapat berupa tipe sembarang, tetapi kumpulan argumen yang dihasilkan harus dikonversi ke dalam satu tipe tunggal atau diuraikan menjadi tipe penjumlahan.  
```
{-# LANGUAGE FlexibleInstances #-}

class Arg a where
  collect' :: [String] -> a

-- extract to IO
instance Arg (IO ()) where
  collect' acc = mapM_ putStrLn acc

-- extract to [String]
instance Arg [String] where
  collect' acc = acc

instance (Show a, Arg r) => Arg (a -> r) where
  collect' acc = \x -> collect' (acc ++ [show x])

collect :: Arg t => t
collect = collect' []

example1 :: [String]
example1 = collect 'a' 2 3.0

example2 :: IO ()
example2 = collect () "foo" [1,2,3]
```

__Penanganan Kesalahan__  
Ada banyak cara untuk menangani kesalahan di Haskell. Meskipun runtime Haskell mendukung pelemparan dan penanganan pengecualian, penting untuk menggunakan metode yang tepat dalam konteks yang tepat.  

__Baik Monad__  
Sesuai dengan tradisi Haskell, selalu lebih baik menggunakan logika murni jika memungkinkan. Dalam banyak kasus sederhana, penanganan kesalahan dapat dilakukan dengan cukup mudah menggunakan instance MonadEither. Monadic bind hanya meneruskan Rightnilai melalui monad dan "memutus" evaluasi ketika sebuah nilai Leftdiperkenalkan. Ini adalah penanganan kesalahan yang cukup sederhana yang memberikan hak istimewa kepada Leftkonstruktor untuk menampung kesalahan. Banyak fungsi sederhana yang dapat gagal dapat menggunakan instance Either Either Error apada tipe hasil untuk mengkodekan penanganan kesalahan sederhana.  

Kelemahan dari hal ini adalah memaksa setiap pengguna fungsi untuk melakukan pencocokan pola pada hasilnya untuk menangani kasus kesalahan. Hal ini juga mengasumsikan bahwa semua Errortipe dapat dikodekan di dalam tipe penjumlahan yang menampung kemungkinan kegagalan.  
```
saveDiv -> Float -> Float -> Either DivError Float
safeDiv x 0 = Left NoDivZero
safeDiv x y = Right (x `div` y)
```

__KecualiT__  
Saat menggunakan transformerstumpukan efek gaya, cukup umum untuk membutuhkan lapisan tumpukan yang dapat gagal. Saat menggunakan gaya penggabungan efek, transformer monad (yang merupakan pembungkus di sekitar monad Either) dapat ditambahkan yang mengangkat penanganan kesalahan ke lapisan efek ExceptT.  

Mulai dari mtl 2.2 atau lebih tinggi, ErrorTkelas tersebut telah digantikan oleh ExceptTpada level transformer.  
```
newtype ExceptT e m a = ExceptT (m (Either e a))

runExceptT :: ExceptT e m a -> m (Either e a)
runExceptT (ExceptT m) = m

instance (Monad m) => Monad (ExceptT e m) where
    return a = ExceptT $ return (Right a)
    m >>= k = ExceptT $ do
        a <- runExceptT m
        case a of
            Left e -> return (Left e)
            Right x -> runExceptT (k x)
    fail = ExceptT . fail

throwE :: (Monad m) => e -> ExceptT e m a
throwE = ExceptT . return . Left

catchE :: (Monad m) =>
    ExceptT e m a               -- ^ the inner computation
    -> (e -> ExceptT e' m a)    -- ^ a handler for exceptions in the inner
                                -- computation
    -> ExceptT e' m a
m `catchE` h = ExceptT $ do
    a <- runExceptT m
    case a of
        Left  l -> runExceptT (h l)
        Right r -> return (Right r)
```
Dan ini juga dapat diperluas ke MonadErrorinstance mtl di mana kita dapat menulis instance untuk IO dan Either itu sendiri:
```
instance MonadTrans (ExceptT e) where
    lift = ExceptT . liftM Right

class (Monad m) => MonadError e m | m -> e where
    throwError :: e -> m a
    catchError :: m a -> (e -> m a) -> m a

instance MonadError IOException IO where
    throwError = ioError
    catchError = catch

instance MonadError e (Either e) where
    throwError             = Left
    Left  l `catchError` h = h l
    Right r `catchError` _ = Right r
```
Lihat:  
- Control.Monad.Except

__Control.Exception__  
GHC memiliki sistem bawaan untuk menyebarkan kesalahan pada tingkat runtime, di bawah tingkat logika bisnis. Ini digunakan secara internal untuk semua jenis konkurensi dan antarmuka sistem. Runtime menyediakan operasi throwdan catchfungsi bawaan yang memungkinkan kita untuk melempar pengecualian dalam kode murni dan menangkap pengecualian yang dihasilkan di dalam IO. Perhatikan bahwa nilai kembalian throwmencakup semua tipe.  
```
throw :: Exception e => e -> a
catch :: Exception e => IO a -> (e -> IO a) -> IO a
try :: Exception e => IO a -> IO (Either e a)
evaluate :: a -> IO a
```
```
{-# LANGUAGE DeriveDataTypeable #-}

import Data.Typeable
import Control.Exception

data MyException = MyException
    deriving (Show, Typeable)

instance Exception MyException

evil :: [Int]
evil = [throw MyException]

example1 :: Int
example1 = head evil

example2 :: Int
example2 = length evil

main :: IO ()
main = do
  a <- try (evaluate example1) :: IO (Either MyException Int)
  print a

  b <- try (return example2) :: IO (Either MyException Int)
  print b
```
Karena suatu nilai tidak akan dievaluasi kecuali jika diperlukan, jika seseorang ingin mengetahui dengan pasti apakah suatu pengecualian ditangkap atau tidak, nilai tersebut dapat dipaksa masuk ke bentuk normal head sebelum memanggil catch. Hal ini strictCatchtidak disediakan oleh pustaka standar tetapi memiliki implementasi sederhana dalam hal deepseq.
```
strictCatch :: (NFData a, Exception e) => IO a -> (e -> IO a) -> IO a
strictCatch = catch . (toNF =<<)
```

__Pengecualian__  
Masalah dengan pendekatan sebelumnya adalah harus bergantung pada penanganan pengecualian asinkron GHC di dalam IO untuk menangani operasi dasar dan pemisahan API yang perlu mengekspos API berbeda untuk setiap monad yang mengalami kegagalan ( IO, STM, ExceptT, dll.).  

Paket ini exceptionsmenyediakan API yang sama Control.Exceptiontetapi mengurangi ketergantungan pada IO. Sebagai gantinya, paket ini menyediakan serangkaian typeclass yang lebih rinci yang dapat beroperasi pada berbagai monad yang membutuhkan subset metode penanganan kesalahan yang tepat.  
- MonadThrow- Monad yang mengekspos antarmuka untuk melempar pengecualian.
- MonadCatch- Monad yang mengekspos antarmuka untuk menangani pengecualian.
- MonadMask- Monad yang mengekspos antarmuka untuk menyembunyikan pengecualian asinkron.
  
Ada tiga primitif inti yang digunakan dalam menangani pengecualian saat runtime:    
- finally- Untuk menangani finalisasi kode yang terjamin meskipun terjadi pengecualian.
- onException- Hanya untuk menangani kasus pengecualian jika terjadi pengecualian.
- bracket- Untuk mengimplementasikan penanganan sumber daya dengan logika akuisisi dan finalisasi khusus, dengan adanya pengecualian.  
  
finallyMelakukan suatu IOtindakan untuk dijalankan sebagai komputasi dan fungsi sekunder untuk dijalankan setelah evaluasi yang pertama.  
```
finally :: IO a  -- ^ computation to run first
        -> IO b  -- ^ computation to run afterward (even if an exception was raised)
        -> IO a  -- returns the value from the first computation
```
onException memiliki tanda tangan yang serupa tetapi fungsi kedua hanya dijalankan jika terjadi pengecualian.  
`onException :: IO a -> IO b -> IO a`  

Fungsi ini bracketmenerima dua fungsi, fungsi akuisisi dan fungsi finalisasi yang "menutup" evaluasi fungsi ketiga. Fungsi finalisasi akan dijalankan jika komputasi menghasilkan pengecualian dan kemudian dibatalkan.  
```
bracket
        :: IO a         -- ^ computation to run first
        -> (a -> IO b)  -- ^ computation to run last
        -> (a -> IO c)  -- ^ computation to run in-between
        -> IO c         -- returns the value from the in-between computation
```
Contoh sederhana penggunaannya adalah logika kurung yang menangani deskriptor file yang perlu ditutup secara eksplisit setelah evaluasi selesai. Inisialisasi dalam hal ini akan mengembalikan deskriptor file ke badan fungsi dan kemudian menjalankan hClosedeskriptor file tersebut setelah badan fungsi selesai melakukan evaluasi.  
```
bracket
  (openFile "myfile" ReadMode)    -- acquisition
  (hClose)                        -- finaliser
  (\fileHandle -> ... )           -- body
```
Selain itu, exceptionspustaka ini menyediakan beberapa fungsi untuk menangani berbagai pengecualian dalam berbagai bentuk secara eksplisit. Handler tingkat atas yang perlu "menangkap semuanya" harus menggunakan catchAnypenanganan kesalahan wildcard.  
```
catch :: (MonadCatch m, Exception e) => m a -> (e -> m a) -> m a
catchIO :: MonadCatch m => m a -> (IOException -> m a) -> m a
catchAny :: MonadCatch m => m a -> (SomeException -> m a) -> m a
catchAsync :: (MonadCatch m, Exception e) => m a -> (e -> m a) -> m a
```
Contoh penggunaan sederhana:  
```
{-# LANGUAGE DeriveDataTypeable #-}

import Data.Typeable
import Control.Monad.Catch
import Control.Monad.Identity

data MyException = MyException
    deriving (Show, Typeable)

instance Exception MyException

example :: MonadCatch m => Int -> Int -> m Int
example x y | y == 0 = throwM MyException
            | otherwise = return $ x `div` y

pure :: MonadCatch m => m (Either MyException Int)
pure = do
  a <- try (example 1 2)
  b <- try (example 1 0)
  return (a >> b)
```
Lihat: pengecualian  

__Sendok__  
Terkadang Anda akan terpaksa berurusan dengan fungsi yang tampaknya murni tetapi dapat menimbulkan kesalahan kapan saja. Ada banyak fungsi seperti ini di pustaka standar, dan lebih banyak lagi di Hackage. Anda ingin menangani logika ini secara murni seolah-olah mengembalikan nilai yang tepat, Maybe atetapi untuk menangkap logika tersebut, Anda perlu memasang penangan IO di dalam IO untuk menangkapnya. Spoon memungkinkan kita untuk dengan aman (dan "murni", meskipun menggunakan pemanggilan unsafePerformIO yang transparan secara referensial) menangkap pengecualian ini dan menempatkannya di Maybe di tempat yang seharusnya.  

Fungsi tersebut spoonmengevaluasi argumennya ke bentuk normal kepala (head normal form), sedangkan teaspoonmengevaluasi ke bentuk normal kepala lemah (weak head normal form ).  
```
import Control.Spoon

goBoom :: Int -> Int -> Int
goBoom x y = x `div` y

-- evaluate to normal form
test1 :: Maybe [Int]
test1 = spoon [1, 2, undefined]

-- evaluate to weak head normal form
test2 :: Maybe [Int]
test2 = teaspoon [1, 2, undefined]

main :: IO ()
main = do
  maybe (putStrLn "Nothing") (print . length) test1
  maybe (putStrLn "Nothing") (print . length) test2
```

__Monad Tingkat Lanjut__  
Saat bekerja dengan pustaka yang lebih luas, Anda akan menemukan berbagai "monad tingkat lanjut" yang merupakan konstruksi tingkat lebih tinggi di atas antarmuka monadik yang memperkaya struktur dengan aturan tambahan atau membangun API untuk menggabungkan berbagai jenis monad. Beberapa kasus yang paling sering digunakan disebutkan di bagian ini.  

__Monad Fungsi__  
Jika seseorang cukup lama menulis kode Haskell, ia mungkin akhirnya akan menemukan hal aneh yang disebut ((->) r)monad instance. Umumnya cenderung tidak intuitif untuk digunakan, tetapi cukup sederhana jika kita menganggapnya sebagai monad Reader yang tidak dibungkus.  
```
instance Functor ((->) r) where
  fmap = (.)

instance Monad ((->) r) where
  return = const
  f >>= k = \r -> k (f r) r
```
Ini hanya menggunakan bentuk awalan dari operator tipe panah.
```
import Control.Monad

id' :: (->) a a
id' = id

const' :: (->) a ((->) b a)
const' = const

-- Monad m => a -> m a
fret :: a -> b -> a
fret = return

-- Monad m => m a -> (a -> m b) -> m b
fbind :: (r -> a) -> (a -> (r -> b)) -> (r -> b)
fbind f k = f >>= k

-- Monad m => m (m a) -> m a
fjoin :: (r -> (r -> a)) -> (r -> a)
fjoin = join

fid :: a -> a
fid = const >>= id

-- Functor f => (a -> b) -> f a -> f b
fcompose :: (a -> b) -> (r -> a) -> (r -> b)
fcompose = (.)
```
```
type Reader r = (->) r -- pseudocode

instance Monad (Reader r) where
  return a = \_ -> a
  f >>= k = \r -> k (f r) r

ask' :: r -> r
ask' = id

asks' :: (r -> a) -> (r -> a)
asks' f = id . f

runReader' :: (r -> a) -> r -> a
runReader' = id
```

__RWS Monad__  
Monad RWS menggabungkan fungsi dari tiga monad yang dibahas di atas, yaitu Reader , Writer , dan State . Terdapat juga sebuah RWSTtransformer.  
```
runReader :: Reader r a -> r -> a
runWriter :: Writer w a -> (a, w)
runState  :: State s a -> s -> (a, s)
```
Ketiga fungsi eval ini sekarang digabungkan menjadi fungsi-fungsi berikut:  
```
runRWS  :: RWS r w s a -> r -> s -> (a, s, w)
execRWS :: RWS r w s a -> r -> s -> (s, w)
evalRWS :: RWS r w s a -> r -> s -> (a, w)
```
```
import Control.Monad.RWS

type R = Int
type W = [Int]
type S = Int

computation :: RWS R W S ()
computation = do
  e <- ask
  a <- get
  let b = a + e
  put b
  tell [b]

example = runRWS computation 2 3  
``` 
Peringatan umum tentang kemalasan penulis juga berlaku untuk RWS.   

__lanjutan__  
```
runCont :: Cont r a -> (a -> r) -> r
callCC :: MonadCont m => ((a -> m b) -> m a) -> m a
cont :: ((a -> r) -> r) -> Cont r a
```
Dalam gaya penerusan kelanjutan (continuation passing style), komputasi komposit dibangun dari rangkaian komputasi bersarang yang diakhiri oleh kelanjutan akhir yang menghasilkan hasil komputasi lengkap dengan meneruskan sebuah fungsi ke dalam rantai kelanjutan.
```
add :: Int -> Int -> Int
add x y = x + y

add :: Int -> Int -> (Int -> r) -> r
add x y k = k (x + y)
```
```
import Control.Monad
import Control.Monad.Cont

add :: Int -> Int -> Cont k Int
add x y = return $ x + y

mult :: Int -> Int -> Cont k Int
mult x y = return $ x * y

contt :: ContT () IO ()
contt = do
    k <- do
      callCC $ \exit -> do
        lift $ putStrLn "Entry"
        exit $ \_ -> do
          putStrLn "Exit"
    lift $ putStrLn "Inside"
    lift $ k ()

callcc :: Cont String Integer
callcc = do
  a <- return 1
  b <- callCC (\k -> k 2)
  return $ a+b

ex1 :: IO ()
ex1 = print $ runCont (f >>= g) id
  where
    f = add 1 2
    g = mult 3
-- 9

ex2 :: IO ()
ex2 = print $ runCont callcc show
-- "3"

ex3 :: IO ()
ex3 = runContT contt print
-- Entry
-- Inside
-- Exit

main :: IO ()
main = do
  ex1
  ex2
  ex3
```
```
newtype Cont r a = Cont { runCont :: ((a -> r) -> r) }

instance Monad (Cont r) where
  return a       = Cont $ \k -> k a
  (Cont c) >>= f = Cont $ \k -> c (\a -> runCont (f a) k)

class (Monad m) => MonadCont m where
  callCC :: ((a -> m b) -> m a) -> m a

instance MonadCont (Cont r) where
  callCC f = Cont $ \k -> runCont (f (\a -> Cont $ \_ -> k a)) k
- MonadCont di Balik Layar
```

__MonadPlus__  
Pilihan dan kegagalan  
```
class (Alternative m, Monad m) => MonadPlus m where
   mzero :: m a
   mplus :: m a -> m a -> m a

instance MonadPlus [] where
   mzero = []
   mplus = (++)

instance MonadPlus Maybe where
   mzero = Nothing

   Nothing `mplus` ys  = ys
   xs      `mplus` _ys = xs
```
MonadPlus membentuk monoid dengan
```
mzero `mplus` a = a
a `mplus` mzero = a
(a `mplus` b) `mplus` c = a `mplus` (b `mplus` c)
```
```
asum :: (Foldable t, Alternative f) => t (f a) -> f a
asum = foldr (<|>) empty

msum :: (Foldable t, MonadPlus m) => t (m a) -> m a
msum = asum
```
```
import Safe
import Control.Monad

list1 :: [(Int,Int)]
list1 = [(a,b) | a <- [1..25], b <- [1..25], a < b]

list2 :: [(Int,Int)]
list2 = do
  a <- [1..25]
  b <- [1..25]
  guard (a < b)
  return $ (a,b)

maybe1 :: String -> String -> Maybe Double
maybe1 a b = do
  a' <- readMay a
  b' <- readMay b
  guard (b' /= 0.0)
  return $ a'/b'

maybe2 :: Maybe Int
maybe2 = msum [Nothing, Nothing, Just 3, Just 4]
```

__MonadFail__  
Sebelum kebangkitan besar, Monad biasanya didefinisikan sebagai kelas berikut.
```
class  Monad m  where
    (>>=)   :: m a -> (a -> m b) -> m b
    (>>)    :: m a -> m b -> m b
    return  :: a -> m a
    fail    :: String -> m a

    m >> k  =  m >>= \_ -> k
    fail s  = error s
```
Pada akhirnya, desain ini dianggap kurang bagus, dan khususnya failfungsi tersebut merupakan entitas tanpa hukum yang salah tempat dan akan menghasilkan nilai bawah. Selain itu, perlu didefinisikan failuntuk semua monad, bahkan yang tidak memiliki konsep kegagalan. Hal ini dianggap cukup buruk dan akhirnya ditambahkan perubahan mendasar (yang diterapkan pada versi 4.9) yang memisahkannya MonadFailke dalam kelas terpisah di tempat yang seharusnya.
```
class Monad m => MonadFail m where
    fail :: String -> m a
```
Beberapa contoh umum MonadFail ditunjukkan di bawah ini:
```
instance MonadFail Maybe where
    fail _ = Nothing

instance MonadFail [] where
    {-# INLINE fail #-}
    fail _ = []

instance MonadFail IO where
    fail = failIO
```

__MonadFix__  
Titik tetap dari komputasi monadik. mfix fmengeksekusi aksi fhanya sekali, dengan output akhirnya dikembalikan sebagai input.
```
fix :: (a -> a) -> a
fix f = let x = f x in x

mfix :: (a -> m a) -> m a
class Monad m => MonadFix m where
   mfix :: (a -> m a) -> m a

instance MonadFix Maybe where
   mfix f = let a = f (unJust a) in a
            where unJust (Just x) = x
                  unJust Nothing  = error "mfix Maybe: Nothing"
```
Notasi do reguler juga dapat diperluas -XRecursiveDountuk mengakomodasi pengikatan monadik rekursif.
```
{-# LANGUAGE RecursiveDo #-}

import Control.Applicative
import Control.Monad.Fix

stream1 :: Maybe [Int]
stream1 = do
  rec xs <- Just (1:xs)
  return (map negate xs)

stream2 :: Maybe [Int]
stream2 = mfix $ \xs -> do
  xs' <- Just (1:xs)
  return (map negate xs')
```

__ST Monad__  
Monad ST memodelkan "utas" komputasi yang memiliki status yang dapat memanipulasi referensi yang dapat diubah tetapi dibatasi hanya untuk mengembalikan nilai murni ketika dievaluasi dan secara statis terbatas pada monad ST dari suatu sutas.  
```
runST :: (forall s. ST s a) -> a
newSTRef :: a -> ST s (STRef s a)
readSTRef :: STRef s a -> ST s a
writeSTRef :: STRef s a -> a -> ST s ()
```
```
import Control.Monad
import Control.Monad.ST
import Control.Monad.State.Strict
import Data.STRef

example1 :: Int
example1 = runST $ do
  x <- newSTRef 0
  forM_ [1 .. 1000] $ \j -> do
    writeSTRef x j
  readSTRef x

example2 :: Int
example2 = runST $ do
  count <- newSTRef 0
  replicateM_ (10 ^ 6) $ modifySTRef' count (+ 1)
  readSTRef count

example3 :: Int
example3 = flip evalState 0 $ do
  replicateM_ (10 ^ 6) $ modify' (+ 1)
  get
```
Dengan menggunakan monad ST, kita dapat membuat kelas struktur data fungsional murni yang efisien yang menggunakan referensi yang dapat diubah dengan cara yang transparan secara referensial.  

__Monad Gratis__  
```
Pure :: a -> Free f a
Free :: f (Free f a) -> Free f a

liftF :: (Functor f, MonadFree f m) => f a -> m a
retract :: Monad f => Free f a -> f a
```  
Monad bebas adalah monad yang, alih-alih memiliki joinoperasi yang menggabungkan komputasi, justru membentuk komputasi komposit dari penerapan sebuah funktor.
```
join :: Monad m => m (m a) -> m a
wrap :: MonadFree f m => f (m a) -> m a
```
Salah satu contoh terbaik adalah monad Partiality yang memodelkan komputasi yang dapat menyimpang. Haskell memungkinkan rekursi tak terbatas, tetapi misalnya kita dapat membuat monad bebas dari functor Maybeyang dapat digunakan untuk memperbaiki kedalaman panggilan, misalnya fungsi Ackermann .
```
import Control.Monad.Fix
import Control.Monad.Free

type Partiality a = Free Maybe a

-- Non-termination.
never :: Partiality a
never = fix (Free . Just)

fromMaybe :: Maybe a -> Partiality a
fromMaybe (Just x) = Pure x
fromMaybe Nothing = Free Nothing

runPartiality :: Int -> Partiality a -> Maybe a
runPartiality 0 _ = Nothing
runPartiality _ (Pure a) = Just a
runPartiality _ (Free Nothing) = Nothing
runPartiality n (Free (Just a)) = runPartiality (n-1) a

ack :: Int -> Int -> Partiality Int
ack 0 n = Pure $ n + 1
ack m 0 = Free $ Just $ ack (m-1) 1
ack m n = Free $ Just $ ack m (n-1) >>= ack (m-1)

main :: IO ()
main = do
  let diverge = never :: Partiality ()
  print $ runPartiality 1000 diverge
  print $ runPartiality 1000 (ack 3 4)
  print $ runPartiality 5500 (ack 3 4)
```
Penggunaan umum lainnya untuk monad bebas adalah untuk membangun bahasa khusus domain tertanam untuk mendeskripsikan komputasi. Kita dapat memodelkan subset dari monad IO dengan membangun deskripsi murni dari komputasi di dalam monad IOFree dan kemudian menggunakan monad bebas untuk mengkodekan terjemahan ke komputasi IO yang berdampak.
```
{-# LANGUAGE DeriveFunctor #-}

import Control.Monad.Free
import System.Exit

data Interaction x
  = Puts String x
  | Gets (Char -> x)
  | Exit
  deriving (Functor)

type IOFree a = Free Interaction a

puts :: String -> IOFree ()
puts s = liftF $ Puts s ()

get :: IOFree Char
get = liftF $ Gets id

exit :: IOFree r
exit = liftF Exit

gets :: IOFree String
gets = do
  c <- get
  if c == '\n'
    then return ""
    else gets >>= \line -> return (c : line)

-- Collapse our IOFree DSL into IO monad actions.
interp :: IOFree a -> IO a
interp (Pure r) = return r
interp (Free x) = case x of
  Puts s t -> putStrLn s >> interp t
  Gets f -> getChar >>= interp . f
  Exit -> exitSuccess

echo :: IOFree ()
echo = do
  puts "Enter your name:"
  str <- gets
  puts str
  if length str > 10
    then puts "You have a long name."
    else puts "You have a short name."
  exit

main :: IO ()
main = interp echo
```
Implementasi seperti yang terdapat pada versi gratis mungkin terlihat seperti berikut:
```
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}

data Free f a
  = Pure a
  | Free (f (Free f a))

instance Functor f => Functor (Free f) where
  fmap f (Pure a) = Pure (f a)
  fmap f x = go x
    where
      go (Free fa) = Free (go <$> fa)

instance Applicative f => Applicative (Free f) where
  pure = Pure
  Pure a <*> Pure b = Pure $ a b
  Pure a <*> Free mb = Free $ fmap a <$> mb
  Free ma <*> Pure b = Free $ fmap ($ b) <$> ma
  Free ma <*> Free mb = Free $ fmap (<*>) ma <*> mb

instance Applicative f => Monad (Free f) where
  return = Pure
  Pure a >>= f = f a
  Free f >>= g = Free (fmap (>>= g) f)

class Monad m => MonadFree f m where
  wrap :: f (m a) -> m a

instance Applicative f => MonadFree f (Free f) where
  wrap = Free

liftF :: (Functor f, MonadFree f m) => f a -> m a
liftF = wrap . fmap return

iter :: Functor f => (f a -> a) -> Free f a -> a
iter _ (Pure a) = a
iter phi (Free m) = phi (iter phi <$> m)

retract :: Monad f => Free f a -> f a
retract (Pure a) = return a
retract (Free as) = as >>= retract
```

__Monad Terindeks__  
Monad terindeks adalah generalisasi dari monad yang menambahkan parameter tipe tambahan ke kelas yang membawa informasi tentang komputasi atau struktur implementasi monadik.
```
class IxMonad md where
  return :: a -> md i i a
  (>>=) :: md i m a -> (a -> md m o b) -> md i o b
```
Kasus penggunaan kanonik adalah varian dari State standar yang memungkinkan perubahan tipe pada state untuk langkah-langkah perantara di dalam monad. Ini memang terbukti sangat berguna untuk menangani kelas masalah yang melibatkan manajemen sumber daya karena parameter indeks tambahan memberi kita ruang untuk secara statis menegakkan urutan tindakan monadik dengan mengizinkan dan membatasi transisi state tertentu pada parameter indeks pada waktu kompilasi.  

Untuk membuatnya lebih mudah digunakan, kita akan menggunakan pendekatan yang agak esoteris -XRebindableSyntaxyang memungkinkan kita untuk menimpa notasi do dan sintaks if-then-else dengan menyediakan definisi alternatif yang bersifat lokal untuk modul tersebut.  
```
{-# LANGUAGE RebindableSyntax #-}
{-# LANGUAGE ScopedTypeVariables #-}
{-# LANGUAGE NoMonomorphismRestriction #-}

import Data.IORef
import Data.Char
import Prelude hiding (fmap, (>>=), (>>), return)
import Control.Applicative

newtype IState i o a = IState { runIState :: i -> (a, o) }

evalIState :: IState i o a -> i -> a
evalIState st i = fst $ runIState st i

execIState :: IState i o a -> i -> o
execIState st i = snd $ runIState st i

ifThenElse :: Bool -> a -> a -> a
ifThenElse b i j = case b of
  True -> i
  False -> j

return :: a -> IState s s a
return a = IState $ \s -> (a, s)

fmap :: (a -> b) -> IState i o a -> IState i o b
fmap f v = IState $ \i -> let (a, o) = runIState v i
                          in (f a, o)

join :: IState i m (IState m o a) -> IState i o a
join v = IState $ \i -> let (w, m) = runIState v i
                        in runIState w m

(>>=) :: IState i m a -> (a -> IState m o b) -> IState i o b
v >>= f = IState $ \i -> let (a, m) = runIState v i
                         in runIState (f a) m

(>>) :: IState i m a -> IState m o b -> IState i o b
v >> w = v >>= \_ -> w

get :: IState s s s
get = IState $ \s -> (s, s)

gets :: (a -> o) -> IState a o a
gets f = IState $ \s -> (s, f s)

put :: o -> IState i o ()
put o = IState $ \_ -> ((), o)

modify :: (i -> o) -> IState i o ()
modify f = IState $ \i -> ((), f i)



data Locked = Locked
data Unlocked = Unlocked

type Stateful a = IState a Unlocked a

acquire :: IState i Locked ()
acquire = put Locked

-- Can only release the lock if it's held, try release the lock
-- that's not held is a now a type error.
release :: IState Locked Unlocked ()
release = put Unlocked

-- Statically forbids improper handling of resources.
lockExample :: Stateful a
lockExample = do
  ptr <- get  :: IState a a a
  acquire     :: IState a Locked ()
  -- ...
  release     :: IState Locked Unlocked ()
  return ptr

-- Couldn't match type `Locked' with `Unlocked'
-- In a stmt of a 'do' block: return ptr
failure1 :: Stateful a
failure1 = do
  ptr <- get
  acquire
  return ptr -- didn't release

-- Couldn't match type `a' with `Locked'
-- In a stmt of a 'do' block: release
failure2 :: Stateful a
failure2 = do
  ptr <- get
  release -- didn't acquire
  return ptr

-- Evaluate the resulting state, statically ensuring that the
-- lock is released when finished.
evalReleased :: IState i Unlocked a -> i -> a
evalReleased f st = evalIState f st

example :: IO (IORef Integer)
example = evalReleased <$> pure lockExample <*> newIORef 0
```

__Alas Terangkat__  
Pendahuluan default mendahului banyak pekerjaan pada transformator monad dan karenanya banyak fungsi umum untuk menangani kesalahan dan berinteraksi dengan IO terikat secara ketat pada monad IO dan bukan pada fungsi yang mengimplementasikan tumpukan di atas IO atau ST. Basis yang diangkat menyediakan operasi kontrol generik seperti yang catchdapat diangkat dari IO atau monad dasar lainnya.  

__monad-base__    
Monad base menyediakan abstraksi di atas liftIOdan fungsi-fungsi lain untuk secara eksplisit mengangkat ke lapisan "istimewa" dari tumpukan transformer. Ini diimplementasikan sebagai typeclass multiparameter dengan monad "base" sebagai parameter b.
```
-- | Lift a computation from the base monad
class (Applicative b, Applicative m, Monad b, Monad m)
      => MonadBase b m | m -> b where
  liftBase ∷ b a -> m a
```

__monad-control__
Kontrol Monad dibangun di atas monad-base untuk memperluas operasi pengangkatan guna mengontrol operasi seperti catchdan bracketdapat ditulis secara generik dalam bentuk transformer apa pun dengan lapisan dasar yang mendukung operasi ini. Operasi generik kemudian dapat diekspresikan dalam bentuk MonadBaseControldan ditulis dalam bentuk kombinator controlyang menangani braket dan pengangkatan penangan otomatis.  
`control :: MonadBaseControl b m => (RunInBase m b -> b (StM m a)) -> m a`  

Sebagai contoh, fungsi catch yang disediakan Control.Exceptionbiasanya terkunci pada IO.  
`catch :: Exception e => IO a -> (e -> IO a) -> IO a`  

Dengan menyusunnya dalam hal kontrol, kita dapat membangun versi generik yang secara otomatis terangkat di dalam kombinasi tumpukan transformer biasa yang memiliki MonadBaseControl instance.  
```
catch
  :: (MonadBaseControl IO m, Exception e)
  => m a        -- ^ Computation
  -> (e -> m a) -- ^ Handler
  -> m a
catch a handler = control $ \runInIO ->
                    E.catch (runInIO a)
                            (\e -> runInIO $ handler e)
```

__Kuantifikasi__  
Dalam logika, predikat adalah pernyataan tentang suatu subjek. Misalnya, pernyataan: Socrates adalah seorang manusia, dapat ditulis sebagai:  

Man(Socrates)  
Predikat yang diberikan pada variabel Man(x) memiliki nilai kebenaran jika predikat tersebut berlaku untuk subjek. Domain suatu variabel adalah himpunan semua variabel yang dapat diberikan pada variabel tersebut. Kuantifikasi mengubah predikat menjadi proposisi dengan memberikan nilai pada semua variabel. Misalnya, pernyataan: Semua manusia fana. Ini adalah contoh kuantifikasi universal yang menggambarkan predikat yang berlaku untuk semua penghuni domain variabel.  

Forall x. If Man(x) then Mortal(x)  
Nilai kebenaran bahwa Socrates fana dapat diturunkan dari relasi di atas. Pemrograman dengan kuantifikasi di Haskell mengikuti konvensi logika yang sama, kecuali kita akan bekerja dengan tipe dan batasan pada tipe.  

__Kuantifikasi Universal__  
Kuantifikasi universal adalah mekanisme utama pengkodean polimorfisme di Haskell. Inti dari kuantifikasi universal adalah kita dapat mengekspresikan fungsi yang beroperasi dengan cara yang sama untuk sekumpulan tipe dan perilaku fungsinya sepenuhnya ditentukan hanya oleh perilaku semua tipe dalam rentang ini. Hal ini direpresentasikan pada tingkat tipe dengan memperkenalkan kuantifikasi universal ( forallatau ∀) pada sekumpulan variabel tipe dalam tanda tangan.  
```
{-# LANGUAGE ExplicitForAll #-}

-- ∀a. [a]
example1 :: forall a. [a]
example1 = []

-- ∀a. [a]
example2 :: forall a. [a]
example2 = [undefined]

-- ∀a. ∀b. (a → b) → [a] → [b]
map' :: forall a. forall b. (a -> b) -> [a] -> [b]
map' f = foldr ((:) . f) []

-- ∀a. [a] → [a]
reverse' :: forall a. [a] -> [a]
reverse' = foldl (flip (:)) []
```
Biasanya kuantifikasi dihilangkan dalam tanda tangan tipe karena dalam bahasa permukaan Haskell standar, tidak ambigu untuk mengasumsikan bahwa variabel tipe bebas dikuantifikasi secara universal. Jadi, dua hal berikut ini setara:
```
id :: forall a. a -> a
id :: a -> a
```

__Teorema Bebas__  
Variabel tipe yang dikuantifikasi secara universal sebenarnya menyiratkan beberapa properti yang cukup mendalam tentang implementasi suatu fungsi yang dapat disimpulkan dari tanda tangan tipenya. Misalnya, fungsi identitas di Haskell dijamin hanya memiliki satu implementasi karena satu-satunya informasi yang dapat disajikan dalam isi fungsi adalah:
```
id :: forall a. a -> a
id x = x
```
Teorema bebas yang disebut demikian adalah sifat-sifat yang berlaku untuk setiap penghuni yang bertipe baik dari tanda tangan yang dikuantifikasi secara universal.  
`fmap :: Functor f => (a -> b) -> f a -> f b`  

Sebagai contoh, teorema bebasnya fmapadalah bahwa setiap implementasi functor hanya dapat memiliki sifat bahwa komposisi peta fungsi sama dengan peta fungsi yang dikomposisikan bersama.  
`forall f g. fmap f . fmap g = fmap (f . g)`  

__Sistem Tipe__  
Sistem tipe Hindley-Milner  

Sistem tipe Hindley-Milner penting secara historis sebagai salah satu kalkulus lambda bertipe pertama yang memungkinkan polimorfisme dan berbagai teknik inferensi yang selalu dapat menentukan tipe utama.  
```
e : x
  | λx:t.e            -- value abstraction
  | e1 e2             -- application
  | let x = e1 in e2  -- let

t : t -> t     -- function types
  | a          -- type variables

σ : ∀ a . t    -- type scheme
```
Dalam implementasi pemeriksa tipe, fungsi generalisasi mengkonversi semua variabel tipe di dalam tipe tersebut menjadi variabel tipe polimorfik yang menghasilkan skema tipe. Sementara fungsi instansiasi memetakan skema ke suatu tipe, tetapi dengan variabel polimorfik apa pun yang dikonversi menjadi variabel tipe yang tidak terikat.  

__Tipe Rank-N__  
System-F adalah sistem tipe yang mendasari Haskell. System-F mencakup sistem tipe HM dalam arti bahwa setiap tipe yang dapat diekspresikan dalam HM dapat diekspresikan dalam System-F. System-F terkadang disebut dalam teks sebagai kalkulus lambda polimorfik Girald-Reynolds atau kalkulus lambda orde kedua .
```
t : t -> t     -- function types
  | a          -- type variables
  | ∀ a . t    -- forall

e : x          -- variables
  | λ(x:t).e   -- value abstraction
  | e1 e2      -- value application
  | Λa.e       -- type abstraction
  | e_t        -- type application
```
Contoh dengan padanan GHC Core di kolom komentar:
```
id : ∀ t. t -> t
id = Λt. λx:t. x
-- id :: forall t. t -> t
-- id = \ (@ t) (x :: t) -> x

tr : ∀ a. ∀ b. a -> b -> a
tr = Λa. Λb. λx:a. λy:b. x
-- tr :: forall a b. a -> b -> a
-- tr = \ (@ a) (@ b) (x :: a) (y :: b) -> x

fl : ∀ a. ∀ b. a -> b -> b
fl = Λa. Λb. λx:a. λy:b. y
-- fl :: forall a b. a -> b -> b
-- fl = \ (@ a) (@ b) (x :: a) (y :: b) -> y

nil : ∀ a. [a]
nil = Λa. Λb. λz:b. λf:(a -> b -> b). z
-- nil :: forall a. [a]
-- nil = \ (@ a) (@ b) (z :: b) (f :: a -> b -> b) -> z

cons : ∀ a. a -> [a] -> [a]
cons = Λa. λx:a. λxs:(∀ b. b -> (a -> b -> b) -> b).
    Λb. λz:b. λf : (a -> b -> b). f x (xs_b z f)
-- cons :: forall a. a -> [a] -> [a]
-- cons = \ (@ a) (x :: a) (xs :: forall b. b -> (a -> b -> b) -> b)
--     (@ b) (z :: b) (f :: a -> b -> b) -> f x (xs @ b z f)
```
Biasanya, ketika pemeriksa tipe Haskell menyimpulkan tanda tangan tipe, ia menempatkan semua kuantifikasi variabel tipe pada posisi terluar sehingga tidak ada kuantifikasi yang muncul di dalam badan ekspresi tipe, yang disebut pembatasan prenex. Hal ini membatasi seluruh kelas tanda tangan tipe yang seharusnya dapat diekspresikan dalam System-F, tetapi memiliki manfaat membuat inferensi jauh lebih mudah.  

-XRankNTypesHal ini melonggarkan batasan prenex sehingga kita dapat secara eksplisit menempatkan kuantifikasi di dalam badan tipe. Kabar buruknya adalah bahwa masalah inferensi umum dalam sistem yang lebih longgar ini pada umumnya tidak dapat diputuskan, sehingga kita diharuskan untuk secara eksplisit memberi anotasi pada fungsi yang menggunakan RankNTypes atau fungsi tersebut akan diinferensikan sebagai rank 1 dan mungkin tidak lolos pemeriksaan tipe sama sekali.  
```
{-# LANGUAGE RankNTypes #-}

-- Can't unify ( Bool ~ Char )
rank1 :: forall a. (a -> a) -> (Bool, Char)
rank1 f = (f True, f 'a')

rank2 :: (forall a. a -> a) -> (Bool, Char)
rank2 f = (f True, f 'a')

auto :: (forall a. a -> a) -> (forall b. b -> b)
auto x = x

xauto :: forall a. (forall b. b -> b) -> a -> a
xauto f = f
```
```
Monomorphic Rank 0: t
Polymorphic Rank 1: forall a. a -> t
Polymorphic Rank 2: (forall a. a -> t) -> t
Polymorphic Rank 3: ((forall a. a -> t) -> t) -> t
```
Hal penting yang perlu diperhatikan adalah bahwa variabel tipe yang terikat oleh kuantifikasi eksplisit dalam tipe berperingkat lebih tinggi mungkin tidak dapat keluar dari cakupan yang melingkupinya. Pemeriksa tipe akan secara eksplisit menegakkan hal ini dengan memastikan bahwa variabel yang terikat di dalam tipe berperingkat-n (disebut konstanta skolem) tidak akan menyatu dengan variabel meta tipe bebas yang disimpulkan oleh mesin inferensi.  
```
{-# LANGUAGE RankNTypes #-}

escape :: (forall a. a -> a) -> Int
escape f = f 0

g x = escape (\a -> x)
```
Dalam contoh ini, agar ekspresi tersebut bertipe dengan benar, fmaka harus ada ( Int -> Int) yang menyiratkan bahwa a ~ Intdi seluruh tipe, tetapi karena aterikat di bawah kuantifikasi maka tidak boleh disatukan dengan Intdan oleh karena itu pemeriksa tipe harus gagal dengan kesalahan penangkapan skolem.  
```
Couldn't match expected type `a' with actual type `t'
`a' is a rigid type variable bound by a type expected by the context: a -> a
`t' is a rigid type variable bound by the inferred type of g :: t -> Int
In the expression: x In the first argument of `escape', namely `(\ a -> x)'
In the expression: escape (\ a -> x)
```
Hal ini sebenarnya dapat dimanfaatkan untuk keuntungan kita dalam menegakkan beberapa jenis invarian tentang cakupan dan penggunaan variabel tipe tertentu. Misalnya, monad ST menggunakan tipe peringkat kedua untuk mencegah penangkapan referensi antar monad ST dengan thread status terpisah di mana svariabel tipe terikat dalam tipe peringkat-2 dan tidak dapat lepas, secara statis menjamin bahwa detail implementasi internal ST tidak dapat bocor dan dengan demikian memastikan transparansi referensialnya.  

__Kuantifikasi Eksistensial__  
Tipe eksistensial adalah pasangan antara tipe dan istilah dengan serangkaian semantik pengemasan dan pembongkaran khusus. Tipe nilai yang dikodekan dalam eksistensial diketahui oleh produsen tetapi tidak oleh konsumen nilai eksistensial tersebut.  
```
{-# LANGUAGE ExistentialQuantification #-}
{-# LANGUAGE RankNTypes #-}

-- ∃ t. (t, t → t, t → String)
data Box = forall a. Box
  { value  :: a
  , update :: a -> a
  , print  :: a -> String
  }

boxa :: Box
boxa = Box 1 negate show

boxb :: Box
boxb = Box "foo" reverse show

apply :: Box -> String
apply (Box x f p) = p (f x)

-- ∃ t. Show t => t
data SBox = forall a. Show a => SBox a

boxes :: [SBox]
boxes = [SBox (), SBox 2, SBox "foo"]

showBox :: SBox -> String
showBox (SBox a) = show a

main :: IO ()
main = mapM_ (putStrLn . showBox) boxes
-- ()
-- 2
-- "foo"
```
Over eksistensial SBoxmengumpulkan sekumpulan nilai yang didefinisikan murni berdasarkan antarmuka Show dan penunjuk buram, tidak ada informasi lain yang tersedia tentang nilai-nilai tersebut dan nilai-nilai tersebut tidak dapat diakses atau diuraikan dengan cara lain.  

Meneruskan tipe eksistensial memungkinkan kita untuk menyembunyikan informasi dari pengguna tipe data dan membatasi perilaku yang dapat digunakan oleh fungsi. Meneruskan record dengan variabel eksistensial memungkinkan suatu tipe untuk "dibundel" dengan serangkaian fungsi tetap yang beroperasi pada internalnya yang tersembunyi.  

__Tipe Impredikatif__  
Meskipun sangat rapuh, GHC juga memiliki dukungan terbatas untuk polimorfisme impredikatif yang memungkinkan instansiasi variabel tipe dengan tipe polimorfik. Implikasinya adalah hal ini melonggarkan batasan bahwa kuantifikasi harus mendahului tipe panah dan sekarang dapat ditempatkan di dalam konstruktor tipe.
```
-- Can't unify ( Int ~ Char )

revUni :: forall a. Maybe ([a] -> [a]) -> Maybe ([Int], [Char])
revUni (Just g) = Just (g [3], g "hello")
revUni Nothing  = Nothing
{-# LANGUAGE ImpredicativeTypes #-}

-- Uses higher-ranked polymorphism.
f :: (forall a. [a] -> a) -> (Int, Char)
f get = (get [1,2], get ['a', 'b', 'c'])

-- Uses impredicative polymorphism.
g :: Maybe (forall a. [a] -> a) -> (Int, Char)
g Nothing = (0, '0')
g (Just get) = (get [1,2], get ['a','b','c'])
```
Penggunaan ekstensi ini sangat jarang, dan ada beberapa pertimbangan yang `-XImpredicativeTypes` pada dasarnya salah. Meskipun GHC sangat longgar dalam menyuruh kita untuk mengaktifkannya ketika seseorang secara tidak sengaja membuat kesalahan ketik dalam tanda tangan tipe!  

Beberapa hal menarik yang perlu diperhatikan, `($)`operator tersebut diintegrasikan ke dalam GHC dengan cara yang sangat khusus sehingga memungkinkan instansiasi impredikatif runST untuk diterapkan melalui `($)`penanganan khusus `($)`operator hanya ketika digunakan untuk monad ST.  

Sebagai contoh, jika kita mendefinisikan sebuah fungsi applyyang seharusnya berperilaku identik dengan fungsi lainnya, ($)kita akan mendapatkan kesalahan tentang instansiasi polimorfik meskipun keduanya didefinisikan secara identik!  
```
{-# LANGUAGE RankNTypes #-}

import Control.Monad.ST

f `apply` x =  f x

foo :: (forall s. ST s a) -> a
foo st = runST $ st

bar :: (forall s. ST s a) -> a
bar st = runST `apply` st
```
```
 Couldn't match expected type `forall s. ST s a'
                with actual type `ST s0 a'
    In the second argument of `apply', namely `st'
    In the expression: runST `apply` st
    In an equation for `bar': bar st = runST `apply` st
```
Lihat :  
- Catatan SPJ tentang $

__Variabel Tipe Terlingkup__  
Biasanya variabel tipe yang digunakan dalam tanda tangan tingkat atas untuk suatu fungsi hanya dicakup ke tanda tangan tipe dan bukan ke badan fungsi dan tanda tangan kaku yang mencakup istilah dan klausa let/where. Mengaktifkan -XScopedTypeVariablesopsi ini melonggarkan batasan tersebut, memungkinkan variabel tipe yang disebutkan dalam tingkat atas untuk dicakup ke dalam badan fungsi tingkat nilai dan semua tanda tangan yang terkandung di dalamnya.
```
{-# LANGUAGE ExplicitForAll #-}
{-# LANGUAGE ScopedTypeVariables #-}

poly :: forall a b c. a -> b -> c -> (a, a)
poly x y z = (f x y, f x z)
  where
    -- second argument is universally quantified from inference
    -- f :: forall t0 t1. t0 -> t1 -> t0
    f x' _ = x'

mono :: forall a b c. a -> b -> c -> (a, a)
mono x y z = (f x y, f x z)
  where
    -- b is not implicitly universally quantified because it is in scope
    f :: a -> b -> a
    f x' _ = x'

example :: IO ()
example = do
  x :: [Int] <- readLn
  print x
```

__GADTs__  
Tipe Data Aljabar Tergeneralisasi (GADT) adalah perluasan dari tipe data aljabar yang memungkinkan kita untuk mengkualifikasi konstruktor ke tipe data dengan batasan kesamaan tipe, sehingga memungkinkan kelas tipe yang tidak dapat diekspresikan menggunakan ADT biasa.  

-XGADTs secara implisit memungkinkan sintaks alternatif untuk deklarasi tipe data ( -XGADTSyntax) sehingga deklarasi berikut ini setara:
```
-- Vanilla
data List a
  = Empty
  | Cons a (List a)

-- GADTSyntax
data List a where
  Empty :: List a
  Cons :: a -> List a -> List a
```
Sebagai contoh, pertimbangkan tipe data Term, kita memiliki istilah di mana kita Succmengambil Termparameter yang amencakup semua tipe. Masalah muncul karena bentrokan antara ( a ~ Bool) atau ( a ~ Int) ketika mencoba menulis evaluator.
```
data Term a
  = Lit a
  | Succ (Term a)
  | IsZero (Term a)

-- can't be well-typed :(
eval (Lit i)      = i
eval (Succ t)     = 1 + eval t
eval (IsZero i)   = eval i == 0
```
Dan kami mengakui adanya penggunaan istilah-istilah yang tidak bermakna yang memaksa lebih banyak kasus penanganan kesalahan.
```
-- This is a valid type.
failure = Succ ( Lit True )
```
Dengan menggunakan GADT, kita dapat mengekspresikan invarian tipe untuk bahasa kita (yaitu, hanya ekspresi yang aman secara tipe yang dapat direpresentasikan). Pencocokan pola pada GADT ini kemudian membawa batasan kesamaan tipe tanpa perlu tag eksplisit.
```
{-# Language GADTs #-}

data Term a where
  Lit    :: a -> Term a
  Succ   :: Term Int -> Term Int
  IsZero :: Term Int -> Term Bool
  If     :: Term Bool -> Term a -> Term a -> Term a

eval :: Term a -> a
eval (Lit i)      = i                                   -- Term a
eval (Succ t)     = 1 + eval t                          -- Term (a ~ Int)
eval (IsZero i)   = eval i == 0                         -- Term (a ~ Int)
eval (If b e1 e2) = if eval b then eval e1 else eval e2 -- Term (a ~ Bool)

example :: Int
example = eval (Succ (Succ (Lit 3)))
```
Kali ini:  
```
-- This is rejected at compile-time.
failure = Succ ( Lit True )
```
Batasan kesamaan eksplisit ( a ~ b) dapat ditambahkan ke konteks fungsi. Misalnya, berikut ini diperluas ke tipe yang sama.  
```
f :: a -> a -> (a, a)
f :: (a ~ b) => a -> b -> (a,b)
```
```
(Int ~ Int)  => ...
(a ~ Int)    => ...
(Int ~ a)    => ...
(a ~ b)      => ...
(Int ~ Bool) => ... -- Will not typecheck.
```
Ini pada dasarnya adalah detail implementasi dari apa yang dilakukan GHC di balik layar untuk mengimplementasikan GADT (secara implisit meneruskan dan menjalankan istilah kesamaan). Jika kita mau, kita bisa melakukan pengaturan yang sama seperti yang dilakukan GHC hanya dengan menggunakan batasan kesamaan dan kuantifikasi eksistensial. Memang, representasi internal GADT adalah sebagai tipe data aljabar biasa yang membawa bukti paksaan sebagai argumen.
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE ExistentialQuantification #-}

-- Using Constraints
data Exp a
  = (a ~ Int) => LitInt a
  | (a ~ Bool) => LitBool a
  | forall b. (b ~ Bool) => If (Exp b) (Exp a) (Exp a)

-- Using GADTs
-- data Exp a where
--   LitInt  :: Int  -> Exp Int
--   LitBool :: Bool -> Exp Bool
--   If      :: Exp Bool -> Exp a -> Exp a -> Exp a

eval :: Exp a -> a
eval e = case e of
  LitInt i   -> i
  LitBool b  -> b
  If b tr fl -> if eval b then eval tr else eval fl
```
Dalam kehadiran GADT, inferensi menjadi sulit dilakukan dalam banyak kasus, seringkali memerlukan anotasi eksplisit. Misalnya, fbisa memiliki T a -> [a]atau T a -> [Int] dan tidak satu pun yang utama.  
```
data T :: * -> * where
  T1 :: Int -> T Int
  T2 :: T a

f (T1 n) = [n]
f T2     = []
```  

__Tanda tangan baik__  
Sistem jenis Haskell (yaitu "tipe dari semua tipe") adalah sistem yang terdiri dari jenis tunggal *dan jenis panah ->.  
```
κ : *
  | κ -> κ
```
```
Int :: *
Maybe :: * -> *
Either :: * -> * -> *
```
Sebenarnya ada beberapa perluasan pada sistem ini yang akan dibahas nanti (lihat: PolyKinds dan tipe Unboxed di bagian selanjutnya), tetapi sebagian besar jenis dalam kode sehari-hari hanyalah bintang atau panah.  

Dengan ekstensi KindSignatures yang diaktifkan, kita sekarang dapat memberi anotasi pada tanda tangan tipe tingkat atas dengan jenis eksplisitnya, melewati prosedur inferensi jenis normal.  
```
{-# LANGUAGE KindSignatures #-}

id :: forall (a :: *). a -> a
id x = x
```
Selain deklarasi GADT default, kita juga dapat membatasi parameter GADT ke jenis tertentu. Untuk penggunaan dasar, inferensi jenis Haskell dapat menyimpulkan hal ini dengan cukup baik, tetapi jika dikombinasikan dengan beberapa ekstensi sistem tipe lain yang memperluas sistem jenis, hal ini menjadi sangat penting.  
```
{-# Language GADTs #-}
{-# LANGUAGE KindSignatures #-}

data Term a :: * where
  Lit    :: a -> Term a
  Succ   :: Term Int -> Term Int
  IsZero :: Term Int -> Term Bool
  If     :: Term Bool -> Term a -> Term a -> Term a

data Vec :: * -> * -> * where
  Nil :: Vec n a
  Cons :: a -> Vec n a -> Vec n a

data Fix :: (* -> *) -> * where
  In :: f (Fix f) -> Fix f
```

__Kosong__  
Tipe Void adalah tipe tanpa penghuni. Ia hanya menyatu dengan dirinya sendiri.  

Dengan menggunakan pembungkus newtype, kita dapat membuat tipe di mana rekursi membuat pembuatan inhabitant menjadi tidak mungkin.  
```
-- Void :: Void -> Void
newtype Void = Void Void
```
Atau dengan menggunakan ini, -XEmptyDataDeclskita juga dapat membangun tipe yang tidak berpenghuni secara setara sebagai deklarasi data tanpa konstruktor.  
`data Void`  

Satu-satunya penghuni dari kedua tipe ini adalah istilah yang berbeda seperti ( undefined).  

__Tipe Phantom__  
Tipe phantom adalah parameter yang muncul di sisi kiri deklarasi tipe tetapi tidak dibatasi oleh nilai-nilai penghuni tipe tersebut. Secara efektif, tipe phantom berfungsi sebagai slot bagi kita untuk menyisipkan informasi tambahan pada tingkat tipe.  
```
import Data.Void

data Foo tag a = Foo a

combine :: Num a => Foo tag a -> Foo tag a -> Foo tag a
combine (Foo a) (Foo b) = Foo (a+b)

-- All identical at the value level, but differ at the type level.
a :: Foo () Int
a = Foo 1

b :: Foo t Int
b = Foo 1

c :: Foo Void Int
c = Foo 1

-- () ~ ()
example1 :: Foo () Int
example1 = combine a a

-- t ~ ()
example2 :: Foo () Int
example2 = combine a b

-- t0 ~ t1
example3 :: Foo t Int
example3 = combine b b

-- Couldn't match type `t' with `Void'
example4 :: Foo t Int
example4 = combine b c
```
Perhatikan bahwa variabel tipe tagtidak muncul di sisi kanan deklarasi. Dengan menggunakan ini, kita dapat mengekspresikan invarian pada tingkat tipe yang tidak perlu muncul pada tingkat nilai. Kita secara efektif memprogram dengan menambahkan informasi tambahan pada tingkat tipe.  

Pertimbangkan kasus penggunaan newtype untuk membedakan secara statis antara plaintext dan cryptotext.  
```
newtype Plaintext = Plaintext Text
newtype Cryptotext = Cryptotext Text

encrypt :: Key -> Plaintext -> Cryptotext
decrypt :: Key -> Cryptotext -> Plaintext
```
Dengan menggunakan tipe phantom, kita menggunakan parameter tambahan.  
```
import Data.Text

data Cryptotext
data Plaintext

data Msg a = Msg Text

encrypt :: Msg Plaintext -> Msg Cryptotext
encrypt = undefined

decrypt :: Msg Cryptotext -> Msg Plaintext
decrypt = undefined
```
Penggunaannya -XEmptyDataDeclsdapat menjadi kombinasi yang ampuh dengan tipe hantu yang tidak mengandung penghuni bernilai dan merupakan "tipe anonim".  
```
{-# LANGUAGE EmptyDataDecls #-}

data Token a
```
Pustaka bertanda tersebut mendefinisikan Taggedpembungkus newtype yang serupa.  

__Operasi Tingkat Tipe__  
Dengan bahasa yang lebih kaya untuk tipe data, kita dapat mengekspresikan istilah yang membuktikan hubungan antara istilah-istilah dalam konstruktor, misalnya kita sekarang dapat mengekspresikan istilah yang menyatakan kesamaan proposisional antara dua tipe.  

Tipe ini Eql a bmerupakan bukti bahwa tipe adan badalah sama, dengan pencocokan pola pada konstruktor tunggal Reflkita memperkenalkan batasan kesamaan ke dalam badan pencocokan pola.  
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE ExplicitForAll #-}

-- a ≡ b
data Eql a b where
  Refl :: Eql a a

-- Congruence
-- (f : A → B) {x y} → x ≡ y → f x ≡ f y
cong :: Eql a b -> Eql (f a) (f b)
cong Refl = Refl

-- Symmetry
-- {a b : A} → a ≡ b → a ≡ b
sym :: Eql a b -> Eql b a
sym Refl = Refl

-- Transitivity
-- {a b c : A} → a ≡ b → b ≡ c → a ≡ c
trans :: Eql a b -> Eql b c -> Eql a c
trans Refl Refl = Refl

-- Coerce one type to another given a proof of their equality.
-- {a b : A} → a ≡ b → a → b
castWith :: Eql a b -> a -> b
castWith Refl = id

-- Trivial cases
a :: forall n. Eql n n
a = Refl

b :: forall. Eql () ()
b = Refl
```
Sejak GHC 7.8, konstruktor dan fungsi ini disertakan dalam Prelude di modul Data.Type.Equality .  

__Penerjemah__  
Kalkulus lambda membentuk dasar teoritis dan praktis bagi banyak bahasa. Inti dari setiap kalkulus terdiri dari tiga komponen:  
- Var - Sebuah variabel
- Lam - Abstraksi lambda
- Aplikasi - Sebuah aplikasi

Ada banyak cara berbeda untuk memodelkan konstruksi dan representasi struktur data ini, tetapi semuanya kurang lebih mengandung tiga elemen ini. Misalnya, kalkulus lambda yang menggunakan nama String pada pengikat lambda dan variabel dapat ditulis seperti berikut:  
```
type Name = String

data Exp
  = Var Name
  | Lam Name Exp
  | App Exp Exp
```  
Ekspresi lambda di mana semua variabel yang muncul di dalam badan ekspresi dirujuk dalam pengikat lambda luar disebut tertutup, sedangkan ekspresi dengan variabel bebas yang tidak terikat disebut terbuka  

__HOAS__  
Higher Order Abstract Syntax ( HOAS ) adalah teknik untuk mengimplementasikan kalkulus lambda dalam suatu bahasa di mana pengikat ekspresi lambda dipetakan langsung ke pengikat lambda dari bahasa induk (misalnya Haskell) untuk memberi kita mesin substitusi dalam bahasa kustom kita dengan memanfaatkan implementasi Haskell.  
```
{-# LANGUAGE GADTs #-}

data Expr a where
  Con :: a -> Expr a
  Lam :: (Expr a -> Expr b) -> Expr (a -> b)
  App :: Expr (a -> b) -> Expr a -> Expr b

i :: Expr (a -> a)
i = Lam (\x -> x)

k :: Expr (a -> b -> a)
k = Lam (\x -> Lam (\y -> x))

s :: Expr ((a -> b -> c) -> (a -> b) -> (a -> c))
s = Lam (\x -> Lam (\y -> Lam (\z -> App (App x z) (App y z))))

eval :: Expr a -> a
eval (Con v) = v
eval (Lam f) = \x -> eval (f (Con x))
eval (App e1 e2) = (eval e1) (eval e2)


skk :: Expr (a -> a)
skk = App (App s k) k

example :: Integer
example = eval skk 1
-- 1  
```
Mencetak istilah HOAS dengan rapi juga bisa cukup rumit karena isi fungsi berada di bawah pengikat lambda Haskell.  

__PHOAS__  
Bentuk HOAS yang sedikit berbeda, yang disebut PHOAS, menggunakan tipe data lambda yang diparameterisasi berdasarkan tipe pengikat. Dalam bentuk ini, evaluasi memerlukan pembongkaran ke dalam tipe Nilai terpisah untuk membungkus ekspresi lambda.
```
{-# LANGUAGE RankNTypes #-}

data ExprP a
  = VarP a
  | AppP (ExprP a) (ExprP a)
  | LamP (a -> ExprP a)
  | LitP Integer

data Value
  = VLit Integer
  | VFun (Value -> Value)

fromVFun :: Value -> (Value -> Value)
fromVFun val = case val of
  VFun f -> f
  _      -> error "not a function"

fromVLit :: Value -> Integer
fromVLit val = case val of
  VLit n -> n
  _      -> error "not an integer"

newtype Expr = Expr { unExpr :: forall a . ExprP a }

eval :: Expr -> Value
eval e = ev (unExpr e) where
  ev (LamP f)      = VFun(ev . f)
  ev (VarP v)      = v
  ev (AppP e1 e2)  = fromVFun (ev e1) (ev e2)
  ev (LitP n)      = VLit n

i :: ExprP a
i = LamP (\a -> VarP a)

k :: ExprP a
k = LamP (\x -> LamP (\y -> VarP x))

s :: ExprP a
s = LamP (\x -> LamP (\y -> LamP (\z -> AppP (AppP (VarP x) (VarP z)) (AppP (VarP y) (VarP z)))))

skk :: ExprP a
skk = AppP (AppP s k) k

example :: Integer
example = fromVLit $ eval $ Expr (AppP skk (LitP 3))
```
Lihat:  
- PHOAS
- Pengkodean Sintaks Abstrak Tingkat Tinggi dengan Polimorfisme Parametrik

__Penerjemah Akhir__  
Dengan menggunakan typeclass, kita dapat mengimplementasikan interpreter akhir yang memodelkan sekumpulan istilah yang dapat diperluas menggunakan fungsi yang terikat pada typeclass, bukan konstruktor data. Instance dari typeclass membentuk interpreter atas istilah-istilah ini.  

Sebagai contoh, kita dapat menulis bahasa kecil yang mencakup aritmatika dasar, dan kemudian secara retroaktif memperluas bahasa ekspresi kita dengan operator perkalian tanpa mengubah basisnya. Pada saat yang sama, logika interpreter kita tetap tidak berubah saat diperluas dengan ekspresi baru.  
```
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE FlexibleContexts #-}
{-# LANGUAGE TypeSynonymInstances #-}
{-# LANGUAGE NoMonomorphismRestriction #-}

class Expr repr where
  lit :: Int -> repr
  neg :: repr -> repr
  add :: repr -> repr -> repr
  mul :: repr -> repr -> repr

instance Expr Int where
  lit n = n
  neg a = -a
  add a b = a + b
  mul a b = a * b

instance Expr String where
  lit n = show n
  neg a = "(-" ++ a ++ ")"
  add a b = "(" ++ a ++ " + " ++ b ++ ")"
  mul a b = "(" ++ a ++ " * " ++ b ++ ")"

class BoolExpr repr where
  eq :: repr -> repr -> repr
  tr :: repr
  fl :: repr

instance BoolExpr Int where
  eq a b = if a == b then tr else fl
  tr = 1
  fl = 0

instance BoolExpr String where
  eq a b = "(" ++ a ++ " == " ++ b ++ ")"
  tr = "true"
  fl = "false"

eval :: Int -> Int
eval = id

render :: String -> String
render = id

expr :: (BoolExpr repr, Expr repr) => repr
expr = eq (add (lit 1) (lit 2)) (lit 3)

result :: Int
result = eval expr
-- 1

string :: String
string = render expr
-- "((1 + 2) == 3)"
```  

__Akhirnya Tanpa Tag__  
Menulis evaluator untuk kalkulus lambda juga dapat dimodelkan dengan interpreter final dan functor identitas.  
```
import Prelude hiding (id)

class Expr rep where
  lam :: (rep a -> rep b) -> rep (a -> b)
  app :: rep (a -> b) -> (rep a -> rep b)
  lit :: a -> rep a

newtype Interpret a = R { reify :: a }

instance Expr Interpret where
  lam f   = R $ reify . f . R
  app f a = R $ reify f $ reify a
  lit     = R

eval :: Interpret a -> a
eval e = reify e

e1 :: Expr rep => rep Int
e1 = app (lam (\x -> x)) (lit 3)

e2 :: Expr rep => rep Int
e2 = app (lam (\x -> lit 4)) (lam $ \x -> lam $ \y -> y)

example1 :: Int
example1 = eval e1
-- 3

example2 :: Int
example2 = eval e2
-- 4
```  
Lihat: Interpretasi Tanpa Tag yang Diketik dan Kompilasi yang Diketik  

__Tipe data__  
Cara umum dan sederhana untuk menjelaskan tipe data aljabar adalah dengan menunjukkan bagaimana korespondensi alami antara tipe penjumlahan, tipe perkalian, dan ekspresi polinomial muncul.  
```
data Void                       -- 0
data Unit     = Unit            -- 1
data Sum a b  = Inl a | Inr b   -- a + b
data Prod a b = Prod a b        -- a * b
type (->) a b = a -> b          -- b ^ a
```  
Secara intuitif, hal ini mengikuti gagasan bahwa kardinalitas himpunan penghuni suatu tipe selalu dapat diberikan sebagai fungsi dari jumlah lubangnya. Tipe produk memiliki jumlah penghuni sebagai fungsi dari produk (yaitu kardinalitas produk Kartesius), tipe penjumlahan sebagai jumlah lubangnya, dan tipe fungsi sebagai eksponen dari rentang domain dan kodomain.  
```
-- 1 + A
data Maybe a = Nothing | Just a
```  
Tipe rekursif sesuai dengan deret tak hingga dari istilah-istilah ini.  
```
-- pseudocode

-- μX. 1 + X
data Nat a = Z | S Nat
Nat a = μ a. 1 + a
      = 1 + (1 + (1 + ...))

-- μX. 1 + A * X
data List a = Nil | Cons a (List a)
List a = μ a. 1 + a * (List a)
       = 1 + a + a^2 + a^3 + a^4 ...

-- μX. A + A*X*X
data Tree a f = Leaf a | Tree a f f
Tree a = μ a. 1 + a * (List a)
       = 1 + a^2 + a^4 + a^6 + a^8 ...
```

__Aljabar F__  
Pendekatan aljabar awal berbeda dari pendekatan interpreter akhir karena sekarang kita merepresentasikan istilah-istilah kita sebagai tipe data aljabar dan interpreter mengimplementasikan rekursi dan evaluasi terjadi melalui pencocokan pola.  
```
type Algebra f a = f a -> a
type Coalgebra f a = a -> f a
newtype Fix f = Fix { unFix :: f (Fix f) }

cata :: Functor f => Algebra f a -> Fix f -> a
ana  :: Functor f => Coalgebra f a -> a -> Fix f
hylo :: Functor f => Algebra f b -> Coalgebra f a -> a -> b
```
Dalam Haskell, F-algebra adalah sebuah funktor f abersama dengan sebuah fungsi f a -> a. Sebuah koaljabar membalikkan fungsi tersebut. Untuk sebuah funktor, fkita dapat membentuk penguraian rekursifnya menggunakan Fixpembungkus newtype rekursif.  
```
newtype Fix f = Fix { unFix :: f (Fix f) }

Fix :: f (Fix f) -> Fix f
unFix :: Fix f -> f (Fix f)
```
```
Fix f = f (f (f (f (f (f ( ... ))))))

newtype T b a = T (a -> b)

Fix (T a)
Fix T -> a
(Fix T -> a) -> a
(Fix T -> a) -> a -> a
...
```
Dalam bentuk ini kita dapat menuliskan fungsi lipat/buka lipatan yang digeneralisasi yang bersifat generik terhadap tipe data dan ditulis murni dalam bentuk rekursi di bawah functor tersebut.  
```
cata :: Functor f => Algebra f a -> Fix f -> a
cata alg = alg . fmap (cata alg) . unFix

ana :: Functor f => Coalgebra f a -> a -> Fix f
ana coalg = Fix . fmap (ana coalg) . coalg
```
Kita menyebut fungsi-fungsi ini sebagai katamorfisme dan anamorfisme . Perhatikan khususnya bahwa tipe dari kedua fungsi ini hanya membalik arah panah. Jika diinterpretasikan dengan cara lain, mereka mengubah aljabar/koaljabar yang mendefinisikan pemetaan datar yang mempertahankan struktur menjadi Fix f ffungsi yang menggulirkan atau membuka guliran titik tetap. Yang sangat bagus dari pendekatan ini adalah bahwa rekursi dihilangkan secara abstrak di dalam definisi fungsi dan kita bebas untuk hanya mengimplementasikan logika transformasi datar!  

Sebagai contoh, konstruksi bilangan asli dalam bentuk ini:  
```
{-# LANGUAGE DeriveFunctor #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE StandaloneDeriving #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE UndecidableInstances #-}

type Algebra f a = f a -> a

type Coalgebra f a = a -> f a

newtype Fix f = Fix {unFix :: f (Fix f)}

-- catamorphism
cata :: Functor f => Algebra f a -> Fix f -> a
cata alg = alg . fmap (cata alg) . unFix

-- anamorphism
ana :: Functor f => Coalgebra f a -> a -> Fix f
ana coalg = Fix . fmap (ana coalg) . coalg

-- hylomorphism
hylo :: Functor f => Algebra f b -> Coalgebra f a -> a -> b
hylo f g = cata f . ana g

type Nat = Fix NatF

data NatF a = S a | Z deriving (Eq, Show)

instance Functor NatF where
  fmap f Z = Z
  fmap f (S x) = S (f x)

plus :: Nat -> Nat -> Nat
plus n = cata phi
  where
    phi Z = n
    phi (S m) = s m

times :: Nat -> Nat -> Nat
times n = cata phi
  where
    phi Z = z
    phi (S m) = plus n m

int :: Nat -> Int
int = cata phi
  where
    phi Z = 0
    phi (S f) = 1 + f

nat :: Integer -> Nat
nat = ana (psi Z S)
  where
    psi f _ 0 = f
    psi _ f n = f (n -1)

z :: Nat
z = Fix Z

s :: Nat -> Nat
s = Fix . S

type Str = Fix StrF

data StrF x = Cons Char x | Nil

instance Functor StrF where
  fmap f (Cons a as) = Cons a (f as)
  fmap f Nil = Nil

nil :: Str
nil = Fix Nil

cons :: Char -> Str -> Str
cons x xs = Fix (Cons x xs)

str :: Str -> String
str = cata phi
  where
    phi Nil = []
    phi (Cons x xs) = x : xs

str' :: String -> Str
str' = ana (psi Nil Cons)
  where
    psi f _ [] = f
    psi _ f (a : as) = f a as

map' :: (Char -> Char) -> Str -> Str
map' f = hylo g unFix
  where
    g Nil = Fix Nil
    g (Cons a x) = Fix $ Cons (f a) x

type Tree a = Fix (TreeF a)

data TreeF a f = Leaf a | Tree a f f deriving (Show)

instance Functor (TreeF a) where
  fmap f (Leaf a) = Leaf a
  fmap f (Tree a b c) = Tree a (f b) (f c)

depth :: Tree a -> Int
depth = cata phi
  where
    phi (Leaf _) = 0
    phi (Tree _ l r) = 1 + max l r

example1 :: Int
example1 = int (plus (nat 125) (nat 25))
-- 150
```
Atau misalnya, penerjemah untuk bahasa ekspresi kecil yang bergantung pada kamus cakupan.
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE DeriveFunctor #-}
{-# LANGUAGE StandaloneDeriving #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE UndecidableInstances #-}

import Control.Applicative
import qualified Data.Map as M

type Algebra f a = f a -> a
type Coalgebra f a = a -> f a

newtype Fix f = Fix { unFix :: f (Fix f) }

cata :: Functor f => Algebra f a -> Fix f -> a
cata alg = alg . fmap (cata alg) . unFix

ana :: Functor f => Coalgebra f a -> a -> Fix f
ana coalg = Fix . fmap (ana coalg) . coalg

hylo :: Functor f => Algebra f b -> Coalgebra f a -> a -> b
hylo f g = cata f . ana g

type Id = String
type Env = M.Map Id Int

type Expr = Fix ExprF
data ExprF a
  = Lit Int
  | Var Id
  | Add a a
  | Mul a a
  deriving (Show, Eq, Ord, Functor)

deriving instance Eq (f (Fix f)) => Eq (Fix f)
deriving instance Ord (f (Fix f)) => Ord (Fix f)
deriving instance Show (f (Fix f)) => Show (Fix f)

eval :: M.Map Id Int -> Fix ExprF -> Maybe Int
eval env = cata phi where
  phi ex = case ex of
    Lit c   -> pure c
    Var i   -> M.lookup i env
    Add x y -> liftA2 (+) x y
    Mul x y -> liftA2 (*) x y

expr :: Expr
expr = Fix (Mul n (Fix (Add x y)))
  where
    n = Fix (Lit 10)
    x = Fix (Var "x")
    y = Fix (Var "y")

env :: M.Map Id Int
env = M.fromList [("x", 1), ("y", 2)]

compose :: (f (Fix f) -> c) -> (a -> Fix f) -> a -> c
compose x y = x . unFix . y

example :: Maybe Int
example = eval env expr
-- Just 30
```
Yang istimewa dari pendekatan ini adalah bagaimana katamorfisme secara alami tersusun menjadi transformasi komposit yang efisien.
```
compose :: Functor f => (f (Fix f) -> c) -> (a -> Fix f) -> a -> c
compose f g = f . unFix . g
```

__Skema Rekursi & Kebun Binatang Morfisme__  
Skema rekursi adalah cara umum untuk mengklasifikasikan keluarga algoritma penelusuran yang memodifikasi struktur data secara rekursif. Skema rekursi menghasilkan serangkaian struktur aljabar yang kaya yang dapat disusun untuk merancang berbagai macam sistem penulisan ulang istilah yang rumit. Sebagian besar aplikasi skema rekursi terjadi dalam konteks penulisan ulang graf atau manipulasi pohon sintaks abstrak.  

Beberapa skema rekursi dasar membentuk landasan aturan-aturan ini. Secara garis besar, anamorfisme adalah pembukaan struktur data menjadi daftar istilah, sedangkan katamorfisme adalah pelipatan kembali struktur data dari daftar istilah.  
| Nama | Ketik Tanda Tangan |
| :--- | :--- |
| Katamorfisme | `cata :: (a -> b -> b) -> b -> [a] -> b` |
| Anamorfisme | `ana :: (b -> Maybe (a, b)) -> b -> [a]` |
| Paramorfisme | `para :: (a -> ([a], b) -> b) -> b -> [a] -> b` |
| Apomorfisme | `apo :: (b -> (a, Either [a] b)) -> b -> [a]` |
| Hilomorfisme | `hylo :: Functor f => (f b -> b) -> (a -> f a) -> a -> b` |  

Untuk `Fix` tipe titik di atas tipe dengan instance Functor sebagai parameternya, fkita dapat menuliskan skema rekursi sebagai definisi berikut:  
```
-- | A fix-point type.
newtype Fix f = Fix { unFix :: f (Fix f) }

-- | Catamorphism or generic function fold.
cata :: Functor f => (f a -> a) -> (Fix f -> a)
cata f = f . fmap (cata f) . unFix

-- | Anamorphism or generic function unfold.
ana :: Functor f => (a -> f a) -> (a -> Fix f)
ana f = Fix . fmap (ana f) . f

-- | Hylomorphism
hylo :: Functor f => (f b -> b) -> (a -> f a) -> a -> b
hylo f g = h where h = f . fmap h . g

-- Paramorphism
para :: Functor f => (f (Fix f, t) -> t) -> Fix f -> t
para f (Fix x) = psi (fmap l x) where
  l x = (x, para f x)
```
Kita juga dapat membuat versi monadik dari fungsi-fungsi ini yang memiliki tipe hasil di dalam sebuah monad. Alih-alih menggunakan komposisi fungsi, kita menggunakan komposisi Kleisi.  
```
-- Monadic catamorphism
cataM :: (Traversable f, Monad m) => (f a -> m a) -> Fix f -> m a
cataM f = f <=< traverse (cataM f) . unfix
```
Pustaka ini `recursion-schemes`mengimplementasikan skema rekursi dasar ini serta seluruh keluarga kombinator tingkat tinggi secara langsung. Ini diimplementasikan dalam bentuk dua kelas tipe `Recursive`yang `Corecursive`memperluas sebuah instance Functor dengan metode default untuk katamorfisme dan anamorfisme. Untuk `Fix`tipe di atas, fungsi-fungsi ini diperluas menjadi definisi berikut:  
```
class Functor t => Recursive t where
  project :: t -> t t
  cata :: (t a -> a) -> t -> a
  cata f = c where c = f . fmap c . project

class Functor t => Corecursive t where
  embed :: t -> t t
  ana :: (a -> t a) -> a -> t
  ana g = a where a = embed . fmap a . g

-- Additional ListF helper
data ListF a b = Nil | Cons a b
```
Contoh kanonik dari katamorfisme adalah fungsi faktorial yang merupakan komposisi dari koaljabar yang menciptakan daftar dari nke 1dan aljabar yang mengalikan daftar yang dihasilkan dengan satu hasil tunggal:  
```
import Data.Functor.Foldable

factorial :: Int -> Int
factorial = hylo alg coalg
  where
    coalg :: Int -> ListF Int Int
    coalg m
      | m <= 1 = Nil
      | otherwise = Cons m (m - 1)
    alg :: ListF Int Int -> Int
    alg Nil = 1
    alg (Cons a x) = a * x
```  
Contoh lain adalah penguraian kalkulus lambda untuk melakukan substitusi pada suatu variabel. Kita dapat mendefinisikan katamorfisme untuk menelusuri AST.  
```
{-# LANGUAGE DeriveFunctor #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE KindSignatures #-}
{-# LANGUAGE TypeSynonymInstances #-}

import Control.Monad hiding (forM_, mapM, sequence)
import qualified Data.Map as M
import Data.Traversable
import Prelude hiding (mapM)

newtype Fix (f :: * -> *) = Fix {outF :: f (Fix f)}

-- Catamorphism
cata :: Functor f => (f a -> a) -> Fix f -> a
cata f = f . fmap (cata f) . outF

-- Monadic catamorphism
cataM :: (Traversable f, Monad m) => (f a -> m a) -> Fix f -> m a
cataM f = f <=< mapM (cataM f) . outF

data ExprF r
  = EVar String
  | EApp r r
  | ELam r r
  deriving (Show, Eq, Ord, Functor)

type Expr = Fix ExprF

instance Show (Fix ExprF) where
  show (Fix f) = show f

instance Eq (Fix ExprF) where
  Fix x == Fix y = x == y

instance Ord (Fix ExprF) where
  compare (Fix x) (Fix y) = compare x y

mkApp :: Fix ExprF -> Fix ExprF -> Fix ExprF
mkApp x y = Fix (EApp x y)

mkVar :: String -> Fix ExprF
mkVar x = Fix (EVar x)

mkLam :: Fix ExprF -> Fix ExprF -> Fix ExprF
mkLam x y = Fix (ELam x y)

i :: Fix ExprF
i = mkLam (mkVar "x") (mkVar "x")

k :: Fix ExprF
k = mkLam (mkVar "x") $ mkLam (mkVar "y") $ (mkVar "x")

subst :: M.Map String (ExprF Expr) -> Expr -> Expr
subst env = cata alg
  where
    alg (EVar x) | Just e <- M.lookup x env = Fix e
    alg e = Fix e  
```
Kasus penggunaan lainnya adalah untuk mengumpulkan variabel bebas di dalam AST. Contoh ini menggunakan recursion-schemespustaka tersebut.  
```
{-# LANGUAGE DeriveFunctor #-}
{-# LANGUAGE TypeFamilies #-}

import Data.Functor.Foldable

type Var = String

data Exp
  = Var Var
  | App Exp Exp
  | Lam [Var] Exp
  deriving (Show)

data ExpF a
  = VarF Var
  | AppF a a
  | LamF [Var] a
  deriving (Functor)

type instance Base Exp = ExpF

instance Recursive Exp where
  project (Var a) = VarF a
  project (App a b) = AppF a b
  project (Lam a b) = LamF a b

instance Corecursive Exp where
  embed (VarF a) = Var a
  embed (AppF a b) = App a b
  embed (LamF a b) = Lam a b

fvs :: Exp -> [Var]
fvs = cata phi
  where
    phi (VarF a) = [a]
    phi (AppF a b) = a ++ b
    phi (LamF a b) = foldr (filter . (/=)) a b
```
Lihat:  
- skema rekursi

__Petunjuk dan Evaluasi__  
GHC sendiri sebenarnya dapat menginterpretasikan kode sumber Haskell secara langsung dengan menggunakan interpreter bytecode GHC (yang sama digunakan untuk GHCi). Paket hint memungkinkan kita untuk mengurai, memeriksa tipe, dan mengevaluasi string sembarang ke dalam program Haskell sembarang dan mengevaluasinya.  
```
import Language.Haskell.Interpreter

foo :: Interpreter String
foo = eval "(\\x -> x) 1"

example :: IO (Either InterpreterError String)
example = runInterpreter foo
```
Secara umum, ini bukanlah hal yang bijaksana untuk dijadikan dasar pembuatan pustaka, kecuali tentu saja tujuan program itu sendiri adalah untuk mengevaluasi kode Haskell sembarangan (sesuatu seperti shell Haskell online atau sejenisnya).  

Baik hint maupun mueval pada dasarnya melakukan tugas yang sama, dirancang berdasarkan mekanisme internal API GHC yang sedikit berbeda.  
Lihat:  
- petunjuk
- mueval

__Pengujian__  
Kerangka kerja pengujian unit merupakan komponen penting dalam ekosistem Haskell. Kebenaran program adalah konsep filosofis utama dan pengujian unit membentuk bagian ketiga dari ekosistem yang mencakup sistem tipe yang kuat dan pengujian properti. Secara umum, pengujian unit cenderung kurang penting di Haskell karena sistem tipe membuat sejumlah besar program yang tidak valid sama sekali tidak dapat diungkapkan berdasarkan konstruksinya. Pengujian unit cenderung ditulis di tahap akhir siklus pengembangan dan umumnya cenderung berkaitan dengan logika inti program dan bukan pada bagian-bagian perantara.  

Salah satu aliran pemikiran terkemuka dalam desain pustaka Haskell cenderung mendukung pembangunan program yang didasarkan pada hukum persamaan yang kuat yang menjamin invariansi yang kuat tentang perilaku program di bawah komposisi. Banyak alat pengujian dibangun berdasarkan gaya desain ini.  

__QuickCheck__  
QuickCheck, mungkin merupakan pustaka Haskell yang paling terkenal, adalah kerangka kerja pengujian. Ini adalah kerangka kerja untuk menghasilkan pengujian acak dalam jumlah besar untuk fungsi-fungsi sembarang secara otomatis berdasarkan tipe argumennya.  
```
quickCheck :: Testable prop => prop -> IO ()
(==>) :: Testable prop => Bool -> prop -> Property
forAll :: (Show a, Testable prop) => Gen a -> (a -> prop) -> Property
choose :: Random a => (a, a) -> Gen a
```
```
import Test.QuickCheck

qsort :: [Int] -> [Int]
qsort []     = []
qsort (x:xs) = qsort lhs ++ [x] ++ qsort rhs
    where lhs = filter  (< x) xs
          rhs = filter (>= x) xs

prop_maximum ::  [Int] -> Property
prop_maximum xs = not (null xs) ==>
                  last (qsort xs) == maximum xs

main :: IO ()
main = quickCheck prop_maximum
```
```
$ runhaskell qcheck.hs
*** Failed! Falsifiable (after 3 tests and 4 shrinks):
[0]
[1]

$ runhaskell qcheck.hs
+++ OK, passed 1000 tests.
```
Generator data uji dapat diperluas dengan tipe khusus dan disempurnakan dengan predikat yang membatasi domain kasus yang akan diuji.  
```
import Test.QuickCheck

data Color = Red | Green | Blue deriving Show

instance Arbitrary Color where
  arbitrary = do
    n <- choose (0,2) :: Gen Int
    return $ case n of
      0 -> Red
      1 -> Green
      2 -> Blue

example1 :: IO [Color]
example1 = sample' arbitrary
-- [Red,Green,Red,Blue,Red,Red,Red,Blue,Green,Red,Red]
```
Lihat: QuickCheck: Alat Pengujian Otomatis untuk Haskell  

__SmallCheck__  
Seperti QuickCheck, SmallCheck adalah sistem pengujian properti, tetapi alih-alih menghasilkan data uji acak yang sembarangan, sistem ini justru menghitung serangkaian data uji deterministik hingga kedalaman tetap.  
```
smallCheck :: Testable IO a => Depth -> a -> IO ()
list :: Depth -> Series Identity a -> [a]
sample' :: Gen a -> IO [a]
```
```
λ: list 3 series :: [Int]
[0,1,-1,2,-2,3,-3]

λ: list 3 series :: [Double]
[0.0,1.0,-1.0,2.0,0.5,-2.0,4.0,0.25,-0.5,-4.0,-0.25]

λ: list 3 series :: [(Int, String)]
[(0,""),(1,""),(0,"a"),(-1,""),(0,"b"),(1,"a"),(2,""),(1,"b"),(-1,"a"),(-2,""),(-1,"b"),(2,"a"),(-2,"a"),(2,"b"),(-2,"b")]
```
Sangat berguna untuk menghasilkan kasus uji atas semua kemungkinan input suatu program hingga kedalaman tertentu.  
```
import Test.SmallCheck

distrib :: Int -> Int -> Int -> Bool
distrib a b c = a * (b + c) == a * b + a * c

cauchy :: [Double] -> [Double] -> Bool
cauchy xs ys = (abs (dot xs ys))^2 <= (dot xs xs) * (dot ys ys)

failure :: [Double] -> [Double] -> Bool
failure xs ys = abs (dot xs ys) <= (dot xs xs) * (dot ys ys)

dot :: Num a => [a] -> [a] -> a
dot xs ys = sum (zipWith (*) xs ys)

main :: IO ()
main = do
  putStrLn "Testing distributivity..."
  smallCheck 25 distrib

  putStrLn "Testing Cauchy-Schwarz..."
  smallCheck 4 cauchy

  putStrLn "Testing invalid Cauchy-Schwarz..."
  smallCheck 4 failure
```
```
$ runhaskell smallcheck.hs
Testing distributivity...
Completed 132651 tests without failure.

Testing Cauchy-Schwarz...
Completed 27556 tests without failure.

Testing invalid Cauchy-Schwarz...
Failed test no. 349.
there exist [1.0] [0.5] such that
  condition is false
```
Sama seperti QuickCheck, kita dapat mengimplementasikan instance seri untuk tipe data kustom kita. Misalnya, tidak ada instance default untuk Vector, jadi mari kita implementasikan satu:
```
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}

import Test.SmallCheck
import Test.SmallCheck.Series
import Control.Applicative

import qualified Data.Vector as V

dot :: Num a => V.Vector a -> V.Vector a -> a
dot xs ys = V.sum (V.zipWith (*) xs ys)

cauchy :: V.Vector Double -> V.Vector Double -> Bool
cauchy xs ys = (abs (dot xs ys))^2 <= (dot xs xs) * (dot ys ys)

instance (Serial m a, Monad m) => Serial m (V.Vector a) where
  series = V.fromList <$> series

main :: IO ()
main = smallCheck 4 cauchy
```
SmallCheck juga dapat menggunakan Generics untuk mendapatkan instance Serial, misalnya untuk menghitung semua pohon dengan kedalaman tertentu kita dapat menggunakan:
```
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}
{-# LANGUAGE DeriveGeneric #-}

import GHC.Generics
import Test.SmallCheck.Series

data Tree a = Null | Fork (Tree a) a (Tree a)
    deriving (Show, Generic)

instance Serial m a => Serial m (Tree a)

example :: [Tree ()]
example = list 3 series

main = print example
```

__QuickSpec__  
Dengan menggunakan mekanisme arbitrer QuickCheck, kita juga dapat secara luar biasa menghitung sejumlah besar kombinasi fungsi untuk mencoba menyimpulkan hukum aljabar dari percobaan input untuk kasus-kasus kecil. Tentu saja, keterbatasan mendasar dari pendekatan ini adalah bahwa suatu fungsi mungkin tidak menunjukkan sifat-sifat menarik untuk kasus-kasus kecil atau untuk komposisi fungsi sederhana. Jadi secara umum pendekatan ini tidak akan berhasil, tetapi secara praktis masih cukup berguna.  
```
{-# LANGUAGE ConstraintKinds #-}
{-# LANGUAGE ScopedTypeVariables #-}
{-# LANGUAGE TypeOperators #-}

import Data.List
import Data.Typeable
import QuickSpec hiding (arith, bools, lists)
import Test.QuickCheck.Arbitrary

type Var k a = (Typeable a, Arbitrary a, CoArbitrary a, k a)

listCons :: forall a. Var Ord a => a -> Sig
listCons a =
  background
    [ "[]" `fun0` ([] :: [a]),
      ":" `fun2` ((:) :: a -> [a] -> [a])
    ]

lists :: forall a. Var Ord a => a -> [Sig]
lists a =
  [ -- Names to print arbitrary variables
    funs',
    funvars',
    vars',
    -- Ambient definitions
    listCons a,
    -- Expressions to deduce properties of
    "sort" `fun1` (sort :: [a] -> [a]),
    "map" `fun2` (map :: (a -> a) -> [a] -> [a]),
    "id" `fun1` (id :: [a] -> [a]),
    "reverse" `fun1` (reverse :: [a] -> [a]),
    "minimum" `fun1` (minimum :: [a] -> a),
    "length" `fun1` (length :: [a] -> Int),
    "++" `fun2` ((++) :: [a] -> [a] -> [a])
  ]
  where
    funs' = funs (undefined :: a)
    funvars' = vars ["f", "g", "h"] (undefined :: a -> a)
    vars' = ["xs", "ys", "zs"] `vars` (undefined :: [a])

tvar :: A
tvar = undefined

main :: IO ()
main = quickSpec (lists tvar)
```
Saat dijalankan, kita melihat bahwa ia mampu menyimpulkan sebagian besar hukum untuk fungsi daftar.
```
$ runhaskell src/quickspec.hs
-- background functions --
id :: A -> A
(:) :: A -> [A] -> [A]
(.) :: (A -> A) -> (A -> A) -> A -> A
[] :: [A]
-- variables --
f, g, h :: A -> A
xs, ys, zs :: [A]
== Equations about map ==
  1: map f [] == []
  2: map id xs == xs
  3: map (f.g) xs == map f (map g xs)
== Equations about minimum ==
  4: minimum [] == undefined
== Equations about (++) ==
  5: xs++[] == xs
  6: []++xs == xs
  7: (xs++ys)++zs == xs++(ys++zs)
== Equations about sort ==
  8: sort [] == []
  9: sort (sort xs) == sort xs
== Equations about id ==
 10: id xs == xs
== Equations about reverse ==
 11: reverse [] == []
 12: reverse (reverse xs) == xs
== Equations about several functions ==
 13: minimum (xs++ys) == minimum (ys++xs)
 14: length (map f xs) == length xs
 15: length (xs++ys) == length (ys++xs)
 16: sort (xs++ys) == sort (ys++xs)
 17: map f (reverse xs) == reverse (map f xs)
 18: minimum (sort xs) == minimum xs
 19: minimum (reverse xs) == minimum xs
 20: minimum (xs++xs) == minimum xs
 21: length (sort xs) == length xs
 22: length (reverse xs) == length xs
 23: sort (reverse xs) == sort xs
 24: map f xs++map f ys == map f (xs++ys)
 25: reverse xs++reverse ys == reverse (ys++xs)
 ```
Perlu diingat fakta yang cukup luar biasa bahwa semua ini disimpulkan secara otomatis hanya dari tipe-tipenya saja!

__Lezat__  
Tasty adalah kerangka kerja pengujian unit yang umum digunakan. Ia menggabungkan semua kerangka kerja pengujian (Quickcheck, SmallCheck, HUnit) ke dalam API umum untuk membentuk kumpulan pengujian yang dapat dijalankan dan mengumpulkan hasilnya.  
```
import Test.Tasty
import Test.Tasty.HUnit
import Test.Tasty.QuickCheck
import qualified Test.Tasty.SmallCheck as SC

arith :: Integer -> Integer -> Property
arith x y = (x > 0) && (y > 0) ==> (x+y)^2 > x^2 + y^2

negation :: Integer -> Bool
negation x = abs (x^2) >= x

suite :: TestTree
suite = testGroup "Test Suite" [
    testGroup "Units"
      [ testCase "Equality" $ True @=? True
      , testCase "Assertion" $ assert $ (length [1,2,3]) == 3
      ],

    testGroup "QuickCheck tests"
      [ testProperty "Quickcheck test" arith
      ],

    testGroup "SmallCheck tests"
      [ SC.testProperty "Negation" negation
      ]
  ]

main :: IO ()
main = defaultMain suite
```
```
$ runhaskell TestSuite.hs
Unit tests
  Units
    Equality:        OK
    Assertion:       OK
  QuickCheck tests
    Quickcheck test: OK
      +++ OK, passed 100 tests.
  SmallCheck tests
    Negation:        OK
      11 tests completed
```

__Diam-diam__  
Seringkali dalam proses pengujian kode yang banyak melibatkan I/O, kita perlu mengarahkan output standar (stdout) untuk membandingkannya dengan sesuatu yang sudah diketahui. silentlyPaket ini memungkinkan kita untuk menangkap apa pun yang dilakukan pada output standar di seluruh pustaka di dalam blok I/O dan mengembalikan hasilnya ke pelaksana pengujian.  
`capture :: IO a -> IO (String, a)` 
```
import Test.Tasty
import Test.Tasty.HUnit
import System.IO.Silently

test :: Int -> IO ()
test n = print (n * n)

testCapture n = do
  (stdout, result) <- capture (test n)
  assert (stdout == show (n*n) ++ "\n")

suite :: TestTree
suite = testGroup "Test Suite" [
    testGroup "Units"
      [ testCase "Equality" $ testCapture 10
      ]
  ]

main :: IO ()
main = defaultMain suite
```

__Keluarga Tipe__  
Type families adalah ekstensi yang ampuh dari sistem tipe Haskell, yang dikembangkan pada tahun 2005, yang menyediakan tipe data berindeks tipe dan fungsi bernama pada tipe. Hal ini memungkinkan tingkat komputasi yang sepenuhnya baru terjadi pada waktu kompilasi dan membuka arena abstraksi tingkat tipe yang sebelumnya tidak mungkin diungkapkan. Type families terbukti hampir sama bermanfaatnya dengan typeclass dan memang, banyak pendekatan sebelumnya untuk pemrograman tingkat tipe menggunakan kelas dicapai jauh lebih sederhana dengan type families.  

__Typeclass MultiParameter__  
Resolusi typeclass Haskell 98 standar berlangsung melalui reduksi konteks yang sangat sederhana yang meminimalkan ketergantungan antar predikat, menyelesaikan superclass, dan mereduksi tipe ke bentuk normal kepala. Misalnya:  
```
(Eq [a], Ord [a]) => [a]
==> Ord a => [a]
```
Jika sebuah typeclass dengan satu parameter menyatakan properti dari suatu tipe (yaitu apakah tipe tersebut berada dalam suatu kelas atau tidak), maka sebuah typeclass dengan banyak parameter menyatakan hubungan antar tipe. Misalnya, jika kita ingin menyatakan hubungan bahwa suatu tipe dapat dikonversi ke tipe lain, kita dapat menggunakan kelas seperti:  
```
{-# LANGUAGE MultiParamTypeClasses #-}

import Data.Char

class Convertible a b where
  convert :: a -> b

instance Convertible Int Integer where
  convert = toInteger

instance Convertible Int Char where
  convert = chr

instance Convertible Char Int where
  convert = ord
```
Tentu saja sekarang instance kita untuk `Convertible Int`tidak lagi unik, jadi tidak ada lagi prosedur yang bagus untuk menentukan tipe yang disimpulkan dari `b`hanya `a`. Untuk mengatasi ini, mari kita tambahkan dependensi fungsional `a -> b`, yang memberi tahu GHC bahwa sebuah instance asecara unik menentukan instance yang dapat menjadi b. Jadi kita akan melihat bahwa dua instance kita yang berkaitan Intdengan Integerdan Charsaling bertentangan.  
```
{-# LANGUAGE MultiParamTypeClasses #-}
{-# LANGUAGE FunctionalDependencies #-}


import Data.Char

class Convertible a b | a -> b where
  convert :: a -> b

instance Convertible Int Char where
  convert = chr

instance Convertible Char Int where
  convert = ord
```
```
Functional dependencies conflict between instance declarations:
  instance Convertible Int Integer
  instance Convertible Int Char
```
Sekarang ada prosedur yang lebih sederhana untuk menentukan instance secara unik dan typeclass multiparameter menjadi lebih mudah digunakan dan disimpulkan kembali. Secara efektif, dependensi fungsional `| a ->` bmengatakan bahwa kita tidak dapat mendefinisikan beberapa instance typeclass multiparameter dengan nilai yang sama atetapi berbeda b.  
```
λ: convert (42 :: Int)
'*'
λ: convert '*'
42
```
Sekarang mari kita persulit hal ini. Mengaktifkan fitur `UndecidableInstances`ini melonggarkan batasan pada pengurangan konteks yang hanya memungkinkan batasan kelas menjadi lebih kecil secara struktural daripada kepala kelas tersebut. Akibatnya, komputasi implisit sekarang dapat terjadi dalam pencarian instance kelas tipe . Dikombinasikan dengan representasi tingkat tipe dari angka Peano, kita menemukan bahwa kita dapat mengkodekan aritmatika dasar pada tingkat tipe.  
```
{-# LANGUAGE FlexibleContexts #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}
{-# LANGUAGE FunctionalDependencies #-}
{-# LANGUAGE UndecidableInstances #-}

data Z
data S n

type Zero  = Z
type One   = S Zero
type Two   = S One
type Three = S Two
type Four  = S Three

zero :: Zero
zero = undefined

one :: One
one = undefined

two :: Two
two = undefined

three :: Three
three = undefined

four :: Four
four = undefined

class Eval a where
  eval :: a -> Int

instance Eval Zero where
  eval _ = 0

instance Eval n => Eval (S n) where
  eval m = 1 + eval (prev m)

class Pred a b | a -> b where
  prev :: a -> b

instance Pred Zero Zero where
  prev = undefined

instance Pred (S n) n where
  prev = undefined

class Add a b c | a b -> c where
  add :: a -> b -> c

instance Add Zero a a where
  add = undefined

instance Add a b c => Add (S a) b (S c) where
  add = undefined

f :: Three
f = add one two

g :: S (S (S (S Z)))
g = add two two

h :: Int
h = eval (add three four)
```
Jika konteks typeclass terlihat mirip dengan Prolog, Anda tidak salah, jika seseorang membaca kualifikasi konteks `(=>)`secara terbalik sebagai turnstiles, `:-`maka persamaannya persis sama.  
```
add(0, A, A).
add(s(A), B, s(C)) :- add(A, B, C).

pred(0, 0).
pred(S(A), A).
```
Ini termasuk penyalahgunaan typeclass dan jika digunakan secara sembarangan dapat menyebabkan program gagal berhenti atau terjadi overflow pada saat kompilasi. UndecidableInstancesSeharusnya tidak diaktifkan tanpa pertimbangan matang mengenai implikasinya.
```
<interactive>:1:1:
    Context reduction stack overflow; size = 201
```

__Keluarga Tipe__  
Type families memungkinkan kita untuk menulis fungsi dalam domain tipe yang mengambil tipe sebagai argumen yang dapat menghasilkan tipe atau nilai yang diindeks pada argumennya yang dievaluasi pada waktu kompilasi selama pemeriksaan tipe. Type families hadir dalam dua variasi: data families dan type synonym families .  
- Keluarga tipe diberi nama berdasarkan fungsi pada tipe.
- Keluarga data adalah tipe data yang diindeks berdasarkan tipe.

Pertama-tama, mari kita lihat keluarga sinonim tipe . Ada dua cara sintaksis yang setara untuk membangunnya. Baik sebagai keluarga tipe terkait yang dideklarasikan di dalam kelas tipe atau sebagai deklarasi mandiri di tingkat atas. Bentuk-bentuk berikut secara semantik setara, meskipun bentuk yang tidak terkait secara ketat lebih umum:  
```
-- (1) Unassociated form
type family Rep a
type instance Rep Int = Char
type instance Rep Char = Int

class Convertible a where
  convert :: a -> Rep a

instance Convertible Int where
  convert = chr

instance Convertible Char where
  convert = ord



-- (2) Associated form
class Convertible a where
  type Rep a
  convert :: a -> Rep a

instance Convertible Int where
  type Rep Int = Char
  convert = chr

instance Convertible Char where
  type Rep Char = Int
  convert = ord
```
Dengan menggunakan contoh yang sama yang kita gunakan untuk ilustrasi multiparameter + dependensi fungsional, kita melihat bahwa ada terjemahan langsung antara pendekatan keluarga tipe dan dependensi fungsional. Kedua pendekatan ini memiliki kekuatan ekspresif yang sama.  

Keluarga tipe terkait dapat ditanyakan menggunakan `:kind!`perintah di GHCi.  
```
λ: :kind! Rep Int
Rep Int :: *
= Char
λ: :kind! Rep Char
Rep Char :: *
= Int
```
Di sisi lain, data families memungkinkan kita untuk membuat konstruktor data berparameter tipe baru. Biasanya kita hanya dapat mendefinisikan fungsi typeclass yang perilakunya menghasilkan hasil seragam yang murni merupakan hasil dari argumen typeclass. Dengan data families, kita dapat mengizinkan perilaku khusus yang diindeks pada tipe tersebut.  

Sebagai contoh, jika kita ingin membuat struktur vektor yang lebih kompleks (vektor bertopeng bit, vektor tuple, ...) yang mengekspos API yang seragam tetapi secara internal menangani perbedaan dalam tata letak datanya, kita dapat menggunakan keluarga data untuk mencapai hal ini:  
```
{-# LANGUAGE TypeFamilies #-}

import qualified Data.Vector.Unboxed as V

data family Array a
data instance Array Int       = IArray (V.Vector Int)
data instance Array Bool      = BArray (V.Vector Bool)
data instance Array (a,b)     = PArray (Array a) (Array b)
data instance Array (Maybe a) = MArray (V.Vector Bool) (Array a)

class IArray a where
  index :: Array a -> Int -> a

instance IArray Int where
  index (IArray xs) i = xs V.! i

instance IArray Bool where
  index (BArray xs) i = xs V.! i

-- Vector of pairs
instance (IArray a, IArray b) => IArray (a, b) where
  index (PArray xs ys) i = (index xs i, index ys i)

-- Vector of missing values
instance (IArray a) => IArray (Maybe a) where
  index (MArray bm xs) i =
    case bm V.! i of
      True  -> Nothing
      False -> Just $ index xs i
```

__Injektivitas__  
Fungsi tingkat tipe yang didefinisikan oleh keluarga tipe tidak selalu bersifat injektif ; fungsi tersebut dapat memetakan dua tipe input yang berbeda ke tipe output yang sama. Hal ini berbeda dengan perilaku konstruktor tipe (yang juga merupakan fungsi tingkat tipe) yang bersifat injektif.  

Misalnya, untuk konstruktor `Maybe`, `Maybe t1 = Maybe t2`ini menyiratkan bahwa `t1 = t2`.  
```
data Maybe a = Nothing | Just a
-- Maybe a ~ Maybe b  implies  a ~ b

type instance F Int = Bool
type instance F Char = Bool

-- F a ~ F b does not imply  a ~ b, in general
```

__Peran__  
Peran merupakan tingkat spesifikasi lebih lanjut untuk parameter variabel tipe dari tipe data.  
- nominal
- representational
- phantom  

Peran-peran tersebut ditambahkan ke dalam bahasa untuk mengatasi bug yang cukup menjengkelkan dan sudah lama ada terkait korespondensi antara newtype dan representasi runtime-nya. Perbedaan mendasar yang diperkenalkan oleh peran adalah adanya dua pengertian kesamaan tipe. Dua tipe secara nominal sama ketika mereka memiliki nama yang sama. Ini adalah kesamaan yang biasa terjadi di Haskell atau Core. Dua tipe secara representasional sama ketika mereka memiliki representasi yang sama. (Jika suatu tipe adalah higher-kinded, semua instansiasi yang secara nominal sama akan menghasilkan tipe yang secara representasional sama.)  
- nominal- Kedua jenis itu sama.
- representational- Kedua tipe tersebut memiliki representasi runtime yang sama.
  
```
{-# LANGUAGE GeneralizedNewtypeDeriving #-}
{-# LANGUAGE StandaloneDeriving #-}
{-# LANGUAGE TypeFamilies #-}

newtype Age = MkAge {unAge :: Int}

type family Inspect x

type instance Inspect Age = Int

type instance Inspect Int = Bool

class Boom a where
  boom :: a -> Inspect a

instance Boom Int where
  boom = (== 0)

deriving instance Boom Age

-- GHC 7.6.3 exhibits undefined behavior
failure = boom (MkAge 3)
-- -6341068275333450897
```
Peran biasanya disimpulkan secara otomatis, tetapi dengan RoleAnnotationsekstensi ini, peran dapat dianotasi secara manual. Kecuali dalam kasus-kasus langka, hal ini seharusnya tidak diperlukan meskipun bermanfaat untuk mengetahui apa yang terjadi di balik layar.
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE KindSignatures #-}
{-# LANGUAGE RoleAnnotations #-}

data Nat = Zero | Suc Nat

type role Vec nominal representational
data Vec :: Nat -> * -> * where
  Nil  :: Vec Zero a
  (:*) :: a -> Vec n a -> Vec (Suc n) a

type role App representational nominal
data App (f :: k -> *) (a :: k) = App (f a)

type role Mu nominal nominal
data Mu (f :: (k -> *) -> k -> *) (a :: k) = Roll (f (Mu f) a)

type role Proxy phantom
data Proxy (a :: k) = Proxy
```
Dengan:
```
coerce :: Coercible * a b => a -> b
class (~R#) k k a b => Coercible k a b
```
Lihat:  
- Data.Coerce
- Peran
- Peran: Fitur Baru di GHC

__Tidak Kosong__  
Daripada memiliki kasus-kasus yang terdegenerasi (dan seringkali parsial) dari banyak fungsi Prelude untuk mengakomodasi kasus null pada daftar, terkadang lebih baik untuk secara statis mencegah daftar kosong agar tidak pernah dibuat sebagai penghuni suatu tipe.  
```
infixr 5 :|, <|
data NonEmpty a = a :| [a]

head :: NonEmpty a -> a
toList :: NonEmpty a -> [a]
fromList :: [a] -> NonEmpty a
```
```
head :: NonEmpty a -> a
head ~(a :| _) = a
```
```
import Data.List.NonEmpty
import Prelude hiding (head, tail, foldl1)
import Data.Foldable (foldl1)

a :: NonEmpty Integer
a = fromList [1,2,3]
-- 1 :| [2,3]

b :: NonEmpty Integer
b = 1 :| [2,3]
-- 1 :| [2,3]

c :: NonEmpty Integer
c = fromList []
-- *** Exception: NonEmpty.fromList: empty list

d :: Integer
d = foldl1 (+) $ fromList [1..100]
-- 5050
```
__Bukti Manual__  
Salah satu hasil terpenting dalam ilmu komputer, korespondensi Curry-Howard , adalah hubungan bahwa proposisi logis dapat dimodelkan oleh tipe dan instansiasi tipe tersebut merupakan bukti dari proposisi ini. Program adalah bukti dan bukti adalah program.  
| Jenis | Logika |
| :--- | :--- |
| `A` | proposisi |
| `a : A` | bukti |
| `B(x)` | predikat |
| `Void` | `⊥` |
| `Unit` | `⊤` |
| `A + B` | `A ∨ B` |
| `A × B` | `A ∧ B` |
| `A -> B` | `A ⇒ B` |  

Dalam bahasa pemrograman dengan tipe dependen, kita dapat memanfaatkan hasil ini sepenuhnya. Di Haskell, kita tidak memiliki kekuatan yang diberikan oleh tipe dependen, tetapi masih dapat membuktikan hasil yang sepele. Misalnya, sekarang kita dapat memodelkan fungsi tingkat tipe untuk penjumlahan dan memberikan bukti kecil bahwa nol adalah identitas penjumlahan.  
```
P 0                   [ base step ]
∀n. P n  → P (1+n)    [ inductive step ]
-------------------
∀n. P(n)
```
```
Axiom 1: a + 0 = a
Axiom 2: a + suc b = suc (a + b)

  0 + suc a
= suc (0 + a)  [by Axiom 2]
= suc a        [Induction hypothesis]
∎
```
Jika diterjemahkan ke dalam Haskell, aksioma kita hanyalah definisi tipe dan rekursi atas tipe data induktif merupakan langkah induktif dari pembuktian kita.  
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE ExplicitForAll #-}
{-# LANGUAGE TypeOperators #-}

data Z
data S n

data SNat n where
  Zero :: SNat Z
  Succ :: SNat n -> SNat (S n)

data Eql a b where
  Refl :: Eql a a

type family Add m n
type instance Add Z n = n
type instance Add (S m) n = S (Add m n)

add :: SNat n -> SNat m -> SNat (Add n m)
add Zero     m = m
add (Succ n) m = Succ (add n m)

cong :: Eql a b -> Eql (f a) (f b)
cong Refl = Refl

-- ∀n. 0 + suc n = suc n
plus_suc :: forall n.  SNat n
         -> Eql (Add Z (S n)) (S n)
plus_suc Zero = Refl
plus_suc (Succ n) = cong (plus_suc n)

-- ∀n. 0 + n = n
plus_zero :: forall n. SNat n
         -> Eql (Add Z n) n
plus_zero Zero = Refl
plus_zero (Succ n) = cong (plus_zero n)
```
Dengan menggunakan TypeOperatorsekstensi ini, kita juga dapat menggunakan notasi infiks pada tingkat tipe.
```
data a :=: b where
  Refl :: a :=: a

cong :: a :=: b -> (f a) :=: (f b)
cong Refl = Refl

type family (n :: Nat) :+ (m :: Nat) :: Nat
type instance Zero     :+ m = m
type instance (Succ n) :+ m = Succ (n :+ m)

plus_suc :: forall n m. SNat n -> SNat m -> (n :+ (S m)) :=: (S (n :+ m))
plus_suc Zero m = Refl
plus_suc (Succ n) m = cong (plus_suc n m)
```

__Jenis Batasan__  
Implementasi GHC juga mengekspos predikat yang membatasi kuantifikasi di Haskell sebagai tipe itu sendiri, dengan -XConstraintKindsekstensi yang diaktifkan. Dengan menggunakan ekstensi ini, kita bekerja dengan batasan sebagai tipe kelas satu.  
```
Num :: * -> Constraint
Odd :: * -> Constraint
```
`type T1 a = (Num a, Ord a)`  
Himpunan batasan kosong ditunjukkan oleh () :: Constraint.  

Sebagai contoh yang dibuat-buat, jika kita ingin membuat Sizedkelas generik yang membawa serta batasan pada elemen-elemen kontainer yang dimaksud, kita dapat mencapainya dengan cukup mudah menggunakan type families.  
```
{-# LANGUAGE ConstrainedClassMethods #-}
{-# LANGUAGE ConstraintKinds #-}
{-# LANGUAGE TypeFamilies #-}

import Data.HashSet
import Data.Hashable
import GHC.Exts (Constraint)

type family Con a :: Constraint

type instance Con [a] = (Ord a, Eq a)

type instance Con (HashSet a) = (Hashable a)

class Sized a where
  gsize :: Con a => a -> Int

instance Sized [a] where
  gsize = length

instance Sized (HashSet a) where
  gsize = size
```
Salah satu kegunaan dari hal ini adalah untuk menangkap kamus typeclass yang dibatasi oleh suatu fungsi dan mereifikasikannya sebagai sebuah nilai.
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE ConstraintKinds #-}
{-# LANGUAGE KindSignatures #-}

import GHC.Exts (Constraint)

data Dict :: Constraint -> * where
  Dict :: (c) => Dict c

dShow :: Dict (Show a) -> a -> String
dShow Dict x = show x

dEqNum :: Dict (Eq a, Num a) -> a -> Bool
dEqNum Dict x = x == 0


fShow :: String
fShow = dShow Dict 10

fEqual :: Bool
fEqual = dEqNum Dict 0
```

__TypeFamilyDependencies__  
Secara historis, type family tidak bersifat injektif, artinya tidak dijamin memetakan elemen-elemen yang berbeda dari argumennya ke elemen yang sama dari hasilnya. Sintaksnya mirip dengan dependensi fungsional typeclass multiparameter karena tipe yang dihasilkan ditentukan secara unik oleh sekumpulan parameter type family.  
```
{-# LANGUAGE XTypeFamilyDependencies #-}

type family F a b c = (result :: k) | result -> a b c
type instance F Int  Char Bool = Bool
type instance F Char Bool Int  = Int
type instance F Bool Int  Char = Char
```  
Lihat:  
- Keluarga tipe injektif untuk Haskell

__Promosi__  
__Jenis yang Lebih Tinggi__  
Apa itu tipe-tipe berketurunan lebih tinggi?  

Sistem kind dalam Haskell unik dibandingkan dengan sebagian besar bahasa lain karena memungkinkan tipe data dibangun yang menerima tipe dan konstruktor tipe ke tipe lain. Sistem seperti itu dikatakan mendukung tipe kind yang lebih tinggi .  

Semua anotasi jenis dalam Haskell pasti menghasilkan suatu jenis *meskipun istilah apa pun di sebelah kiri mungkin merupakan jenis yang lebih tinggi ( * -> *).  

Contoh yang umum adalah Monad yang memiliki jenis * -> *. Tetapi kita juga telah melihat jenis yang lebih tinggi ini pada monad bebas.  
```
data Free f a where
  Pure :: a -> Free f a
  Free :: f (Free f a) -> Free f a

data Cofree f a where
  Cofree :: a -> f (Cofree f a) -> Cofree f a
```
```
Free :: (* -> *) -> * -> *
Cofree :: (* -> *) -> * -> *
```
Misalnya, Cofree Maybe auntuk beberapa model tipe monokind, adaftar yang tidak kosong dengan Maybe :: * -> *.
```
-- Cofree Maybe a is a non-empty list
testCofree :: Cofree Maybe Int
testCofree = (Cofree 1 (Just (Cofree 2 Nothing)))
```

__Polimorfisme Jenis__  
Fungsi tingkat nilai reguler yang mengambil sebuah fungsi dan menerapkannya pada sebuah argumen digeneralisasikan secara universal dengan cara Hindley-Milner yang biasa.
```
app :: forall a b. (a -> b) -> a -> b
app f a = f a
```
Namun ketika kita melakukan hal yang sama pada tingkat tipe, kita melihat bahwa kita kehilangan informasi tentang polimorfisme dari konstruktor yang diterapkan.  
```
-- TApp :: (* -> *) -> * -> *
data TApp f a = MkTApp (f a)
```
Mengaktifkan opsi ini `-XPolyKinds`memungkinkan variabel polimorfik pada tingkat jenis juga.
```
-- Default:   (* -> *) -> * -> *
-- PolyKinds: (k -> *) -> k -> *
data TApp f a = MkTApp (f a)

-- Default:   ((* -> *) -> (* -> *)) -> (* -> *)
-- PolyKinds: ((k -> *) -> (k -> *)) -> (k -> *)
data Mu f a = Roll (f (Mu f) a)

-- Default:   * -> *
-- PolyKinds: k -> *
data Proxy a = Proxy
```
Penggunaan tipe polikind Proxymemungkinkan kita untuk menuliskan fungsi kelas tipe pada konstruktor dengan aritas jenis yang sembarang.
```
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE GADTs #-}
{-# LANGUAGE KindSignatures #-}

data Proxy a = Proxy
data Rep = Rep

class PolyClass a where
  foo :: Proxy a -> Rep
  foo = const Rep

-- () :: *
-- [] :: * -> *
-- Either :: * -> * -> *

instance PolyClass ()
instance PolyClass []
instance PolyClass Either
```
Sebagai contoh, kita sekarang dapat menuliskan S Kkombinator polimorfik pada tingkat tipe.
```
{-# LANGUAGE PolyKinds #-}

newtype I (a :: *) = I a
newtype K (a :: *) (b :: k) = K a
newtype Flip (f :: k1 -> k2 -> *) (x :: k2) (y :: k1) = Flip (f y x)

unI :: I a -> a
unI (I x) = x

unK :: K a b -> a
unK (K x) = x

unFlip :: Flip f x y -> f y x
unFlip (Flip x) = x
```

__Jenis Data__  
Ekstensi ini `-XDataKinds`memungkinkan kita untuk merujuk pada konstruktor pada tingkat nilai dan tingkat tipe. Pertimbangkan tipe penjumlahan sederhana:
```
data S a b = L a | R b

-- S :: * -> * -> *
-- L :: a -> S a b
-- R :: b -> S a b
```
Dengan ekstensi yang diaktifkan, kita melihat bahwa konstruktor tipe kita sekarang secara otomatis dipromosikan sehingga Ldapat Rdilihat sebagai konstruktor data dari tipe tersebut Satau sebagai tipe Ldengan kind S.
```
{-# LANGUAGE DataKinds #-}

data S a b = L a | R b

-- S :: * -> * -> *
-- L :: * -> S * *
-- R :: * -> S * *
```
Konstruktor data yang dipromosikan dapat dirujuk dalam tanda tangan tipe dengan menambahkan tanda kutip tunggal di depannya. Yang juga penting adalah bahwa konstruktor yang dipromosikan ini tidak diekspor bersama modul secara default, tetapi instance sinonim tipe dapat dibuat untuk tipe yang dipromosikan yang dicentang dan diekspor secara langsung.  
```
data Foo = Bar | Baz
type Bar = 'Bar
type Baz = 'Baz
```
Dengan menggabungkan ini dengan type families, kita melihat bahwa kita dapat menulis fungsi tingkat tipe yang bermakna dengan mengangkat tipe ke tingkat kind.
```
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE DataKinds #-}

import Prelude hiding (Bool(..))

data Bool = False | True

type family Not (a :: Bool) :: Bool

type instance Not True = False
type instance Not False = True

false :: Not True ~ False => a
false = undefined

true :: Not False ~ True => a
true = undefined

-- Fails at compile time.
-- Couldn't match type 'False with 'True
invalid :: Not True ~ True => a
invalid = undefined
```

__Vektor yang Diindeks Ukuran__   
Dengan menggunakan struktur baru ini, kita dapat membuat Vectipe yang diparameterisasi oleh panjangnya serta tipe elemennya, karena sekarang kita memiliki bahasa jenis yang cukup kaya untuk mengkodekan tipe penerus dalam tanda tangan jenis dari tipe data aljabar umum.
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE KindSignatures #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE FlexibleContexts #-}

data Nat = Z | S Nat deriving (Eq, Show)

type Zero  = Z
type One   = S Zero
type Two   = S One
type Three = S Two
type Four  = S Three
type Five  = S Four

data Vec :: Nat -> * -> * where
  Nil :: Vec Z a
  Cons :: a -> Vec n a -> Vec (S n) a

instance Show a => Show (Vec n a) where
  show Nil         = "Nil"
  show (Cons x xs) = "Cons " ++ show x ++ " (" ++ show xs ++ ")"

class FromList n where
  fromList :: [a] -> Vec n a

instance FromList Z where
  fromList [] = Nil

instance FromList n => FromList (S n) where
  fromList (x:xs) = Cons x $ fromList xs


lengthVec :: Vec n a -> Nat
lengthVec Nil = Z
lengthVec (Cons x xs) = S (lengthVec xs)

zipVec :: Vec n a -> Vec n b -> Vec n (a,b)
zipVec Nil Nil = Nil
zipVec (Cons x xs) (Cons y ys) = Cons (x,y) (zipVec xs ys)

vec4 :: Vec Four Int
vec4 = fromList [0, 1, 2, 3]

vec5 :: Vec Five Int
vec5 = fromList [0, 1, 2, 3, 4]


example1 :: Nat
example1 = lengthVec vec4
-- S (S (S (S Z)))

example2 :: Vec Four (Int, Int)
example2 = zipVec vec4 vec4
-- Cons (0,0) (Cons (1,1) (Cons (2,2) (Cons (3,3) (Nil))))
```
Jadi sekarang, jika kita mencoba menggabungkan dua Vectipe dengan bentuk yang salah, kita akan mendapatkan kesalahan pada saat kompilasi tentang kesalahan selisih satu angka.
```
example2 = zipVec vec4 vec5
-- Couldn't match type 'S 'Z with 'Z
-- Expected type: Vec Four Int
--   Actual type: Vec Five Int
```
Teknik yang sama dapat kita gunakan untuk membuat kontainer yang diindeks secara statis oleh flag kosong atau tidak kosong, sehingga jika kita mencoba mengambil elemen pertama dari daftar kosong, kita akan mendapatkan kesalahan kompilasi, atau dengan kata lain kita berkewajiban untuk membuktikan kepada kompiler bahwa argumen yang kita berikan kepada fungsi head tidak kosong.
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE FlexibleContexts #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE GADTs #-}
{-# LANGUAGE KindSignatures #-}

data Size = Empty | NonEmpty

data List a b where
  Nil :: List Empty a
  Cons :: a -> List b a -> List NonEmpty a

head' :: List NonEmpty a -> a
head' (Cons x _) = x

example1 :: Int
example1 = head' (1 `Cons` (2 `Cons` Nil))

-- Cannot match type Empty with NonEmpty
example2 :: Int
example2 = head' Nil
```
```
Couldn't match type None with Many
Expected type: List NonEmpty Int
  Actual type: List Empty Int
```
Lihat:  
- Memberikan promosi kepada Haskell

__Angka Tingkat Tipe__  
Literal tipe GHC juga dapat digunakan sebagai pengganti aritmatika Peano eksplisit.  
GHC 7.6 sangat konservatif dalam melakukan reduksi, GHC 7.8 jauh lebih tidak konservatif dan dapat menyelesaikan banyak kendala tingkat tipe yang melibatkan bilangan asli tetapi terkadang masih membutuhkan sedikit dorongan.
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE KindSignatures #-}
{-# LANGUAGE TypeOperators #-}

import GHC.TypeLits

data Vec :: Nat -> * -> * where
  Nil :: Vec 0 a
  Cons :: a -> Vec n a -> Vec (1 + n) a

-- GHC 7.6 will not reduce
-- vec3 :: Vec (1 + (1 + (1 + 0))) Int

vec3 :: Vec 3 Int
vec3 = 0 `Cons` (1 `Cons` (2 `Cons` Nil))
```
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE KindSignatures #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE FlexibleContexts #-}

import GHC.TypeLits
import Data.Type.Equality

data Foo :: Nat -> * where
  Small    :: (n <= 2)  => Foo n
  Big      :: (3 <= n) => Foo n

  Empty    :: ((n == 0) ~ True) => Foo n
  NonEmpty :: ((n == 0) ~ False) => Foo n

big :: Foo 10
big = Big

small :: Foo 2
small = Small

empty :: Foo 0
empty = Empty

nonempty :: Foo 3
nonempty = NonEmpty
```
Lihat: Literal Tingkat Tipe  

__String Tingkat Tipe__  
Sejak GHC 8.0, kita dapat bekerja dengan nilai string tingkat tipe yang direpresentasikan pada tingkat tipe seperti halnya Symboldengan kind Symbol. GHC.TypeLitsModul ini mendefinisikan serangkaian typeclass untuk mengangkat nilai-nilai ini ke dan dari tingkat nilai serta membandingkan dan menghitung nilai-nilai tersebut pada tingkat tipe.  
```
symbolVal :: forall n proxy. KnownSymbol n => proxy n -> String
type family AppendSymbol (m :: Symbol) (n :: Symbol) :: Symbol
type family CmpSymbol (m :: Symbol) (n :: Symbol) :: Ordering
sameSymbol :: (KnownSymbol a, KnownSymbol b) => Proxy a -> Proxy b -> Maybe (a :~: b)
```
Ini dapat digunakan untuk memberi tag pada data spesifik di tingkat tipe dengan informasi waktu kompilasi yang dikodekan dalam string. Misalnya, kita dapat membangun sistem satuan sederhana yang memungkinkan kita untuk melampirkan satuan pada besaran numerik dan melakukan analisis dimensi dasar.  
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE TypeOperators #-}

import GHC.TypeLits

data Tagged (l :: Symbol) a = Tag a
  deriving (Show)

m :: Tagged "m" Double
m = Tag 10.0

s :: Tagged "s" Double
s = Tag 20.0

divUnits ::
  Fractional a =>
  Tagged u1 a ->
  Tagged u2 a ->
  Tagged (u1 `AppendSymbol` u2) a
divUnits (Tag x) (Tag y) = Tag (x / y)

addUnits ::
  (Num a, u1 `CmpSymbol` u2 ~ 'EQ) =>
  Tagged u1 a ->
  Tagged u2 a ->
  Tagged u1 a
addUnits (Tag x) (Tag y) = Tag (x + y)
```

__Kesalahan Kustom__  
Mulai GHC 8.0, kami memiliki kemampuan untuk menyediakan kesalahan tipe kustom menggunakan keluarga tipe. Pesan-pesan itu sendiri terhubung ke GHC dan diekspresikan menggunakan tipe data kecil yang terdapat di`GHC.TypeLits`  
```
data ErrorMessage where
  Text :: Symbol -> ErrorMessage
  ShowType :: t -> ErrorMessage

  -- Put two messages next to each other
  (:<>:) :: ErrorMessage -> ErrorMessage -> ErrorMessage

  -- Put two messages on top of each other
  (:$$:) :: ErrorMessage -> ErrorMessage -> ErrorMessage
```
Jika salah satu ekspresi ini ditemukan dalam tanda tangan suatu ekspresi, GHC akan melaporkan pesan kesalahan dalam bentuk:
```
example.hs:1:1: error:
    • My custom error message line 1.
    • My custom error message line 2.
    • In the expression: example
      In an equation for ‘foo’: foo = ECoerce (EFloat 3) (EInt 4)
```
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE UndecidableInstances #-}

import GHC.TypeLits

instance-- Error Message

  TypeError
    ( Text "Equality is not defined for functions"
        :$$: (ShowType a :<>: Text " -> " :<>: ShowType b)
    ) =>
  -- Instance head
  Eq (a -> b)
  where
  (==) = undefined

-- Fail when we try to equate two functions
example = id == id
```
Contoh yang kurang dibuat-buat adalah membuat DSL tertanam yang aman tipe dan memberlakukan invarian tentang semantik pada tingkat tipe. Kita telah mampu melakukan hal semacam ini menggunakan GADT dan keluarga tipe untuk beberapa waktu, tetapi pelaporan kesalahannya sangat buruk. Dengan versi 8.0, kita dapat memiliki keluarga tipe yang mengeluarkan kesalahan tipe yang bermanfaat yang mencerminkan apa yang sebenarnya salah dan mengintegrasikannya ke dalam GHC.
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE UndecidableInstances #-}

import GHC.TypeLits

type family Coerce a b where
  Coerce Int Int     = Int
  Coerce Float Float = Float
  Coerce Int Float   = Float
  Coerce Float Int   = TypeError (Text "Cannot cast to smaller type")

data Expr a where
  EInt    :: Int -> Expr Int
  EFloat  :: Float -> Expr Float
  ECoerce :: Expr b -> Expr c -> Expr (Coerce b c)

foo :: Expr Int
foo = ECoerce (EFloat 3) (EInt 4)
```

__Kesamaan Tipe__  
Melanjutkan tema membangun bukti yang lebih rumit di Haskell, GHC 7.8 baru-baru ini merilis `Data.Type.Equality`modul yang menyediakan serangkaian operasi tingkat tipe yang diperluas untuk mengekspresikan kesamaan tipe sebagai nilai, batasan, dan boolean yang dipromosikan.  
```
(~)   :: k -> k -> Constraint
(==)  :: k -> k -> Bool
(<=)  :: Nat -> Nat -> Constraint
(<=?) :: Nat -> Nat -> Bool
(+)   :: Nat -> Nat -> Nat
(-)   :: Nat -> Nat -> Nat
(*)   :: Nat -> Nat -> Nat
(^)   :: Nat -> Nat -> Nat
```
```
(:~:)     :: k -> k -> *
Refl      :: a1 :~: a1
sym       :: (a :~: b) -> b :~: a
trans     :: (a :~: b) -> (b :~: c) -> a :~: c
castWith  :: (a :~: b) -> a -> b
gcastWith :: (a :~: b) -> (a ~ b => r) -> r
```
Dengan ini, kita memiliki bahasa yang jauh lebih kuat untuk menulis batasan yang dapat diperiksa pada waktu kompilasi, dan mekanisme yang nantinya memungkinkan kita untuk menulis bukti yang lebih canggih.
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE ConstraintKinds #-}

import GHC.TypeLits
import Data.Type.Equality

type Not a b = ((b == a) ~ False)

restrictUnit :: Not () a => a -> a
restrictUnit = id

restrictChar :: Not Char a => a -> a
restrictChar = id
```

__Proksi__  
Penggunaan polimorfisme jenis dengan tipe hantu memungkinkan kita untuk mengekspresikan tipe Proxy yang dihuni oleh satu konstruktor tanpa argumen tetapi dengan variabel tipe hantu polimorfik yang membawa tipe sembarang.  
```
{-# LANGUAGE PolyKinds #-}

-- | A concrete, poly-kinded proxy type
data Proxy t = Proxy
```
```
import Data.Proxy

a :: Proxy ()
a = Proxy

b :: Proxy 3
b = Proxy

c :: Proxy "symbol"
c = Proxy

d :: Proxy Maybe
d = Proxy

e :: Proxy (Maybe ())
e = Proxy
```
Dalam kasus di mana kita biasanya meneruskan sebuah objek undefinedsebagai saksi dari kamus typeclass, kita dapat meneruskan objek Proxy yang membawa tipe phantom tanpa perlu menggunakan bottom. Dengan menggunakan variabel tipe terlingkup, kita kemudian dapat beroperasi dengan parameter phantom dan memanipulasinya di mana pun diperlukan.
```
t1 :: a
t1 = (undefined :: a)

t2 :: Proxy a
t2 Proxy :: Proxy a
```

__Sintaks yang Dipromosikan__  
Kita telah melihat konstruktor dipromosikan menggunakan DataKinds, tetapi seperti halnya pada tingkat nilai, GHC juga memungkinkan kita beberapa sintaksis yang lebih mudah untuk list dan tuple, alih-alih menggunakan cons dan pair secara eksplisit. Hal ini dimungkinkan dengan ekstensi -XTypeOperatorsyang memperkenalkan sintaks list dan tuple dengan aritas sembarang pada tingkat tipe.  
```
data HList :: [*] -> * where
  HNil  :: HList '[]
  HCons :: a -> HList t -> HList (a ': t)

data Tuple :: (*,*) -> * where
  Tuple :: a -> b -> Tuple '(a,b)
```
Dengan menggunakan ini, kita dapat membangun berbagai macam objek tingkat tipe komposit.
```
λ: :kind 1
1 :: Nat

λ: :kind "foo"
"foo" :: Symbol

λ: :kind [1,2,3]
[1,2,3] :: [Nat]

λ: :kind [Int, Bool, Char]
[Int, Bool, Char] :: [*]

λ: :kind Just [Int, Bool, Char]
Just [Int, Bool, Char] :: Maybe [*]

λ: :kind '("a", Int)
(,) Symbol *

λ: :kind [ '("a", Int), '("b", Bool) ]
[ '("a", Int), '("b", Bool) ] :: [(,) Symbol *]
```

__Tipe Singleton__  
Tipe singleton adalah tipe dengan satu nilai tunggal. Tipe singleton dapat dibangun dengan berbagai cara menggunakan GADT atau dengan keluarga data.
```
data instance Sing (a :: Nat) where
  SZ :: Sing 'Z
  SS :: Sing n -> Sing ('S n)

data instance Sing (a :: Maybe k) where
  SNothing :: Sing 'Nothing
  SJust :: Sing x -> Sing ('Just x)

data instance Sing (a :: Bool) where
  STrue :: Sing True
  SFalse :: Sing False
```  
__Promoted Naturals__  
| Tingkat nilai | Tingkat tipe | Model |
| :--- | :--- | :---: |
| `SZ` | `Sing 'Z` | `0` |
| `SS SZ` | `Sing ('S 'Z)` | `1` |
| `SS (SS SZ)` | `Sing ('S ('S 'Z))` | `2` |  

__Boolean yang Dipromosikan__  
| Tingkat nilai | Tingkat tipe | Model |
| :--- | :--- | :---: |
| `SFalse` | `Sing 'False` | `False` |
| `STrue` | `Sing 'True` | `True` |  

__Dipromosikan Mungkin__  
| Tingkat nilai | Tingkat tipe | Model |
| :--- | :--- | :---: |
| `SJust a` | `Sing (SJust 'a)` | `Just a` |
| `SNothing` | `Sing Nothing` | `Nothing` |  

Tipe singleton merupakan bagian integral dari industri rumahan kecil yang memalsukan tipe dependen di Haskell, yaitu membangun tipe dengan istilah yang didasarkan pada nilai. Tipe singleton adalah cara untuk "menipu" dengan memodelkan pemetaan antara tipe dan nilai sebagai properti struktural dari tipe tersebut.
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE RankNTypes #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE KindSignatures #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE StandaloneDeriving #-}
{-# LANGUAGE TypeSynonymInstances #-}
{-# LANGUAGE FlexibleContexts #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE UndecidableInstances #-}

import Data.Proxy
import GHC.Exts (Any)
import Prelude hiding (succ)

data Nat = Z | S Nat

-- kind-indexed data family
data family Sing (a :: k)

data instance Sing (a :: Nat) where
  SZ :: Sing 'Z
  SS :: Sing n -> Sing ('S n)

data instance Sing (a :: Maybe k) where
  SNothing :: Sing 'Nothing
  SJust :: Sing x -> Sing ('Just x)

data instance Sing (a :: Bool) where
  STrue :: Sing True
  SFalse :: Sing False

data Fin (n :: Nat) where
  FZ :: Fin (S n)
  FS :: Fin n -> Fin (S n)

data Vec a n where
  Nil  :: Vec a Z
  Cons :: a -> Vec a n -> Vec a (S n)

class SingI (a :: k) where
  sing :: Sing a

instance SingI Z where
  sing = SZ

instance SingI n => SingI (S n) where
  sing = SS sing

deriving instance Show Nat
deriving instance Show (SNat a)
deriving instance Show (SBool a)
deriving instance Show (Fin a)
deriving instance Show a => Show (Vec a n)

type family (m :: Nat) :+ (n :: Nat) :: Nat where
  Z :+ n = n
  S m :+ n = S (m :+ n)

type SNat (k :: Nat) = Sing k
type SBool (k :: Bool) = Sing k
type SMaybe (b :: a) (k :: Maybe a) = Sing k

size :: Vec a n -> SNat n
size Nil         = SZ
size (Cons x xs) = SS (size xs)

forget :: SNat n -> Nat
forget SZ = Z
forget (SS n) = S (forget n)

natToInt :: Integral n => Nat -> n
natToInt Z     = 0
natToInt (S n) = natToInt n + 1

intToNat :: (Integral a, Ord a) => a -> Nat
intToNat 0 = Z
intToNat n = S $ intToNat (n - 1)

sNatToInt :: Num n => SNat x -> n
sNatToInt SZ     = 0
sNatToInt (SS n) = sNatToInt n + 1

index :: Fin n -> Vec a n -> a
index FZ (Cons x _)      = x
index (FS n) (Cons _ xs) = index n xs


test1 :: Fin (S (S (S Z)))
test1 = FS (FS FZ)

test2 :: Int
test2 = index FZ (1 `Cons` (2 `Cons` Nil))

test3 :: Sing ('Just ('S ('S Z)))
test3 = SJust (SS (SS SZ))

test4 :: Sing ('S ('S Z))
test4 = SS (SS SZ)

-- polymorphic constructor SingI
test5 :: Sing ('S ('S Z))
test5 = sing
```
Tipe singleton bawaan yang disediakan GHC.TypeLitsmemiliki implementasi yang berguna di mana nilai tingkat tipe dapat direfleksikan ke tingkat nilai dan kembali ke tingkat tipe, meskipun dalam kondisi eksistensial.
```
someNatVal :: Integer -> Maybe SomeNat
someSymbolVal :: String -> SomeSymbol

natVal :: KnownNat n => proxy n -> Integer
symbolVal :: KnownSymbol n => proxy n -> String
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE TypeOperators #-}

import Data.Proxy
import GHC.TypeLits

a :: Integer
a = natVal (Proxy :: Proxy 1)
-- 1

b :: String
b = symbolVal (Proxy :: Proxy "foo")
-- "foo"

c :: Integer
c = natVal (Proxy :: Proxy (2 + 3))
-- 5
```

__Keluarga Tipe Tertutup__  
Dalam keluarga tipe yang telah kita gunakan sejauh ini (disebut keluarga tipe terbuka), tidak ada konsep pengurutan persamaan yang terlibat dalam fungsi tingkat tipe. Keluarga tipe dapat diperluas di titik mana pun dalam kode, resolusi hanya berjalan secara berurutan melalui definisi yang tersedia. Keluarga tipe tertutup memungkinkan deklarasi alternatif yang memungkinkan kasus dasar untuk resolusi, memungkinkan kita untuk benar-benar menulis fungsi rekursif atas tipe.  

Sebagai contoh, pertimbangkan jika kita ingin menulis sebuah fungsi yang menghitung argumen dalam tipe suatu fungsi dan mereifikasinya pada tingkat nilai.  
```
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE UndecidableInstances #-}

import Data.Proxy
import GHC.TypeLits

type family Count (f :: *) :: Nat where
  Count (a -> b) = 1 + (Count b)
  Count x = 1

type Fn1 = Int -> Int
type Fn2 = Int -> Int -> Int -> Int

fn1 :: Integer
fn1 = natVal (Proxy :: Proxy (Count Fn1))
-- 2

fn2 :: Integer
fn2 = natVal (Proxy :: Proxy (Count Fn2))
-- 4
```
Beragamnya fungsi yang sekarang dapat kita tuliskan cukup luar biasa, memungkinkan kita untuk menulis logika yang bermakna pada tingkat tipe data.
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE ScopedTypeVariables #-}
{-# LANGUAGE UndecidableInstances #-}

import GHC.TypeLits
import Data.Proxy
import Data.Type.Equality

-- Type-level functions over type-level lists.

type family Reverse (xs :: [k]) :: [k] where
  Reverse '[] = '[]
  Reverse xs = Rev xs '[]

type family Rev (xs :: [k]) (ys :: [k]) :: [k] where
  Rev '[] i = i
  Rev (x ': xs) i = Rev xs (x ': i)

type family Length (as :: [k]) :: Nat where
  Length '[] = 0
  Length (x ': xs) = 1 + Length xs

type family If (p :: Bool) (a :: k) (b :: k) :: k where
  If True a b = a
  If False a b = b

type family Concat (as :: [k]) (bs :: [k]) :: [k] where
  Concat a '[] = a
  Concat '[] b = b
  Concat (a ': as) bs = a ': Concat as bs

type family Map (f :: a -> b) (as :: [a]) :: [b] where
  Map f '[] = '[]
  Map f (x ': xs) = f x ': Map f xs

type family Sum (xs :: [Nat]) :: Nat where
  Sum '[] = 0
  Sum (x ': xs) = x + Sum xs

ex1 :: Reverse [1,2,3] ~ [3,2,1] => Proxy a
ex1 = Proxy

ex2 :: Length [1,2,3] ~ 3 => Proxy a
ex2 = Proxy

ex3 :: (Length [1,2,3]) ~ (Length (Reverse [1,2,3])) => Proxy a
ex3 = Proxy

-- Reflecting type level computations back to the value level.
ex4 :: Integer
ex4 = natVal (Proxy :: Proxy (Length (Concat [1,2,3] [4,5,6])))
-- 6

ex5 :: Integer
ex5 = natVal (Proxy :: Proxy (Sum [1,2,3]))
-- 6

-- Couldn't match type ‘2’ with ‘1’
ex6 :: Reverse [1,2,3] ~ [3,1,2] => Proxy a
ex6 = Proxy
```
Hasil dari fungsi keluarga tipe tidak harus dikategorikan sebagai kinded atau kinded (*). Misalnya, penggunaan Nat atau Constraint diperbolehkan.
```
type family Elem (a :: k) (bs :: [k]) :: Constraint where
  Elem a (a ': bs) = (() :: Constraint)
  Elem a (b ': bs) = a `Elem` bs

type family Sum (ns :: [Nat]) :: Nat where
  Sum '[] = 0
  Sum (n ': ns) = n + Sum ns
```

__Jenis Keluarga Tipe Terindeks__  
Sama seperti typeclass yang biasanya diindeks berdasarkan tipe, type family juga dapat diindeks berdasarkan kind dengan kind yang diberikan sebagai tanda tangan kind eksplisit pada variabel tipe.  
```
type family (a :: k) == (b :: k) :: Bool
type instance a == b = EqStar a b
type instance a == b = EqArrow a b
type instance a == b = EqBool a b

type family EqStar (a :: *) (b :: *) where
  EqStar a a = True
  EqStar a b = False

type family EqArrow (a :: k1 -> k2) (b :: k1 -> k2) where
  EqArrow a a = True
  EqArrow a b = False

type family EqBool a b where
  EqBool True  True  = True
  EqBool False False = True
  EqBool a     b     = False

type family EqList a b where
  EqList '[]        '[]        = True
  EqList (h1 ': t1) (h2 ': t2) = (h1 == h2) && (t1 == t2)
  EqList a          b          = False

type family a && b where
  True && True = True
  a    && a    = False
```

__HLists__  
Daftar heterogen adalah daftar cons yang tipenya secara statis mengkodekan tipe terurut dari nilainya.
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE GADTs #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE KindSignatures #-}

infixr 5 :::

data HList (ts :: [ * ]) where
  Nil :: HList '[]
  (:::) :: t -> HList ts -> HList (t ': ts)

-- Take the head of a non-empty list with the first value as Bool type.
headBool :: HList (Bool ': xs) -> Bool
headBool hlist = case hlist of
  (a ::: _) -> a

hlength :: HList x -> Int
hlength Nil = 0
hlength (_ ::: b) = 1 + (hlength b)


tuple :: (Bool, (String, (Double, ())))
tuple = (True, ("foo", (3.14, ())))

hlist :: HList '[Bool, String , Double , ()]
hlist = True ::: "foo" ::: 3.14 ::: () ::: Nil
```
Tentu saja ini langsung menimbulkan pertanyaan tentang bagaimana mencetak daftar tersebut ke dalam string jika terdapat heterogenitas tipe. Dalam hal ini, kita dapat menggunakan famili tipe yang dikombinasikan dengan jenis batasan untuk menerapkan Show pada parameter HLists guna menghasilkan batasan agregat bahwa semua tipe dalam HList dapat ditampilkan (Showable), dan kemudian menurunkan instance Show.
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE KindSignatures #-}
{-# LANGUAGE ConstraintKinds #-}
{-# LANGUAGE UndecidableInstances #-}

import GHC.Exts (Constraint)

infixr 5 :::

data HList (ts :: [ * ]) where
  Nil :: HList '[]
  (:::) :: t -> HList ts -> HList (t ': ts)

type family Map (f :: a -> b) (xs :: [a]) :: [b]
type instance Map f '[] = '[]
type instance Map f (x ': xs) = f x ': Map f xs

type family Constraints (cs :: [Constraint]) :: Constraint
type instance Constraints '[] = ()
type instance Constraints (c ': cs) = (c, Constraints cs)

type AllHave (c :: k -> Constraint) (xs :: [k]) = Constraints (Map c xs)

showHList :: AllHave Show xs => HList xs -> [String]
showHList Nil = []
showHList (x ::: xs) = (show x) : showHList xs

instance AllHave Show xs => Show (HList xs) where
  show = show . showHList

example1 :: HList '[Bool, String , Double , ()]
example1 = True ::: "foo" ::: 3.14 ::: () ::: Nil
-- ["True","\"foo\"","3.14","()"]
```

__Kamus Tingkat Tipe__  
Sebagian besar diskusi tentang promosi ini menimbulkan pertanyaan apakah kita dapat membuat struktur data pada tingkat tipe untuk menyimpan informasi pada waktu kompilasi. Misalnya, daftar asosiasi tingkat tipe dapat digunakan untuk memodelkan pemetaan antara simbol tingkat tipe dan tipe lain yang dapat dipromosikan. Bersama dengan famili tipe, kita dapat menuliskan fungsi penelusuran dan pencarian tingkat tipe.  
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE RankNTypes #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE KindSignatures #-}
{-# LANGUAGE ConstraintKinds #-}
{-# LANGUAGE UndecidableInstances #-}

import GHC.TypeLits
import Data.Proxy
import Data.Type.Equality

type family If (p :: Bool) (a :: k) (b :: k) :: k where
  If True a b = a
  If False a b = b

type family Lookup (k :: a) (ls :: [(a, b)]) :: Maybe b where
  Lookup k '[] = 'Nothing
  Lookup k ('(a, b) ': xs) = If (a == k) ('Just b) (Lookup k xs)

type M = [
    '("a", 1)
  , '("b", 2)
  , '("c", 3)
  , '("d", 4)
  ]

type K = "a"
type (!!) m (k :: Symbol) a = (Lookup k m) ~ Just a

value :: Integer
value = natVal ( Proxy :: (M !! "a") a => Proxy a )
```
Jika kita meminta GHC untuk memperluas tanda tangan tipe, kita dapat melihat implementasi eksplisit dari fungsi pencarian peta tingkat tipe.
```
(!!)
  :: If
       (GHC.TypeLits.EqSymbol "a" k)
       ('Just 1)
       (If
          (GHC.TypeLits.EqSymbol "b" k)
          ('Just 2)
          (If
             (GHC.TypeLits.EqSymbol "c" k)
             ('Just 3)
             (If (GHC.TypeLits.EqSymbol "d" k) ('Just 4) 'Nothing)))
     ~ 'Just v =>
     Proxy k -> Proxy v
```

__Bukti Lanjutan__  
Sekarang setelah kita memiliki vektor yang diindeks berdasarkan panjangnya, mari kita tulis fungsi kebalikannya, seberapa sulitkah itu?  

Jadi, kita tuliskan sesuatu seperti ini:  
```
reverseNaive :: forall n a. Vec a n -> Vec a n
reverseNaive xs = go Nil xs -- Error: n + 0 != n
  where
    go :: Vec a m -> Vec a n -> Vec a (n :+ m)
    go acc Nil = acc
    go acc (Cons x xs) = go (Cons x acc) xs -- Error: n + succ m != succ (n + m)
```
Saat menjalankan kode ini, kita menemukan bahwa GHC tidak menyukai dua baris kode berikut:
```
Couldn't match type ‘n’ with ‘n :+ 'Z’
    Expected type: Vec a n
      Actual type: Vec a (n :+ 'Z)

Could not deduce ((n1 :+ 'S m) ~ 'S (n1 :+ m))
    Expected type: Vec a1 (k :+ m)
      Actual type: Vec a1 (n1 :+ 'S m)
```  
Saat kita menguraikan elemen-elemen dari vektor, kita akan melakukan banyak aritmatika tingkat tipe pada indeks saat kita menggabungkan bagian-bagian vektor secara terbalik, tetapi sebagai konsekuensinya kita menemukan bahwa GHC akan mengalami beberapa kesalahan penyatuan karena tidak mengetahui sifat-sifat aritmatika dasar dari bilangan asli. Yaitu bahwa forall n. n + 0 = 0 dan forall n m. n + (1 + m) = 1 + (n + m). Yang tentu saja seharusnya tidak terjadi mengingat kita telah membangun sistem pada tingkat tipe yang secara intuitif memodelkan aritmatika, tetapi GHC hanyalah kompiler yang bodoh, ia tidak dapat secara otomatis menyimpulkan isomorfisme antara bilangan asli dan bilangan Peano.  

Jadi, di setiap lokasi panggilan ini, kita sekarang memiliki kewajiban pembuktian untuk membangun istilah pembuktian. Ingat dari diskusi kita tentang kesamaan proposisional dari GADT bahwa kita sebenarnya memiliki mekanisme untuk membangun hal ini sekarang.  
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE KindSignatures #-}
{-# LANGUAGE ExplicitForAll #-}

import Data.Type.Equality

data Nat = Z | S Nat

data SNat n where
  Zero :: SNat Z
  Succ :: SNat n -> SNat (S n)

data Vec :: * -> Nat -> * where
  Nil :: Vec a Z
  Cons :: a -> Vec a n -> Vec a (S n)

instance Show a => Show (Vec a n) where
  show Nil         = "Nil"
  show (Cons x xs) = "Cons " ++ show x ++ " (" ++ show xs ++ ")"

type family (m :: Nat) :+ (n :: Nat) :: Nat where
  Z :+ n = n
  S m :+ n = S (m :+ n)

-- (a ~ b) implies (f a ~ f b)
cong :: a :~: b -> f a :~: f b
cong Refl = Refl

-- (a ~ b) implies (f a) implies (f b)
subst :: a :~: b -> f a -> f b
subst Refl = id

plus_zero :: forall n. SNat n -> (n :+ Z) :~: n
plus_zero Zero = Refl
plus_zero (Succ n) = cong (plus_zero n)

plus_suc :: forall n m. SNat n -> SNat m -> (n :+ (S m)) :~: (S (n :+ m))
plus_suc Zero m = Refl
plus_suc (Succ n) m = cong (plus_suc n m)

size :: Vec a n -> SNat n
size Nil         = Zero
size (Cons _ xs) = Succ $ size xs

reverse :: forall n a. Vec a n -> Vec a n
reverse xs = subst (plus_zero (size xs)) $ go Nil xs
  where
    go :: Vec a m -> Vec a k -> Vec a (k :+ m)
    go acc Nil = acc
    go acc (Cons x xs) = subst (plus_suc (size xs) (size acc)) $ go (Cons x acc) xs

append :: Vec a n -> Vec a m -> Vec a (n :+ m)
append (Cons x xs) ys = Cons x (append xs ys)
append Nil         ys = ys

vec :: Vec Int (S (S (S Z)))
vec = 1 `Cons` (2 `Cons` (3 `Cons` Nil))

test :: Vec Int (S (S (S Z)))
test = Main.reverse vec
```
Kita mungkin mempertimbangkan apakah kita dapat menghindari penggunaan trik singleton dan hanya menggunakan bilangan asli tingkat tipe, dan secara teknis pendekatan ini seharusnya layak meskipun tampaknya pemecah bilangan asli di GHC 7.8 dapat menentukan beberapa properti tetapi bukan yang dibutuhkan untuk menyelesaikan bukti bilangan asli untuk fungsi kebalikannya.
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE ExplicitForAll #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE UndecidableInstances #-}

import Prelude hiding (Eq)
import GHC.TypeLits
import Data.Type.Equality

type Z = 0

type family S (n :: Nat) :: Nat where
  S n = n + 1

-- Yes!
eq_zero :: Z :~: Z
eq_zero = Refl

-- Yes!
zero_plus_one :: (Z + 1) :~: (1 + Z)
zero_plus_one = Refl

-- Yes!
plus_zero :: forall n. (n + Z) :~: n
plus_zero = Refl

-- Yes!
plus_one :: forall n. (n + S Z) :~: S n
plus_one = Refl

-- No.
plus_suc :: forall n m. (n + (S m)) :~: (S (n + m))
plus_suc = Refl
```
Perlu dicatat bahwa mungkin ada cara untuk melakukan ini di GHC 7.6 yang belum saya ketahui. Di GHC 7.10, ada beberapa perubahan yang direncanakan pada solver yang seharusnya dapat menyelesaikan masalah ini. Secara khusus, ada rencana untuk mengizinkan ekstensi sistem tipe yang dapat dipasang (pluggable) yang dapat mengalihkan jenis masalah ini ke solver SMT pihak ketiga yang dapat menyelesaikan jenis relasi numerik ini dan mengembalikan informasi ini kembali ke pemeriksa tipe GHC.  

Sebagai catatan tambahan, ini adalah transliterasi langsung dari bukti yang setara di Agda, yang dicapai melalui metode yang sama tetapi tanpa kerumitan untuk mengatasi kurangnya tipe dependen.
```
module Vector where

infixr 10 _∷_

data ℕ : Set where
  zero : ℕ
  suc  : ℕ → ℕ

{-# BUILTIN NATURAL ℕ    #-}
{-# BUILTIN ZERO    zero #-}
{-# BUILTIN SUC     suc  #-}

infixl 6 _+_

_+_ : ℕ → ℕ → ℕ
0 + n = n
suc m + n = suc (m + n)

data Vec (A : Set) : ℕ → Set where
  []  : Vec A 0
  _∷_ : ∀ {n} → A → Vec A n → Vec A (suc n)

_++_ : ∀ {A n m} → Vec A n → Vec A m → Vec A (n + m)
[] ++ ys = ys
(x ∷ xs) ++ ys = x ∷ (xs ++ ys)

infix 4 _≡_

data _≡_ {A : Set} (x : A) : A → Set where
  refl : x ≡ x

subst : {A : Set} → (P : A → Set) → ∀{x y} → x ≡ y → P x → P y
subst P refl p = p

cong : {A B : Set} (f : A → B) → {x y : A} → x ≡ y → f x ≡ f y
cong f refl = refl

vec : ∀ {A} (k : ℕ) → Set
vec {A} k = Vec A k

plus_zero : {n : ℕ} → n + 0 ≡ n 
plus_zero {zero}  = refl
plus_zero {suc n} = cong suc plus_zero

plus_suc : {n : ℕ} → n + (suc 0) ≡ suc n 
plus_suc {zero}  = refl
plus_suc {suc n} = cong suc (plus_suc {n})

reverse : ∀ {A n} → Vec A n → Vec A n
reverse []       = []
reverse {A} {suc n} (x ∷ xs) = subst vec (plus_suc {n}) (reverse xs ++ (x ∷ []))
```

__Liquid Haskell__  
LiquidHaskell adalah ekstensi untuk sistem tipe GHC yang menambahkan kemampuan untuk tipe penyempurnaan menggunakan sintaks anotasi. Tanda tangan tipe fungsi dapat diperiksa oleh pihak eksternal untuk semantik tipe yang lebih kaya daripada yang disediakan GHC secara default, termasuk pola yang tidak lengkap dan properti aritmatika kompleks yang memerlukan pemecah SMT eksternal untuk diverifikasi. Misalnya, LiquidHaskell dapat memverifikasi secara statis bahwa fungsi yang beroperasi pada suatu tipe data Maybe aselalu menghasilkan tipe data yang sama, Justatau bahwa fungsi aritmatika selalu menghasilkan bilangan bulat positif genap.  

LiquidHaskell menganalisis modul dan memenuhi kewajiban pembuktian kepada pemecah SMT untuk melihat apakah kondisi tersebut dapat dipenuhi. Hal ini memungkinkan kita untuk membuktikan tidak adanya serangkaian kesalahan terkait keamanan memori, pengecualian aritmatika, dan aliran informasi.  

Anda memerlukan salah satu dari perangkat lunak berikut: Microsoft Research Z3 SMT solver atau Stanford CVC4 SMT solver .  

Untuk Linux:  
```
sudo apt install z3 # z3
sudo apt install cvc4 # cvc4
```
Untuk Mac:
```
brew tap z3 # z3
brew tap cvc4/cvc4 # cvc4
brew install cvc4/cvc4/cvc4
```
Kemudian instal LiquidHaskell baik dengan Cabal atau Stack:
```
# Run one of the following
cabal install liquidhaskell
stack install liquidhaskell
```
Kemudian, setelah kerangka kerja LiquidHaskell terpasang, Anda dapat memberi anotasi pada modul Haskell Anda dengan tipe penyempurnaan dan menjalankannya.liquid  
```
import Prelude hiding (mod, gcd)

{-@ mod :: a:Nat -> b:{v:Nat| 0 < v} -> {v:Nat | v < b} @-}
mod :: Int -> Int -> Int
mod a b
  | a < b = a
  | otherwise = mod (a - b) b

{-@ gcd :: a:Nat -> b:{v:Nat | v < a} -> Int @-}
gcd :: Int -> Int -> Int
gcd a 0 = a
gcd a b = gcd b (a `mod` b)
```
Modul tersebut dapat dijalankan melalui pemecah masalah menggunakan liquidalat baris perintah.
```
$ liquid example.hs
Done solving.

**** DONE:  solve **************************************************************


**** DONE:  annotate ***********************************************************


**** RESULT: SAFE **************************************************************
```
Untuk menjalankan Liquid Haskell pada proyek Cabal, Anda dapat menyertakan direktori cabal dengan memberikan cabaldir flag dan kemudian menyertakan direktori sumber yang berisi kode aplikasi Anda. Anda dapat menentukan spesifikasi tambahan untuk modul eksternal dengan menyertakan specfolder yang berisi modul LH khusus beserta definisinya.

Contoh modul spesifikasi.
```
module spec MySpec where

import GHC.Base
import GHC.Integer
import Data.Foldable

assume length :: Data.Foldable.Foldable f => xs:f a -> {v:Nat | v = len xs}
```
Untuk menjalankan pemeriksa pada proyek Anda:
`$ liquid -f --cabaldir -i src -i spec src/*.hs`  

Untuk dokumentasi yang lebih lengkap dan contoh penggunaan lainnya, lihat dokumentasi resmi:  
- Dokumentasi Liquid Haskell

__Generik__  
Haskell memiliki beberapa teknik untuk pembuatan kelas tipe secara otomatis untuk berbagai tugas yang sebagian besar terdiri dari pembuatan kode boilerplate, seperti:  
- Pencetakan Cantik
- Kesetaraan
- Serialisasi
- Pemesanan
- Penelusuran

__Umum__  
Metode paling modern dalam pemrograman generik menggunakan keluarga tipe untuk mencapai metode yang lebih baik dalam menurunkan properti struktural dari kelas tipe arbitrer. Generik mengimplementasikan kelas tipe dengan tipe terkait Rep(Representasi) bersama dengan sepasang fungsi yang membentuk invers dua sisi (isomorfisme) untuk mengkonversi ke dan dari tipe terkait dan tipe turunan yang dimaksud.   
```
class Generic a where
  type Rep a
  from :: a -> Rep a
  to :: Rep a -> a

class Datatype d where
  datatypeName :: t d f a -> String
  moduleName :: t d f a -> String

class Constructor c where
  conName :: t c f a -> String
```
GHC.Generics mendefinisikan sekumpulan tipe bernama untuk memodelkan berbagai properti struktural tipe yang tersedia di Haskell.
```
-- | Sums: encode choice between constructors
infixr 5 :+:
data (:+:) f g p = L1 (f p) | R1 (g p)

-- | Products: encode multiple arguments to constructors
infixr 6 :*:
data (:*:) f g p = f p :*: g p

-- | Tag for M1: datatype
data D
-- | Tag for M1: constructor
data C

-- | Constants, additional parameters and recursion of kind *
newtype K1 i c p = K1 { unK1 :: c }

-- | Meta-information (constructor names, etc.)
newtype M1 i c f p = M1 { unM1 :: f p }

-- | Type synonym for encoding meta-information for datatypes
type D1 = M1 D

-- | Type synonym for encoding meta-information for constructors
type C1 = M1 C
```
Dengan menggunakan mekanisme deriving, GHC dapat menghasilkan instance Generic ini secara otomatis untuk kita. Jika kita menuliskannya secara manual untuk tipe sederhana, mungkin akan terlihat seperti ini:
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE TypeOperators #-}

import GHC.Generics

data Animal
  = Dog
  | Cat

instance Generic Animal where
  type
    Rep Animal =
      D1 ( 'MetaData "Animal" "Main" "main" 'False )
         ( C1 ( 'MetaCons "Dog" 'PrefixI 'False)
           U1 :+: C1 ( 'MetaCons "Cat" 'PrefixI 'False) U1
         )

  from Dog = M1 (L1 (M1 U1))
  from Cat = M1 (R1 (M1 U1))

  to (M1 (L1 (M1 U1))) = Dog
  to (M1 (R1 (M1 U1))) = Cat

data T_Animal -- Animal type
data C_Dog -- Dog Constructor
data C_Cat -- Cat Constructor

instance Datatype T_Animal where
  datatypeName _ = "Animal"
  moduleName _ = "Main"
  packageName _ = "main"

instance Constructor C_Dog where
  conName _ = "Dog"

instance Constructor C_Cat where
  conName _ = "Cat"
```
Dengan menggunakan kind!GHCi, kita dapat melihat tipe keluarga Repyang terkait dengan sebuah instance Generic.
```
λ: :kind! Rep Animal
Rep Animal :: * -> *
= M1 D T_Animal (M1 C C_Dog U1 :+: M1 C C_Cat U1)

λ: :kind! Rep ()
Rep () :: * -> *
= M1 D GHC.Generics.D1() (M1 C GHC.Generics.C1_0() U1)

λ: :kind! Rep [()]
Rep [()] :: * -> *
= M1
    D
    GHC.Generics.D1[]
    (M1 C GHC.Generics.C1_0[] U1
     :+: M1
           C
           GHC.Generics.C1_1[]
           (M1 S NoSelector (K1 R ()) :*: M1 S NoSelector (K1 R [()])))
```
Nah, bagian yang cerdasnya adalah, alih-alih menulis fungsi generik kita di atas tipe data, kita malah menuliskannya di atas Rep dan kemudian mereifikasi hasilnya menggunakan from. Jadi, untuk versi yang setara dengan default Haskell Eqyang menggunakan derivasi generik, kita bisa menulis:
```
class GEq' f where
  geq' :: f a -> f a -> Bool

instance GEq' U1 where
  geq' _ _ = True

instance (GEq c) => GEq' (K1 i c) where
  geq' (K1 a) (K1 b) = geq a b

instance (GEq' a) => GEq' (M1 i c a) where
  geq' (M1 a) (M1 b) = geq' a b

-- Equality for sums.
instance (GEq' a, GEq' b) => GEq' (a :+: b) where
  geq' (L1 a) (L1 b) = geq' a b
  geq' (R1 a) (R1 b) = geq' a b
  geq' _      _      = False

-- Equality for products.
instance (GEq' a, GEq' b) => GEq' (a :*: b) where
  geq' (a1 :*: b1) (a2 :*: b2) = geq' a1 a2 && geq' b1 b2
```
Untuk mengakomodasi dua metode penulisan kelas (turunan generik atau implementasi kustom), kita dapat menggunakan DefaultSignaturesekstensi untuk memungkinkan pengguna mengosongkan fungsi typeclass dan mengacu pada Generic atau mendefinisikan fungsi mereka sendiri.
```
{-# LANGUAGE DefaultSignatures #-}

class GEq a where
  geq :: a -> a -> Bool

  default geq :: (Generic a, GEq' (Rep a)) => a -> a -> Bool
  geq x y = geq' (from x) (from y)
```
Sekarang siapa pun yang menggunakan pustaka kami hanya perlu menurunkan Generic dan membuat instance kosong dari instance typeclass kami tanpa perlu menulis kode berulang apa pun GEq.  

Berikut contoh lengkap untuk mendapatkan generik kesamaan:
```
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE FlexibleContexts #-}
{-# LANGUAGE DefaultSignatures #-}

import GHC.Generics

-- Auxiliary class
class GEq' f where
  geq' :: f a -> f a -> Bool

instance GEq' U1 where
  geq' _ _ = True

instance (GEq c) => GEq' (K1 i c) where
  geq' (K1 a) (K1 b) = geq a b

instance (GEq' a) => GEq' (M1 i c a) where
  geq' (M1 a) (M1 b) = geq' a b

instance (GEq' a, GEq' b) => GEq' (a :+: b) where
  geq' (L1 a) (L1 b) = geq' a b
  geq' (R1 a) (R1 b) = geq' a b
  geq' _      _      = False

instance (GEq' a, GEq' b) => GEq' (a :*: b) where
  geq' (a1 :*: b1) (a2 :*: b2) = geq' a1 a2 && geq' b1 b2

--
class GEq a where
  geq :: a -> a -> Bool
  default geq :: (Generic a, GEq' (Rep a)) => a -> a -> Bool
  geq x y = geq' (from x) (from y)

-- Base equalities
instance GEq Char where geq = (==)
instance GEq Int where geq = (==)
instance GEq Float where geq = (==)

-- Equalities derived from structure of (:+:) and (:*:)
instance GEq a => GEq (Maybe a)
instance (GEq a, GEq b) => GEq (a,b)

main :: IO ()
main = do
  print $ geq 2 (3 :: Int)
  print $ geq 'a' 'b'
  print $ geq (Just 'a') (Just 'a')
  print $ geq ('a','b') ('a', 'b')
```
Lihat:  
- Kelas Memasak dengan Pemrograman Generik Tipe Data
- Pemrograman Generik Tipe Data di Haskell
- turunan generik
  
__Turunan Generik__  
Dengan menggunakan Generics, banyak pustaka umum menyediakan mekanisme untuk mendapatkan instance typeclass umum. Beberapa contoh di dunia nyata:  

Pustaka hashable memungkinkan kita untuk menurunkan fungsi hashing.
```
{-# LANGUAGE DeriveGeneric #-}

import GHC.Generics (Generic)
import Data.Hashable

data Color = Red | Green | Blue deriving (Generic, Show)

instance Hashable Color where

example1 :: Int
example1 = hash Red
-- 839657738087498284

example2 :: Int
example2 = hashWithSalt 0xDEADBEEF Red
-- 62679985974121021
```
Pustaka sereal memungkinkan kita untuk secara otomatis memperoleh representasi biner.
```
{-# LANGUAGE DeriveGeneric #-}

import Data.Word
import Data.ByteString
import Data.Serialize

import GHC.Generics

data Val = A [Val] | B [(Val, Val)] | C
  deriving (Generic, Show)

instance Serialize Val where

encoded :: ByteString
encoded = encode (A [B [(C, C)]])
-- "\NUL\NUL\NUL\NUL\NUL\NUL\NUL\NUL\SOH\SOH\NUL\NUL\NUL\NUL\NUL\NUL\NUL\SOH\STX\STX"

bytes :: [Word8]
bytes = unpack encoded
-- [0,0,0,0,0,0,0,0,1,1,0,0,0,0,0,0,0,1,2,2]

decoded :: Either String Val
decoded = decode encoded
```
Pustaka aeson memungkinkan kita untuk mendapatkan representasi JSON untuk instance JSON.
```
{-# LANGUAGE DeriveGeneric #-}
{-# LANGUAGE OverloadedStrings #-}

import Data.Aeson
import GHC.Generics

data Point = Point { _x :: Double, _y :: Double }
   deriving (Show, Generic)

instance FromJSON Point
instance ToJSON Point

example1 :: Maybe Point
example1 = decode "{\"x\":3.0,\"y\":-1.0}"

example2 = encode $ Point 123.4 20
```
Lihat: Mekanisme Derivasi Generik untuk Haskell  

__Generik Tingkat Tinggi__  
Dengan menggunakan antarmuka yang sama, GHC.Generics menyediakan typeclass terpisah untuk generic dengan jenis yang lebih tinggi (higher-kinded generics).  
```
class Generic1 f where
  type Rep1 f :: * -> *
  from1  :: f a -> (Rep1 f) a
  to1    :: (Rep1 f) a -> f a
```
Jadi misalnya Maybememiliki Rep1bentuk:
```
type instance Rep1 Maybe
  = D1
      GHC.Generics.D1Maybe
      (C1 C1_0Maybe U1
       :+: C1 C1_1Maybe (S1 NoSelector Par1))
```

__Dapat diketik__  
Kelas ini Typeabledapat digunakan untuk membuat informasi tipe saat runtime untuk tipe apa pun.  
```
typeOf :: Typeable a => a -> TypeRep
{-# LANGUAGE DeriveDataTypeable #-}

import Data.Typeable

data Animal = Cat | Dog deriving Typeable
data Zoo a = Zoo [a] deriving Typeable

equal :: (Typeable a, Typeable b) => a -> b -> Bool
equal a b = typeOf a == typeOf b

example1 :: TypeRep
example1 = typeOf Cat
-- Animal

example2 :: TypeRep
example2 = typeOf (Zoo [Cat, Dog])
-- Zoo Animal

example3 :: TypeRep
example3 = typeOf ((1, 6.636e-34, "foo") :: (Int, Double, String))
-- (Int,Double,[Char])

example4 :: Bool
example4 = equal False ()
-- False
```
Dengan menggunakan instance Typeable, kita dapat menuliskan fungsi konversi tipe yang aman, yang dapat digunakan dengan aman unsafeCastdan memberikan bukti bahwa tipe yang dihasilkan sesuai dengan input.
```
cast :: (Typeable a, Typeable b) => a -> Maybe b
cast x
  | typeOf x == typeOf ret = Just ret
  | otherwise = Nothing
  where
    ret = unsafeCast x
```
Secara historis, perlu dicatat bahwa menulis kelas Typeable sendiri saat ini dimungkinkan di GHC 7.6, tetapi hal ini memungkinkan kita untuk memperkenalkan perilaku berbahaya yang dapat menyebabkan crash, dan sebaiknya tidak dilakukan kecuali oleh GHC sendiri. Mulai versi 7.8, GHC melarang instance Typeable yang ditulis secara manual. Mulai versi 7.10, fitur -XAutoDeriveTypeableini diaktifkan secara default.  
Lihat: Typeable dan Data di Haskell  

__Tipe Dinamis__  
Karena kita memiliki cara untuk menanyakan informasi tipe saat runtime, kita dapat menggunakan mekanisme ini untuk mengimplementasikan suatu Dynamictipe. Hal ini memungkinkan kita untuk membungkus setiap monotipe ke dalam tipe seragam yang dapat diteruskan ke fungsi apa pun yang menerima tipe Dinamis, yang kemudian dapat membongkar nilai yang mendasarinya dengan cara yang aman secara tipe.
```
toDyn :: Typeable a => a -> Dynamic
fromDyn :: Typeable a => Dynamic -> a -> a
fromDynamic :: Typeable a => Dynamic -> Maybe a
cast :: (Typeable a, Typeable b) => a -> Maybe b
```
```
import Data.Dynamic
import Data.Maybe

dynamicBox :: Dynamic
dynamicBox = toDyn (6.62 :: Double)

example1 :: Maybe Int
example1 = fromDynamic dynamicBox
-- Nothing

example2 :: Maybe Double
example2 = fromDynamic dynamicBox
-- Just 6.62

example3 :: Int
example3 = fromDyn dynamicBox 0
-- 0

example4 :: Double
example4 = fromDyn dynamicBox 0.0
-- 6.62
```
Di GHC 7.8, kelas Typeable bersifat polykinded sehingga fungsi polimorfik dapat diterapkan pada fungsi dan tipe dengan kind yang lebih tinggi.  

Penggunaan Dynamic agak jarang, kecuali dalam kasus-kasus tertentu yang berkaitan dengan memori eksternal dan antarmuka FFI. Menggunakannya untuk logika bisnis dianggap sebagai kode yang kurang baik. Pertimbangkan solusi yang lebih umum.  

__Data__  
Sama seperti Typeable yang memungkinkan kita membuat informasi tipe saat runtime, kelas Data memungkinkan kita untuk merefleksikan informasi tentang struktur tipe data ke runtime sesuai kebutuhan.
```
class Typeable a => Data a where
  gfoldl  :: (forall d b. Data d => c (d -> b) -> d -> c b)
          -> (forall g. g -> c g)
          -> a
          -> c a

  gunfold :: (forall b r. Data b => c (b -> r) -> c r)
          -> (forall r. r -> c r)
          -> Constr
          -> c a

  toConstr :: a -> Constr
  dataTypeOf :: a -> DataType
  gmapQl :: (r -> r' -> r) -> r -> (forall d. Data d => d -> r') -> a -> r
```
Tipe untuk gfoldldan gunfoldagak membingungkan (dan bergantung pada RankNTypes), cara terbaik untuk memahaminya adalah dengan melihat beberapa contoh. Pertama, kasus paling sederhana, tipe penjumlahan sederhana Animalakan menghasilkan kode berikut:  
`data Animal = Cat | Dog deriving Typeable`  
```
instance Data Animal where
  gfoldl k z Cat = z Cat
  gfoldl k z Dog = z Dog

  gunfold k z c
    = case constrIndex c of
        1 -> z Cat
        2 -> z Dog

  toConstr Cat = cCat
  toConstr Dog = cDog

  dataTypeOf _ = tAnimal

tAnimal :: DataType
tAnimal = mkDataType "Main.Animal" [cCat, cDog]

cCat :: Constr
cCat = mkConstr tAnimal "Cat" [] Prefix

cDog :: Constr
cDog = mkConstr tAnimal "Dog" [] Prefix
```
Untuk tipe data dengan kontainer yang tidak kosong, kita mendapatkan sesuatu yang sedikit lebih menarik. Pertimbangkan tipe data list:
```
instance Data a => Data [a] where
  gfoldl _ z []     = z []
  gfoldl k z (x:xs) = z (:) `k` x `k` xs

  toConstr []    = nilConstr
  toConstr (_:_) = consConstr

  gunfold k z c
    = case constrIndex c of
        1 -> z []
        2 -> k (k (z (:)))

  dataTypeOf _ = listDataType

nilConstr :: Constr
nilConstr = mkConstr listDataType "[]" [] Prefix

consConstr :: Constr
consConstr = mkConstr listDataType "(:)" [] Infix

listDataType :: DataType
listDataType = mkDataType "Prelude.[]" [nilConstr,consConstr]
```
Jika kita perhatikan, gfoldlData memiliki implementasi fungsi yang memungkinkan kita untuk menjalankan aplikatif pada elemen-elemen konstruktor dengan menerapkan fungsi kpada setiap elemen dan menerapkannya zpada spine. Misalnya, lihat juga contoh untuk 2-tuple:
```
instance (Data a, Data b) => Data (a,b) where
  gfoldl k z (a,b) = z (,) `k` a `k` b

  toConstr (_,_) = tuple2Constr

  gunfold k z c
    = case constrIndex c of
      1 -> k (k (z (,)))

  dataTypeOf _  = tuple2DataType

tuple2Constr :: Constr
tuple2Constr = mkConstr tuple2DataType "(,)" [] Infix

tuple2DataType :: DataType
tuple2DataType = mkDataType "Prelude.(,)" [tuple2Constr]
```
Ini cukup bagus, sekarang dalam typeclass yang sama kita memiliki cara generik untuk memeriksa Datainstance apa pun dan menulis logika yang bergantung pada struktur dan tipe subtermnya. Kita sekarang dapat menulis fungsi yang memungkinkan kita untuk menelusuri instance Data yang sembarang dan mengubah nilai berdasarkan pencocokan pola pada tipe runtime. Jadi mari kita tulis fungsi overyang menaikkan nilai suatu Valuetipe untuk n-tuple dan list.
```
{-# LANGUAGE DeriveDataTypeable #-}

import Data.Data
import Control.Monad.Identity
import Control.Applicative

data Animal = Cat | Dog deriving (Data, Typeable)

newtype Val = Val Int deriving (Show, Data, Typeable)

incr :: Typeable a => a -> a
incr = maybe id id (cast f)
  where f (Val x) = Val (x * 100)

over :: Data a => a -> a
over x = runIdentity $ gfoldl cont base (incr x)
  where
    cont k d = k <*> (pure $ over d)
    base = pure


example1 :: Constr
example1 = toConstr Dog
-- Dog

example2 :: DataType
example2 = dataTypeOf Cat
-- DataType {tycon = "Main.Animal", datarep = AlgRep [Cat,Dog]}

example3 :: [Val]
example3 = over [Val 1, Val 2, Val 3]
-- [Val 100,Val 200,Val 300]

example4 :: (Val, Val, Val)
example4 = over (Val 1, Val 2, Val 3)
-- (Val 100,Val 200,Val 300)
```
Kita juga dapat menulis operasi generik, misalnya untuk menghitung jumlah parameter dalam suatu tipe data.
```
numHoles :: Data a => a -> Int
numHoles = gmapQl (+) 0 (const 1)

example1 :: Int
example1 = numHoles (1,2,3,4,5,6,7)
-- 7

example2 :: Int
example2 = numHoles (Just 3)
-- 1
```

__Uniplate__  
Uniplate adalah pustaka generik untuk menulis penelusuran dan transformasi untuk struktur data sembarang. Pustaka ini sangat berguna untuk menulis transformasi AST dan sistem penulisan ulang.  
```
plate :: from -> Type from to
(|*)  :: Type (to -> from) to -> to -> Type from to
(|-)  :: Type (item -> from) to -> item -> Type from to

descend   :: Uniplate on => (on -> on) -> on -> on
transform :: Uniplate on => (on -> on) -> on -> on
rewrite   :: Uniplate on => (on -> Maybe on) -> on -> on
```
Fungsi ini descendakan menerapkan sebuah fungsi ke setiap turunan langsung dari suatu ekspresi dan kemudian menggabungkannya kembali menjadi ekspresi induk.  

Fungsi ini transform akan melakukan transformasi bottom-up satu kali pada semua suku dalam ekspresi.  

Fungsi ini rewriteakan melakukan transformasi menyeluruh dari semua suku dalam ekspresi ke titik tetap, menggunakan Maybe untuk menandakan penghentian.  
```
import Data.Generics.Uniplate.Direct

data Expr a
  = Fls
  | Tru
  | Var a
  | Not (Expr a)
  | And (Expr a) (Expr a)
  | Or  (Expr a) (Expr a)
  deriving (Show, Eq)

instance Uniplate (Expr a) where
  uniplate (Not f)     = plate Not |* f
  uniplate (And f1 f2) = plate And |* f1 |* f2
  uniplate (Or f1 f2)  = plate Or |* f1 |* f2
  uniplate x           = plate x

simplify :: Expr a -> Expr a
simplify = transform simp
 where
   simp (Not (Not f)) = f
   simp (Not Fls) = Tru
   simp (Not Tru) = Fls
   simp x = x

reduce :: Show a => Expr a -> Expr a
reduce = rewrite cnf
  where
    -- double negation
    cnf (Not (Not p)) = Just p

    -- de Morgan
    cnf (Not (p `Or` q))  = Just $ (Not p) `And` (Not q)
    cnf (Not (p `And` q)) = Just $ (Not p) `Or` (Not q)

    -- distribute conjunctions
    cnf (p `Or` (q `And` r)) = Just $ (p `Or` q) `And` (p `Or` r)
    cnf ((p `And` q) `Or` r) = Just $ (p `Or` q) `And` (p `Or` r)
    cnf _ = Nothing


example1 :: Expr String
example1 = simplify (Not (Not (Not (Not (Var "a")))))
-- Var "a"

example2 :: [String]
example2 = [a | Var a <- universe ex]
  where
    ex = Or (And (Var "a") (Var "b")) (Not (And (Var "c") (Var "d")))
-- ["a","b","c","d"]

example3 :: Expr String
example3 = reduce $ ((a `And` b) `Or` (c `And` d)) `Or` e
  where
    a = Var "a"
    b = Var "b"
    c = Var "c"
    d = Var "d"
    e = Var "e"
```
Alternatifnya, instance Uniplate dapat diturunkan secara otomatis dari instance Data tanpa perlu menulis instance Uniplate secara eksplisit. Pendekatan ini memiliki sedikit overhead dibandingkan dengan instance yang ditulis secara manual.
```
import Data.Data
import Data.Typeable
import Data.Generics.Uniplate.Data

data Expr a
  = Fls
  | Tru
  | Lit a
  | Not (Expr a)
  | And (Expr a) (Expr a)
  | Or (Expr a) (Expr a)
  deriving (Data, Typeable, Show, Eq)
```

__Biplate__  
Biplate merupakan generalisasi dari plate di mana tipe target tidak selalu sama dengan tipe sumber; ia menggunakan typeclass multiparameter untuk menunjukkan subtipe dari sub-target. Semua fungsi Uniplate memiliki bentuk biplate umum yang setara.
```
descendBi   :: Biplate from to => (to -> to) -> from -> from
transformBi :: Biplate from to => (to -> to) -> from -> from
rewriteBi   :: Biplate from to => (to -> Maybe to) -> from -> from

descendBiM   :: (Monad m, Biplate from to) => (to -> m to) -> from -> m from
transformBiM :: (Monad m, Biplate from to) => (to -> m to) -> from -> m from
rewriteBiM   :: (Monad m, Biplate from to) => (to -> m (Maybe to)) -> from -> m from
```
```
{-# LANGUAGE MultiParamTypeClasses #-}
{-# LANGUAGE FlexibleContexts #-}

import Data.Generics.Uniplate.Direct

type Name = String

data Expr
  = Var Name
  | Lam Name Expr
  | App Expr Expr
  deriving Show

data Stmt
  = Decl [Stmt]
  | Let Name Expr
  deriving Show

instance Uniplate Expr where
  uniplate (Var x  ) = plate Var |- x
  uniplate (App x y) = plate App |* x |* y
  uniplate (Lam x y) = plate Lam |- x |* y

instance Biplate Expr Expr where
  biplate = plateSelf

instance Uniplate Stmt where
  uniplate (Decl x  ) = plate Decl ||* x
  uniplate (Let x y) = plate Let |-  x |- y

instance Biplate Stmt Stmt where
  biplate = plateSelf

instance Biplate Stmt Expr where
  biplate (Decl x) = plate Decl ||+ x
  biplate (Let x y) = plate Let |- x |* y

rename :: Name -> Name -> Expr -> Expr
rename from to = rewrite f
  where
    f (Var a) | a == from = Just (Var to)
    f (Lam a b) | a == from = Just (Lam to b)
    f _ = Nothing

s, k, sk :: Expr
s = Lam "x" (Lam "y" (Lam "z" (App (App (Var "x") (Var "z")) (App (Var "y") (Var "z")))))
k = Lam "x" (Lam "y" (Var "x"))
sk = App s k

m :: Stmt
m = descendBi f $ Decl [ (Let "s" s) , Let "k" k , Let "sk" sk ]
  where
    f = rename "x" "a"
      . rename "y" "b"
      . rename "z" "c"
```

__Matematika__  
__Menara Numerik__  
Struktur menara numerik Haskell tidak biasa dan menjadi sumber kebingungan bagi para pemula. Haskell adalah salah satu dari sedikit bahasa yang menggabungkan literal kelebihan beban bertipe statis tanpa mekanisme untuk "konversi" yang sering ditemukan di bahasa lain.  

Untuk menambah kebingungan, literal numerik di Haskell diurai menjadi sebuah fungsi dari typeclass numerik yang menghasilkan nilai polimorfik yang dapat diinstansiasi ke instance apa pun dari typeclass tersebut Numdi Fractionaltempat pemanggilan, tergantung pada tipe yang disimpulkan.  

Untuk menggunakan metafora yang lugas, kita pada dasarnya menempatkan sebuah objek di dalam sebuah lubang dan ukuran serta bentuk lubang tersebut menentukan objek yang kita tempatkan di sana. Ini sangat berbeda dengan bahasa pemrograman lain di mana literal numerik seperti 2.718itu dikodekan secara permanen dalam kompiler sebagai tipe tertentu (double atau semacamnya) dan kita melakukan casting nilai tersebut saat runtime menjadi sesuatu yang lebih kecil atau lebih besar sesuai kebutuhan.  
```
42 :: Num a => a
fromInteger (42 :: Integer)

2.71 :: Fractional a => a
fromRational (2.71 :: Rational)
```
Hierarki typeclass numerik didefinisikan sebagai berikut:  
```
class Num a
class (Num a, Ord a) => Real a
class Num a => Fractional a
class (Real a, Enum a) => Integral a
class (Real a, Fractional a) => RealFrac a
class Fractional a => Floating a
class (RealFrac a, Floating a) => RealFloat a
```
Konversi antara tipe numerik konkret (dari: kolom kiri, ke: baris atas) dilakukan dengan beberapa fungsi generik.  
| | Ganda | Mengambang | Int | Kata | Bilangan bulat | Rasional |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Ganda | `id` | `dari Rational` | `potong` | `potong` | `potong` | `toRational` |
| Mengambang | `dari Rational` | `id` | `potong` | `potong` | `potong` | `toRational` |
| Int | `dariIntegral` | `dariIntegral` | `id` | `dariIntegral` | `dariIntegral` | `dariIntegral` |
| Kata | `dariIntegral` | `dariIntegral` | `dariIntegral` | `id` | `dariIntegral` | `dariIntegral` |
| Bilangan bulat | `dariIntegral` | `dariIntegral` | `dariIntegral` | `dariIntegral` | `id` | `dariIntegral` |
| Rasional | `dari Rational` | `dari Rational` | `potong` | `potong` | `potong` | `id` |  

__Bilangan Bulat GMP__  
Tipe Integerdata di GHC diimplementasikan oleh libgmppustaka aritmatika presisi sembarang GMP ( ). Tidak seperti Inttipe data lainnya, ukuran nilai Integer hanya dibatasi oleh memori yang tersedia.
```
λ: (2^64 :: Int)
0
λ: (2^64 :: Integer)
18446744073709551616
```
Yang paling penting libgmpadalah libgmp merupakan salah satu dari sedikit pustaka yang dihubungkan secara dinamis dengan biner Haskell yang telah dikompilasi. Pustaka alternatif integer-simpledapat dihubungkan sebagai pengganti libgmp.  

__Bilangan Kompleks__  
Haskell mendukung aritmatika dengan bilangan kompleks melalui tipe data Complex dari Data.Complexmodul tersebut. Argumen pertama adalah bagian riil, sedangkan argumen kedua adalah bagian imajiner. Tipe ini memiliki satu parameter dan mewarisi komponen kelas tipe numeriknya (Num, Fractional, Floating) dari tipe parameter ini. 
```
-- 1 + 2i
let complex = 1 :+ 2
data Complex a = a :+ a
mkPolar :: RealFloat a => a -> a -> Complex a
```
Instans Num untuk Complexhanya didefinisikan jika parameter dari Complexmerupakan instans dari RealFloat.
```
λ: 0 :+ 1
0 :+ 1 :: Complex Integer

λ: (0 :+ 1) + (1 :+ 0)
1.0 :+ 1.0 :: Complex Integer

λ: exp (0 :+ 2 * pi)
1.0 :+ (-2.4492935982947064e-16) :: Complex Double

λ: mkPolar 1 (2*pi)
1.0 :+ (-2.4492935982947064e-16) :: Complex Double

λ: let f x n = (cos x :+ sin x)^n
λ: let g x n = cos (n*x) :+ sin (n*x)
```  

__Tipe Desimal & Ilmiah__  
Scientific menyediakan angka presisi sembarang yang direpresentasikan menggunakan notasi ilmiah. Konstruktor menerima argumen Integer dengan ukuran sembarang untuk digit dan Int untuk eksponen. Alternatifnya, nilai dapat diuraikan dari String atau dikonversi dari Double/Float.
```
scientific :: Integer -> Int -> Scientific
fromFloatDigits :: RealFloat a => a -> Scientific
```
```
import Data.Scientific

c , h, g, a, k :: Scientific
c = scientific 299792458 (0) -- Speed of light
h = scientific 662606957 (-42) -- Planck's constant
g = scientific 667384 (-16) -- Gravitational constant
a = scientific 729735257 (-11) -- Fine structure constant
k = scientific 268545200 (-9) -- Khinchin-Levy Constant

tau :: Scientific
tau = fromFloatDigits (2 * pi)

maxDouble64 :: Double
maxDouble64 = read "1.7976931348623159e308"

-- Infinity

maxScientific :: Scientific
maxScientific = read "1.7976931348623159e308"
-- 1.7976931348623159e308
```

__Aritmatika Polinomial__  
Pustaka standar untuk bekerja dengan polinomial simbolik adalah polypustaka tersebut. Pustaka ini menyediakan antarmuka untuk bekerja dengan polinomial univariat yang didukung oleh pustaka vektor yang efisien. Hal ini memungkinkan kita untuk memanipulasi dan melakukan operasi aritmatika pada polinomial univariat secara efisien.  

Sebagai contoh, kita dapat membuat instansi polinomial simbolik, menulis aturan rekurensi dan generator di atasnya, serta memfaktorkannya.  
```
import Data.Poly

abel :: VPoly Integer
abel = X ^ 5 - X + 1

fibPoly :: Integer -> VPoly Integer
fibPoly 0 = 0
fibPoly 1 = 1
fibPoly n = X * fibPoly (n - 1) + fibPoly (n - 2)

division :: (VPoly Double, VPoly Double)
division = gcdExt (X ^ 3 - 2 * X ^ 2 - 4) (X - 3)
```
Lihat: poli  

__Kombinatorika__  
Combinat adalah pustaka standar Haskell untuk melakukan perhitungan kombinatorial. Pustaka ini menyediakan berbagai fungsi untuk menghitung:  
- Permutasi & Kombinasi
- Grup Kepang
- Partisi Bilangan Bulat
- Young's Tableux
- Jalur Kisi  
Lihat: Kombinasi  

__Teori Bilangan__  
Arithmoi adalah pustaka teori bilangan standar untuk Haskell. Pustaka ini menyediakan fungsi untuk menghitung operasi teori bilangan umum yang digunakan dalam kombinator dan aplikasi kriptografi di Haskell. Termasuk:  
- Akar kuadrat modular
- Inversi Möbius
- Terutama Pengujian
- Fungsi Riemann Zeta
- Algoritma Rho Pollard
- Simbol Jacobi
- Fungsi Meijer-G
```
import Data.Maybe
import Math.NumberTheory.ArithmeticFunctions
import Math.NumberTheory.Moduli.Sqrt
import Math.NumberTheory.Primes
import Math.NumberTheory.Zeta

-- Riemann zeta function
exampleZeta :: Double
exampleZeta = zetas 1e-10 !! 10

-- Euler totient function
exampleEuler :: Integer
exampleEuler = totient 25

-- Ramanujan tau function
exampleRamanujan :: Integer
exampleRamanujan = ramanujan 16

-- Primality testing
examplePrimality :: Maybe (Prime Integer)
examplePrimality = isPrime 2147483647

-- Square roots moduluo prime
exampleSqrt :: [Integer]
exampleSqrt = sqrtsModPrime 42 (fromJust examplePrimality)
```  
Lihat: arithmoi  

__Kalkulus Stokastik__  
HQuantLib menyediakan berbagai fungsi untuk bekerja dengan proses stokastik. Ini terutama berlaku untuk kalkulus stokastik yang diterapkan pada penetapan harga produk keuangan seperti mesin penetapan harga Black-Scholes dan rutinitas untuk menghitung kurva volatilitas produk opsi.  

Lihat: HQuantLib  

__Persamaan Diferensial__  
Terdapat beberapa pustaka Haskell untuk menemukan solusi numerik dari sistem persamaan diferensial. Jenis masalah ini cukup sering muncul dalam masalah komputasi ilmiah.  

Sebagai contoh, persamaan diferensial sederhana adalah osilator Van der Pol yang sering muncul dalam fisika. Ini adalah persamaan diferensial orde kedua yang menghubungkan posisi osilator x terhadap waktu, percepatan ${d^{2}x \over dt^{2}}$ , dan kecepatan $dx \over dt$, sebuah parameter skalar μ . Persamaan ini diberikan oleh persamaan berikut.  

$$ {\displaystyle {d^{2}x \over dt^{2}}-\mu (1-x^{2}){dx \over dt}+x=0,} $$  

Sebagai contoh, persamaan ini dapat diselesaikan untuk μ tetap dan serangkaian kondisi batas untuk parameter waktu t . Solusinya dikembalikan sebagai vektor HMatrix.  
```
{-# LANGUAGE OverloadedLists #-}

module Main where

import Numeric.GSL.ODE
import Numeric.LinearAlgebra

-- Differential equation
f :: Double -> [Double] -> [Double]
f t [x, v] = [v, - x + mu * v * (1 - x ^ 2)]

-- Mu scalar, dampening strenth
mu :: Double
mu = 0.1

-- Boundary conditions
ts :: Vector Double
ts = linspace 1000 (0, 50)

-- Use default solver: Embedded Runge-Kutta-Fehlberg (4, 5) method.
vanderpol1 :: [Vector Double]
vanderpol1 = toColumns $ odeSolve f [1, 0] ts

-- Use Runge-Kutta (2,3) solver
vanderpol2 :: [Vector Double]
vanderpol2 = toColumns $ odeSolveV RK2 hi epsAbs epsRel (l2v f) [1, 0] ts
  where
    epsAbs = 1.49012e-08
    epsRel = epsAbs
    hi = (ts ! 1 - ts ! 0) / 100
    l2v f = \t -> fromList . f t . toList

main :: IO ()
main = do
  print vanderpol1
  print vanderpol2
```

__Statistik & Probabilitas__  
Haskell memiliki pustaka statistik dasar untuk menghitung statistik deskriptif, menghasilkan dan mengambil sampel distribusi probabilitas, serta melakukan uji statistik.  
```
import Data.Vector
import Statistics.Sample

import Statistics.Distribution.Normal
import Statistics.Distribution.Poisson
import qualified Statistics.Distribution as S

s1 :: Vector Double
s1 = fromList [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

s2 :: PoissonDistribution
s2 = poisson 2.5

s3 :: NormalDistribution
s3 = normalDistr mean stdDev
  where
    mean   = 1
    stdDev = 1

descriptive :: IO ()
descriptive = do
  print $ range s1
  -- 9.0
  print $ mean s1
  -- 5.5
  print $ stdDev s1
  -- 3.0276503540974917
  print $ variance s1
  -- 8.25
  print $ harmonicMean s1
  -- 3.414171521474055
  print $ geometricMean s1
  -- 4.5287286881167645

discrete :: IO ()
discrete = do
  print $ S.cumulative s2 0
  -- 8.208499862389884e-2
  print $ S.mean s2
  -- 2.5
  print $ S.variance s2
  -- 2.5
  print $ S.stdDev s2
  -- 1.5811388300841898

continuous :: IO ()
continuous = do
  print $ S.cumulative s3 0
  -- 0.15865525393145707
  print $ S.quantile s3 0.5
  -- 1.0
  print $ S.density s3 0
  -- 0.24197072451914334
  print $ S.mean s3
  -- 1.0
  print $ S.variance s3
  -- 1.0
  print $ S.stdDev s3
  -- 1.0
```

__Real Konstruktif__  
Alih-alih memodelkan bilangan riil pada bilangan floating point presisi terbatas, kita secara alternatif bekerja dengan Numyang secara internal memanipulasi ekspansi deret pangkat untuk ekspresi saat melakukan operasi seperti aritmatika atau fungsi transendental tanpa kehilangan presisi saat melakukan komputasi perantara. Kemudian kita cukup memotong sejumlah suku tetap dan mendekati bilangan yang dihasilkan ke presisi yang diinginkan. Pendekatan ini bukannya tanpa keterbatasan dan peringatan (terutama bahwa ia dapat menyimpang).  
```
exp(x)    = 1 + x + 1/2*x^2 + 1/6*x^3 + 1/24*x^4 + 1/120*x^5 ...
sqrt(1+x) = 1 + 1/2*x - 1/8*x^2 + 1/16*x^3 - 5/128*x^4 + 7/256*x^5 ...
atan(x)   = x - 1/3*x^3 + 1/5*x^5 - 1/7*x^7 + 1/9*x^9 - 1/11*x^11 ...
pi        = 16 * atan (1/5) - 4 * atan (1/239)
```
```
import Data.Number.CReal

-- algebraic
phi :: CReal
phi = (1 + sqrt 5) / 2

-- transcendental
ramanujan :: CReal
ramanujan = exp (pi * sqrt 163)

main :: IO ()
main = do
  putStrLn $ showCReal 30 pi
  -- 3.141592653589793238462643383279
  putStrLn $ showCReal 30 phi
  -- 1.618033988749894848204586834366
  putStrLn $ showCReal 15 ramanujan
  -- 262537412640768743.99999999999925
```

__Pemecah Soal SAT__  
Sekumpulan masalah kendala yang dikenal sebagai masalah kepuasan muncul di sejumlah disiplin ilmu yang berbeda, mulai dari pengecekan tipe hingga manajemen paket. Sederhananya, masalah kepuasan berupaya menemukan solusi untuk pernyataan konjungsi dan disjungsi yang digabungkan dalam bentuk serangkaian variabel. Misalnya:  
`(A v ¬B v C) ∧ (B v D v E) ∧ (D v F)`  

Untuk menggunakan pustaka picosat untuk menyelesaikan ini, dapat ditulis sebagai daftar bilangan bulat yang diakhiri dengan nol dan dimasukkan ke dalam pemecah masalah sesuai dengan hubungan bilangan-ke-variabel:
```
1 -2 3  -- (A v ¬B v C)
2 4 5   -- (B v D v E)
4 6     -- (D v F)
```
```
import Picosat

main :: IO [Int]
main = do
  solve [[1, -2, 3], [2,4,5], [4,6]]
  -- Solution [1,-2,3,4,5,6]
```
Pemecah SAT itu sendiri dapat digunakan untuk memecahkan masalah kepuasan dengan jutaan variabel dalam bentuk ini dan disetel dengan sangat baik.  

Lihat:  
- picosat
  
__SMT Solvers__  
Generalisasi masalah SAT untuk menyertakan predikat teori lain memunculkan ranah masalah "Satisfiability Modulo Theory" yang sangat canggih. Pemecah SMT yang ada saat ini merupakan proyek yang sangat canggih (biasanya didanai oleh lembaga besar) dan biasanya harus dipanggil melalui antarmuka fungsi eksternal atau melalui antarmuka umum yang disebut SMT-lib. Dua yang paling umum digunakan di Haskell berasal cvc4dari Stanford dan z3Microsoft Research.  

Pustaka SBV dapat melakukan abstraksi terhadap berbagai pemecah SMT untuk memungkinkan kita mengekspresikan masalah dalam bahasa domain tertanam di Haskell dan kemudian menyerahkan pekerjaan pemecahan ke pustaka pihak ketiga.  

Sebagai contoh, berikut cara Anda dapat menyelesaikan kriptaritma sederhana.  
| | | | | | | | |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| | | | `M` | `O` | `N` | `A` | `D` |
| `+` | `B` | `U` | `R` | `R` | `I` | `T` | `O` |
| `=` | `B` | `A` | `N` | `D` | `A` | `I` | `D` |  

menggunakan pustaka SBV:  
```
import Data.Foldable
import Data.SBV

-- | val [4,2] == 42
val :: [SInteger] -> SInteger
val = foldr1 (\d r -> d + 10*r) . reverse

puzzle :: Symbolic SBool
puzzle = do
  ds@[b,u,r,i,t,o,m,n,a,d] <- sequenceA [ sInteger [v] | v <- "buritomnad" ]
  constrain $ distinct ds
  for_ ds $ \d -> constrain $ inRange d (0,9)
  pure $    val [b,u,r,r,i,t,o]
          + val     [m,o,n,a,d]
        .== val [b,a,n,d,a,i,d]
```
Mari kita lihat semua solusi yang mungkin,
```
λ: allSat puzzle
Solution #1:
  b = 4 :: Integer
  u = 1 :: Integer
  r = 5 :: Integer
  i = 9 :: Integer
  t = 7 :: Integer
  o = 0 :: Integer
  m = 8 :: Integer
  n = 3 :: Integer
  a = 2 :: Integer
  d = 6 :: Integer
This is the only solution.
```

__Struktur Data__  
__Peta__  
Map adalah array asosiatif yang memetakan setiap instance Ordkunci ke nilai dari tipe apa pun.  
| Fungsionalitas | Fungsi | Kompleksitas Waktu |
| :--- | :--- | :--- |
| Inisialisasi | `empty` | $O(1)$ |
| Ukuran | `size` | $O(1)$ |
| Pencarian | `lookup` | $O(\log(n))$ |
| Penyisipan | `insert` | $O(\log(n))$ |
| Penelusuran | `traverse` | $O(n)$ |  
```
import qualified Data.Map as Map

kv :: Map.Map Integer String
kv = Map.fromList [(1, "a"), (2, "b")]

lkup :: Integer -> String -> String
lkup key def =
  case Map.lookup key kv of
    Just val -> val
    Nothing  -> def
```

__Pohon__  
Pohon adalah graf berarah dengan satu akar tunggal.  
| Fungsionalitas | Fungsi | Kompleksitas Waktu |
| :--- | :--- | :---: |
| Inisialisasi | `empty` | $O(1)$ |
| Ukuran | `size` | $O(1)$ |
| Pencarian | `lookup` | $O(\log(n))$ |
| Penyisipan | `insert` | $O(\log(n))$ |
| Penelusuran | `traverse` | $O(n)$ |  
```
import Data.Tree

{-

   A
  / \
 B   C
    / \
   D   E

-}

tree :: Tree String
tree = Node "A" [Node "B" [], Node "C" [Node "D" [], Node "E" []]]

postorder :: Tree a -> [a]
postorder (Node a ts) = elts ++ [a]
  where elts = concat (map postorder ts)

preorder :: Tree a -> [a]
preorder (Node a ts) = a : elts
  where elts = concat (map preorder ts)

ex1 = drawTree tree
ex2 = drawForest (subForest tree)
ex3 = flatten tree
ex4 = levels tree
ex5 = preorder tree
ex6 = postorder tree  
```

__Atur__  
Himpunan adalah struktur data tak berurut yang berisi Ordnilai dari berbagai tipe dan menjamin keunikan di dalam struktur tersebut. Himpunan tidak identik dengan konsep matematis Himpunan meskipun memiliki nama yang sama.
| Fungsionalitas | Fungsi | Kompleksitas Waktu |
| :--- | :--- | :---: |
| Inisialisasi | `empty` | $O(1)$ |
| Ukuran | `size` | $O(1)$ |
| Penyisipan | `insert` | $O(\log(n))$ |
| Penghapusan | `delete` | $O(\log(n))$ |
| Penelusuran | `traverse` | $O(n)$ |
| Tes Keanggotaan | `member` | $O(\log(n))$ |  
```
import qualified Data.Set as Set

set :: Set.Set Integer
set = Set.fromList [1..1000]

memtest :: Integer -> Bool
memtest elt = Set.member elt set
```

__Vektor__  
Vektor adalah array satu dimensi berkinerja tinggi yang hadir dalam enam varian, dua untuk masing-masing jenis varian yang dapat diubah (mutable) dan yang tidak dapat diubah (immutable).  
| Fungsionalitas | Fungsi | Kompleksitas Waktu |
| :--- | :--- | :---: |
| Inisialisasi | `empty` | $O(1)$ |
| Ukuran | `length` | $O(1)$ |
| Pengindeksan | `(!)` | $O(1)$ |
| Tambahkan | `append` | $O(n)$ |
| Penelusuran | `traverse` | $O(n)$ |  
- Data.Vector
- Data.Vector.Storable
- Data.Vector.Unboxed

Fitur paling menonjol dari vektor adalah akses memori waktu konstan dengan ( (!)) serta berbagai operasi map, fold, dan scan yang efisien di atas kerangka kerja fusi yang menghasilkan kode yang sangat optimal.  
```
fromList :: [a] -> Vector a
toList :: Vector a -> [a]
(!) :: Vector a -> Int -> a
map :: (a -> b) -> Vector a -> Vector b
foldl :: (a -> b -> a) -> a -> Vector b -> a
scanl :: (a -> b -> a) -> a -> Vector b -> Vector a
zipWith :: (a -> b -> c) -> Vector a -> Vector b -> Vector c
iterateN :: Int -> (a -> a) -> a -> Vector a
```
```
import Data.Vector.Unboxed as V

norm ::  Vector Double -> Double
norm = sqrt . V.sum . V.map (\x -> x*x)

example1 :: Double
example1 = norm $ V.iterateN 100000000 (+1) 0.0
```

__Vektor yang Dapat Diubah__  
Vektor yang dapat diubah adalah varian dari vektor yang memungkinkan pembaruan di tempat.  
| Fungsionalitas | Fungsi | Kompleksitas Waktu |
| :--- | :--- | :---: |
| Inisialisasi | `empty` | $O(1)$ |
| Ukuran | `length` | $O(1)$ |
| Pengindeksan | `(!)` | $O(1)$ |
| Tambahkan | `append` | $O(n)$ |
| Penelusuran | `traverse` | $O(n)$ |
| Perbarui | `modify` | $O(1)$ |
| Baca | `read` | $O(1)$ |
| Tulis | `write` | $O(1)$ |  
```
freeze :: MVector (PrimState m) a -> m (Vector a)
thaw :: Vector a -> MVector (PrimState m) a
```
Di dalam monad IO, kita dapat melakukan operasi baca dan tulis sembarangan pada vektor yang dapat diubah dengan waktu baca dan tulis konstan. Jika diperlukan, vektor statis dapat dibuat ke/dari vektor tersebut MVectormenggunakan fungsi freeze/thaw.   
```
import GHC.Prim
import Control.Monad
import Control.Monad.ST
import Control.Monad.Primitive

import Data.Vector.Unboxed (freeze)
import Data.Vector.Unboxed.Mutable
import qualified Data.Vector.Unboxed as V

example :: PrimMonad m => m (V.Vector Int)
example = do
  v <- new 10
  forM_ [0..9] $ \i ->
     write v i (2*i)
  freeze v

-- vector computation in IO
vecIO :: IO (V.Vector Int)
vecIO = example

-- vector computation in ST
vecST :: ST s (V.Vector Int)
vecST = example


main :: IO ()
main = do
  vecIO >>= print
  print $ runST vecST
  ```
Pustaka vektor itu sendiri biasanya melakukan pemeriksaan batas pada operasi indeks untuk melindungi dari kerusakan memori. Ini dapat diaktifkan atau dinonaktifkan pada tingkat pustaka dengan mengkompilasi menggunakan boundschecksflag cabal.  

__Kontainer Tak Berurutan__  
Baik HashMapdan HashSetmerupakan struktur data fungsional murni yang dapat langsung menggantikan struktur data yang containerssetara, tetapi dengan kinerja ruang dan waktu yang lebih efisien. Selain itu, semua elemen yang disimpan harus memiliki Hashableinstance. Struktur ini memiliki kompleksitas waktu yang berbeda untuk penyisipan dan pencarian.  
| Fungsionalitas | Fungsi | Kompleksitas Waktu |
| :--- | :--- | :---: |
| Inisialisasi | `empty` | $O(1)$ |
| Ukuran | `size` | $O(1)$ |
| Pencarian | `lookup` | $O(\log(n))$ |
| Penyisipan | `insert` | $O(\log(n))$ |
| Penelusuran | `traverse` | $O(n)$ |  
```
fromList :: (Eq k, Hashable k) => [(k, v)] -> HashMap k v
lookup :: (Eq k, Hashable k) => k -> HashMap k v -> Maybe v
insert :: (Eq k, Hashable k) => k -> v -> HashMap k v -> HashMap k v
```
```
import qualified Data.HashSet as S
import qualified Data.HashMap.Lazy as M

example1 :: M.HashMap Int Char
example1 = M.fromList $ zip [1..10] ['a'..]

example2 :: S.HashSet Int
example2 = S.fromList [1..10]
```  
Lihat: Pengumuman Kontainer yang Tidak Berurutan  

__Hashtable__  
Hashtables menyediakan hashtable dengan pencarian efisien di dalam monad ST atau IO. Ini memiliki waktu pencarian konstan seperti kebanyakan bahasa:  
| Fungsionalitas | Fungsi | Kompleksitas Waktu |
| :--- | :--- | :---: |
| Inisialisasi | `empty` | $O(1)$ |
| Ukuran | `size` | $O(1)$ |
| Pencarian | `lookup` | $O(1)$ |
| Penyisipan | `insert` | $O(1)$ diamortisasi |
| Penelusuran | `traverse` | $O(n)$ |  
```
import Prelude hiding (lookup)

import Control.Monad.ST
import Data.HashTable.ST.Basic

-- Hashtable parameterized by ST "thread"
type HT s = HashTable s String String

set :: ST s (HT s)
set = do
  ht <- new
  insert ht "key" "value1"
  return ht

get :: HT s -> ST s (Maybe String)
get ht = do
  val <- lookup ht "key"
  return val

example :: Maybe String
example = runST (set >>= get)
```
```
new :: ST s (HashTable s k v)
insert :: (Eq k, Hashable k) => HashTable s k v -> k -> v -> ST s ()
lookup :: (Eq k, Hashable k) => HashTable s k v -> k -> ST s (Maybe v)
```

__Grafik__  
Modul Graph dalam pustaka containers adalah API yang agak kuno untuk bekerja dengan graf berarah. Sedikit pembungkusan data membuatnya sedikit lebih mudah digunakan. Pustaka ini tidak selalu cocok untuk operasi teori graf yang besar, tetapi sangat baik, misalnya, untuk digunakan dalam pemeriksa tipe yang perlu menyelesaikan komponen yang terhubung kuat dari graf definisi modul.
```
import Data.Tree
import Data.Graph

data Grph node key = Grph
  { _graph :: Graph
  , _vertices :: Vertex -> (node, key, [key])
  }

fromList :: Ord key => [(node, key, [key])] -> Grph node key
fromList = uncurry Grph . graphFromEdges'

vertexLabels :: Functor f => Grph b t -> (f Vertex) -> f b
vertexLabels g = fmap (vertexLabel g)

vertexLabel :: Grph b t -> Vertex -> b
vertexLabel g = (\(vi, _, _) -> vi) . (_vertices g)

-- Topologically sort graph
topo' :: Grph node key -> [node]
topo' g = vertexLabels g $ topSort (_graph g)

-- Strongly connected components of graph
scc' :: Grph node key -> [[node]]
scc' g = fmap (vertexLabels g . flatten) $ scc (_graph g)
```
Jadi, misalnya kita dapat membuat grafik sederhana:  
```
ex1 :: [(String, String, [String])]
ex1 = [
    ("a","a",["b"]),
    ("b","b",["c"]),
    ("c","c",["a"])
  ]

ts1 :: [String]
ts1 = topo' (fromList ex1)
-- ["a","b","c"]

sc1 :: [[String]]
sc1 = scc' (fromList ex1)
-- [["a","b","c"]]
```
Atau dengan dua subgraf yang terhubung kuat:
```
ex2 :: [(String, String, [String])]
ex2 = [
    ("a","a",["b"]),
    ("b","b",["c"]),
    ("c","c",["a"]),

    ("d","d",["e"]),
    ("e","e",["f", "e"]),
    ("f","f",["d", "e"])
  ]


ts2 :: [String]
ts2 = topo' (fromList ex2)
-- ["d","e","f","a","b","c"]

sc2 :: [[String]]
sc2 = scc' (fromList ex2)
-- [["d","e","f"],["a","b","c"]]
```  
Lihat: GraphSCC  

__Teori Graf__  
Pustaka ini fglmenyediakan struktur graf yang lebih efisien dan berbagai macam operasi teori graf umum. Misalnya, menghitung batas dominasi suatu graf sering muncul dalam analisis aliran kontrol untuk desain kompiler.  
```
import qualified Data.Graph.Inductive as G

cyc3 :: G.Gr Char String
cyc3 = G.buildGr
       [([("ca",3)],1,'a',[("ab",2)]),
                ([],2,'b',[("bc",3)]),
                ([],3,'c',[])]

-- Loop query
ex1 :: Bool
ex1 = G.hasLoop x

-- Dominators
ex2 :: [(G.Node, [G.Node])]
ex2 = G.dom x 0
```
```
x :: G.Gr Int ()
x = G.insEdges edges gr
  where
  gr = G.insNodes nodes G.empty
  edges = [(0,1,()), (0,2,()), (2,1,()), (2,3,())]
  nodes = zip [0,1 ..] [2,3,4,1]
```

__DList__  
| Fungsionalitas | Fungsi | Kompleksitas Waktu |
| :--- | :--- | :---: |
| Inisialisasi | `empty` | $O(1)$ |
| Ukuran | `size` | $O(1)$ |
| Pencarian | `lookup` | $O(\log(n))$ |
| Penyisipan | `insert` | $O(\log(n))$ |
| Penelusuran | `traverse` | $O(n)$ |
| Tambahkan | `(\|>)` | $O(1)$ |
| Sisipkan di depan | `(<\|)` | $O(1)$ |  

Sebuah dlist adalah struktur mirip daftar yang dioptimalkan untuk operasi penambahan O(1), secara internal menggunakan pengkodean Church dari struktur daftar. Struktur ini secara khusus cocok untuk operasi yang hanya menambahkan dan hanya perlu mengaksesnya ketika mewujudkan seluruh struktur. Struktur ini sangat cocok untuk digunakan dalam monad Writer.  
```
import Data.DList
import Control.Monad
import Control.Monad.Writer

logger :: Writer (DList Int) ()
logger = replicateM_ 100000 $ tell (singleton 0)
```

__Urutan__  
Struktur data sequence memiliki perilaku struktural yang mirip dengan list, tetapi dioptimalkan untuk operasi penambahan/penyisipan dan penelusuran.  
```
import Data.Sequence

a :: Seq Int
a = fromList [1,2,3]

a0 :: Seq Int
a0 = a |> 4
-- [1,2,3,4]

a1 :: Seq Int
a1 = 0 <| a
-- [0,1,2,3]
```

__FFI__  
Haskell tidak berdiri sendiri dan seringkali perlu berinteraksi dengan atau memindahkan komputasi ke bahasa pemrograman lain. Karena GHC sendiri dibangun di atas ekosistem GCC, berinteraksi dengan pustaka yang dapat dihubungkan melalui ABI C adalah hal yang wajar. Bahkan, banyak pustaka berkinerja tinggi akan memanggil kode Fortran, C, atau C++ untuk melakukan komputasi numerik yang dapat dihubungkan dengan mulus ke dalam runtime Haskell. Ada beberapa pendekatan untuk menggabungkan Haskell dengan bahasa lain melalui Foreign Function Interface atau FFI.  

__Fungsi Murni__  
Membungkus fungsi C murni dengan tipe data primitif sangatlah mudah.  
```
/* $(CC) -c simple.c -o simple.o */

int example(int a, int b)
{
  return a + b;
}
```
```
-- ghc simple.o simple_ffi.hs -o simple_ffi
{-# LANGUAGE ForeignFunctionInterface #-}

import Foreign.C.Types

foreign import ccall safe "example" example
    :: CInt -> CInt -> CInt

main = print (example 42 27)
```

__Array yang Dapat Disimpan__  
Terdapat sebuah Storabletypeclass yang dapat digunakan untuk menyediakan akses tingkat rendah ke memori yang mendasari nilai-nilai Haskell. PtrObjek-objek di Haskell berperilaku hampir sama seperti pointer C meskipun aritmatika dengannya hanya dalam satuan byte, bukan ukuran tipe yang terkait dengan pointer (ini berbeda dari C).  

Pendahuluan mendefinisikan antarmuka Storable untuk sebagian besar tipe dasar serta tipe-tipe dalam Foreign.Storable modul tersebut.  
```
class Storable a where
  sizeOf :: a -> Int
  alignment :: a -> Int
  peek :: Ptr a -> IO a
  poke :: Ptr a -> a -> IO ()
```
Untuk mengirimkan array dari Haskell ke C, kita dapat kembali menggunakan Storable Vector dan beberapa operasi tidak aman untuk mengambil pointer asing ke data yang mendasarinya yang dapat diserahkan ke C. Setelah kita berada di ranah C, tidak ada yang akan melindungi kita dari melakukan hal-hal jahat pada memori!
```
/* $(CC) -c qsort.c -o qsort.o */
void swap(int *a, int *b)
{
    int t = *a;
    *a = *b;
    *b = t;
}

void sort(int *xs, int beg, int end)
{
    if (end > beg + 1) {
        int piv = xs[beg], l = beg + 1, r = end;

        while (l < r) {
            if (xs[l] <= piv) {
                l++;
            } else {
                swap(&xs[l], &xs[--r]);
            }
        }

        swap(&xs[--l], &xs[beg]);
        sort(xs, beg, l);
        sort(xs, r, end);
    }
}
```
```
-- ghc qsort.o ffi.hs -o ffi
{-# LANGUAGE ForeignFunctionInterface #-}

import Foreign.Ptr
import Foreign.C.Types

import qualified Data.Vector.Storable as V
import qualified Data.Vector.Storable.Mutable as VM

foreign import ccall safe "sort" qsort
    :: Ptr a -> CInt -> CInt -> IO ()

main :: IO ()
main = do
  let vs = V.fromList ([1,3,5,2,1,2,5,9,6] :: [CInt])
  v <- V.thaw vs
  VM.unsafeWith v $ \ptr -> do
    qsort ptr 0 9
  out <- V.freeze v
  print out
```
Nama-nama fungsi asing dari file header khusus C dapat dikualifikasi.
```
foreign import ccall unsafe "stdlib.h malloc"
    malloc :: CSize -> IO (Ptr a)
```
Menambahkan awalan "a" pada nama fungsi &memungkinkan kita untuk membuat referensi ke penunjuk fungsi itu sendiri.
```
foreign import ccall unsafe "stdlib.h &malloc"
    malloc :: FunPtr a
```

__Pointer Fungsi__  
Dengan menggunakan fungsi FFI di atas, sangat mudah untuk meneruskan pointer fungsi C ke Haskell, tetapi bagaimana dengan kebalikannya, yaitu meneruskan pointer fungsi ke fungsi Haskell ke C menggunakan foreign import ccall "wrapper".  
```
#include <stdio.h>

void invoke(void (*fn)(int))
{
  int n = 42;
  printf("Inside of C, now we'll call Haskell.\n");
  fn(n);
  printf("Back inside of C again.\n");
}
```
```
{-# LANGUAGE ForeignFunctionInterface #-}

import Foreign
import System.IO
import Foreign.C.Types(CInt(..))

foreign import ccall "wrapper"
  makeFunPtr :: (CInt -> IO ()) -> IO (FunPtr (CInt -> IO ()))

foreign import ccall "pointer.c invoke"
  invoke :: FunPtr (CInt -> IO ()) -> IO ()

fn :: CInt -> IO ()
fn n = do
  putStrLn "Hello from Haskell, here's a number passed between runtimes:"
  print n
  hFlush stdout

main :: IO ()
main = do
  fptr <- makeFunPtr fn
  invoke fptr
```
Akan menghasilkan keluaran sebagai berikut:
```
Inside of C, now we'll call Haskell
Hello from Haskell, here's a number passed between runtimes:
42
Back inside of C again.
```

__hsc2hs__  
Saat melakukan pemrograman tingkat soket, ketika menangani paket UDP, terdapat struktur C terkompresi dengan serangkaian bidang yang didefinisikan oleh kernel Linux. Bidang-bidang ini didefinisikan dalam pseudokode C berikut.
```
struct msghdr {
  void         *msg_name;        /* protocol address */
  socklen_t     msg_namelen;     /* size of protocol address */
  struct iovec *msg_iov;         /* scatter/gather array */
  int           msg_iovlen;      /* # elements in msg_iov */
  void         *msg_control;     /* ancillary data (cmsghdr struct) */
  socklen_t     msg_controllen;  /* length of ancillary data */
  int           msg_flags;       /* flags returned by recvmsg() */
};
```
Jika kita ingin memproses paket ke dan dari tipe data Haskell, kita perlu dapat mengambil pointer ke memori yang menyimpan header pesan paket dan memindai memori ke dalam tipe Haskell asli. Ini melibatkan pengetahuan tentang beberapa informasi tentang offset memori untuk struktur paket. GHC dilengkapi dengan alat yang dikenal sebagai hsc2hsyang dapat digunakan untuk membaca informasi dari file header C untuk secara otomatis menghasilkan instance boilerplate untuk Storablemelakukan pemrosesan ini. hsc2hsPustaka ini bertindak sebagai preprosesor pada .hscfile dan dapat mengisi informasi sesuai spesifikasi oleh beberapa makro untuk menghasilkan kode sumber Haskell.
```
#include <file.h>
#const <C_expression>
#peek <struct_type>, <field>
#poke <struct_type>, <field>
```
Sebagai contoh, modul berikut dari networkpustaka tersebut harus memeriksa msghdrstruktur dari <sys/socket.h>.
```
#include <sys/types.h>
#include <sys/socket.h>

import Network.Socket.Imports
import Network.Socket.Internal (zeroMemory)
import Network.Socket.Types (SockAddr)

import Network.Socket.ByteString.IOVec (IOVec)

data MsgHdr = MsgHdr
    { msgName    :: !(Ptr SockAddr)
    , msgNameLen :: !CUInt
    , msgIov     :: !(Ptr IOVec)
    , msgIovLen  :: !CSize
    }

instance Storable MsgHdr where
  sizeOf _    = (#const sizeof(struct msghdr))
  alignment _ = alignment (undefined :: CInt)

  peek p = do
    name       <- (#peek struct msghdr, msg_name)       p
    nameLen    <- (#peek struct msghdr, msg_namelen)    p
    iov        <- (#peek struct msghdr, msg_iov)        p
    iovLen     <- (#peek struct msghdr, msg_iovlen)     p
    return $ MsgHdr name nameLen iov iovLen

  poke p mh = do
    zeroMemory p (#const sizeof(struct msghdr))
    (#poke struct msghdr, msg_name)       p (msgName       mh)
    (#poke struct msghdr, msg_namelen)    p (msgNameLen    mh)
    (#poke struct msghdr, msg_iov)        p (msgIov        mh)
    (#poke struct msghdr, msg_iovlen)     p (msgIovLen     mh)
```
Dengan menjalankan alat baris perintah pada modul ini, kita mendapatkan output Haskell berikut Example.hs. Ini juga dapat dijalankan sebagai bagian dari langkah pembangunan Cabal dengan menyertakannya hsc2hsdalam file Anda build-tools.  
`$ hsc2hs Example.hsc`  
```
import Network.Socket.ByteString.IOVec (IOVec)
import Network.Socket.Imports
import Network.Socket.Internal (zeroMemory)
import Network.Socket.Types (SockAddr)

data MsgHdr
  = MsgHdr
      { msgName :: !(Ptr SockAddr),
        msgNameLen :: !CUInt,
        msgIov :: !(Ptr IOVec),
        msgIovLen :: !CSize
      }

instance Storable MsgHdr where
  sizeOf _ = (56)
  alignment _ = alignment (undefined :: CInt)
  peek p = do
    name <- ((\hsc_ptr -> peekByteOff hsc_ptr 0)) p
    nameLen <- ((\hsc_ptr -> peekByteOff hsc_ptr 8)) p
    iov <- ((\hsc_ptr -> peekByteOff hsc_ptr 16)) p
    iovLen <- ((\hsc_ptr -> peekByteOff hsc_ptr 24)) p
    return $ MsgHdr name nameLen iov iovLen

  poke p mh = do
    zeroMemory p (56)
    ((\hsc_ptr -> pokeByteOff hsc_ptr 0)) p (msgName mh)
    ((\hsc_ptr -> pokeByteOff hsc_ptr 8)) p (msgNameLen mh)
    ((\hsc_ptr -> pokeByteOff hsc_ptr 16)) p (msgIov mh)
    ((\hsc_ptr -> pokeByteOff hsc_ptr 24)) p (msgIovLen mh)
```

__Konkurensi__  
GHC Haskell memiliki runtime paralel yang sangat canggih yang mencakup beberapa model konkurensi berbeda untuk beradaptasi dengan kebutuhan berbagai domain. Tidak seperti bahasa lain, Haskell tidak memiliki Global Interpreter Lock atau yang setara. Kode Haskell dapat dieksekusi dalam konteks multi-thread dan memiliki status yang dapat diubah bersama serta saluran komunikasi antar thread.  

Dalam Haskell, sebuah thread dibuat dengan melakukan fork dari proses utama menggunakan forkIOperintah `fork`. Proses ini dilakukan di dalam monad IO dan menghasilkan `ThreadId` yang dapat digunakan untuk berkomunikasi dengan thread baru tersebut.  
`forkIO :: IO () -> IO ThreadId`  

Thread Haskell sangat murah untuk dibuat, hanya menggunakan 1,5 KB RAM tergantung pada platform dan jauh lebih murah daripada pthread di C. Memanggil forkIO 10⁶ kali hanya membutuhkan waktu kurang dari 1 detik. Selain itu, kemurnian fungsional di Haskell juga menjamin bahwa sebuah thread hampir selalu dapat dihentikan bahkan di tengah komputasi tanpa perlu khawatir.  
Lihat:  
- Penjadwal

__Percikan__  
“Atom” paling dasar dari paralelisme di Haskell adalah spark. Ini adalah petunjuk bagi runtime GHC bahwa suatu komputasi dapat dievaluasi ke bentuk normal kepala lemah secara paralel.
```
rpar :: a -> Eval a
rseq :: Strategy a
rdeepseq :: NFData a => Strategy a

runEval :: Eval a -> a
```
rpar aIa menghasilkan sebuah spark terpisah yang mengevaluasi bentuk normal kepala lemah dan menempatkan komputasi tersebut ke dalam kumpulan spark. Ketika runtime menentukan bahwa ada CPU yang tersedia untuk mengevaluasi komputasi tersebut, ia akan mengevaluasi ( mengonversi ) spark tersebut. Jika thread utama program adalah evaluator untuk spark tersebut, spark tersebut dikatakan telah gagal (fizzled ). Kegagalan (fizzling) umumnya buruk dan menunjukkan bahwa logika atau strategi paralelisme tidak sesuai dengan pekerjaan yang sedang dievaluasi.  

Jumlah spark pool juga dibatasi (tetapi dapat disesuaikan oleh pengguna) hingga nilai default 8000 (pada GHC 7.8.3). Spark yang dibuat melebihi batas tersebut dikatakan mengalami overflow .  
```
-- Evaluates the arguments to f in parallel before application.
par2 f x y = x `rpar` y `rpar` f x y
```
Argumen untuk rseqmemaksa evaluasi percikan api sebelum evaluasi berlanjut.
| Aksi | Deskripsi |
| :--- | :--- |
| `Fizzled` | Nilai yang dihasilkan telah dievaluasi oleh thread utama sehingga spark tidak perlu dikonversi. |
| `Dud` | Ekspresi tersebut telah dievaluasi, nilai yang dihitung dikembalikan, dan spark tidak dikonversi. |
| `GC'd` | Spark ditambahkan ke dalam pool spark, tetapi hasilnya tidak dirujuk, sehingga akan dihapus oleh garbage collector. |
| `Overflowed` | Ruang yang tersedia di kolam percikan api tidak mencukupi saat memunculkan percikan api. |  

Runtime paralel diperlukan untuk menggunakan Spark, dan program yang dihasilkan harus dikompilasi dengan -threaded. Selain itu, program itu sendiri dapat ditentukan untuk mengambil opsi runtime -rtsoptsseperti jumlah inti yang akan digunakan.  
```
ghc -threaded -rtsopts program.hs
./program +RTS -s N8 -- use 8 cores
```
Runtime dapat diminta untuk menampilkan informasi tentang evaluasi Spark dengan memberikan -sflag tersebut.
```
$ ./spark +RTS -N4 -s

                                    Tot time (elapsed)  Avg pause  Max pause
  Gen  0         5 colls,     5 par    0.02s    0.01s     0.0017s    0.0048s
  Gen  1         3 colls,     2 par    0.00s    0.00s     0.0004s    0.0007s

  Parallel GC work balance: 1.83% (serial 0%, perfect 100%)

  TASKS: 6 (1 bound, 5 peak workers (5 total), using -N4)

  SPARKS: 20000 (20000 converted, 0 overflowed, 0 dud, 0 GC'd, 0 fizzled)
```
Komputasi paralel itu sendiri diurutkan dalam Evalmonad, yang evaluasinya sendiri runEvalmerupakan komputasi murni.
```
example :: (a -> b) -> a -> a -> (b, b)
example f x y = runEval $ do
  a <- rpar $ f x
  b <- rpar $ f y
  rseq a
  rseq b
  return (a, b)
```

__Utas__  
Untuk konkurensi dan paralelisme yang lebih detail, Haskell memiliki sistem thread ringan yang menjadwalkan thread logis pada thread sistem operasi yang tersedia. Thread ringan ini disebut thread tak terikat (unbound threads) , sedangkan sistem operasi asli disebut thread terikat (bound threads) karena terikat pada satu thread sistem operasi. Fungsi untuk membuat dan menjalankan tugas di dalam thread ini semuanya berada di monad IO. Jumlah thread simultan yang mungkin ditentukan oleh getNumCapabilitiesfungsi berdasarkan lingkungan sistem.
```
forkIO :: IO () -> IO ThreadId
forkOS :: IO () -> IO ThreadId
runInBoundThread :: IO a -> IO a
runInUnboundThread :: IO a -> IO a
getNumCapabilities :: IO Int
isCurrentThreadBound :: IO Bool
```
Thread terkelola bekerja dengan pengelola IO sistem runtime yang akan menjadwalkan dan mengelola multitasking dan polling kooperatif. Ketika sebuah thread yang tidak terikat diblokir saat melakukan polling pada deskripsi file atau kunci, thread tersebut akan memberikan giliran kepada thread runnable lain yang dikelola oleh runtime. Tindakan pemberian giliran ini juga dapat dipanggil secara eksplisit dengan yieldfungsi tersebut. Sebuah thread juga dapat menjadwalkan penantian menggunakan threadDelayuntuk memberikan giliran kepada penjadwal untuk interval tetap yang diberikan dalam mikrodetik.
```
yield :: IO ()
threadDelay :: Int -> IO ()
```
Setelah sebuah thread di-fork, aksi fork akan mengembalikan sebuah objek ThreadIdyang dapat digunakan untuk memanggil aksi dan menghentikan thread dari konteks lain. Di dalam thread yang sedang berjalan, ThreadId saat ini dapat ditanyakan dengan menggunakan myThreadId.
```
myThreadId :: IO ThreadId
killThread :: ThreadId -> IO ()
```
Pengecualian juga dapat muncul pada ThreadIdinstance Exceptiontypeclass tertentu.  
`throwTo :: Exception e => ThreadId -> e -> IO ()`  

Saat melakukan polling secara individual pada deskriptor file, terdapat beberapa fungsi yang dapat menjadwalkan thread untuk bangun kembali ketika file yang diberikan menerima peristiwa bangun dari kernel. Fungsi-fungsi berikut akan menampilkan thread saat ini yang menunggu peristiwa baca atau tulis pada deskripsi file yang diberikan Fd.
```
threadWaitRead :: Fd -> IO ()
threadWaitWrite :: Fd -> IO ()
```

__IORef__  
IORefadalah referensi yang dapat diubah yang dapat dibaca dan ditulis di dalam monad IO. Ini adalah referensi yang dapat diubah paling sederhana dan paling rendah tingkatnya yang disediakan oleh pustaka dasar.
```
newIORef :: a -> IO (IORef a)
writeIORef :: IORef a -> a -> IO ()
readIORef :: IORef a -> IO a
modifyIORef' :: IORef a -> (a -> a) -> IO ()
```
Sebagai contoh, kita dapat membuat dua IORefreferensi yang secara dapat diubah menyimpan saldo untuk dua rekening bank imajiner. Referensi ini dapat diteruskan ke IOfungsi lain yang dapat memperbarui nilai-nilai tersebut di tempatnya.
```
import Data.IORef

example :: IO Integer
example = do
  account1 <- newIORef 5000
  account2 <- newIORef 1000
  transfer 500 account1 account2
  readIORef account1

transfer :: Integer -> IORef Integer -> IORef Integer -> IO ()
transfer n from to = do
  modifyIORef from (+ (-n))
  modifyIORef to (+ n)
```
Terdapat juga beberapa fungsi atomik yang perlu diperbarui IORefsaat bekerja dengan runtime berulir.
```
atomicWriteIORef :: IORef a -> a -> IO ()
atomicModifyIORef :: IORef a -> (a -> (a, b)) -> IO b
```
Fungsi modifikasi atomik atomicModifyIORefmembaca nilai rdan menerapkan fungsi tersebut fke rnilai yang dikembalikan (a',b). Kemudian nilai rdiperbarui dengan nilai baru a'dan bmerupakan nilai kembalian. Baik pembacaan maupun penulisan dilakukan secara atomik sehingga tidak mungkin nilai apa pun akan mengubah nilai yang mendasarinya IORefantara pembacaan dan penulisan.  

Biasanya, IORefnilai ini dikumpulkan oleh garbage collector seperti nilai lainnya. Setelah keluar dari cakupan dan runtime tidak lagi memiliki referensi ke nilai tersebut, runtime akan mengumpulkan thunk yang memegang nilai tersebut IORefserta nilai yang ditunjuk oleh pointer yang mendasarinya. Terkadang, saat bekerja dengan referensi ini, diperlukan penambahan logika finalisasi tambahan.  
`mkWeakIORef :: IORef a -> IO () -> IO (Weak (IORef a))`  

Fungsi ini mkWeakIORef melampirkan fungsi finalisasi pada argumen kedua yang dijalankan ketika nilai tersebut dikumpulkan oleh garbage collector.  

__MVars__  
MVar adalah referensi yang dapat diubah seperti IORef yang dapat digunakan untuk berbagi status yang dapat diubah antar thread. Sebuah MVar MVarmemiliki dua status: kosong dan penuh . Membaca dari MVar kosong akan memblokir thread saat ini. Menulis ke MVar penuh juga akan memblokir thread saat ini. Dengan demikian, hanya satu nilai yang dapat disimpan di dalam MVar, memungkinkan kita untuk menyinkronkan nilai di seluruh thread. MVar merupakan blok bangunan untuk banyak primitif konkurensi tingkat tinggi yang menggunakannya di balik layar.  

MVar dapat diinisialisasi dalam keadaan kosong atau dengan nilai yang diberikan.  
```
newEmptyMVar :: IO (MVar a)
newMVar :: a -> IO (MVar a)
```
Fungsi ini takeMVarberoperasi seperti operasi baca yang mengembalikan nilai, tetapi setelah nilai dibaca, status MVar yang mendasarinya dibiarkan kosong. Pembacaan ini dilakukan sekali untuk thread pertama yang bangun dan melakukan polling untuk pembacaan tersebut.
```
takeMVar :: MVar a -> IO a
putMVar :: MVar a -> a -> IO ()
readMVar :: MVar a -> IO a
swapMVar :: MVar a -> a -> IO a
isEmptyMVar :: MVar a -> IO Bool
```
Sebagai contoh, pertimbangkan skenario multithreading di mana thread kedua dibuat yang secara atomik melakukan polling pada pembaruan MVar.
```
import Control.Concurrent
import Control.Monad
import Prelude hiding (take)

take :: MVar [Char] -> IO ()
take m = forever $ do
  x <- takeMVar m
  putStrLn x

put :: MVar [Char] -> IO ()
put m = do
  replicateM_ 10 $ do
    threadDelay 100000
    putMVar m "Value set."

example :: IO ()
example = do
  m <- newEmptyMVar
  forkIO (take m)
  put m
```
Jika sebuah thread dibiarkan tidur menunggu MVar dan runtime tidak lagi memiliki referensi ke kode yang dapat menulis ke MRef (yaitu semua referensi ke MVar telah dikumpulkan oleh garbage collector), thread tersebut akan menerima pengecualian BlockedIndefinitelyOnMVarkarena tidak ada nilai yang dapat ditulis ke dalamnya setelah itu.  

__TVar__  
TVar adalah variabel mutable transaksional yang dapat dibaca dan ditulis di dalam monad STM. Monad STM menyediakan dukungan untuk Software Transactional Memory , yaitu abstraksi tingkat tinggi untuk komunikasi konkuren yang tidak memerlukan pemeliharaan thread eksplisit dan memiliki sifat komposisi yang mudah dan menyenangkan.

Monad STM secara ajaib terhubung ke sistem runtime dan menyediakan dua operasi kunci atomically yang retry memungkinkan blok monadik dari aksi STM untuk dilakukan secara atomik dan diteruskan secara simbolis. Jika runtime gagal melakukan commit transaksi, retryfungsi tersebut dapat menjalankan kembali logika yang terdapat di dalamnya STM a.
```
atomically :: STM a -> IO a
retry :: STM a
```
TVar dapat dibuat seperti halnya IORef, tetapi selain berada di IO, TVar juga dapat dibuat dengan monad STM.
```
newTVar :: a -> STM (TVar a)
newTVarIO :: a -> IO (TVar a)
```
Proses membaca, menulis, dan memperbarui berlangsung persis seperti pembaruan IORef tetapi di dalam STM.
```
readTVar :: TVar a -> STM a
writeTVar :: TVar a -> a -> STM ()
modifyTVar :: TVar a -> (a -> a) -> STM ()
```
Sebagai contoh, perhatikan transfer akun IORef di atas, tetapi kedua modifyTVartindakan tersebut dilakukan secara atomik di dalam fungsi transfer.
```
import Control.Concurrent
import Control.Concurrent.STM
import Control.Concurrent.STM.TVar

example :: IO Integer
example = do
  account1 <- atomically $ newTVar 5000
  account2 <- atomically $ newTVar 1000
  atomically (transfer 500 account1 account2)
  readTVarIO account1

transfer :: Integer -> TVar Integer -> TVar Integer -> STM ()
transfer n from to = do
  modifyTVar from (+ (-n))
  modifyTVar to (+ n)
```
Terdapat tambahan TMVaryang berperilaku persis seperti yang tradisional MVar(yaitu memiliki keadaan kosong dan penuh) tetapi tertanam dalam IO. Ia memiliki semantik yang sama persis dengan MVar tetapi memancarkan nilai di dalam STM.
```
-- Control.Concurrent.STM.TMVar
newTMVar :: a -> STM (TMVar a)
putTMVar :: TMVar a -> a -> STM ()
takeTMVar :: TMVar a -> STM a
```

__Chans__  
Channel adalah antrian tak terbatas yang dapat diisi dengan sejumlah nilai tak terbatas sebanyak jumlah kali yang tak terbatas. Channel diimplementasikan menggunakan MVar dan dapat dikonsumsi oleh sejumlah thread lain yang membaca data dari Channel. Channel dibuat, dibaca, dan ditulis menggunakan antarmuka sederhana , newseperti yang telah kita lihat pada primitif konkurensi lainnya.readwrite
```
newChan :: IO (Chan a)
readChan :: Chan a -> IO a
writeChan :: Chan a -> a -> IO ()
```
Contoh pembuatan saluran antara thread produsen dan konsumen ditunjukkan di bawah ini. Ini dapat digunakan untuk berbagi data antar thread dan membuat sistem pemrosesan latar belakang antrian kerja.
```
import System.IO
import Control.Monad
import Control.Concurrent
import Control.Concurrent.Chan

producer :: Chan Integer -> IO ()
producer chan = forM_ [0 .. 1000] $ \i -> do
  writeChan chan i
  putStrLn "Writing to channel."

consumer :: Chan Integer -> IO ()
consumer chan = forever $ do
  val <- readChan chan
  thread <- myThreadId
  putStrLn ("Recieved item in thread: " ++ show thread)
  print val

example :: IO ()
example = do
  chan <- newChan
  forkIO (consumer chan)
  forkIO (consumer chan)
  forkIO (consumer chan)
  forkIO (producer chan)
  pure ()

main :: IO ()
main = do
  hSetBuffering stdout LineBuffering
  example
```
Terdapat juga varian STM dari Chan yang disebut TChan.
```
newTChan :: STM (TChan a)
readTChan :: TChan a -> STM a
writeTChan :: TChan a -> a -> STM ()
```

__Semaphore__  
Semaphore adalah primitif konkurensi yang digunakan untuk mengontrol akses ke sumber daya umum yang digunakan oleh banyak thread. Semaphore adalah variabel yang berisi nilai bilangan bulat yang dapat ditambah atau dikurangi oleh proses konkuren. Semaphore akan membatasi konkurensi ke jumlah konsumen bilangan bulat yang disebut limit . menyediakan QSemantarmuka untuk semaphore kunci sederhana yang dapat dibuat di IO dan diakses menggunakan waitQSem.  
```
newQSem :: Int -> IO QSem
waitQSem :: QSem -> IO ()
signalQSem :: QSem -> IO ()
```
Contoh penggunaan sederhana:
```
import Control.Concurrent
import Control.Concurrent.QSem

task :: Integer -> QSem -> IO ()
task index sem = do
  waitQSem sem
  forkIO $ putStrLn ("Thread: " ++ show index ++ "\n")
  signalQSem sem

example :: IO ()
example = do
  sem <- newQSem 1
  forkIO (task 1 sem)
  forkIO (task 2 sem)
  forkIO (task 3 sem)
  return ()
```
QSem juga memiliki varian QSemNyang memungkinkan sumber daya diperoleh dan dilepaskan dalam jumlah tetap selain satu. waitQSemNFungsi tersebut kemudian mengambil jumlah bilangan bulat untuk ditunggu.
```
newQSemN :: Int -> IO QSemN
waitQSemN :: QSemN -> Int -> IO ()
```
Terdapat juga varian STM dari QSem TSemyang memiliki semantik yang sama.
```
newTSem :: Integer -> STM TSem
waitTSem :: TSem -> STM ()
```

__Threadscope__  
Dengan meneruskan flag tersebut -l, akan dihasilkan eventlog yang dapat dirender dengan pustaka threadscope.
```
$ ghc -O2 -threaded -rtsopts -eventlog Example.hs
$ ./program +RTS -N4 -l
$ threadscope Example.eventlog
```
Lihat:  
- Pembuatan profil kinerja dengan ghc-events-analyze

__Strategi__  
Spark itu sendiri membentuk dasar bagi konstruksi paralelisme tingkat tinggi yang dikenal sebagai strategiesyang menyesuaikan pembuatan spark agar sesuai dengan komputasi atau struktur data yang dievaluasi. Misalnya, jika kita ingin mengevaluasi kedua elemen tuple secara paralel, kita dapat membuat strategi yang menggunakan spark untuk mengevaluasi kedua sisi tuple tersebut.
```
type Strategy a = a -> Eval a
using :: a -> Strategy a -> a
```
```
import Control.Parallel.Strategies

parPair' :: Strategy (a, b)
parPair' (a, b) = do
  a' <- rpar a
  b' <- rpar b
  return (a', b')

fib :: Int -> Int
fib 0 = 0
fib 1 = 1
fib n = fib (n-1) + fib (n-2)

serial :: (Int, Int)
serial   = (fib 30, fib 31)

parallel :: (Int, Int)
parallel = runEval . parPair' $ (fib 30, fib 31)
```
Pola ini muncul begitu sering sehingga kombinator usingdapat digunakan untuk menuliskannya secara setara dalam bentuk seperti operator yang mungkin lebih menarik secara visual bagi sebagian orang.
```
using :: a -> Strategy a -> a
x `using` s = runEval (s x)

parallel ::: (Int, Int)
parallel = (fib 30, fib 31) `using` parPair
```
Sebagai contoh yang kurang dibuat-buat, pertimbangkan sebuah paralel parmapyang memetakan fungsi murni ke seluruh daftar nilai secara paralel.
```
import Control.Parallel.Strategies

parMap' :: (a -> b) -> [a] -> Eval [b]
parMap' f [] = return []
parMap' f (a:as) = do
  b  <- rpar (f a)
  bs <- parMap' f as
  return (b:bs)

result :: [Int]
result = runEval $ parMap' (+1) [1..1000]
```
Fungsi-fungsi di atas cukup berguna, tetapi akan gagal jika evaluasi argumen perlu diparalelkan lebih dari sekadar bentuk normal kepala lemah. Misalnya, jika argumennya rparadalah konstruktor bersarang, kita ingin memparalelkan seluruh bagian pekerjaan dalam mengevaluasi ekspresi ke bentuk normal, bukan hanya lapisan terluar. Karena itu, kita ingin menggeneralisasi strategi kita sehingga strategi evaluasi untuk argumen dapat diteruskan sebagai argumen ke strategi tersebut.  

Control.Parallel.Strategies berisi versi umum rparyang menyematkan logika evaluasi tambahan di dalam rparkomputasi pada monad Eval.  
`rparWith :: Strategy a -> Strategy a`  

Dengan menggunakan pustaka deepseq, kita sekarang dapat membangun varian Strategi dari rseq yang menghasilkan bentuk normal penuh.  
```
rdeepseq :: NFData a => Strategy a
rdeepseq x = rseq (force x)
```
Sekarang kita dapat membuat strategi "tingkat lebih tinggi" yang mengambil dua strategi dan menghasilkan komputasi yang, ketika dievaluasi, menggunakan strategi yang diberikan dalam penjadwalannya.
```
import Control.DeepSeq
import Control.Parallel.Strategies

evalPair :: Strategy a -> Strategy b -> Strategy (a, b)
evalPair sa sb (a, b) = do
  a' <- sa a
  b' <- sb b
  return (a', b')

parPair :: Strategy a -> Strategy b -> Strategy (a, b)
parPair sa sb = evalPair (rparWith sa) (rparWith sb)

fib :: Int -> Int
fib 0 = 0
fib 1 = 1
fib n = fib (n-1) + fib (n-2)

serial :: ([Int], [Int])
serial = (a, b)
  where
    a = fmap fib [0..30]
    b = fmap fib [1..30]

parallel :: ([Int], [Int])
parallel = (a, b) `using` evalPair rdeepseq rdeepseq
  where
    a = fmap fib [0..30]
    b = fmap fib [1..30]
```
Pola-pola ini diimplementasikan dalam pustaka Strategies bersama dengan beberapa bentuk umum dan kombinator lainnya untuk menggabungkan strategi agar sesuai dengan berbagai komputasi paralel.
```
parTraverse :: Traversable t => Strategy a -> Strategy (t a)
dot :: Strategy a -> Strategy a -> Strategy a
($||) :: (a -> b) -> Strategy a -> a -> b
(.||) :: (b -> c) -> Strategy b -> (a -> b) -> a -> c
```
Lihat:  
- Kontrol.Strategi.Konkuren

__STM__  
Memori transaksional perangkat lunak adalah teknik untuk membatasi blok transaksi atomik yang dijamin oleh runtime memiliki beberapa properti:  
- Tidak ada proses paralel yang dapat membaca dari blok atomik sampai transaksi selesai.
- Proses saat ini terisolasi dan tidak dapat melihat perubahan apa pun yang dilakukan oleh proses paralel lainnya.

Ini mirip dengan atomisitas yang dijamin oleh basis data. stmPustaka ini menyediakan antarmuka komposisi yang bagus untuk membangun primitif tingkat tinggi yang dapat disusun dalam blok atomik untuk membangun logika konkurensi yang aman tanpa perlu khawatir tentang kebuntuan dan kerusakan memori dari pendekatan threaded dan referensi yang dapat diubah untuk membangun algoritma paralel.  
```
atomically :: STM a -> IO a
orElse :: STM a -> STM a -> STM a
retry :: STM a

newTVar :: a -> STM (TVar a)
newTVarIO :: a -> IO (TVar a)
writeTVar :: TVar a -> a -> STM ()
readTVar :: TVar a -> STM a

modifyTVar :: TVar a -> (a -> a) -> STM ()
modifyTVar' :: TVar a -> (a -> a) -> STM ()
```
Kekuatan prinsip kemurnian Haskell menjamin bahwa transaksi dalam STM bersifat murni dan selalu dapat di-rollback jika sebuah commit gagal. Contoh penggunaannya ditunjukkan di bawah ini.
```
import Control.Monad
import Control.Concurrent
import Control.Concurrent.STM

type Account = TVar Double

transfer :: Account -> Account -> Double -> STM ()
transfer from to amount = do
  available <- readTVar from
  when (amount > available) retry

  modifyTVar from (+ (-amount))
  modifyTVar to   (+ amount)

-- Threads are scheduled non-deterministically.
actions :: Account -> Account -> [IO ThreadId]
actions a b = map forkIO [
     -- transfer to
       atomically (transfer a b 10)
     , atomically (transfer a b (-20))
     , atomically (transfer a b 30)

     -- transfer back
     , atomically (transfer a b (-30))
     , atomically (transfer a b 20)
     , atomically (transfer a b (-10))
   ]

main :: IO ()
main = do
  accountA <- atomically $ newTVar 60
  accountB <- atomically $ newTVar 0

  sequence_ (actions accountA accountB)

  balanceA <- atomically $ readTVar accountA
  balanceB <- atomically $ readTVar accountB

  print $ balanceA == 60
  print $ balanceB == 0
```

__Monad Par__  
Dengan menggunakan monad Par, kita mengekspresikan komputasi kita sebagai grafik aliran data yang dijadwalkan sesuai urutan koneksi antara komputasi bercabang yang saling bertukar komputasi hasil dengan IVar.  
```
new :: Par (IVar a)
put :: NFData a => IVar a -> a -> Par ()
get :: IVar a -> Par a
fork :: Par () -> Par ()
spawn :: NFData a => Par a -> Par (IVar a)
```
```
{-# LANGUAGE NoMonadFailDesugaring #-}

import Control.Monad
import Control.Monad.Par

f , g :: Int -> Int
f x = x + 10
g x = x * 10

--   f x      g x
--     \     /
--      a + b
--      /   \
-- f (a+b)  g (a+b)
--      \   /
--      (d,e)

example1 :: Int -> (Int, Int)
example1 x = runPar $ do
  [a, b, c, d, e] <- replicateM 5 new
  fork (put a (f x))
  fork (put b (g x))
  a' <- get a
  b' <- get b
  fork (put c (a' + b'))
  c' <- get c
  fork (put d (f c'))
  fork (put e (g c'))
  d' <- get d
  e' <- get e
  return (d', e')

example2 :: [Int]
example2 = runPar $ do
  xs <- parMap (+ 1) [1 .. 25]
  return xs

-- foldr (+) 0 (map (^2) [1..xs])
example3 :: Int -> Int
example3 n = runPar $ do
  let range = (InclusiveRange 1 n)
  let mapper x = return (x ^ 2)
  let reducer x y = return (x + y)
  parMapReduceRangeThresh 10 range mapper reducer 0
```

__Asinkron__  
Async adalah serangkaian fungsi tingkat lebih tinggi yang bekerja di atas Control.Concurrent dan STM.
```
async :: IO a -> IO (Async a)
wait :: Async a -> IO a
cancel :: Async a -> IO ()
concurrently :: IO a -> IO b -> IO (a, b)
race :: IO a -> IO b -> IO (Either a b)
```
```
import Control.Monad
import Control.Applicative
import Control.Concurrent
import Control.Concurrent.Async
import Data.Time

timeit :: IO a -> IO (a,Double)
timeit io = do
  t0 <- getCurrentTime
  a <- io
  t1 <- getCurrentTime
  return (a, realToFrac (t1 `diffUTCTime` t0))

worker :: Int -> IO Int
worker n = do
  -- simulate some work
  threadDelay (10^2 * n)
  return (n * n)

-- Spawn 2 threads in parallel, halt on both finished.
test1 :: IO (Int, Int)
test1 = do
  val1 <- async $ worker 1000
  val2 <- async $ worker 2000
  (,) <$> wait val1 <*> wait val2

-- Spawn 2 threads in parallel, halt on first finished.
test2 :: IO (Either Int Int)
test2 = do
  let val1 = worker 1000
  let val2 = worker 2000
  race val1 val2

-- Spawn 10000 threads in parallel, halt on all finished.
test3 :: IO [Int]
test3 = mapConcurrently worker [0..10000]

main :: IO ()
main = do
  print =<< timeit test1
  print =<< timeit test2
  print =<< timeit test3
``` 

__Penguraian__  
Kombinator parser awalnya dikembangkan dalam bahasa pemrograman Haskell dan dalam 10 tahun terakhir telah terjadi banyak penyempurnaan dan peningkatan pada pustaka kombinator parser. Saat ini Haskell memiliki ekosistem parser yang luar biasa.  

__Parsec__  
Untuk melakukan parsing di Haskell, cukup umum untuk menggunakan serangkaian pustaka yang dikenal sebagai Parser Combinators yang memungkinkan kita menulis kode untuk menghasilkan parser yang membangun dirinya sendiri dari deskripsi abstrak tata bahasa yang dijelaskan dengan kombinator.
|       | Kombinator |
| :--- | :--- |
| `<\|>` | Operator pilihan mencoba untuk menguraikan argumen pertama sebelum melanjutkan ke argumen kedua. |
| `many` | Menerima sejumlah ekspresi yang sesuai dengan pola yang diberikan dan mengembalikannya sebagai sebuah daftar. |
| `many1` | Seperti `many`, tetapi membutuhkan setidaknya satu kecocokan. |
| `optional` | Secara opsional menguraikan pola yang diberikan dan mengembalikan nilainya sebagai `Maybe`. |
| `try` | Operator backtracking memungkinkan kita untuk mengurai ekspresi pencocokan yang ambigu dan memulai kembali dengan pola yang berbeda. |  

<|> dapat dirangkai secara berurutan untuk menghasilkan serangkaian opsi.

Ada dua gaya penulisan Parsec, seseorang dapat memilih untuk menulis dengan monad atau dengan aplikatif.  
```
parseM :: Parser Expr
parseM = do
  a <- identifier
  char '+'
  b <- identifier
  return $ Add a b
```
Kode yang sama yang ditulis dengan menggunakan aplikatif juga menggunakan kombinator aplikatif:
```
-- | Sequential application.
(<*>) :: f (a -> b) -> f a -> f b

-- | Sequence actions, discarding the value of the first argument.
(*>) :: f a -> f b -> f b
(*>) = liftA2 (const id)

-- | Sequence actions, discarding the value of the second argument.
(<*) :: f a -> f b -> f a
(<*) = liftA2 const
```
```
parseA :: Parser Expr
parseA = Add <$> identifier <* char '+' <*> identifier
```
Sebagai contoh, jika kita ingin mengurai ekspresi lambda sederhana, kita dapat mengkodekan logika pengurai sebagai komposisi dari kombinator-kombinator ini yang menghasilkan pengurai string ketika dievaluasi dengan parse.  
```
import Text.Parsec
import Text.Parsec.String

data Expr
  = Var Char
  | Lam Char Expr
  | App Expr Expr
  deriving Show

lam :: Parser Expr
lam = do
  char '\\'
  n <- letter
  string "->"
  e <- expr
  return $ Lam n e

app :: Parser Expr
app = do
  apps <- many1 term
  return $ foldl1 App apps

var :: Parser Expr
var = do
  n <- letter
  return $ Var n

parens :: Parser Expr -> Parser Expr
parens p = do
  char '('
  e <- p
  char ')'
  return e

term :: Parser Expr
term = var <|> parens expr

expr :: Parser Expr
expr = lam <|> app

decl :: Parser Expr
decl = do
  e <- expr
  eof
  return e

test :: IO ()
test = parseTest decl "\\y->y(\\x->x)y"

main :: IO ()
main = test >>= print
```

__Lexer Kustom__  
Pada contoh sebelumnya, proses leksikal tidak diperlukan karena setiap leksim dipetakan ke kumpulan karakter berurutan dalam tipe aliran. Jika kita ingin memperluas parser ini dengan serangkaian token yang tidak sepele, maka Parsec menyediakan serangkaian fungsi untuk mendefinisikan leksikal dan mengintegrasikannya dengan kombinator parser. Contoh paling sederhana dibangun di atas definisi bahasa Parsec bawaan yang mendefinisikan serangkaian skema leksikal yang paling umum.  

Sebagai contoh, kita akan membangun tata bahasa bahasa kosong di atas tata bahasa haskellDef yang menggunakan token Teks alih-alih string.  
```
{-# LANGUAGE OverloadedStrings #-}

import Text.Parsec
import Text.Parsec.Text
import qualified Text.Parsec.Token as Tok
import qualified Text.Parsec.Language as Lang

import Data.Functor.Identity (Identity)
import qualified Data.Text as T
import qualified Data.Text.IO as TIO

data Expr
  = Var T.Text
  | App Expr Expr
  | Lam T.Text Expr
  deriving (Show)

lexer :: Tok.GenTokenParser T.Text () Identity
lexer = Tok.makeTokenParser style

style :: Tok.GenLanguageDef T.Text () Identity
style = Lang.emptyDef
  { Tok.commentStart    = "{-"
  , Tok.commentEnd      = "-}"
  , Tok.commentLine     = "--"
  , Tok.nestedComments  = True
  , Tok.identStart      = letter
  , Tok.identLetter     = alphaNum <|> oneOf "_'"
  , Tok.opStart         = Tok.opLetter style
  , Tok.opLetter        = oneOf ":!#$%&*+./<=>?@\\^|-~"
  , Tok.reservedOpNames = []
  , Tok.reservedNames   = []
  , Tok.caseSensitive   = True
  }

parens :: Parser a -> Parser a
parens = Tok.parens lexer

reservedOp :: T.Text -> Parser ()
reservedOp op = Tok.reservedOp lexer (T.unpack op)

ident :: Parser T.Text
ident = T.pack <$> Tok.identifier lexer

contents :: Parser a -> Parser a
contents p = do
  Tok.whiteSpace lexer
  r <- p
  eof
  return r

var :: Parser Expr
var = do
  var <- ident
  return (Var var )

app :: Parser Expr
app = do
  e1 <- expr
  e2 <- expr
  return (App e1 e2)

fun :: Parser Expr
fun = do
  reservedOp "\\"
  binder <- ident
  reservedOp "."
  rhs <- expr
  return (Lam binder rhs)

expr :: Parser Expr
expr = do
  es <- many1 aexp
  return (foldl1 App es)

aexp :: Parser Expr
aexp = fun <|> var <|> (parens expr)

test :: T.Text -> Either ParseError Expr
test = parse (contents expr) "<stdin>"

repl :: IO ()
repl = do
  str <- TIO.getLine
  print (test str)
  repl

main :: IO ()
main = repl
```
Lihat: Teks.Parsec.Bahasa  

__Penguraian Sederhana__  
Dengan menggabungkan leksikal dan parser kita, kita dapat menulis parser yang lebih tangguh untuk sintaks kalkulus lambda sederhana kita.
```
module Parser (parseExpr) where

import Text.Parsec
import Text.Parsec.String (Parser)
import Text.Parsec.Language (haskellStyle)

import qualified Text.Parsec.Expr as Ex
import qualified Text.Parsec.Token as Tok

type Id = String

data Expr
  = Lam Id Expr
  | App Expr Expr
  | Var Id
  | Num Int
  | Op  Binop Expr Expr
  deriving (Show)

data Binop = Add | Sub | Mul deriving Show

lexer :: Tok.TokenParser ()
lexer = Tok.makeTokenParser style
  where ops = ["->","\\","+","*","-","="]
        style = haskellStyle {Tok.reservedOpNames = ops }

reservedOp :: String -> Parser ()
reservedOp = Tok.reservedOp lexer

identifier :: Parser String
identifier = Tok.identifier lexer

parens :: Parser a -> Parser a
parens = Tok.parens lexer

contents :: Parser a -> Parser a
contents p = do
  Tok.whiteSpace lexer
  r <- p
  eof
  return r

natural :: Parser Integer
natural = Tok.natural lexer

variable :: Parser Expr
variable = do
  x <- identifier
  return (Var x)

number :: Parser Expr
number = do
  n <- natural
  return (Num (fromIntegral n))

lambda :: Parser Expr
lambda = do
  reservedOp "\\"
  x <- identifier
  reservedOp "->"
  e <- expr
  return (Lam x e)

aexp :: Parser Expr
aexp =  parens expr
    <|> variable
    <|> number
    <|> lambda

term :: Parser Expr
term = Ex.buildExpressionParser table aexp
  where infixOp x f = Ex.Infix (reservedOp x >> return f)
        table = [[infixOp "*" (Op Mul) Ex.AssocLeft],
                 [infixOp "+" (Op Add) Ex.AssocLeft]]

expr :: Parser Expr
expr = do
  es <- many1 term
  return (foldl1 App es)

parseExpr :: String -> Expr
parseExpr input =
  case parse (contents expr) "<stdin>" input of
    Left err -> error (show err)
    Right ast -> ast

main :: IO ()
main = getLine >>= print . parseExpr >> main
```
Mencobanya:
```
λ: runhaskell simpleparser.hs
1+2
Op Add (Num 1) (Num 2)

\i -> \x -> x
Lam "i" (Lam "x" (Var "x"))

\s -> \f -> \g -> \x -> f x (g x)
Lam "s" (Lam "f" (Lam "g" (Lam "x" (App (App (Var "f") (Var "x")) (App (Var "g") (Var "x"))))))
```

__Megaparsec__  
Megaparsec adalah generalisasi dari parsec yang dapat bekerja dengan beberapa aliran input.  
- Teks (ketat dan malas)  
- ByteString (ketat dan malas)
- String = [Char]

Megaparsec adalah bentuk parsec yang diperluas dan dioptimalkan yang dapat digunakan untuk menulis parser yang jauh lebih besar dan kompleks dengan lexer khusus dan penanganan pesan kesalahan ala Clang.  

Contoh kalkulus lambda di bawah ini cukup ringkas:
```
{-# LANGUAGE OverloadedStrings #-}

import Control.Monad.Combinators
import Data.Text (Text)
import Text.Megaparsec
import Text.Megaparsec.Char

type Parser = Parsec Expr Text

data Expr
  = Var Char
  | Lam Char Expr
  | App Expr Expr
  deriving (Eq, Ord, Show)

instance ShowErrorComponent Expr where
  showErrorComponent = show

lam :: Parser Expr
lam = do
  char '\\'
  n <- letterChar
  string "->"
  e <- expr
  return $ Lam n e

app :: Parser Expr
app = do
  apps <- many term
  return $ foldl1 App apps

var :: Parser Expr
var = do
  n <- letterChar
  return $ Var n

parens :: Parser Expr -> Parser Expr
parens p = do
  char '('
  e <- p
  char ')'
  return e

term :: Parser Expr
term = var <|> parens expr

expr :: Parser Expr
expr = lam <|> app

decl :: Parser Expr
decl = do
  e <- expr
  eof
  return e

example :: Text
example = "\\y->y(\\x->x)y"

main :: IO ()
main = case parse decl "<stdin>" example of
  Left bundle -> putStr (errorBundlePretty bundle)
  Right result -> print result
```

__Attoparsec__  
Attoparsec adalah kombinator parser seperti Parsec tetapi lebih cocok untuk parsing massal file teks dan biner berukuran besar daripada parsing sintaks bahasa ke AST. Jika ditulis dengan benar, parser Attoparsec dapat efisien .  

Salah satu perbedaan penting antara Parsec dan Attoparsec adalah trytidak adanya operator backtracking ( ) dan hal ini mencerminkan model parser yang mendasari Attoparsec yang berbeda.  

Untuk bahasa kalkulus lambda sederhana, kita dapat menggunakan attoparsec dengan cara yang hampir sama seperti kita menggunakan parsec:  
```
{-# LANGUAGE OverloadedStrings #-}
{-# OPTIONS_GHC -fno-warn-unused-do-bind #-}

import Control.Applicative
import Data.Attoparsec.Text
import qualified Data.Text as T
import qualified Data.Text.IO as T
import Data.List (foldl1')

data Name
  = Gen Int
  | Name T.Text
  deriving (Eq, Show, Ord)

data Expr
  = Var Name
  | App Expr Expr
  | Lam [Name] Expr
  | Lit Int
  | Prim PrimOp
  deriving (Eq, Show)

data PrimOp
  = Add
  | Sub
  | Mul
  | Div
  deriving (Eq, Show)

data Defn = Defn Name Expr
  deriving (Eq, Show)

name :: Parser Name
name = Name . T.pack <$> many1 letter

num :: Parser Expr
num = Lit <$> signed decimal

var :: Parser Expr
var = Var <$> name

lam :: Parser Expr
lam = do
  string "\\"
  vars <- many1 (skipSpace *> name)
  skipSpace *> string "->"
  body <- expr
  return (Lam vars body)

eparen :: Parser Expr
eparen = char '(' *> expr <* skipSpace <* char ')'

prim :: Parser Expr
prim = Prim <$> (
      char '+' *> return Add
  <|> char '-' *> return Sub
  <|> char '*' *> return Mul
  <|> char '/' *> return Div)

expr :: Parser Expr
expr = foldl1' App <$> many1 (skipSpace *> atom)

atom :: Parser Expr
atom = try lam
    <|> eparen
    <|> prim
    <|> var
    <|> num

def :: Parser Defn
def = do
  skipSpace
  nm <- name
  skipSpace *> char '=' *> skipSpace
  ex <- expr
  skipSpace <* char ';'
  return $ Defn nm ex

file :: T.Text -> Either String [Defn]
file = parseOnly (many def <* skipSpace)

parseFile :: FilePath -> IO (Either T.Text [Defn])
parseFile path = do
  contents <- T.readFile path
  case file contents of
    Left a -> return $ Left (T.pack a)
    Right b -> return $ Right b

main :: IO (Either T.Text [Defn])
main = parseFile "simple.ml"
```
Sebagai contoh, coba gunakan parser di atas dengan ekspresi lambda sederhana berikut.
```
f = g (x - 1);
g = f (x + 1);
h = \x y -> (f x) + (g y);
```
Attoparsec beradaptasi dengan sangat baik terhadap penguraian gaya protokol biner dan jaringan, ini diekstrak dari implementasi kecil protokol jaringan konsensus terdistribusi:
```
{-# LANGUAGE OverloadedStrings #-}

import Control.Monad
import Data.Attoparsec.ByteString
import Data.Attoparsec.ByteString.Char8 as A
import Data.ByteString.Char8

data Action
  = Success
  | KeepAlive
  | NoResource
  | Hangup
  | NewLeader
  | Election
  deriving (Show)

newtype Sender = Sender ByteString
  deriving (Show)

newtype Payload = Payload ByteString
  deriving (Show)

data Message
  = Message
      { action :: Action,
        sender :: Sender,
        payload :: Payload
      }
  deriving (Show)

proto :: Parser Message
proto = do
  act <- paction
  send <- Sender <$> A.takeTill (== '.')
  body <- Payload <$> A.takeTill A.isSpace
  endOfLine
  return $ Message act send body

paction :: Parser Action
paction = do
  c <- anyWord8
  case c of
    1 -> return Success
    2 -> return KeepAlive
    3 -> return NoResource
    4 -> return Hangup
    5 -> return NewLeader
    6 -> return Election
    _ -> mzero

main :: IO ()
main = do
  let msgtext = "\x01\x6c\x61\x70\x74\x6f\x70\x2e\x33\x2e\x31\x34\x31\x35\x39\x32\x36\x35\x33\x35\x0A"
  let msg = parseOnly proto msgtext
  print msg
```

__Konfigurator__  
Configurator adalah sebuah pustaka untuk mengkonfigurasi daemon dan program Haskell. Pustaka ini menggunakan bahasa konfigurasi yang sederhana namun fleksibel, mendukung beberapa tipe data yang paling umum dibutuhkan, serta interpolasi string dari konfigurasi atau lingkungan sistem.  
```
{-# LANGUAGE OverloadedStrings #-}

import Data.Text
import qualified Data.Configurator as C

data Config = Config
  { verbose      :: Bool
  , loggingLevel :: Int
  , logfile      :: FilePath
  , dbHost       :: Text
  , dbUser       :: Text
  , dbDatabase   :: Text
  , dbpassword   :: Maybe Text
  } deriving (Eq, Show)

readConfig :: FilePath -> IO Config
readConfig cfgFile = do
  cfg          <- C.load [C.Required cfgFile]
  verbose      <- C.require cfg "logging.verbose"
  loggingLevel <- C.require cfg "logging.loggingLevel"
  logFile      <- C.require cfg "logging.logfile"
  hostname     <- C.require cfg "database.hostname"
  username     <- C.require cfg "database.username"
  database     <- C.require cfg "database.database"
  password     <- C.lookup cfg "database.password"
  return $ Config verbose loggingLevel logFile hostname username database password

main :: IO ()
main = do
  cfg <-readConfig "example.config"
  print cfg
```
Contoh berkas konfigurasi:
```
logging 
{
  verbose      = true
  logfile      = "/tmp/app.log"
  loggingLevel = 3
}

database
{
  hostname = "us-east-1.rds.amazonaws.com"
  username = "app"
  database = "booktown"
  password = "hunter2"
}
```
Configurator juga menyertakan sebuah importarahan yang memungkinkan konfigurasi aplikasi kompleks untuk dibagi menjadi beberapa file yang lebih kecil, atau data konfigurasi untuk dibagikan di antara beberapa aplikasi.  

__Aplikasi Optparse__  
Optparse-applicative adalah pustaka kombinator untuk membangun antarmuka baris perintah yang menerima berbagai flag, perintah, dan switch pengguna, lalu memetakannya ke dalam struktur data Haskell yang dapat menangani input tersebut. Antarmuka utamanya adalah melalui functor aplikatif Parserdan berbagai kombinator seperti strArgumentdan flagyang mengisi tabel parsing opsi dengan beberapa aksi monadik yang mengembalikan nilai Haskell. Urutan nilai yang dihasilkan dapat digabungkan secara aplikatif ke dalam struktur data Config yang lebih besar yang menyimpan semua opsi yang diberikan. Header --help juga secara otomatis dihasilkan dari kombinator.
```
./optparse
Usage: optparse.hs [filename...] [--quiet] [--cheetah]

Available options:
  -h,--help                Show this help text
  filename...              Input files
  --quiet                  Whether to shut up.
  --cheetah                Perform task quickly.
import Data.List
import Data.Monoid
import Options.Applicative

data Opts = Opts
  { _files :: [String]
  , _quiet :: Bool
  , _fast :: Speed
  }

data Speed = Slow | Fast

options :: Parser Opts
options = Opts <$> filename <*> quiet <*> fast
  where
    filename :: Parser [String]
    filename = many $ argument str $
         metavar "filename..."
      <> help "Input files"

    fast :: Parser Speed
    fast = flag Slow Fast $
         long "cheetah"
      <> help "Perform task quickly."

    quiet :: Parser Bool
    quiet = switch $
         long "quiet"
      <> help "Whether to shut up."

greet :: Opts -> IO ()
greet (Opts files quiet fast) = do
  putStrLn "reading these files:"
  mapM_ print files

  case fast of
    Fast -> putStrLn "quickly"
    Slow -> putStrLn "slowly"

  case quiet of
    True  -> putStrLn "quietly"
    False -> putStrLn "loudly"

opts :: ParserInfo Opts
opts = info (helper <*> options) fullDesc

main :: IO ()
main = execParser opts >>= greet
```

__Optparse Generik__  
Banyak optparse-applicativeparser baris perintah juga dapat dihasilkan menggunakan Generics dari deskripsi record. Pendekatan ini tidak sepenuhnya sempurna tetapi cukup berfungsi dengan baik untuk aplikasi baris perintah sederhana dengan beberapa opsi. Untuk antarmuka yang lebih kompleks dengan subperintah dan informasi bantuan, Anda perlu kembali ke optparse-applicativelevel tersebut. Misalnya:
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE DeriveAnyClass #-}
{-# LANGUAGE DeriveGeneric #-}
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE TypeOperators #-}

import Options.Generic

data Options = Options
  { verbose :: Bool     <?> "Enable verbose mode"
  , input   :: FilePath <?> "Input file"
  , output  :: FilePath <?> "Output file"
  }
  deriving (Generic, Show, ParseRecord)

main :: IO ()
main = do
  opts <- getRecord "My CLI"
  print (opts :: Options)
```

__Happy & Alex__  
Happy adalah sistem generator parser untuk Haskell, mirip dengan alat `yacc` untuk C. Ia bekerja sebagai preprosesor dengan sintaksnya sendiri yang menghasilkan tabel parse dari dua spesifikasi, file lexer dan file parser. Happy tidak memiliki implementasi parser yang sama dengan kombinator parser dan dapat bekerja secara efektif dengan tata bahasa rekursif kiri tanpa faktorisasi eksplisit. Ia juga dapat dengan mudah dimodifikasi untuk melacak informasi posisi untuk token dan menangani aturan parsing offside untuk tata bahasa yang sensitif terhadap indentasi. Happy digunakan dalam GHC sendiri untuk tata bahasa Haskell.  
- Lexer.x
- Parser.y
  
Menjalankan perintah mandiri akan mengambil file sumber Alex/Happy dari stdin dan menghasilkan serta mengeluarkan modul Haskell. File Alex dan Happy dapat berisi kode Haskell sembarang yang dapat di-escape ke output.  
```
$ alex Lexer.x -o Lexer.hs
$ happy Parser.y -o Parser.hs
```
Modul yang dihasilkan umumnya tidak mudah dibaca manusia dan sayangnya pesan kesalahan diberikan dalam kode sumber Haskell, bukan kode sumber Happy. Apa pun yang diapit dalam tanda kurung kurawal diinterpretasikan sebagai Haskell literal, sedangkan kode di luar tanda kurung kurawal diinterpretasikan sebagai tata bahasa parser.  
```
{

-- This is Haskell 
module Parser where

}

-- This is Happy
%tokentype { Lexeme Token }
%error { parseError }

%monad { Parse }

{

-- This is Haskell again
parseExpr :: String -> Either String [Expr]
parseExpr input = 
  let tokenStream = scanTokens input in
  runExcept (expr tokenStream)
}
```
Happy dan Alex dapat diintegrasikan ke dalam file cabal hanya dengan menyertakan file Parser.ydan Lexer.x di dalam modul yang diekspos dan menambahkannya ke pragma build-tools.
```
exposed-modules: Parser, Lexer
build-tools: alex , happy
```

__Lexer__  
Sebagai contoh, kita dapat mendefinisikan lexer mainan kecil dengan serangkaian token khusus.
```
{
module Lexer (
  Token(..),
  scanTokens
) where

import Syntax
}

%wrapper "basic"

$digit = 0-9
$alpha = [a-zA-Z]
$eol   = [\n]

tokens :-

  -- Whitespace insensitive
  $eol                          ;
  $white+                       ;
  print                         { \s -> TokenPrint }
  $digit+                       { \s -> TokenNum (read s) }
  \=                            { \s -> TokenEq }
  $alpha [$alpha $digit \_ \']* { \s -> TokenSym s }

{

data Token 
  = TokenNum Int
  | TokenSym String
  | TokenPrint
  | TokenEq
  | TokenEOF
  deriving (Eq,Show)

scanTokens :: String -> [Token]
scanTokens = alexScanTokens

}
```

__Parser__  
Parser terkait adalah daftar aturan produksi dan monad untuk menjalankan parser. Aturan produksi terdiri dari serangkaian opsi di sebelah kiri dan menghasilkan ekspresi Haskell di sebelah kanan dengan metavariabel terindeks ( $1, $2, …) yang dipetakan ke istilah yang diurutkan di sebelah kiri (yaitu pada istilah kedua term~ $1, term~ $2).
```
terms
    : term                   { [$1] }
    | term terms             { $1 : $2 }
```
Contoh modul parser:
```
{
{-# LANGUAGE GeneralizedNewtypeDeriving #-}

module Parser (
  parseExpr,
) where

import Lexer
import Syntax

import Control.Monad.Except
}

%name expr
%tokentype { Token }
%monad { Except String } { (>>=) } { return }
%error { parseError }

%token
    int   { TokenNum $$ }
    var   { TokenSym $$ }
    print { TokenPrint }
    '='   { TokenEq }

%%

terms 
  : term                   { [$1] }
  | term terms             { $1 : $2 }

term 
  : var                    { Var $1 }
  | var '=' int            { Assign $1 $3 }
  | print term             { Print $2 }

{

parseError :: [Token] -> Except String a
parseError (l:ls) = throwError (show l)
parseError [] = throwError "Unexpected end of Input"

parseExpr :: String -> Either String [Expr]
parseExpr input = 
  let tokenStream = scanTokens input in
  runExcept (expr tokenStream)
}
```
Sebagai contoh input sederhana, perhatikan program sederhana berikut ini.
```
x = 4
print x
y = 5
print y
y = 6
print y
```

__Streaming__  
__Lazy IO__  
Masalah dengan menggunakan pendekatan monadik biasa untuk memproses data yang terkumpul melalui IO adalah bahwa alat Prelude mengharuskan kita untuk memuat sejumlah besar data ke dalam memori sekaligus sebelum kita dapat memulai komputasi.
```
mapM :: (Monad m, Traversable t) => (a -> m b) -> t a -> m (t b)
sequence :: (Monad m, Traversable t) => t (m a) -> m (t a)
```
Membaca dari file akan membuat thunk untuk string yang kemudian akan membaca file tersebut. Masalahnya adalah metode ini mengaitkan urutan efek IO dengan urutan evaluasi, yang sulit dipahami dalam skala besar.  

Perhatikan bahwa biasanya hukum monad (dengan tidak adanya seq) menjamin bahwa komputasi ini harus identik. Tetapi dengan menggunakan lazy IO, kita dapat membangun kasus degenerasi.  
```
import System.IO

main :: IO ()
main = do
  withFile "foo.txt" ReadMode $ \fd -> do
    contents <- hGetContents fd
    print contents
  -- "foo\n"

  contents <- withFile "foo.txt" ReadMode hGetContents
  print contents
  -- ""
```
Jadi yang kita butuhkan adalah sistem untuk menjamin penanganan sumber daya yang deterministik dengan penggunaan memori yang konstan. Untuk tujuan itu, baik pustaka Conduits maupun Pipes memecahkan masalah ini menggunakan pendekatan yang berbeda (meskipun sebagian besar setara).  

__Pipa__  
```
await :: Monad m => Pipe a y m a
yield :: Monad m => a -> Pipe x a m ()

(>->) :: Monad m
      => Pipe a b m r
      -> Pipe b c m r
      -> Pipe a c m r

runEffect :: Monad m => Effect m r -> m r
toListM :: Monad m => Producer a m () -> m [a]
```
Pipes adalah pustaka pemrosesan aliran data dengan penekanan kuat pada semantik statis komposisi. Penggunaan paling sederhana adalah menghubungkan fungsi "pipe" dengan (>->)operator komposisi, di mana setiap komponen dapat awaitmendorong yield dan menarik nilai di sepanjang aliran data.
```
import Pipes
import Pipes.Prelude as P
import Control.Monad
import Control.Monad.Identity

a :: Producer Int Identity ()
a = forM_ [1..10] yield

b :: Pipe Int Int Identity ()
b =  forever $ do
  x <- await
  yield (x*2)
  yield (x*3)
  yield (x*4)

c :: Pipe Int Int Identity ()
c = forever $ do
  x <- await
  if (x `mod` 2) == 0
    then yield x
    else return ()

result :: [Int]
result = P.toList $ a >-> b >-> c
```
Sebagai contoh, kita bisa membuat pipa "FizzBuzz".
```
{-# LANGUAGE MultiWayIf #-}

import Pipes
import qualified Pipes.Prelude as P

count :: Producer Integer IO ()
count = each [1..100]

fizzbuzz :: Pipe Integer String IO ()
fizzbuzz = do
  n <- await
  if | n `mod` 15 == 0 -> yield "FizzBuzz"
     | n `mod` 5  == 0 -> yield "Fizz"
     | n `mod` 3  == 0 -> yield "Buzz"
     | otherwise       -> return ()
  fizzbuzz

main :: IO ()
main = runEffect $ count >-> fizzbuzz >-> P.stdoutLn
```
Untuk melanjutkan kasus degeneratif yang telah kita buat dengan Lazy IO, pertimbangkan bahwa sekarang kita dapat menyusun dan mengurutkan tindakan deterministik pada file tanpa perlu khawatir tentang urutan efek.
```
import Pipes
import Pipes.Prelude as P
import System.IO

readF :: FilePath -> Producer String IO ()
readF file = do
    lift $ putStrLn $ "Opened" ++ file
    h <- lift $ openFile file ReadMode
    fromHandle h
    lift $ putStrLn $ "Closed" ++ file
    lift $ hClose h

main :: IO ()
main = runEffect $ readF "foo.txt" >-> P.take 3 >-> stdoutLn
```
Ini adalah contoh sederhana dari fungsionalitas pipe. Dokumentasi untuk pipe sangat luas dan banyak perhatian telah diberikan untuk membuat pustaka ini sangat lengkap. pipesIni adalah contoh cemerlang dari desain yang mudah diakses namun didorong oleh teori kategori.  

Lihat: Tutorial Pipa  

__ZeroMQ__  
-bracket :: MonadSafe m => Base m a -> (a -> Base m b) -> (a -> m c) -> m c-  
Sebagai contoh yang memotivasi, ZeroMQ adalah pustaka pengiriman pesan jaringan yang mengabstraksi soket Unix tradisional ke berbagai topologi jaringan. Yang paling penting, ZeroMQ tidak dirancang untuk menjamin jaminan transaksional apa pun untuk pengiriman atau pemulihan jika terjadi kesalahan, sehingga perlu dirancang lapisan di atasnya untuk menyediakan perilaku yang diinginkan pada lapisan aplikasi.  

Dalam Haskell, kita ingin menjamin bahwa jika kita melakukan polling pada sebuah socket, pesan akan terkirim tepat waktu atau menganggap sumber daya tersebut dalam keadaan error dan pulih darinya. Dengan menggunakan pipe, pipes-safekita dapat mengelola siklus hidup sumber daya IO lazy dan dapat menangani kegagalan, penghentian sumber daya, dan finalisasi dengan aman dan elegan. Dalam bahasa lain, logika semacam ini akan tersebar di beberapa tempat, atau ditempatkan dalam konteks global dan rentan menimbulkan kesalahan dan kondisi race yang halus. Dengan menggunakan pipe, kita mendapatkan abstraksi yang rapi dan tepat yang dirancang khusus untuk kasus penggunaan seperti ini.  

Sebagai contoh, sekarang kita dapat mengapit pembuatan dan finalisasi soket ZeroMQ di dalam SafeTmonad transformer, yang menjamin bahwa setelah pengiriman pesan berhasil, kita akan menjalankan fungsi pipes seperti yang diharapkan, atau jika gagal, kita akan menghentikan eksekusi dan memfinalisasi soket.  
```
import Pipes
import Pipes.Safe
import qualified Pipes.Prelude as P

import System.Timeout (timeout)
import Data.ByteString.Char8
import qualified System.ZMQ as ZMQ

data Opts = Opts
  { _addr    :: String  -- ^ ZMQ socket address
  , _timeout :: Int     -- ^ Time in milliseconds for socket timeout
  }

recvTimeout :: Opts -> ZMQ.Socket a -> Producer ByteString (SafeT IO) ()
recvTimeout opts sock = do
  body <- liftIO $ timeout (_timeout opts) (ZMQ.receive sock [])
  case body of
    Just msg -> do
      liftIO $ ZMQ.send sock msg []
      yield msg
      recvTimeout opts sock
    Nothing  -> liftIO $ print "socket timed out"

collect :: ZMQ.Context
        -> Opts
        -> Producer ByteString (SafeT IO) ()
collect ctx opts = bracket zinit zclose (recvTimeout opts)
  where
    -- Initialize the socket
    zinit = do
      liftIO $ print "waiting for messages"
      sock <- ZMQ.socket ctx ZMQ.Rep
      ZMQ.bind sock (_addr opts)
      return sock

    -- On timeout or completion guarantee the socket get closed.
    zclose sock = do
      liftIO $ print "finalizing"
      ZMQ.close sock

runZmq :: ZMQ.Context -> Opts -> IO ()
runZmq ctx opts = runSafeT $ runEffect $
  collect ctx opts >-> P.take 10 >-> P.print

main :: IO ()
main = do
  ctx <- ZMQ.init 1
  let opts = Opts {_addr = "tcp://127.0.0.1:8000", _timeout = 1000000 }
  runZmq ctx opts
  ZMQ.term ctx
```

__Saluran__  
```
await :: Monad m => ConduitM i o m (Maybe i)
yield :: Monad m => o -> ConduitM i o m ()

runConduit :: Monad m => ConduitT () Void m r -> m r
(.|) :: Monad m
     => ConduitM a b m ()
     -> ConduitM b c m r
     -> ConduitM a c m r
```
Conduit secara konseptual serupa meskipun secara filosofis berbeda dalam pendekatan terhadap masalah yang sama, yaitu penanganan sumber daya deterministik dengan ruang konstan untuk sumber daya I/O.  

Perbedaan awal pertama adalah bahwa fungsi `await` sekarang mengembalikan nilai Maybeyang memungkinkan penanganan penghentian yang berbeda.  

Sejak versi 1.2.8, operator penghubung dan penggabungan terpisah telah dihentikan penggunaannya dan digantikan oleh satu operator penggabungan tunggal (.|).  
```
{-# LANGUAGE MultiWayIf #-}

import Control.Monad.Trans
import Data.Conduit
import qualified Data.Conduit.List as CL

source :: ConduitT () Int IO ()
source = CL.sourceList [1 .. 100]

conduit :: ConduitT Int String IO ()
conduit = do
  val <- await
  case val of
    Nothing -> return ()
    Just n -> do
      if  | n `mod` 15 == 0 -> yield "FizzBuzz"
          | n `mod` 5 == 0 -> yield "Fizz"
          | n `mod` 3 == 0 -> yield "Buzz"
          | otherwise -> return ()
      conduit

sink :: ConduitT String o IO ()
sink = CL.mapM_ putStrLn

main :: IO ()
main = runConduit $ source .| conduit .| sink
```

__Kriptografi__  
Baru-baru ini Haskell telah mengalami banyak pengembangan pustaka kriptografi karena merupakan bahasa yang sangat baik untuk bekerja dengan dan memanipulasi struktur aljabar yang ditemukan dalam primitif kriptografi. Selain sebagian besar pustaka hashing, kurva eliptik, dan rangkaian sandi dasar, Haskell memiliki pustaka kriptografi standar yang sangat baik cryptoniteyang menyediakan semua kebutuhan dasar sebagian besar primitif modern. Ini termasuk fungsi hash, kriptografi kurva eliptik, algoritma tanda tangan digital, sandi, kata sandi sekali pakai, pembangkitan entropi, dan penanganan memori yang aman.  

__Hashing SHA__  
Fungsi hash kriptografi adalah kelas khusus dari fungsi hash yang memiliki properti tertentu yang membuatnya cocok untuk digunakan dalam kriptografi. Ini adalah algoritma matematika yang memetakan data dengan ukuran sembarang ke string bit dengan ukuran tetap (fungsi hash) yang dirancang juga sebagai fungsi satu arah, yaitu, fungsi yang tidak mungkin untuk dibalik.  

SHA-256 adalah fungsi hash kriptografi dari keluarga SHA-2 dan distandarisasi oleh NIST. Fungsi ini menghasilkan ringkasan pesan 256-bit.  
```
{-# LANGUAGE OverloadedStrings #-}

import Crypto.Hash (SHA256, Digest, hash)
import Data.ByteArray (convert)
import Data.ByteString.Char8 (ByteString)

v1 :: ByteString
v1 = "The quick brown fox jumps over the lazy dog"

h1 :: Digest SHA256
h1 = hash v1

s1 :: ByteString
s1  = convert h1

main :: IO ()
main = do
  print v1
  print h1
  print s1
```
```
{-# LANGUAGE OverloadedStrings #-}

import Crypto.Hash (Keccak_256, Digest, hash)
import Data.ByteArray (convert)
import Data.ByteString.Char8 (ByteString)

v1 :: ByteString
v1 = "The quick brown fox jumps over the lazy dog"

h1 :: Digest Keccak_256
h1 = hash v1

s1 :: ByteString
s1  = convert h1

main :: IO ()
main = do
  print v1
  print h1
  print s1
```

__Hashing Kata Sandi__  
Aplikasi modern sebaiknya menggunakan salah satu algoritma hashing Blake2 atau Argon2 untuk menyimpan kata sandi dalam basis data sebagai bagian dari alur kerja autentikasi.  

Untuk menggunakan Argon2:  
```
{-# LANGUAGE OverloadedStrings #-}

module Argon where

import Crypto.Error
import Crypto.KDF.Argon2
import Crypto.Random (getRandomBytes)
import Data.ByteString

passHash :: IO ()
passHash = do
  salt <- getRandomBytes 16 :: IO ByteString
  out <- throwCryptoErrorIO (hash defaultOptions ("hunter2" :: ByteString) salt 256)
  print (out :: ByteString)
```
Untuk menggunakan Blake2:
```
{-# LANGUAGE OverloadedStrings #-}

module Blake2 where

import Crypto.Hash
import Data.ByteString

passHash :: Digest Blake2b_256
passHash = hash ("hunter2" :: ByteString)
```

__Curve25519 Diffie-Hellman__  
Curve25519 adalah fungsi Diffie-Hellman yang banyak digunakan dan cocok untuk berbagai aplikasi. Kunci privat dan publik yang menggunakan Curve25519 masing-masing berukuran 32 byte. Elliptic curve Diffie-Hellman adalah protokol di mana dua pihak dapat bertukar kunci publik mereka secara terbuka dan menghasilkan rahasia bersama yang dapat digunakan untuk berbagi informasi melalui saluran yang aman.  

Kunci privat adalah nilai bilangan bulat besar yang dikalikan dengan titik dasar pada kurva untuk menghasilkan kunci publik. Untuk mendapatkan kunci publik dari titik awal, diperlukan penyelesaian logaritma diskrit kurva eliptik yang diyakini secara komputasi tidak memungkinkan.  
```
generateSecretKey :: MonadRandom m => m SecretKey
toPublic :: SecretKey -> PublicKey
```
Pertukaran kunci Diffie-Hellman dilakukan dengan mengeksekusi fungsi tersebut dhpada kunci privat dan publik untuk Alice dan Bob.  
`dh :: PublicKey -> SecretKey -> DhSecret`  

Contohnya ditunjukkan di bawah ini:
```
import Crypto.Error
import qualified Crypto.PubKey.Curve25519 as Curve25519

-- Diffie-Hellman Key Exchange for Curve25519
dh :: IO ()
dh = do
  alicePriv <- Curve25519.generateSecretKey
  bobPriv <- Curve25519.generateSecretKey
  let secret1 = Curve25519.dh (Curve25519.toPublic alicePriv) bobPriv
  let secret2 = Curve25519.dh (Curve25519.toPublic bobPriv) alicePriv
  print (secret1 == secret2)
```
Lihat:  
- curve25519

__Ed25519 EdDSA__  
EdDSA adalah skema tanda tangan digital berbasis tanda tangan Schnorr yang menggunakan kurva Edwards terpilin Ed25519 dan SHA-512 (SHA-2). Skema ini menghasilkan tanda tangan yang ringkas (64 byte) dan memiliki waktu verifikasi yang cepat.
```
{-# LANGUAGE OverloadedStrings #-}

module Ed25519 where

import Crypto.PubKey.Ed25519 as Ed25519
import Data.ByteString

msg :: ByteString
msg = "My example message"

example :: IO ()
example = do
  privKey <- Ed25519.generateSecretKey
  let pubKey = Ed25519.toPublic privKey
  let sig = sign privKey pubKey msg
  print sig
  print (Ed25519.verify pubKey msg sig)
```
Lihat Juga:  
- ed25519
  
__Penanganan Memori yang Aman__  
Saat menggunakan Haskell untuk pekerjaan kriptografi dan bahkan di dalam layanan web, beberapa kehati-hatian harus dilakukan untuk memastikan bahwa primitif yang Anda gunakan tidak secara tidak sengaja mengekspos rahasia atau data pengguna. Hal ini dapat terjadi dalam banyak cara melalui kesalahan penanganan kunci, serangan waktu terhadap protokol interaktif, dan penghapusan memori yang tidak aman.  

Saat menggunakan bilangan bulat Haskell, perlu diingat bahwa operasi aritmatika tidak berjalan dalam waktu konstan dan hanya didukung oleh bilangan bulat GMP. Hal ini mungkin sesuai atau tidak sesuai untuk kode Anda jika Anda mengharapkan operasi aritmatika bebas percabangan atau memiliki penjumlahan atau perkalian dalam waktu konstan. Jika Anda membutuhkan aritmatika konstan, Anda mungkin harus beralih ke C atau Assembly dan menautkan kode yang dihasilkan ke dalam logika Haskell Anda. Banyak pustaka kriptografi Haskell melakukan hal ini.  

Terkait serangan waktu (timing attack), perhatikan fungsi mana yang ditandai sebagai rentan terhadap serangan waktu karena sebagian besar fungsi tersebut ditandai dalam dokumentasi API publik.  

Saat membandingkan hash dan data yang tidak terenkripsi untuk kesamaan, pastikan juga untuk menggunakan uji kesamaan yang memiliki waktu konstan. Instance turunan default untuk Eqtidak memiliki properti ini. securememPustaka ini menyediakan SecureMemtipe data yang dapat menampung ByteString dengan ukuran sembarang dan hanya dapat dibandingkan dengan SecureMemByteString lain menggunakan algoritma waktu konstan.  
```
-- import Data.SecureMem
allocateSecureMem :: Int -> IO SecureMem
finalizeSecureMem :: SecureMem -> IO ()
toSecureMem :: ByteString -> SecureMem
```
Struktur data ini juga akan secara otomatis membersihkan byte-nya dengan finalizer terintegrasi runtime pada pointer ke memori yang mendasarinya. Ini memastikan bahwa segera setelah nilai tersebut dikumpulkan oleh garbage collector, memori yang mendasarinya akan dihapus menjadi nilai nol dan tidak akan tetap berada di memori proses.  

__Enkripsi AES__  
AES (Advanced Encryption Standard) adalah algoritma enkripsi blok simetris yang distandarisasi oleh NIST. Ukuran blok enkripsi tetap 16 byte dan dienkripsi menggunakan kunci 128, 192, atau 256 bit. AES adalah standar enkripsi umum untuk enkripsi simetris dan banyak digunakan dalam protokol internet.  

Contoh enkripsi dan dekripsi data menggunakan cryptonitepustaka tersebut ditunjukkan di bawah ini:
```
{-# LANGUAGE OverloadedStrings #-}

module AES where

import Crypto.Cipher.AES
import Crypto.Cipher.Types
import Crypto.Error
import Crypto.Random.Types
import Data.ByteString

type AesKey = ByteString

genKey :: IO AesKey
genKey = getRandomBytes 32 -- AES256 key size

aesEncrypt :: ByteString -> AesKey -> Either CryptoError ByteString
aesEncrypt input sk =
  ctrCombine
    <$> init
    <*> pure nullIV
    <*> pure input
  where
    init :: Either CryptoError AES256
    init = eitherCryptoError $ cipherInit sk

aesDecrypt :: ByteString -> AesKey -> Either CryptoError ByteString
aesDecrypt = aesEncrypt

main :: IO ()
main = do
  key <- genKey
  let message = "The quick brown fox jumped over the lazy dog."
      mcipherText = aesEncrypt message key
  case mcipherText of
    Right cipherText -> do
      print cipherText
      print (aesDecrypt cipherText key)
    Left err -> print err
```

__Galois Fields__  
Banyak protokol kriptografi modern memerlukan penggunaan aritmatika medan hingga. Medan hingga adalah struktur aljabar yang memiliki struktur medan aljabar (penjumlahan, perkalian, pembagian) dan penutupan.
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE FlexibleContexts #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}
{-# LANGUAGE OverloadedLists #-}

module Galois where

import Data.Field.Galois
import Prelude hiding ((/))

-- Prime field
type Fq = Prime 2147483647

exampleFq :: IO ()
exampleFq = do
  print ((1 + 0x7FFFFFFF16) :: Fq)
  print ((10000 * 10000) :: Fq)
  print ((1 / 524287) :: Fq)

-- Polynomial term
data P2

-- Extension field
type Fq2 = Extension P2 Fq

-- Irreducublie monic polynomial extension
instance IrreducibleMonic P2 Fq where
  poly _ = X2 + 1

-- Polynomial 2*x^2 + 1 over Fq2
p1 :: Fq2
p1 = [1, 2]

p2 :: Fq2
p2 = (p1 + p1) * 2

p3 :: Bool
p3 = p2 / p1 == 4
```
Lihat:  
- galois-field
  
__Kurva Elips__  
Kurva eliptik adalah jenis struktur aljabar yang banyak digunakan dalam kriptografi. Secara umum, kurva eliptik adalah keluarga kurva hingga kurva bidang orde kedua dalam dua variabel yang didefinisikan di atas medan hingga. Kurva eliptik ini memungkinkan konstruksi grup di atas titik-titik kurva yang memiliki perkalian dan penjumlahan. Untuk medan hingga dengan orde besar, menghitung inversi cukup sulit secara komputasi dan menimbulkan fungsi jebakan yang mudah dihitung dalam satu arah tetapi sulit dalam arah sebaliknya.  

Terdapat banyak jenis kurva bidang dengan koefisien berbeda yang dapat didefinisikan. Kelompok yang banyak dipelajari adalah salah satu dari empat kelas tersebut. Kelas-kelas ini didefinisikan dalam elliptic-curve pustaka sebagai tipe data yang diangkat (lifted datatypes) yang digunakan pada tingkat tipe untuk membedakan operasi kurva.  
- Biner
- Edwards
- Montgomery
- Weierstrass

Di atas kurva-kurva ini terdapat derajat kebebasan tambahan dalam pemilihan sistem koordinat yang digunakan. Ada banyak cara untuk menginterpretasikan bidang Kartesius dalam hal koordinat, dan beberapa sistem koordinat ini memungkinkan operasi yang lebih efisien untuk perkalian dan penjumlahan titik.  
- Affine
- Jacobian
- Proyektif

Sebagai contoh, kurva Ed25519 umum dapat didefinisikan sebagai struktur grup berikut yang didefinisikan sebagai serangkaian konstruksi tingkat tipe:
```
type Fr = Prime 
  7237005577332262213973186563042994240857116359379907606001950938285454250989
type Fq = Prime 
  57896044618658097711785492504343953926634992332820282019728792003956564819949
type PA = Point Edwards Affine Ed25519 Fq Fr
type PP = Point Edwards Projective Ed25519 Fq Fr
```
Operasi pada hal ini dapat dieksekusi oleh beberapa fungsi kelas tipe.
```
module Example where

import Data.Curve.Edwards.Ed25519 as Ed25519
import Protolude

-- generate random affine point
p1 :: Ed25519.PA
p1 = Ed25519.gen

-- generate affine point by multiply by field coefficient
p2 :: Ed25519.PA
p2 = Ed25519.mul p1 (3 :: Ed25519.Fr)

-- point addition
p3 :: Ed25519.PA
p3 = Ed25519.add p1 p2

-- point identity
p4 :: Ed25519.PA
p4 = Ed25519.id

-- point doubling
p5 :: Ed25519.PA
p5 = Ed25519.dbl p1

-- point inversion
p6 :: Ed25519.PA
p6 = Ed25519.inv p1

-- Frobenius endomorphism
p7 :: Ed25519.PA
p7 = Ed25519.frob p1

-- base point
p8 :: Ed25519.PA
p8 = Ed25519.gA

-- convert affine coordinates to projective coordinates
p9 :: Ed25519.PP
p9 = Ed25519.fromA p8

-- get y coordinate (point from Fq) from coordinate
p10 :: Maybe Ed25519.Fq
p10 = Ed25519.yX p1 (2 :: Fq)
```
Lihat: kurva eliptik  

__Kriptografi Berpasangan__  
Pasangan kriptografi adalah teknik baru yang memungkinkan kita untuk membangun pemetaan bilinear dalam bentuk:  

e  : 𝔾 1  × 𝔾 2  → 𝔾 T  

Ini adalah operasi bilinear untuk penjumlahan dan perkalian kelompok.  

e ( g 1  +  g 2 ,  h ) =  e ( g 1 ,  h ) e ( g 2 ,  h )  

e ( g ,  h 1  +  h 2 ) =  e ( g ,  h 1 ) e ( g ,  h 2 )  

Terdapat banyak jenis pasangan yang dapat dihitung. pairingPustaka ini mengimplementasikan pasangan Ate pada beberapa grup kurva eliptik termasuk keluarga Barreto-Naehrig dan kurva BLS12-381. Jenis pasangan ini cukup sering digunakan dalam protokol kriptografi modern seperti konstruksi zkSNARK.  
```
{-# LANGUAGE OverloadedLists #-}

module Main where

import Data.Curve.Weierstrass (Point (A), mul')
import Data.Group (pow)
import Data.Pairing.BN254 (BN254, G1, G2, pairing)

p :: G1 BN254
p =
  A
    1368015179489954701390400359078579693043519447331113978918064868415326638035
    9918110051302171585080402603319702774565515993150576347155970296011118125764

q :: G2 BN254
q =
  A
    [ 2725019753478801796453339367788033689375851816420509565303521482350756874229,
      7273165102799931111715871471550377909735733521218303035754523677688038059653
    ]
    [ 2512659008974376214222774206987427162027254181373325676825515531566330959255,
      957874124722006818841961785324909313781880061366718538693995380805373202866
    ]

main :: IO ()
main = do
  putStrLn "e(P, Q):"
  print (pairing p q)
  putStrLn "e(P, Q) is bilinear:"
  print $ pairing (mul' p a) (mul' q b) == pow (pairing p q) (a * b)
  where
    a = 2 :: Int
    b = 3 :: Int
```
Lihat  
- Berpasangan
- Pasangan Makanan Optimal
  
__zkSNARKs__  
zkSNARKS (zero knowledge succinct non-interactive arguments of knowledge) adalah konstruksi kriptografi modern yang memungkinkan dua pihak yang disebut Pembukti dan Pemeriksa untuk meyakinkan pemeriksa bahwa pernyataan komputasi umum adalah benar tanpa mengungkapkan hal lain.  

Haskell memiliki berbagai pustaka untuk membangun protokol zkSNARK, termasuk pustaka untuk membangun representasi sirkuit dari bahasa khusus domain tertanam dan menghasilkan bukti tanpa pengetahuan berbasis pasangan yang ringkas.  
- zkp - Implementasi protokol Groth16 berdasarkan pasangan bilinear.
- Bulletproofs - Implementasi protokol Bulletproofs.
- arithmetic-circuits Struktur data generik untuk membangun sirkuit aritmatika dan sistem kendala Rank-1 (R1CS) di Haskell.

__Tanggal dan Waktu__  
__waktu__  
Pustaka datetime Haskell secara jelas disebut time dan menyediakan enam struktur data inti yang menyimpan besaran waktu dengan berbagai tingkat presisi.  
- Hari - Tiga serangkai tanggal dan waktu yang terdiri dari hari, bulan, dan tahun dalam sistem kalender Gregorian.
- TimeOfDay - Satuan waktu dalam jam, menit, dan detik.
- UTCTime - Waktu Unix yang diukur dalam detik sejak epoch Unix.
- Zona Waktu - Zona waktu ISO8601
- LocalTime - Gabungan antara Hari dan Waktu dalam Sehari menjadi tipe agregat.
- ZonedTime - Waktu Lokal yang dikombinasikan dengan Zona Waktu.

Terdapat beberapa jenis delta yang sesuai dengan perubahan waktu yang diukur dalam berbagai satuan hari atau detik.  
- NominalDiffTime - Selisih waktu yang diukur dalam pikodetik.
- CalendarDiffDays - Selisih kalender yang diukur dalam bulan dan hari.
- CalendarDiffTime - Selisih waktu yang diukur dalam bulan dan pikodetik.
```
module Time where

import Data.Maybe
import Data.Time

-- Example date:
-- April 5, 2063
day :: Day
day = fromJust $ fromGregorianValid year month day
  where
    year = 2063
    month = 4
    day = 5

-- Adding day deltas to dates
delta :: Day
delta = 3 `addDays` day

-- Adding month deltas to dates
deltaMo :: Day
deltaMo = 8 `addGregorianMonthsClip` day

-- Number of days between two dates
diff :: Integer
diff = delta `diffDays` day

-- Example time
time :: IO UTCTime
time = getCurrentTime

-- Add NominalDiffTime (i.e. picoseconds) to the time
-- Add 5 minutes.
-- Num instance converts from integral seconds to picoseconds
tdelta :: IO UTCTime
tdelta = do
  time <- getCurrentTime
  pure (300 `addUTCTime` time)

-- Get the current time zone
zone :: IO TimeZone
zone = getCurrentTimeZone

-- Get current time with timezone attached
zonetime :: IO ZonedTime
zonetime = getZonedTime

timer :: IO NominalDiffTime
timer = do
  start <- getCurrentTime
  end <- getCurrentTime
  pure (diffUTCTime end start)
```

__ISO8601__  
Standar ISO untuk rendering dan parsing tanggal dan waktu dapat bekerja dengan tipe data temporal default. Ini bekerja secara dua arah untuk parsing dan pretty printing. Contoh penggunaan sederhana ditunjukkan di bawah ini:
```
module Time where

import Data.Maybe
import Data.Time
import Data.Time.Format.ISO8601

-- April 5, 2063
day :: Day
day = fromJust (fromGregorianValid year month day)
  where
    year = 2063
    month = 4
    day = 5

printing :: IO ()
printing = do
  t <- getCurrentTime
  zt <- getZonedTime
  print (iso8601Show day)
  print (iso8601Show t)
  print (iso8601Show zt)

parsing :: IO ()
parsing = do
  d <- iso8601ParseM "2063-04-05" :: IO Day
  t <- iso8601ParseM "2020-01-29T15:03:43.013033515Z" :: IO UTCTime
  zt <- iso8601ParseM "2020-01-29T15:03:43.013040029+00:00" :: IO ZonedTime
  print d
  print t
  print zt
```

__Format Data__  
__JSON__  
Aeson adalah pustaka untuk mengurai dan menghasilkan JSON secara efisien. Ini adalah pustaka JSON standar untuk menangani JSON.
```
decode :: FromJSON a => ByteString -> Maybe a
encode :: ToJSON a => a -> ByteString
eitherDecode :: FromJSON a => ByteString -> Either String a

fromJSON :: FromJSON a => Value -> Result a
toJSON :: ToJSON a => a -> Value
```
Satu hal yang perlu diperhatikan oleh pemula adalah bahwa tipe kembalian untuk fungsi Aeson bersifat polimorfik, artinya tipe hasil dari fungsi `decode` hanya ditentukan dalam konteks penggunaan fungsi `decode` dalam program Anda. Jadi, jika Anda menggunakan `decode` di suatu titik dalam program Anda dan mengikatnya ke suatu nilai x, lalu menggunakannya xseolah-olah itu adalah bilangan bulat di sepanjang sisa program Anda, Aeson akan memilih instance typeclass yang menguraikan string input yang diberikan menjadi bilangan bulat Haskell.  
- Perpustakaan Aeson

__Nilai__  
Aeson menggunakan beberapa struktur data berkinerja tinggi (Vector, Text, HashMap) secara default, bukan versi yang sederhana, sehingga biasanya penggunaan Aeson mengharuskan kita untuk mengimpornya dan menggunakannya OverloadedStringssaat mengindeks objek.  

Struktur Aeson yang mendasarinya disebut Valuedan mengkodekan struktur pohon rekursif yang memodelkan semantik objek JSON tanpa tipe dengan memetakannya ke tipe penjumlahan besar yang mencakup semua nilai JSON yang mungkin.  
```
type Object = HashMap Text Value

type Array = Vector Value

-- | A JSON value represented as a Haskell value.
data Value
  = Object !Object
  | Array !Array
  | String !Text
  | Number !Scientific
  | Bool !Bool
  | Null
```
Sebagai contoh, perluasan nilai dari blob JSON berikut:
```
{
  "a": [1,2,3],
  "b": 1
}
```
Diwakili di Aeson sebagai Value:
```
Object
   (fromList
      [ ( "a"
        , Array (fromList [ Number 1.0 , Number 2.0 , Number 3.0 ])
        )
      , ( "b" , Number 1.0 )
      ])
```
Mari kita pertimbangkan beberapa contoh yang lebih besar, kita akan menggunakan contoh JSON yang dibuat-buat ini:
```
{
    "id": 1,
    "name": "A green door",
    "price": 12.50,
    "tags": ["home", "green"],
    "refs": {
      "a": "red",
      "b": "blue"
    }
}
```

__JSON Tidak Terstruktur atau Dinamis__  
Dalam bahasa scripting dinamis, hal umum untuk mengurai gumpalan JSON yang tidak berstruktur dan kemudian menangani masalah validasi dengan melempar pengecualian saat melewatinya. Kita dapat melakukan hal yang sama menggunakan Aeson dan monad Maybe.
```
{-# LANGUAGE OverloadedStrings #-}

import Data.Text
import Data.Aeson
import Data.Vector
import qualified Data.HashMap.Strict as M
import qualified Data.ByteString.Lazy as BL

-- Pull a key out of an JSON object.
(^?) :: Value -> Text -> Maybe Value
(^?) (Object obj) k = M.lookup k obj
(^?) _ _ = Nothing

-- Pull the ith value out of a JSON list.
ix :: Value -> Int -> Maybe Value
ix (Array arr) i = arr !? i
ix _ _ = Nothing

readJSON str = do
  obj <- decode str
  price <- obj ^? "price"
  refs  <- obj ^? "refs"
  tags  <- obj ^? "tags"
  aref  <- refs ^? "a"
  tag1  <- tags `ix` 0
  return (price, aref, tag1)

main :: IO ()
main = do
  contents <- BL.readFile "example.json"
  print $ readJSON contents
```

__JSON Terstruktur__  
Ini bukan solusi ideal karena kita telah mencampurkan semua logika validasi ke dalam logika traversal kita, alih-alih memisahkan tanggung jawab dan menangani validasi dalam logika terpisah. Kita ingin mendeskripsikan struktur terlebih dahulu dan kasus yang tidak valid secara terpisah. Menggunakan Generic juga memungkinkan Haskell untuk secara otomatis menulis serializer dan deserializer antara tipe data kita dan string JSON berdasarkan nama-nama field record.
```
{-# LANGUAGE DeriveGeneric #-}

import Data.Text
import Data.Aeson
import GHC.Generics
import qualified Data.ByteString.Lazy as BL

import Control.Applicative

data Refs = Refs
  { a :: Text
  , b :: Text
  } deriving (Show,Generic)

data Data = Data
  { id    :: Int
  , name  :: Text
  , price :: Float
  , tags  :: [Text]
  , refs  :: Refs
  } deriving (Show,Generic)

instance FromJSON Data
instance FromJSON Refs
instance ToJSON Data
instance ToJSON Refs

main :: IO ()
main = do
  contents <- BL.readFile "example.json"
  let Just dat = decode contents
  print $ name dat
  print $ a (refs dat)
```
Sekarang kita mendapatkan JSON yang telah divalidasi dan dikemas ke dalam ADT Haskell yang bertipe rapi.
```
Data
  { id = 1
  , name = "A green door"
  , price = 12
  , tags = [ "home" , "green" ]
  , refs = Refs { a = "red" , b = "blue" }
  }
```
Fungsi-fungsi tersebut fromJSONdapat toJSONdigunakan untuk mengkonversi antara tipe penjumlahan ini dan tipe Haskell reguler dengan.  
`data Result a = Error String | Success a`  
```
λ: fromJSON (Bool True) :: Result Bool
Success True  

λ: fromJSON (Bool True) :: Result Double
Error "when expecting a Double, encountered Boolean instead"
```
Mulai versi 7.10.2, kita dapat menggunakan -XDeriveAnyClass yang baru untuk secara otomatis menurunkan instance FromJSON dan ToJSON tanpa perlu deklarasi instance terpisah. Implementasi ini sepenuhnya dilakukan melalui metode default yang menggunakan Generics di baliknya.
```
{-# LANGUAGE DeriveAnyClass #-}
{-# LANGUAGE DeriveGeneric #-}

import Data.Aeson
import Data.ByteString.Lazy.Char8 as BL
import Data.Text
import GHC.Generics

data Refs
  = Refs
      { a :: Text,
        b :: Text
      }
  deriving (Show, Generic, FromJSON, ToJSON)

data Data
  = Data
      { id :: Int,
        name :: Text,
        price :: Int,
        tags :: [Text],
        refs :: Refs
      }
  deriving (Show, Generic, FromJSON, ToJSON)

main :: IO ()
main = do
  contents <- BL.readFile "example.json"
  let Just dat = decode contents
  print $ name dat
  print $ a (refs dat)
  BL.putStrLn $ encode dat
```

__Contoh Tulisan Tangan__  
Meskipun berguna untuk menggunakan generik untuk mendapatkan instance, terkadang Anda sebenarnya menginginkan kontrol yang lebih detail atas serialisasi dan deserialisasi. Jadi kita kembali pada penulisan instance ToJSON dan FromJSON secara manual. Dengan menggunakan FromJSON, kita dapat memproyeksikan ke dalam hashmap menggunakan (.:)operator untuk mengekstrak kunci. Jika kunci tidak ada, parser akan berhenti dengan pesan kesalahan kunci. Instance ToJSON tidak akan pernah gagal dan hanya mengharuskan kita untuk mencocokkan pola pada tipe data kustom kita dan menghasilkan nilai yang sesuai.  

Aturan yang harus dipatuhi oleh kelas FromJSON dan ToJSON adalah bahwa encode . decode keduanya decode . encode harus dipetakan ke objek yang sama. Meskipun dalam praktiknya seringkali kita melanggar aturan ini, terutama jika proses serialisasi atau deserialisasi hanya satu arah.
```
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE ScopedTypeVariables #-}

import Data.Text
import Data.Aeson
import Data.Maybe
import Data.Aeson.Types
import Control.Applicative
import qualified Data.ByteString.Lazy as BL

data Crew = Crew
  { name  :: Text
  , rank  :: Rank
  } deriving (Show)

data Rank
  = Captain
  | Ensign
  | Lieutenant
  deriving (Show)

-- Custom JSON Deserializer

instance FromJSON Crew where
  parseJSON (Object o) = do
    _name <- o .: "name"
    _rank <- o .: "rank"
    pure (Crew _name _rank)

instance FromJSON Rank where
  parseJSON (String s) = case s of
    "Captain"    -> pure Captain
    "Ensign"     -> pure Ensign
    "Lieutenant" -> pure Lieutenant
    _            -> typeMismatch "Could not parse Rank" (String s)
  parseJSON x = typeMismatch "Expected String" x

-- Custom JSON Serializer

instance ToJSON Crew where
  toJSON (Crew name rank) = object [
      "name" .= name
    , "rank" .= rank
    ]

instance ToJSON Rank where
  toJSON Captain    = String "Captain"
  toJSON Ensign     = String "Ensign"
  toJSON Lieutenant = String "Lieutenant"


roundTrips :: Crew -> Bool
roundTrips = isJust . go
  where
    go :: Crew -> Maybe Crew
    go = decode . encode


picard :: Crew
picard = Crew { name = "Jean-Luc Picard", rank = Captain }

main :: IO ()
main = do
  contents <- BL.readFile "crew.json"
  let (res :: Maybe Crew) = decode contents
  print res
  print $ roundTrips picard
```
Lihat: Dokumentasi Aeson  

__Yaml__  
YAML adalah format serialisasi tekstual yang mirip dengan JSON. Ia menggunakan struktur yang peka terhadap indentasi untuk mengkodekan peta bersarang dari kunci dan nilai. Antarmuka YAML untuk Haskell adalah salinan persis dariData.Aeson  
- Pustaka YAML

Input YAML:
```
invoice: 34843
date   : 2001-01-23
bill: 
    given  : Chris
    family : Dumars
    address:
        lines: |
            458 Walkman Dr.
            Suite #292
        city    : Royal Oak
        state   : MI
        postal  : 48046
```
Output YAML:
```
Object
  (fromList
     [ ( "invoice" , Number 34843.0 )
     , ( "date" , String "2001-01-23" )
     , ( "bill-to"
       , Object
           (fromList
              [ ( "address"
                , Object
                    (fromList
                       [ ( "state" , String "MI" )
                       , ( "lines" , String "458 Walkman Dr.\nSuite #292\n" )
                       , ( "city" , String "Royal Oak" )
                       , ( "postal" , Number 48046.0 )
                       ])
                )
              , ( "family" , String "Dumars" )
              , ( "given" , String "Chris" )
              ])
       )
     ])
```
Untuk mengurai file ini, kami menggunakan tipe data dan fungsi berikut:
```
{-# LANGUAGE DeriveAnyClass #-}
{-# LANGUAGE DeriveGeneric #-}
{-# LANGUAGE ScopedTypeVariables #-}

import qualified Data.ByteString as BL
import Data.Text (Text)
import Data.Yaml
import GHC.Generics

data Invoice
  = Invoice
      { invoice :: Int,
        date :: Text,
        bill :: Billing
      }
  deriving (Show, Generic, FromJSON)

data Billing
  = Billing
      { address :: Address,
        family :: Text,
        given :: Text
      }
  deriving (Show, Generic, FromJSON)

data Address
  = Address
      { lines :: Text,
        city :: Text,
        state :: Text,
        postal :: Int
      }
  deriving (Show, Generic, FromJSON)

main :: IO ()
main = do
  contents <- BL.readFile "example.yaml"
  let (res :: Either ParseException Invoice) = decodeEither' contents
  case res of
    Left err -> print err
    Right val -> print val
```
Yang menghasilkan:
```
Invoice
  { invoice = 34843
  , date = "2001-01-23"
  , bill =
      Billing
        { address =
            Address
              { lines = "458 Walkman Dr.\nSuite #292\n"
              , city = "Royal Oak"
              , state = "MI"
              , postal = 48046
              }
        , family = "Dumars"
        , given = "Chris"
        }
  }
```

__CSV__  
Cassava adalah pustaka pengurai CSV yang efisien. Kita akan bekerja dengan cuplikan kecil ini dari dataset iris:  
- Perpustakaan Singkong
```
sepal_length,sepal_width,petal_length,petal_width,plant_class
5.1,3.5,1.4,0.2,Iris-setosa
5.0,2.0,3.5,1.0,Iris-versicolor
6.3,3.3,6.0,2.5,Iris-virginica
```

__CSV tidak terstruktur__  
Sama seperti Aeson, jika kita benar-benar ingin bekerja dengan data tidak terstruktur, pustaka ini mengakomodasi hal tersebut.  
```
import Data.Csv

import Text.Show.Pretty

import qualified Data.Vector as V
import qualified Data.ByteString.Lazy as BL

type ErrorMsg = String
type CsvData = V.Vector (V.Vector BL.ByteString)

example :: FilePath -> IO (Either ErrorMsg CsvData)
example fname = do
  contents <- BL.readFile fname
  return $ decode NoHeader contents
```
Kita melihat kita mendapatkan himpunan vektor string bersarang:
```
[ [ "sepal_length"
  , "sepal_width"
  , "petal_length"
  , "petal_width"
  , "plant_class"
  ]
, [ "5.1" , "3.5" , "1.4" , "0.2" , "Iris-setosa" ]
, [ "5.0" , "2.0" , "3.5" , "1.0" , "Iris-versicolor" ]
, [ "6.3" , "3.3" , "6.0" , "2.5" , "Iris-virginica" ]
]
```

__CSV Terstruktur__  
Sama seperti Aeson, kita dapat menggunakan Generic untuk secara otomatis menulis deserializer antara data CSV kita dan tipe data kustom kita.
```
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE DeriveGeneric #-}

import Data.Csv
import GHC.Generics
import qualified Data.Vector as V
import qualified Data.ByteString.Lazy as BL

data Plant = Plant
  { sepal_length :: Double
  , sepal_width  :: Double
  , petal_length :: Double
  , petal_width  :: Double
  , plant_class :: String
  } deriving (Generic, Show)

instance FromNamedRecord Plant
instance ToNamedRecord Plant

type ErrorMsg = String
type CsvData = (Header, V.Vector Plant)

parseCSV :: FilePath -> IO (Either ErrorMsg CsvData)
parseCSV fname = do
  contents <- BL.readFile fname
  return $ decodeByName contents

main = parseCSV "iris.csv" >>= print
```
Dan sekali lagi, kita mendapatkan ADT bertipe yang bagus sebagai hasilnya.
```
[ Plant
    { sepal_length = 5.1
    , sepal_width = 3.5
    , petal_length = 1.4
    , petal_width = 0.2
    , plant_class = "Iris-setosa"
    }
, Plant
    { sepal_length = 5.0
    , sepal_width = 2.0
    , petal_length = 3.5
    , petal_width = 1.0
    , plant_class = "Iris-versicolor"
    }
, Plant
    { sepal_length = 6.3
    , sepal_width = 3.3
    , petal_length = 6.0
    , petal_width = 2.5
    , plant_class = "Iris-virginica"
    }
]
```

__Pemrograman Jaringan & Web__  
Ada anggapan umum bahwa membangun aplikasi CRUD web di Haskell itu mustahil. Ini sama sekali salah, dan ekosistemnya menyediakan berbagai macam alat dan kerangka kerja untuk membangun layanan web modern. Meskipun demikian, meskipun Haskell memiliki kerangka kerja web, basis pengguna pustaka-pustaka ini jauh lebih kecil dibandingkan alat-alat umum seperti PHP dan Wordpress, dan karenanya tidak mendekati tingkat kesempurnaan, dokumentasi, atau basis pengguna yang sama. Sederhananya, Anda tidak akan bisa membangun aplikasi web Haskell dengan asal-asalan hanya dengan menyalin dan menempel kode dari Stackoverflow.  

Membangun aplikasi web di Haskell selalu merupakan keseimbangan antara kekuatan dan fleksibilitas cara membangun perangkat lunak berbasis tipe versus efek jaringan ekosistem yang berbasis pada bahasa pemrograman bertipe dinamis dengan hambatan masuk yang lebih rendah.  

Paket web pada umumnya dapat dibagi menjadi beberapa kategori:  
- Server web - Layanan yang menangani pengiriman konten dan layanan protokol pada tingkat TCP.
- Pustaka permintaan - Pustaka untuk mengirimkan permintaan HTTP ke server lain.
- Pustaka Templating - Pustaka untuk menghasilkan HTML dari interpolasi string.
- Pembuatan HTML - Pustaka untuk menghasilkan HTML dari tipe data Haskell.
- Penanganan & Validasi Formulir - Pustaka untuk menangani input formulir dan serialisasi serta memvalidasi data terhadap skema dan kumpulan batasan yang diberikan.
- Kerangka Kerja Web - Kerangka kerja untuk membangun layanan RESTful dan menangani siklus hidup permintaan HTTP dalam kerangka kerja logika bisnis.
- Pemetaan Basis Data - ORM dan pustaka basis data untuk bekerja dengan model basis data dan menserialisasi data ke layanan web. Lihat Basis Data .

__Kerangka kerja__  
Terdapat tiga kerangka kerja web Haskell besar:  

__IHP__  
IHP, dari digitallyInduced, adalah kerangka kerja web baru yang serba lengkap dan dioptimalkan untuk produktivitas jangka panjang dan kebahagiaan programmer. Kerangka kerja ini mengelola instalasi IDE, basis data, dan Haskell untuk Anda, sebagai hasil dari upaya untuk ramah bagi pemula dengan semua fitur lengkap, sambil tetap memiliki banyak fitur baru. Kerangka kerja ini memiliki dokumentasinya sendiri.  

__Pelayan__  
Servant adalah framework web Haskell standar terbaru. Framework ini muncul setelah GHC 8.0 dan menggabungkan banyak ekstensi bahasa modern. Konsep utamanya adalah sistem routing yang aman tipe (type-safe) di mana banyak aspek siklus permintaan/respons server diekspresikan pada tingkat tipe. Hal ini memungkinkan pencegahan banyak kesalahan umum yang ditemukan dalam aplikasi web. Servant juga memiliki kemampuan pembuatan dokumentasi yang sangat canggih dan dapat secara otomatis menghasilkan dokumentasi endpoint API dari tanda tangan tipe aplikasi. Servant memiliki reputasi agak lebih menantang untuk dipelajari, tetapi cukup ampuh dan memiliki basis pengguna yang luas di komunitas Haskell industri.  
Lihat: Pelayan  

__Scotty__  
Scotty adalah kerangka kerja web minimal yang dibangun di atas server web Warp. Kerangka kerja ini didasarkan pada model perutean sederhana, sehingga memudahkan pembuatan layanan API REST sederhana. Desainnya meniru model Flask dan Sinatra yang terdapat pada Python dan Ruby.  
Lihat: Scotty  

__Yesod__  

Yesod adalah ekosistem besar dan kaya fitur yang dibangun di atas banyak metaprogramming menggunakan Template Haskell. Terdapat dokumentasi yang sangat baik dan sebuah buku tentang membangun aplikasi dunia nyata. Gaya metaprogramming ini menarik bagi beberapa tipe programmer yang dapat bekerja dengan gaya pembuatan kode.  

__Jepret__  

Snap adalah kerangka kerja web Haskell kecil yang dikembangkan secara intensif pada awal tahun 2000-an. Kerangka kerja ini berbasis pada inti yang telah teruji dengan sangat baik dan memiliki kerangka kerja modular di mana "snaplet" dapat memperluas server dasar. Sebagian besar infrastruktur paket dan pengembangan Haskell.org berjalan di atas aplikasi web Snap.  

__Permintaan HTTP__  
Haskell memiliki berbagai pustaka permintaan dan pemrosesan HTTP. Yang paling sederhana dan fleksibel adalah pustaka HTTP .
```
{-# LANGUAGE OverloadedStrings #-}

import Control.Applicative
import Control.Concurrent.Async
import Network.HTTP.Client
import Network.HTTP.Types

type URL = String

get :: Manager -> URL -> IO Int
get m url = do
  req <- parseUrlThrow url
  statusCode . responseStatus <$> httpNoBody req m

single :: IO Int
single = do
  manager <- newManager defaultManagerSettings
  get manager "http://haskell.org"

parallel :: IO [Int]
parallel = do
  manager <- newManager defaultManagerSettings
  -- Fetch w3.org 10 times concurrently
  let urls = replicate 10 "http://www.w3.org"
  mapConcurrently (get manager) urls

main :: IO ()
main = do
  print =<< single
  print =<< parallel
```

__Req__  
Req adalah pustaka permintaan HTTP modern yang menyediakan monad sederhana untuk mengeksekusi sejumlah permintaan HTTP ke server. Pustaka ini terintegrasi erat dengan pustaka Aeson untuk penanganan JSON dan mengekspos API yang aman tipe untuk mencegah pencampuran permintaan dan tipe payload yang tidak valid.  

Dua fungsi tingkat atas yang perlu diperhatikan adalah reqdan runReqyang berjalan di dalam Req monad yang menyimpan status soket.  
```
runReq :: MonadIO m => HttpConfig -> Req a -> m a
req
  :: ( MonadHttp    m
     , HttpMethod   method
     , HttpBody     body
     , HttpResponse response
     , HttpBodyAllowed (AllowsBody method) (ProvidesBody body) )
  => method            -- ^ HTTP method
  -> Url scheme        -- ^ 'Url'—location of resource
  -> body              -- ^ Body of the request
  -> Proxy response    -- ^ A hint how to interpret response
  -> Option scheme     -- ^ Collection of optional parameters
  -> m response        -- ^ Response
```
Contoh menyeluruh dapat mencakup proses serialisasi dan deserialisasi permintaan ke dan dari JSON dari layanan RESTful.
```
{-# LANGUAGE DeriveAnyClass #-}
{-# LANGUAGE DeriveGeneric #-}
{-# LANGUAGE OverloadedStrings #-}

import Control.Monad.Trans
import Data.Aeson
import GHC.Generics
import Network.HTTP.Req

data Point = Point {x :: Int, y :: Int}
  deriving (Generic, ToJSON, FromJSON)

example :: IO ()
example = runReq defaultHttpConfig $ do
  -- GET request http response
  r <- req GET (https "w3.org") NoReqBody bsResponse mempty
  liftIO $ print (responseBody r)
  -- GET request json response
  r <- req GET (https "api.github.com" /: "users" /: "sdiehl") NoReqBody jsonResponse mempty
  liftIO $ print (responseBody r :: Value)
  -- POST request json payload
  r <- req POST (https "example.com") (ReqBodyJson (Point 1 2)) jsonResponse mempty
  liftIO $ print (responseBody r :: Value)
```

__Blaze__  
Blaze adalah pustaka kombinator HTML yang menyediakan kemampuan untuk membangun bagian-bagian HTML yang dapat disusun secara terprogram. Ia tidak menggunakan pustaka templat string seperti Hastache , tetapi menyediakan API untuk membangun dokumen HTML dari logika di mana format output dihasilkan secara prosedural.  

Untuk mengurutkan elemen HTML, elemen-elemen tersebut dapat diurutkan dalam monad atau dengan operasi monoid.
```
{-# LANGUAGE OverloadedStrings #-}

module Html where

import Text.Blaze.Html5
import Text.Blaze.Html.Renderer.Text

import qualified Data.Text.Lazy.IO as T

example :: Html
example = do
  h1 "First header"
  p $ ul $ mconcat [li "First", li "Second"]

main :: IO ()
main = do
  T.putStrLn $ renderHtml example
```
Untuk tipe data kustom, kita dapat mengimplementasikan ToMarkupkelas untuk mengkonversi antara struktur data Haskell dan representasi HTML.
```
{-# LANGUAGE RecordWildCards #-}
{-# LANGUAGE OverloadedStrings #-}

module Html where

import Text.Blaze.Html5
import Text.Blaze.Html.Renderer.Text

import qualified Data.Text.Lazy as T
import qualified Data.Text.Lazy.IO as T

data Employee = Employee
  { name :: T.Text
  , age :: Int
  }

instance ToMarkup Employee where
  toMarkup Employee {..} = ul $ mconcat
    [ li (toHtml name)
    , li (toHtml age)
    ]

fred :: Employee
fred = Employee { name = "Fred", age = 35 }

main :: IO ()
main = do
  T.putStrLn $ renderHtml (toHtml fred)
```

__Lucid__  
Lucid adalah pustaka pembuatan HTML lainnya. Ia menggunakan pendekatan penamaan yang berbeda dari Blaze dan tidak menggunakan nama yang bertentangan dengan ekspor default Prelude. Jadi elemen seperti div, id, dan headdiganti dengan fungsi yang diakhiri dengan garis bawah. div_, id_dan head_.  

Antarmuka dasar didefinisikan melalui ToHTMLtypeclass yang merender elemen ke dalam antarmuka pembangun teks yang dibungkus dalam HtmlTtransformer.
```
class ToHtml a where
  toHtml :: Monad m => a -> HtmlT m ()
  toHtmlRaw :: Monad m => a -> HtmlT m ()

execHtmlT :: Monad m => HtmlT m a -> m Builder
renderText :: Html a -> Text
renderBS :: Html a -> ByteString
```
Elemen dan atribut baru dapat dibuat oleh konstruktor cerdas untuk tipe Attributedan Element.
```
makeAttribute
  :: Text -- ^ Attribute name.
  -> Text -- ^ Attribute value.
  -> Attribute

makeElement
  :: Functor m
  => Text       -- ^ Name.
  -> HtmlT m a  -- ^ Children HTML.
  -> HtmlT m a -- ^ A parent element.
```
Contoh penggunaan sederhana ditunjukkan di bawah ini:
```
{-# LANGUAGE BlockArguments #-}
{-# LANGUAGE OverloadedStrings #-}

module Main where

import Lucid
import Lucid.Base
import Lucid.Html5

example1 :: Html ()
example1 = table_ (tr_ (td_ (p_ "My table.")))

example2 :: Html ()
example2 = html_ do
  head_ do
    title_ "HTML from Haskell"
    link_ [rel_ "stylesheet", type_ "text/css", href_ "bootstrap.css"]
  body_ do
    p_ "Generating HTMl form Haskell datatypes:"
    ul_ $ mapM_ (li_ . toHtml . show) [1 .. 100]

main :: IO ()
main = do
  print (renderText example1)
  print (renderBS example2)
```

__Hashtag__  
Hastache adalah templat string yang didasarkan pada gaya pengkodean metavariabel "Mustache" dengan tanda kurung kurawal ganda {{ x }}. Hastache mendukung konversi otomatis banyak tipe Haskell menjadi string dan menggunakan fungsi Text yang efisien untuk pemformatan.  

Variabel yang dimuat ke dalam templat ditentukan dalam fungsi yang memetakan nama variabel ke nilai MuType yang dapat dicetak. Misalnya, menggunakan sebuah fungsi.
```
{-# LANGUAGE OverloadedStrings #-}

import Text.Hastache
import Text.Hastache.Context

import qualified Data.Text as T
import qualified Data.Text.Lazy as TL
import qualified Data.Text.Lazy.IO as TL

import Data.Data

template :: FilePath -> MuContext IO -> IO TL.Text
template = hastacheFile defaultConfig

-- Function strContext
context :: String -> MuType IO
context "body"  = MuVariable ("Hello World" :: TL.Text)
context "title" = MuVariable ("Haskell is lovely" :: TL.Text)
context _       = MuVariable ()

main :: IO ()
main = do
  output <- template "templates/home.html" (mkStrContext context)
  TL.putStrLn output
```
Atau dengan menggunakan record Data-Typeable mkGenericContext, nama field Haskell dikonversi menjadi nama variabel.
```
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE DeriveDataTypeable #-}

import Text.Hastache
import Text.Hastache.Context

import qualified Data.Text.Lazy as TL
import qualified Data.Text.Lazy.IO as TL

import Data.Data

template :: FilePath -> MuContext IO -> IO TL.Text
template = hastacheFile defaultConfig

-- Record context
data TemplateCtx = TemplateCtx
  { body :: TL.Text
  , title :: TL.Text
  } deriving (Data, Typeable)

main :: IO ()
main = do
  let ctx = TemplateCtx { body = "Hello", title = "Haskell" }
  output <- template "templates/home.html" (mkGenericContext ctx)
  TL.putStrLn output
```
Tipe MuType dan MuContext dapat diparameterisasi oleh monad atau transformer apa pun yang mengimplementasikan MonadIO, bukan hanya IO.

__Warp__  
Warp adalah server web konkuren masif yang efisien, ia merupakan server backend di balik beberapa kerangka kerja web Haskell populer. Bagian internalnya telah disetel dengan baik untuk memanfaatkan runtime konkuren Haskell dan mampu menangani banyak permintaan konkuren. Misalnya, kita dapat membuat layanan web sederhana yang hanya mengembalikan kode status 200 dengan ByteString yang dikirimkan ke soket.
```
{-# LANGUAGE OverloadedStrings #-}

import Network.HTTP.Types
import Network.Wai
import Network.Wai.Handler.Warp (run)

app :: Application
app req respond = respond $ responseLBS status200 [] "Make it so."

main :: IO ()
main = run 8000 app
```
Lihat: Warp  

__Scotty__  
Melanjutkan perjalanan kita menelusuri pustaka web, Scotty adalah kerangka kerja mikro web yang prinsipnya mirip dengan Flask di Python atau Sinatra di Ruby.
```
{-# LANGUAGE OverloadedStrings #-}

import Web.Scotty

import qualified Text.Blaze.Html5 as H
import Text.Blaze.Html5 (toHtml, Html)
import Text.Blaze.Html.Renderer.Text (renderHtml)

greet :: String -> Html
greet user = H.html $ do
  H.head $
    H.title "Welcome!"
  H.body $ do
    H.h1 "Greetings!"
    H.p ("Hello " >> toHtml user >> "!")

app = do
  get "/" $
    text "Home Page"

  get "/greet/:name" $ do
    name <- param "name"
    html $ renderHtml (greet name)

main :: IO ()
main = scotty 8000 app
```
Penting untuk dicatat bahwa pustaka Blaze yang digunakan di sini melakukan overloading notasi do tetapi bukan merupakan monad yang sebenarnya, sehingga berbagai hukum dan invarian yang biasanya berlaku untuk monad dapat rusak atau gagal dengan istilah kesalahan.  
Kumpulan sumber daya terkait yang bermanfaat dapat ditemukan di wiki Scotty: Tutorial & Contoh Scotty  

__Pelayan__  
Servant adalah kerangka kerja web Haskell modern yang sangat berbasis pada pola pemrograman tingkat tipe. Inovasi baru Servant adalah cara yang aman secara tipe untuk menentukan rute URL. Ini terdiri dari dua kombinator infiks tingkat tipe :>dan :<|>kombinator yang menggabungkan fragmen URL menjadi rute yang dijalankan oleh server web. Kedua tipe data tersebut didefinisikan sebagai berikut:
```
data (path :: k) :> (a :: *) 
data a :<|> b 
```
Sebagai contoh, endpoint URL untuk rute GET yang mengembalikan JSON.
| Titik akhir | Rute pelayan |
| :--- | :--- |
| `GET /api/hello` | `"api" :> "hello" :> Get '[JSON] String` |  

Metode HTTP diangkat ke tingkat tipe sebagai DataKinds dari definisi berikut.  
`data StdMethod = GET | POST | HEAD | PUT | DELETE | TRACE | CONNECT | OPTIONS | PATCH`  

Dan sinonim tipe umum diberikan untuk permintaan yang berhasil:  
```
type Post = Verb POST 200
type Get  = Verb GET 200
```
Untuk permintaan yang menerima payload dari klien, sebuah atribut ReqBodydilampirkan ke rute yang berisi tipe konten dari payload yang diminta. Atribut ini menerima daftar opsi tingkat tipe dan tipe nilai Haskell untuk diserialisasi.  
`data ReqBody' (mods :: [*]) (contentTypes :: [*]) (a :: *)`  
| Titik akhir | Rute pelayan |
| :--- | :--- |
| `POST /api/hello` | `"api" :> "hello" :> ReqBody '[JSON] MyData :> Post '[JSON] MyData` |  

Aplikasi itu sendiri diekspresikan secara sederhana sebagai sebuah fungsi yang menerima sebuah input Requestyang berisi header dan payload, lalu menanganinya dengan mengevaluasinya menjadi sebuah Responseoutput di dalam IO. Server yang mendasarinya servant-serveradalah Warp.
```
type Application 
  = Request 
  -> (Response -> IO ResponseReceived)
  -> IO ResponseReceived
```
Middleware pada dasarnya adalah fungsi tingkat tinggi yang mengambil satu nilai Applicationke nilai lainnya Application.  
`type Middleware = Application -> Application`  

Handler ditentukan dan didefinisikan dalam servant-server dan merupakan komputasi IO dengan kegagalan yang ditangani oleh ServerError. Fungsi tingkat atas rundan servedapat digunakan untuk menginstansiasi aplikasi di dalam server.
```
newtype Handler a = Handler { runHandler' :: ExceptT ServerError IO a }
serve :: HasServer api '[] => Proxy api -> Server api -> Application
run :: Port -> Application -> IO ()
```
Untuk penanganan kesalahan, throwError fungsi tersebut dapat digunakan dengan melampirkannya pada kode respons kesalahan.
```
fail404 :: Handler ()
fail404 = throwError $ err404 { errBody = "Not found" }
```

__Contoh Minimal__  
Contoh ujung ke ujung yang paling sederhana adalah sebuah router yang memiliki satu titik akhir yang terhubung ke penangan server yang mengembalikan String “Hello World” sebagai application/jsontipe konten.
```
type AppAPI = "api" :> "hello" :> Get ‘[JSON] String

appAPI :: Proxy AppAPI
appAPI = Proxy :: Proxy AppAPI

helloHandler :: Handler String
helloHandler = return "Hello World!"

apiHandler :: Server AppAPI
apiHandler = helloHandler

runServer :: IO ()
runServer = do
  let port = 8000
  run port (serve appAPI apiHandler)
```

__Contoh Lengkap__  
Sebagai kasus kedua, kita mempertimbangkan aplikasi yang lebih besar yang membangun antarmuka pengguna yang memungkinkan antarmuka tersebut untuk mengirim dan menerima data dari klien ke REST API.  

Pertama, kita mendefinisikan Usertipe data khusus dan menggunakan deriving generik, kita dapat menurunkan serializer dari data formulir URI secara otomatis.
```
data User = User {name :: Text, userId :: Int}
  deriving stock (Generic, Show)
  deriving anyclass (FromForm, FromHttpApiData)
```
Rute URL ditentukan dalam tipe API yang memetakan kata kerja REST ke penangan respons.
```
type API =
  Get '[HTML] Markup
  :<|> ( "user" :> ReqBody '[FormUrlEncoded] User :> Post '[HTML] Markup )
```
Handler merupakan bagian dari APItipe tersebut dan mendefinisikan handler tingkat nilai yang sesuai dengan rute pada :<|>istilah tingkat tipe.
```
server :: Handler Markup :<|> (User -> Handler Markup)
server = index :<|> createUser
```
Rendering halaman itu sendiri sebagian besar merupakan kode standar Blaze yang menghasilkan markup secara terprogram menggunakan kombinator. Kita juga bisa dengan mudah menggunakan bahasa templat lainnya (Mustache, ...) di sini.
```
index :: Handler Markup
index = do
  pure (page userForm)

userForm :: Html.Html
userForm =
  Html.div ! Attr.class_ "row" $ do
    form "/user" "post" $ do
      field "name"
      field "userId"
      submit "Create user"
```
Halaman tersebut akan menyertakan HTML dan header yang berisi file sumber. Dalam hal ini, kita cukup memuat pustaka Bootstrap dari CDN.
```
page :: Markup -> Markup
page body = do
  Html.html do
    Html.head do
      Html.title "Example App"
      Html.link
        ! Attr.rel "stylesheet"
        ! Attr.href "https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css"
    Html.body do
      ... other body markup ...
```
Kemudian, handler untuk POST pada endpoint tunggal akan melakukan deserialisasi tipe data User dari data POST dan menampilkannya ke dalam halaman dengan field yang telah diekstrak.
```
createUser :: User -> Handler Markup
createUser user@User {..} = do
  liftIO (print user)
  pure $ page $ do
    Html.p ("Id: " <> toHtml userId)
    Html.p ("Username: " <> toHtml name)
```
Dengan menggabungkan semuanya, kita dapat menjalankan perintah pada port tertentu dan menjalankan aplikasi. Arahkan browser Anda ke alamat tersebut localhost:8000untuk melihat aplikasi berjalan.
```
main :: IO ()
main = do
  putStrLn "Running Server"
  let application = Server.serve @API Proxy server
  Warp.run 8000 application
```
Dari sini Anda dapat menambahkan berbagai macam logika tambahan, seperti menambahkan pemetaan relasional objek Selda , menambahkan servant-auth otentikasi, atau menggunakannya swagger2 untuk membangun spesifikasi Open API.

__Basis Data__  
Haskell memiliki binding untuk sebagian besar basis data dan mesin persistensi utama. Umumnya, pustaka tersebut akan terdiri dari dua lapisan berbeda. Binding mentah yang membungkus pustaka C atau protokol wire biasanya disebut `<Http>` -simple. Jadi, misalnya, postgresql-simple`<Http>` adalah pustaka Haskell untuk berinteraksi dengan pustaka C ` libpq-dev<Http>`. Pustaka tingkat yang lebih tinggi akan bergantung pada pustaka ini untuk binding dan menyediakan antarmuka tingkat yang lebih tinggi untuk membangun kueri, mengelola transaksi, dan pooling koneksi.  

__Postgres__  
Postgres adalah sistem manajemen basis data objek-relasional dengan perluasan standar SQL yang kaya. Perhatikan tabel-tabel berikut yang ditentukan dalam DDL.
```
CREATE TABLE "books" (
        "id" integer NOT NULL,
        "title" text NOT NULL,
        "author_id" integer,
        "subject_id" integer,
        Constraint "books_id_pkey" Primary Key ("id")
);

CREATE TABLE "authors" (
        "id" integer NOT NULL,
        "last_name" text,
        "first_name" text,
        Constraint "authors_pkey" Primary Key ("id")
);
```
Binding postgresql-simple menyediakan pembungkus tipis untuk berbagai perintah libpq untuk berinteraksi dengan server Postgres. Semua fungsi ini menerima Connectionobjek ke instance basis data dan memungkinkan berbagai kueri bytestring dikirim dan kumpulan hasil dipetakan ke tipe data Haskell. Terdapat empat fungsi utama untuk interaksi ini:
```
query_ :: FromRow r => Connection -> Query -> IO [r]
query :: (ToRow q, FromRow r) => Connection -> Query -> q -> IO [r]
execute :: ToRow q => Connection -> Query -> q -> IO Int64
execute_ :: Connection -> Query -> IO Int64
```
Hasil dari query fungsi tersebut adalah daftar elemen yang mengimplementasikan typeclass FromRow. Ini bisa berupa banyak hal, termasuk elemen tunggal (Only), daftar tuple di mana setiap elemen mengimplementasikan sesuatu FromField, atau tipe data kustom yang sendiri mengimplementasikan sesuatu FromRow. Di balik layar, binding basis data memeriksa oidobjek Postgres dan kemudian mencoba mengonversinya ke tipe data Haskell dari field yang sedang diperiksa. Ini dapat gagal saat runtime jika tipe dalam basis data tidak sesuai dengan tipe yang diharapkan dalam logika yang mengeksekusi kueri SQL.


__Tuple__  
```
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE ScopedTypeVariables #-}

import qualified Data.Text as T
import qualified Database.PostgreSQL.Simple as SQL

creds :: SQL.ConnectInfo
creds =
  SQL.defaultConnectInfo
    { SQL.connectUser = "example",
      SQL.connectPassword = "example",
      SQL.connectDatabase = "booktown"
    }

selectBooks :: SQL.Connection -> IO [(Int, T.Text, Int)]
selectBooks conn = SQL.query_ conn "select id, title, author_id from books"

main :: IO ()
main = do
  conn <- SQL.connect creds
  books <- selectBooks conn
  print books
```
Ini menghasilkan himpunan hasil sebagai berikut:
```
[ ( 7808 , "The Shining" , 4156 )
, ( 4513 , "Dune" , 1866 )
, ( 4267 , "2001: A Space Odyssey" , 2001 )
, ( 1608 , "The Cat in the Hat" , 1809 )
, ( 1590 , "Bartholomew and the Oobleck" , 1809 )
, ( 25908 , "Franklin in the Dark" , 15990 )
, ( 1501 , "Goodnight Moon" , 2031 )
, ( 190 , "Little Women" , 16 )
, ( 1234 , "The Velveteen Rabbit" , 25041 )
, ( 2038 , "Dynamic Anatomy" , 1644 )
, ( 156 , "The Tell-Tale Heart" , 115 )
, ( 41473 , "Programming Python" , 7805 )
, ( 41477 , "Learning Python" , 7805 )
, ( 41478 , "Perl Cookbook" , 7806 )
, ( 41472 , "Practical PostgreSQL" , 1212 )
]
```

__Tipe Kustom__  
```
{-# LANGUAGE OverloadedStrings #-}

import qualified Data.Text as T

import qualified Database.PostgreSQL.Simple as SQL
import Database.PostgreSQL.Simple.FromRow (FromRow(..), field)

data Book = Book
  { id_ :: Int
  , title :: T.Text
  , author_id :: Int
  } deriving (Show)

instance FromRow Book where
  fromRow = Book <$> field <*> field <*> field

creds :: SQL.ConnectInfo
creds = SQL.defaultConnectInfo
  { SQL.connectUser = "example"
  , SQL.connectPassword = "example"
  , SQL.connectDatabase = "booktown"
  }

selectBooks :: SQL.Connection -> IO [Book]
selectBooks conn = SQL.query_ conn "select id, title, author_id from books limit 4"

main :: IO ()
main = do
  conn <- SQL.connect creds
  books <- selectBooks conn
  print books
```
Ini menghasilkan himpunan hasil sebagai berikut:
```
[ Book { id_ = 7808 , title = "The Shining" , author_id = 4156 }
, Book { id_ = 4513 , title = "Dune" , author_id = 1866 }
, Book { id_ = 4267 , title = "2001: A Space Odyssey" , author_id = 2001 }
, Book { id_ = 1608 , title = "The Cat in the Hat" , author_id = 1809 }
]
```

__Quasiquoter__  
Seiring bertambahnya kompleksitas ekspresi SQL, ekspresi tersebut seringkali mencakup beberapa baris dan terkadang berguna untuk langsung menggunakan quasiquoter untuk menyematkan seluruh kueri. Quoter di sini murni, dan hanya menghasilkan objek Querydi baliknya sebagai ByteString.
```
{-# LANGUAGE QuasiQuotes #-}
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE ScopedTypeVariables #-}

import qualified Data.Text as T

import qualified Database.PostgreSQL.Simple as SQL
import Database.PostgreSQL.Simple.SqlQQ (sql)
import Database.PostgreSQL.Simple.FromRow (FromRow(..), field)

data Book = Book
  { id_ :: Int
  , title :: T.Text
  , first_name :: T.Text
  , last_name :: T.Text
  } deriving (Show)

instance FromRow Book where
  fromRow = Book <$> field <*> field <*> field <*> field

creds :: SQL.ConnectInfo
creds = SQL.defaultConnectInfo
  { SQL.connectUser = "example"
  , SQL.connectPassword = "example"
  , SQL.connectDatabase = "booktown"
  }

selectBooks :: SQL.Query
selectBooks = [sql|
select
  books.id,
  books.title,
  authors.first_name,
  authors.last_name
from books
join authors on
  authors.id = books.author_id
limit 5
|]

main :: IO ()
main = do
  conn <- SQL.connect creds
  (books :: [Book]) <- SQL.query_ conn selectBooks
  print books
```
Ini menghasilkan himpunan hasil sebagai berikut:
```
[ Book
    { id_ = 41472
    , title = "Practical PostgreSQL"
    , first_name = "John"
    , last_name = "Worsley"
   }
, Book
    { id_ = 25908
    , title = "Franklin in the Dark"
    , first_name = "Paulette"
    , last_name = "Bourgeois"
    }
, Book
    { id_ = 1234
    , title = "The Velveteen Rabbit"
    , first_name = "Margery Williams"
    , last_name = "Bianco"
    }
, Book
    { id_ = 190
    , title = "Little Women"
    , first_name = "Louisa May"
    , last_name = "Alcott"
    }
]
```

__Sqlite__  
Pustaka ini sqlite-simple menyediakan antarmuka libsqlite3yang dapat berinteraksi dengan dan melakukan kueri ke basis data SQLite. Pustaka ini menyediakan antarmuka yang persis sama dengan pustaka Postgres yang memiliki nama serupa.
```
query_ :: FromRow r => Connection -> Query -> IO [r]
query :: (ToRow q, FromRow r) => Connection -> Query -> q -> IO [r]
execute :: ToRow q => Connection -> Query -> q -> IO Int64
execute_ :: Connection -> Query -> IO Int64
```
Semua tipe data dapat diserialisasi ke dan dari kumpulan hasil dengan mendefinisikan FromRowtipe ToRowdata yang memetakan tipe data kustom Anda ke RowParser yang mengkonversi kumpulan hasil, atau serialiser yang memetakan kustom ke salah satu tipe sqlite primitif berikut.  
- SQLInteger
- SQLFloat
- SQLText
- SQLBlob
- SQLNull
```   
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE ScopedTypeVariables #-}

import Data.Text as T
import Database.SQLite.Simple as SQL

selectBooks :: SQL.Connection -> IO [(Int, T.Text, Int)]
selectBooks conn = SQL.query_ conn "select id, title, author_id from books"

main :: IO ()
main = do
  conn <- open "books.db"
  books <- selectBooks conn
  pure ()
```
Untuk contoh serialisasi ke tipe data, lihat bagian Postgres sebelumnya karena memiliki antarmuka yang identik.  

__Redis__  
Redis adalah penyimpanan key-value dalam memori yang mendukung berbagai struktur data. Eksposur Haskell diekspos dalam sebuah Redismonad yang mengurutkan serangkaian perintah redis yang menerima argumen ByteString dan kemudian mengeksekusinya terhadap objek koneksi.
```
{-# LANGUAGE OverloadedStrings #-}

import Database.Redis
import Data.ByteString.Char8

session :: Redis (Either Reply (Maybe ByteString))
session = do
  set "hello" "haskell"
  get "hello"

main :: IO ()
main = do
  conn <- connect defaultConnectInfo
  res <- runRedis conn session
  print res
```
Redis cukup sering digunakan sebagai server pubsub yang ringan, dan binding-nya terintegrasi dengan primitif konkurensi Haskell sehingga listener dapat diaktifkan dan dibagikan di antara thread tanpa memblokir thread utama.
```
{-# LANGUAGE OverloadedStrings #-}

import Database.Redis

import Control.Monad
import Control.Monad.Trans
import Data.ByteString.Char8

import Control.Concurrent

subscriber :: Redis ()
subscriber =
 pubSub (subscribe ["news"]) $ \msg -> do
   print msg
   return mempty

publisher :: Redis ()
publisher = forM_ [1..100] $ \n -> publish "news" (pack (show n))

-- connects to localhost:6379
main :: IO ()
main = do
  conn1 <- connect defaultConnectInfo
  conn2 <- connect defaultConnectInfo

  -- Fork off a publisher
  forkIO $ runRedis conn1 publisher

  -- Subscribe for messages
  runRedis conn2 subscriber
```

__Keadaan Asam__  
Acid-state memungkinkan kita untuk membangun "basis data" di sekitar tipe data Haskell yang sudah ada yang menjamin transaksi atomik. Misalnya, kita dapat membangun penyimpanan key-value sederhana yang membungkus tipe Map.
```
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE TemplateHaskell #-}
{-# LANGUAGE DeriveDataTypeable #-}

import Data.Acid
import Data.Typeable
import Data.SafeCopy
import Control.Monad.Reader (ask)

import qualified Data.Map as Map
import qualified Control.Monad.State as S

type Key = String
type Value = String

data Database = Database !(Map.Map Key Value)
    deriving (Show, Ord, Eq, Typeable)

$(deriveSafeCopy 0 'base ''Database)

insertKey :: Key -> Value -> Update Database ()
insertKey key value
    = do Database m <- S.get
         S.put (Database (Map.insert key value m))

lookupKey :: Key -> Query Database (Maybe Value)
lookupKey key
    = do Database m <- ask
         return (Map.lookup key m)

deleteKey :: Key -> Update Database ()
deleteKey key
    = do Database m <- S.get
         S.put (Database (Map.delete key m))

allKeys :: Int -> Query Database [(Key, Value)]
allKeys limit
    = do Database m <- ask
         return $ take limit (Map.toList m)

$(makeAcidic ''Database ['insertKey, 'lookupKey, 'allKeys, 'deleteKey])

fixtures :: Map.Map String String
fixtures = Map.empty

test ::  Key -> Value -> IO ()
test key val = do
    database <- openLocalStateFrom "db/" (Database fixtures)
    result <- update database (InsertKey key val)
    result <- query database (AllKeys 10)
    print result
```

__Selda__  
Selda adalah pemetaan relasi objek dan abstraksi basis data yang menyediakan antarmuka tingkat tinggi untuk membuat skema basis data untuk berbagai backend basis data, serta antarmuka kueri yang aman tipe yang memanfaatkan fitur sistem tipe tingkat lanjut untuk memastikan integritas kueri.    

Selda sangat unik karena menggunakan OverloadedLabelsekstensi untuk melakukan query yang merujuk pada field database yang dipetakan langsung ke field record. Dengan melakukan deriving Genericdan instantiating SqlRow melalui , DeriveAnyClasskita dapat membuat skema database secara otomatis dengan deriving generik.  
```
data Employee = Employee
  { id        :: ID Employee
  , name      :: Text
  , title     :: Text
  , companyId :: ID Company
  }
  deriving (Generic, SqlRow)

data Company = Company
  { id :: ID Company
  , name :: Text
  }
  deriving (Generic, SqlRow)

instance SqlRow Employee
instance SqlRow Company
```
Tabel-tabel itu sendiri dapat diberi nama, diberi anotasi dengan metadata tentang batasan dan kunci asing, serta ditetapkan ke nilai Haskell.
```
employees :: Table Employee
employees = table "employees" [#id :- autoPrimary, #companyId :- foreignKey companies #id]

companies :: Table Company
companies = table "companies" [#id :- autoPrimary]
```
Tabel ini kemudian dapat dibuat dan diisi.
```
main :: IO ()
main = withSQLite "company.sqlite" $ do
  createTable employees
  createTable companies
  -- Populate companies
  insert_
    companies
    [Company (toId 0) "Dunder Mifflin Inc."]
  -- Populate employees
  insert_
    employees
    [ Employee (toId 0) "Michael Scott" "Director" (toId 0),
      Employee (toId 1) "Dwight Schrute" "Regional Manager" (toId 0)
    ]
```
Ini akan menghasilkan DDL Sqlite berikut untuk membuat instance tabel secara langsung dari tipe struktur data Haskell.
```
CREATE TABLEIF NOT EXISTS "companies" 
( 
   "id" integer PRIMARY KEY autoincrement NOT NULL, 
   "name" text NOT NULL 
);

CREATE TABLEIF NOT EXISTS "employees" 
( 
   "id" integer PRIMARY KEY autoincrement NOT NULL, 
   "name" text NOT NULL, 
   "title" text NOT NULL, 
   "companyId" integer NOT NULL, 
   CONSTRAINT "fk0_companyId" FOREIGN KEY ("companyId") REFERENCES "companies"("id" ) 
);
```
Selda juga menyediakan bahasa kueri terintegrasi untuk menentukan kueri yang aman tipe dengan memungkinkan Anda menambahkan label yang kelebihan beban untuk bekerja dengan nilai-nilai ini secara langsung sebagai pemilih SQL.
```
select :: Relational a => Table a -> Query s (Row s a)
insert :: (MonadSelda m, Relational a) => Table a -> [a] -> m Int
query :: (MonadSelda m, Result a) => Query (Backend m) a -> m [Res a]
from :: (Typeable t, SqlType a) => Selector t a -> Query s (Row s t) -> Query s (Col s a)

restrict :: Same s t => Col s Bool -> Query t ()
order :: (Same s t, SqlType a) => Col s a -> Order -> Query t ()
```
Contoh SELECT kueri SQL:
```
exampleSelect :: IO ([Employee], [Company])
exampleSelect = withSQLite "company.sqlite" $
  query $ do
      employee <- select employees
      restrict (employee ! #id .>= 1)
```

__GHC__  
__Desain Kompilator__  
Alur kode melalui GHC adalah proses penerjemahan antara beberapa bahasa perantara serta optimasi dan transformasi yang terjadi. Pola umum untuk banyak tipe AST ini adalah bahwa tipe tersebut diparameterisasi berdasarkan tipe pengikat (binder type), dan pada berbagai tahap, pengikat tersebut akan ditransformasikan. Misalnya, proses Renamer secara efektif menerjemahkan tipe HsSyndata dari AST yang diparameterisasi berdasarkan string literal yang dimasukkan pengguna menjadi tipe HsSyndata yang diparameterisasi berdasarkan nama yang memenuhi syarat yang mencakup nama modul dan paket ke tipe Nama (Name type) tingkat yang lebih tinggi.  

Kompiler GHC Lulus  
- Parser/Frontend : Sebuah AST (Abstract Syntax Tree) yang sangat besar yang diterjemahkan dari sintaks manusia yang secara eksplisit menjelaskan semua sintaks yang mungkin diekspresikan (deklarasi, notasi do, klausa where, ekstensi sintaks, template haskell, …). Ini adalah Haskell yang tidak difilter dan ukurannya sangat besar .
- Renamer mengambil sintaks dari frontend dan mengubah semua nama menjadi nama yang memenuhi syarat ( base:Prelude.mapbukan map) dan nama-nama yang terbayangkan dalam lambda binder diubah menjadi nama unik.
- Typechecker adalah proses besar yang memiliki dua tujuan, pertama adalah mesin inferensi tipe dua arah inti tempat sebagian besar pekerjaan terjadi dan kedua adalah penerjemahan antara Coresintaksis frontend.
- Desugarer menerjemahkan beberapa konstruktor sintaksis tingkat tinggi.
  - where Pernyataan-pernyataan tersebut diubah menjadi letpernyataan bersarang (yang mungkin bersifat rekursif).
  - Pencocokan pola bersarang diperluas menjadi pohon pemisahan pernyataan kasus.
  - Notasi "do" diperluas menjadi pernyataan pengikatan eksplisit.
  - Banyak lainnya
- Simplifier mengubah banyak konstruksi Core menjadi bentuk yang lebih mudah diadaptasi untuk kompilasi. Misalnya, pernyataan `let` akan diubah menjadi `float` atau `raise`, pencocokan pola akan disederhanakan, loop dalam akan dipisahkan dan diubah menjadi bentuk yang lebih optimal. Secara tidak intuitif, hasilnya mungkin sebenarnya jauh lebih kompleks (bagi manusia) setelah melalui simplifier!
- Stg pass menerjemahkan Core yang dihasilkan menjadi STG (Spineless Tagless G-Machine) yang secara efektif membuat semua kemalasan menjadi eksplisit dan mengkodekan thunk dan frame pembaruan yang akan ditangani selama evaluasi.
- Proses pembuatan kode/Cmm kemudian akan menerjemahkan STG ke dalam Cmm, sebuah bahasa imperatif sederhana yang menunjukkan detail implementasi tingkat rendah dari tipe runtime. Tipe penutupan runtime dan frame tumpukan dibuat eksplisit, dan informasi tingkat rendah tentang data dan kode (arity, kemampuan pembaruan, variabel bebas, tata letak pointer) ditunjukkan dalam tabel info yang ada pada sebagian besar konstruksi.
- Kode Asli Tahap akhir kemudian akan menerjemahkan kode yang dihasilkan ke dalam LLVM atau Assembly melalui generator kode asli (NCG) buatan GHC sendiri atau backend LLVM.

Informasi untuk setiap tahapan dapat ditampilkan melalui sejumlah besar flag. Bagian internal GHC sangat mudah diakses meskipun beberapa tahapan agak lebih mudah dipahami daripada yang lain. Sebagian besar waktu -ddump-simpl, informasi -ddump-stgtersebut sudah cukup untuk memahami bagaimana kode akan dikompilasi, kecuali jika Anda berurusan dengan optimasi yang sangat khusus atau melakukan modifikasi pada GHC itu sendiri.  
| Bendera | Aksi |
| :--- | :--- |
| `-ddump-parsed` | AST Frontend |
| `-ddump-rn` | Hasil dari proses penggantian nama. |
| `-ddump-tc` | Output dari pemeriksa tipe. |
| `-ddump-splices` | Hasil dari penggabungan TemplateHaskell. |
| `-ddump-types` | Representasi AST bertipe |
| `-ddump-deriv` | Hasil dari pembuatan instance turunan. |
| `-ddump-ds` | Hasil keluaran dari proses penghilangan gula. |
| `-ddump-spec` | Hasil kelulusan spesialisasi. |
| `-ddump-rules` | Hasil penerapan aturan penulisan ulang. |
| `-ddump-vect` | Hasil keluaran dari proses vektorisasi. |
| `-ddump-simpl` | Output dari proses SimplCore. |
| `-ddump-inlinings` | Output dari inliner. |
| `-ddump-cse` | Hasil dari proses penghapusan subekspresi umum. |
| `-ddump-prep` | Kartu CorePrep |
| `-ddump-stg` | STG yang dihasilkan |
| `-ddump-cmm` | Cmm yang dihasilkan |
| `-ddump-opt-cmm` | Hasil dari proses optimasi CMM. |
| `-ddump-asm` | Hasil perakitan akhir telah dibuat. |
| `-ddump-llvm` | IR LLVM final telah dihasilkan. |  

__API GHC__  
GHC dapat digunakan sebagai pustaka untuk memanipulasi dan mengubah kode sumber Haskell menjadi kode yang dapat dieksekusi. GHC terdiri dari banyak fungsi, dan penggerak utama dalam alur kerja tersebut diuraikan di bawah ini.
```
-- Parse a module.
parseModule :: GhcMonad m => ModSummary -> m ParsedModule

-- Typecheck and rename a parsed module.
typecheckModule :: GhcMonad m => ParsedModule -> m TypecheckedModule

-- Desugar a typechecked module.
desugarModule :: GhcMonad m => TypecheckedModule -> m DesugaredModule

-- Generated ModIface and Generated Code
loadModule :: (TypecheckedMod mod, GhcMonad m) => mod -> m mod
```
Output dari fungsi-fungsi ini terdiri dari empat struktur data utama:  
- ParsedModule
- TypecheckedModule
- DesugaredModule
- CoreModule

GHC sendiri dapat digunakan sebagai pustaka seperti halnya pustaka lainnya. Contoh di bawah ini mengkompilasi modul sumber sederhana "B" yang tidak berisi kode apa pun.
```
import GHC
import GHC.Paths (libdir)
import DynFlags

targetFile :: FilePath
targetFile = "B.hs"

example :: IO ()
example =
  defaultErrorHandler defaultFatalMessager defaultFlushOut $ do
    runGhc (Just libdir) $ do
      dflags <- getSessionDynFlags
      setSessionDynFlags dflags

      target <- guessTarget targetFile Nothing
      setTargets [target]
      load LoadAllTargets
      modSum <- getModSummary $ mkModuleName "B"

      p <- parseModule modSum      -- ModuleSummary
      t <- typecheckModule p       -- TypecheckedSource
      d <- desugarModule t         -- DesugaredModule
      l <- loadModule d
      let c = coreModule d         -- CoreModule
      g <- getModuleGraph
      mapM showModule g
      return c

main :: IO ()
main = do
   res <- example
   putStrLn $ showSDoc ( ppr res )
```

__DynFlags__  
Keadaan kompiler internal GHC sebagian besar didorong oleh serangkaian banyak flag konfigurasi yang dikenal sebagai DynFlags. Flag-flag ini sebagian besar dibagi menjadi empat kategori:  
- Bendera Buang
- Bendera Peringatan
- Bendera Ekstensi
- Bendera Umum  
  
Bendera-bendera ini diatur melalui fungsi pengubah berikut:
```
dopt_set :: DynFlags -> DumpFlag -> DynFlags
wopt_set :: DynFlags -> WarningFlag -> DynFlags
xopt_set :: DynFlags -> Extension -> DynFlags
gopt_set :: DynFlags -> GeneralFlag -> DynFlags
```
Lihat:  
- DynFlags

__Paket Basis Data__  
Sebuah paket adalah pustaka modul Haskell yang dikenal oleh kompiler. Kompilasi modul Haskell melalui Cabal menggunakan struktur direktori yang dikenal sebagai basis data paket. Direktori ini diberi nama `package_database` package.conf.d, dan berisi file untuk setiap paket yang digunakan untuk mengkompilasi modul dan digabungkan dengan cache biner data cabal paket di `package_database` package.cache.  

Saat Cabal beroperasi, ia menyimpan basis data paket aktif dalam variabel lingkungan:GHC_PACKAGE_PATH  
Untuk melihat paket mana yang saat ini tersedia, gunakan perintah ghc-pkg list:
```
$ ghc-pkg list
/home/sdiehl/.ghcup/ghc/8.6.5/lib/ghc-8.6.5/package.conf.d
    Cabal-2.4.0.1
    array-0.5.3.0
    base-4.12.0.0
    binary-0.8.6.0
    bytestring-0.10.8.2
    containers-0.6.0.1
    deepseq-1.4.4.0
    directory-1.3.3.0
    filepath-1.4.2.1
    ghc-8.6.5
    ghc-boot-8.6.5
    ghc-boot-th-8.6.5
    ghc-compact-0.1.0.0
    ghc-heap-8.6.5
    ghc-prim-0.5.3
    ghci-8.6.5
    haskeline-0.7.4.3
    hpc-0.6.0.3
    integer-gmp-1.0.2.0
    libiserv-8.6.3
    mtl-2.2.2
    parsec-3.1.13.0
    pretty-1.1.3.6
    process-1.6.5.0
    rts-1.0
    stm-2.5.0.0
    template-haskell-2.14.0.0
    terminfo-0.4.1.2
    text-1.2.3.1
    time-1.8.0.2
    transformers-0.5.6.2
    unix-2.7.2.2
    xhtml-3000.2.2.1
```
Basis data paket dapat diakses untuk metadata spesifik dari file cabal yang terkait dengan setiap paket. Misalnya, untuk menanyakan versi pustaka dasar yang saat ini digunakan untuk kompilasi, kita dapat melakukan kueri dari perintah ghc-pkg:
```
$ ghc-pkg field base version
version: 4.12.0.0

$ ghc-pkg field rts license
license: BSD-3-Clause

$ ghc-pkg field haskeline exposed-modules
exposed-modules:
    System.Console.Haskeline System.Console.Haskeline.Completion
    System.Console.Haskeline.History System.Console.Haskeline.IO
    System.Console.Haskeline.MonadException
```

__HIE Bios__  
Suatu sesi sepenuhnya ditentukan oleh serangkaian dynflag GHC yang dibutuhkan untuk mengkompilasi sebuah modul. Biasanya, ketika kompiler dipanggil oleh Cabal, semua flag ini dihasilkan selama waktu kompilasi. Flag ini berisi seluruh grafik dependensi transisi modul, ekstensi bahasa, dan lokasi sistem file dari semua jalur. Mengingat banyaknya bifuka dari alat-alat ini, menyiapkan lingkungan GHC dari dalam pustaka di masa lalu bukanlah hal yang mudah. ​​HIE-bios adalah pustaka baru yang dapat membaca metadata paket dari file Cabal dan Stack serta secara dinamis menyiapkan sesi yang sesuai untuk suatu proyek.  

Hie-bios akan membaca file Cradle ( hie.yaml) di root ruang kerja yang menjelaskan cara menyiapkan lingkungan. Misalnya, untuk menggunakan Stack, file ini akan berisi:  
`cradle: {stack: {component: "myproject:lib" }}`  

Saat menggunakan Cabal, file tersebut akan berisi:  
`cradle: {cabal: {component: "myproject:lib" }}`  

Ini sangat berguna untuk proyek-proyek yang memerlukan akses ke artefak kompilator internal atau melakukan analisis statis pada kode Haskell. Contoh pengaturan sesi kompilator dari cradle ditunjukkan di bawah ini:
```
import Control.Monad.Trans
import DynFlags
import GHC
import GHC.LanguageExtensions.Type
import GHC.Paths
import GhcMonad
import HIE.Bios
import InteractiveEval
import Outputable

example :: Ghc ()
example = do
  cradle <- liftIO (loadImplicitCradle ".")
  comp <- liftIO $ getCompilerOptions "." cradle
  case comp of
    CradleSuccess r -> do
      liftIO (print "Success")
      session <- initSession r
      dflags <- getSessionDynFlags
      let dflags' = foldl xopt_set dflags [ImplicitPrelude]
      setSessionDynFlags
        dflags'
          { hscTarget = HscInterpreted,
            ghcLink = LinkInMemory,
            ghcMode = CompManager
          }
      liftIO (putStrLn (showSDoc dflags (ppr session)))
    CradleFail err -> liftIO $ print err
    CradleNone -> liftIO $ print "No cradle"
  pure ()

main :: IO ()
main = runGhc (Just GHC.Paths.libdir) example
```

__Pohon Sintaksis Abstrak__  
GHC menggunakan beberapa pohon sintaks selama kompilasinya. Pohon sintaks ini didefinisikan dalam modul-modul berikut:  
- HsExpr- Pohon sintaks untuk bagian depan (frontend) kompiler GHC.
- StgSyn- Pohon sintaksis representasi perantara STG
- Cmm- Pohon sintaksis untuk representasi perantara CMM

Struktur kode sumber frontend GHC dikelompokkan ke dalam tipe data untuk konstruksi bahasa berikut dan menggunakan konvensi penamaan:  
- Binds- Deklarasi fungsi. Misalnya, isi deklarasi kelas atau instance kelas.
- Decl- Deklarasi tipe data, tipe, tipe baru, dll.
- Expr- Ekspresi. Misalnya, pernyataan let, lambda, blok if, blok do, dll.
- Lit- Literal. Misalnya, bilangan bulat, karakter, string, dll.
- Module- Modul yang mencakup deklarasi impor, ekspor, dan pragma.
- Name- Nama-nama yang muncul dalam konstruksi lain. Seperti nama modul, konstruktor, dan variabel.
- Pat- Pola yang muncul dalam pernyataan case dan pengikat.
- Type- Sintaks tipe yang muncul dalam tanda tangan tingkat atas dan anotasi eksplisit.

Secara umum, semua AST di bagian depan kompiler diberi anotasi dengan informasi posisi yang disimpan untuk memberikan pelaporan kesalahan yang lebih baik tentang asal-usul kumpulan sintaksis bermasalah tertentu. Hal ini dilakukan melalui tipe data GenLocatedyang melampirkan informasi posisi lke elemen tersebut e.
```
data GenLocated l e = L l e
  deriving (Eq, Ord, Data, Functor, Foldable, Traversable)

type Located = GenLocated SrcSpan
```
Sebagai contoh, tipe ekspresi sumber yang ditemukan didefinisikan oleh tipe:
```
type LHsExpr p = Located (HsExpr p)
data HsExpr p
  = HsVar (XVar p) (Located (IdP p))    
  | HsLam (XLam p) (MatchGroup p (LHsExpr p))   
  | HsApp (XApp p) (LHsExpr p) (LHsExpr p)      
  ...
```
AST tersebut HsSyndigunakan kembali di beberapa tahapan kompilasi.
```
data GhcPass (c :: Pass)
data Pass = Parsed | Renamed | Typechecked

type GhcPs = GhcPass 'Parsed
type GhcRn = GhcPass 'Renamed
type GhcTc = GhcPass 'Typechecked
```
```
type family IdP p
type instance IdP GhcPs = RdrName
type instance IdP GhcRn = Name
type instance IdP GhcTc = Id

type LIdP p = Located (IdP p)
```
Elemen-elemen individual dari sintaks didefinisikan oleh keluarga tipe yang memiliki satu parameter tunggal untuk proses tersebut.
```
type family XVar x
type family XLam x
type family XApp x
```
Tipe yang HsExpr digunakan dalam proses parser kemudian dapat didefinisikan dengan mudah sebagai LHsExpr GhcPsdan dari proses typechecker LHsExpr GhcTc .  

__Nama__  
GHC memiliki beragam nama menarik yang digunakan secara internal untuk pengidentifikasi dalam pohon sintaksis. Ada lebih dari nama-nama berikut, tetapi ini adalah nama-nama utama yang paling sering Anda temui:  
- RdrName- Nama yang berasal langsung dari parser tanpa metadata.
- OccName- Nama yang disertai metadata tentang namespace tempat variabel tersebut berada.
- Name- Nama unik yang diperkenalkan selama proses penggantian nama dengan metadata tentang asal-usulnya.
- Var- Nama variabel bertipe dengan metadata tentang lokasi penggunaannya.
- Id- Pengidentifikasi tingkat istilah. Ketik Sinonim untuk Var.
- TyVar- Pengidentifikasi tingkat tipe. Sinonim tipe untuk Var.
- TcTyVar- Variabel tipe yang digunakan dalam pemeriksa tipe. Sinonim tipe untuk Var.

Lihat: Pohon yang Tumbuh  

__Parser__  
Parser GHC sendiri ditulis dalam Happy. Ia mendefinisikan monad Parser-nya sebagai definisi berikut yang menghasilkan urutan Locatedtoken dengan informasi posisi leksim. Parser tersebut tertanam di dalam Pmonad.  
```
%monad { P } { >>= } { return }
%lexer { (lexer True) } { L _ ITeof }
%tokentype { (Located Token) }
```
Karena terdapat banyak variasi sintaks Haskell yang diaktifkan oleh ekstensi sintaks bahasa, parser monad itu sendiri menerima serangkaian parameter spesifik DynFlagsyang menentukan sintaks Haskell khusus bahasa yang akan diurai. Contoh pemanggilan parser akan terlihat seperti:
```
runParser :: DynFlags -> String -> P a -> ParseResult a
runParser flags str parser = unP parser parseState
where
  filename   = "<interactive>"
  location   = mkRealSrcLoc (mkFastString filename) 1 1
  buffer     = stringToStringBuffer str
  parseState = mkPState flags buffer location
```
Argumen parserdi atas dapat berupa salah satu fungsi titik masuk Happy berikut yang mengurai berbagai fragmen tata bahasa Haskell.  
- parseModule
- parseSignature
- parseStatement
- parseDeclaration
- parseExpression
- parseTypeSignature
- parseStmt
- parseIdentifier
- parseType

Lihat:  
- GHC Lexer.x
- GHC Parser.y
- ghc-lib-parser

__Outputable__  
GHC secara internal menggunakan kelas pretty printer untuk menampilkan struktur intinya ke dalam teks. Ini didasarkan pada gaya Wadler-Leijen dan menggunakan Outputablekelas sebagai antarmuka:
```
class Outputable a where
  ppr :: a -> SDoc
  pprPrec :: Rational -> a -> SDoc
```
Renderer utama untuk tipe SDoc adalah showSDocyang menerima argumen berupa serangkaian DynFlags yang menentukan bagaimana struktur tersebut dicetak.  
`showSDoc :: DynFlags -> SDoc -> String`  

Kita juga bisa berbuat curang dan menggunakan pertunjukan yang tidak aman yang menggunakan serangkaian DynFlags palsu.
```
-- | Show a GHC.Outputable structure
showGhc :: (GHC.Outputable a) => a -> String
showGhc = GHC.showPpr GHC.unsafeGlobalDynFlags
```
Lihat:  
- Outputable

__Tipe data__  
GHC memiliki banyak tipe data, tetapi beberapa di antaranya adalah struktur data sentral yang merupakan tipe data inti yang dimanipulasi selama kompilasi. Struktur data ini dibagi menjadi tujuh kategori inti.  

Monad  
Monad GHC yang merangkum pipeline driver compiler dan menyimpan interaksi antara pengguna dan fase compiler internal secara stateful.  
- GHC- Monad GHC tingkat atas yang berisi driver kompiler.
- P- Monad parser.
- Hsc- Modul kompilasi untuk satu modul.
- TcRn- Monad yang menyimpan status untuk proses pengecekan tipe dan penggantian - nama.
- DsM- Keadaan penahan monad untuk proses desugaring.
- SimplM- Monad yang memegang keadaan lintasan penyederhanaan.
- MonadUnique- Sebuah monad untuk menghasilkan pengidentifikasi unik

Nama  
- ModuleName- Nama modul yang memenuhi syarat.
- Name- Nama unik yang dihasilkan setelah proses penggantian nama dengan informasi asal usul simbol.
- Var- Sebuah Name.
- Type- Representasi suatu tipe dalam sistem tipe GHC.
- RdrName- Nama yang dihasilkan dari parser tanpa informasi cakupan atau tipe.
- Token- Token lexer Alex
- SrcLoc- Informasi posisi suatu leksim dalam kode sumber.
- SrcSpan- Informasi rentang (span) dari sebuah leksim dalam kode sumber.
- Located- Pembungkus newtype lokasi kode sumber untuk AST yang berisi informasi posisi dan rentang.

Sesi  
- `DynFlags` — Sebuah status yang dapat diubah yang menyimpan semua flag dan opsi kompiler untuk mengkompilasi sebuah proyek.
- `HscEnv` — Suatu keadaan monad yang tidak dapat diubah yang menyimpan flag dan sesi untuk mengkompilasi satu modul.
- `Settings` — Tipe data tetap yang menyimpan pengaturan sistem, arsitektur, dan jalur untuk kompilasi.
- `Target` — Target kompilasi.
- `TargetId` — Nama target kompilasi, baik modul maupun file.
- `HscTarget` — Output kode target. Bisa LLVM, ASM, atau diinterpretasikan.
- `GhcMode` — Mode operasi GHC, baik kompilasi multi-modul atau sekali jalan.
- `ModSummary` — Sebuah elemen dalam grafik modul proyek yang berisi informasi file dan lokasi grafik.
- `InteractiveContext` — Konteks untuk shell interaktif GHCI saat menggunakan target interpreter.
- `TypeEnv` — Tabel simbol yang memetakan dari `Name` ke `TyThing`.
- `GlobalRdrEnv` — Tabel simbol yang memetakan `RdrName` ke `GlobalRdrElt`.
- `GlobalRdrElt` — Sebuah simbol yang dihasilkan oleh parser beserta informasi asal-usulnya, yaitu di mana simbol tersebut didefinisikan dan dimasukkan ke dalam cakupan.
- `TcGblEnv` — Tabel simbol yang dihasilkan setelah suatu modul selesai menjalani pemeriksaan tipe.
- `FixityEnv` — Tabel simbol yang memetakan operator infiks ke deklarasi fiksitas.
- `Module` — Nama dan pengidentifikasi modul.
- `ModGuts` — Status total dari semua tahapan yang terakumulasi selama kompilasi sebuah modul. Setelah kompilasi `ModIFace`, status `ModDetails` tersebut akan disimpan.
- `ModuleInfo` — Wadah untuk informasi tentang sebuah `Module`.
- `ModDetails` — Struktur data merangkum semua metadata tentang modul yang telah dikompilasi.
- `AvailInfo` — Tabel simbol yang menunjukkan objek mana yang termasuk dalam cakupan.
- `Class` — Struktur data yang menyimpan semua metadata tentang definisi typeclass.
- `ClsInst` — Struktur data yang menyimpan semua metadata tentang sebuah instance typeclass.
- `FamInst` — Struktur data yang menyimpan semua metadata tentang deklarasi instance tipe/keluarga data.
- `TyCon` — Struktur data yang menyimpan semua metadata tentang konstruktor tipe.
- `DataCon` — Struktur data yang menyimpan semua metadata tentang konstruktor data.
- `InstEnv` — Sebuah `InstEnv` menyimpan pemetaan dari instance yang dikenal untuk keluarga tersebut.
- `TyThing` — Nama global dengan tipe yang terlampir. Diklasifikasikan berdasarkan namespace.
- `DataConRep` — Representasi konstruktor data yang dihasilkan dari parser.
- `GhcException` — Pengecualian yang dilemparkan oleh GHC di dalam monad `Hsc` untuk perilaku kompiler yang menyimpang. Panik atau kesalahan internal.

HsSyn  
- `HsModule` — Modul sumber Haskell yang berisi semua definisi tingkat atas, pragma, dan impor.
- `HsBind` — Tipe universal untuk semua binding Haskell yang memetakan nama ke cakupan.
- `HsDecl` — Deklarasi tingkat atas dalam sebuah modul.
- `HsGroup` — Sebuah tipe pengklasifikasi dari deklarasi tingkat atas.
- `HsExpr` — Sebuah ungkapan yang digunakan dalam sebuah deklarasi.
- `HsLit` — Ekspresi literal (angka, karakter, char, dll.) yang digunakan dalam deklarasi.
- `Pat` — Pencocokan pola yang terjadi dalam deklarasi fungsi di sebelah kiri pengikatan pola.
- `HsType` — Representasi kode sumber Haskell dari ekspresi tingkat tipe.
- `Literal` — Representasi kode sumber Haskell dari pemetaan literal ke tipe numerik literal atau tipe mesin.

CoreSyn  
Sintaks intinya adalah sekumpulan konstruktor yang sangat kecil untuk bahasa perantara inti. Sebagian besar tipe data terdapat dalam Exprtipe data tersebut. Semua ekspresi inti terdiri dari Bindobjek ekspresi tingkat atas.  
- `Expr` — Ekspresi inti.
- `Bind` — Pengikat inti, baik rekursif maupun non-rekursif.
- `Arg` — Ekspresi yang muncul dalam argumen fungsi.
- `Alt` — Alternatif pemisahan kasus berdasarkan pencocokan pola.
- `AltCon` — Konstruktor alternatif kasus.

StgSyn  
Spineless tagless G-machine atau STG adalah representasi perantara yang digunakan GHC sebelum menghasilkan kode asli. Ini adalah bahasa yang bahkan lebih sederhana daripada Core dan memodelkan mesin virtual yang memetakan ke target kompilasi asli.    
- StgTopBinding- Sebuah binding STG modul tingkat atas.
- StgBinding- Sebuah pengikatan STG, baik rekursif maupun non-rekursif.
- StgExpr- Ekspresi STG atas nama ID.
  - StgApp- Penerapan suatu fungsi pada sekumpulan argumen yang tetap.
  - StgLit- Ekspresi literal.
  - StgConApp- Penerapan konstruktor data pada sekumpulan nilai tetap.
  - StgOpApp- Penerapan primop pada sekumpulan argumen tetap.
  - StgLam- Sebuah ikatan lambda STG.
  - StgCase- Perluasan kasus STG.
  - StgLet- Sebuah ikatan let STG.
  - 
__Inti__  
Core adalah sintaks keluarga System-F yang diketik secara eksplisit, yang melalui sintaks tersebut semua konstruksi Haskell dapat diekspresikan.
```
data Bind b
  = NonRec b (Expr b)
  | Rec [(b, Expr b)]

data Expr b
  = Var Id
  | Lit Literal  
  | App (Expr b) (Arg b)
  | Lam b (Expr b)
  | Let (Bind b) (Expr b)
  | Case (Expr b) b Type [Alt b]
  | Cast (Expr b) Coercion
  | Tick (Tickish Id) (Expr b)
  | Type Type
  | Coercion Coercion
```
Untuk memeriksa core dari GHCi, kita dapat memanggilnya menggunakan flag berikut dan alias shell berikut. Kami secara eksplisit menonaktifkan pencetakan metadata dan nama panjang tertentu agar representasinya lebih mudah dibaca.
```
alias ghci-core="ghci -ddump-simpl -dsuppress-idinfo \
-dsuppress-coercions -dsuppress-type-applications \
-dsuppress-uniques -dsuppress-module-prefixes"
```
Pada prompt interaktif, kita kemudian dapat menjelajahi representasi inti secara interaktif:
```
$ ghci-core
λ: let f x = x + 2 ; f :: Int -> Int

==================== Simplified expression ====================
returnIO
  (: ((\ (x :: Int) -> + $fNumInt x (I# 2)) `cast` ...) ([]))

λ: let f x = (x, x)

==================== Simplified expression ====================
returnIO (: ((\ (@ t) (x :: t) -> (x, x)) `cast` ...) ([]))
```
ghc-core juga sangat berguna untuk melihat artefak kompilasi GHC.  
`$ ghc-core --no-cast --no-asm`  

Alternatifnya, tahapan utama kompilator (parse tree, core, stg, cmm, asm) dapat dikeluarkan dan diperiksa secara manual dengan memberikan beberapa flag ke kompilator:  
`$ ghc -ddump-to-file -ddump-parsed -ddump-simpl -ddump-stg -ddump-cmm -ddump-asm

Reading Core`  
Kode inti dari GHC secara umum mudah dibaca manusia, tetapi akan sangat membantu jika melihat contoh sederhana yang ditulis manusia untuk memahami apa yang sedang terjadi.
```
id :: a -> a
id x = x
```
```
id :: forall a. a -> a
id = \ (@ a) (x :: a) -> x

idInt :: GHC.Types.Int -> GHC.Types.Int
idInt = id @ GHC.Types.Int
```
```
compose :: (b -> c) -> (a -> b) -> a -> c
compose f g x = f (g x)
```
```
compose :: forall b c a. (b -> c) -> (a -> b) -> a -> c
compose = \ (@ b) (@ c) (@ a) (f1 :: b -> c) (g :: a -> b) (x1 :: a) -> f1 (g x1)
```
```
map :: (a -> b) -> [a] -> [b]
map f []     = []
map f (x:xs) = f x : map f xs
```
```
map :: forall a b. (a -> b) -> [a] -> [b]
map =
  \ (@ a) (@ b) (f :: a -> b) (xs :: [a]) ->
    case xs of _ {
      []     -> [] @ b;
      : y ys -> : @ b (f y) (map @ a @ b f ys)
    }
```
Nama yang dihasilkan mesin dibuat untuk banyak transformasi Core. Umumnya, nama tersebut terdiri dari awalan dan pengidentifikasi unik. Awalan seringkali spesifik untuk setiap pass (misalnya dsuntuk nama yang dihasilkan oleh desugar) dan terkadang nama spesifik dihasilkan untuk kode yang dihasilkan secara otomatis. Daftar awalan umum dan artinya ditunjukkan di bawah ini.  
| Awalan | Deskripsi |
| :--- | :--- |
| `$f...` | Pengidentifikasi Dict-fun (dari deklarasi inst) |
| `$dmop` | Metode default untuk `op` |
| `$wf` | Pekerja untuk fungsi `f` |
| `$sf` | Versi khusus dari `f` |
| `$gdm` | Metode kelas yang dihasilkan |
| `$d` | Nama-nama kamus |
| `$s` | Nama fungsi khusus |
| `$f` | Ekspor luar negeri |
| `$pnC` | Pemilih superkelas ke-`n` untuk kelas `C` |
| `T:C` | `TyCon` untuk kamus untuk kelas `C` |
| `D:C` | Konstruktor data untuk kamus untuk kelas `C` |
| `NTCo:T` | Pemaksaan tipe baru `T` ke representasi runtime yang mendasarinya |  

Hal penting yang perlu diperhatikan adalah bahwa Λ dan λ untuk abstraksi lambda tingkat tipe dan tingkat nilai diwakili oleh simbol yang sama ( \) di inti, yang merupakan detail penyederhanaan dari implementasi GHC tetapi menjadi sumber kebingungan saat memulai.
```
-- System-F Notation
Λ b c a. λ (f1 : b -> c) (g : a -> b) (x1 : a). f1 (g x1)

-- Haskell Core
\ (@ b) (@ c) (@ a) (f1 :: b -> c) (g :: a -> b) (x1 :: a) -> f1 (g x1)
```
Fungsi tersebut seqmemiliki implementasi yang intuitif dalam bahasa Core.  
`x `seq` y`  
```
case x of _ {
  __DEFAULT -> y
}
```
Salah satu contoh yang sangat penting dari proses desugaring Core adalah bahwa pencocokan pola pada angka yang kelebihan beban secara implisit diterjemahkan menjadi uji kesamaan (yaitu  Eq).
```
f 0 = 1
f 1 = 2
f 2 = 3
f 3 = 4
f 4 = 5
f _ = 0


f :: forall a b. (Eq a, Num a, Num b) => a -> b
f =
  \ (@ a)
    (@ b)
    ($dEq :: Eq a)
    ($dNum :: Num a)
    ($dNum1 :: Num b)
    (ds :: a) ->
    case == $dEq ds (fromInteger $dNum (__integer 0)) of _ {
      False ->
        case == $dEq ds (fromInteger $dNum (__integer 1)) of _ {
          False ->
            case == $dEq ds (fromInteger $dNum (__integer 2)) of _ {
              False ->
                case == $dEq ds (fromInteger $dNum (__integer 3)) of _ {
                  False ->
                    case == $dEq ds (fromInteger $dNum (__integer 4)) of _ {
                      False -> fromInteger $dNum1 (__integer 0);
                      True -> fromInteger $dNum1 (__integer 5)
                    };
                  True -> fromInteger $dNum1 (__integer 4)
                };
              True -> fromInteger $dNum1 (__integer 3)
            };
          True -> fromInteger $dNum1 (__integer 2)
        };
      True -> fromInteger $dNum1 (__integer 1)
    }
```
Tentu saja, menambahkan tanda tangan tipe konkret mengubah proses desuspensi hanya dengan mencocokkan nilai yang tidak dikemas.
```
f :: Int -> Int
f =
  \ (ds :: Int) ->
    case ds of _ { I# ds1 ->
    case ds1 of _ {
      __DEFAULT -> I# 0;
      0 -> I# 1;
      1 -> I# 2;
      2 -> I# 3;
      3 -> I# 4;
      4 -> I# 5
    }
    }
```
Lihat:  
- Spesifikasi Inti
- CoreSynType

__Inliner__  
```
infixr 0  $

($):: (a -> b) -> a -> b
f $ x =  f x
```
Jika kita harus memasukkan penutupan sekunder setiap kali menggunakannya, ($)itu akan menimbulkan beban yang sangat besar. Untungnya, GHC memiliki mekanisme untuk menghilangkan fungsi-fungsi kecil seperti ini dengan hanya mengganti panggilan fungsi dengan isi definisinya di tempat pemanggilan yang sesuai. Kompilator ini berisi berbagai heuristik untuk menentukan kapan substitusi semacam ini tepat dan potensi biaya yang terlibat.  

Selain inliner otomatis, pragma manual juga disediakan untuk kontrol yang lebih rinci terhadap inlining. Penting untuk dicatat bahwa inlining secara naif seringkali menghasilkan kinerja yang jauh lebih buruk dan waktu kompilasi yang lebih lama.
```
{-# INLINE func #-}
{-# INLINABLE func #-}
{-# NOINLINE func #-}
```
Sebagai contoh, kasus yang dibuat-buat di mana kita menerapkan fungsi biner ke dua argumen. Badan fungsinya kecil dan alih-alih memasuki closure lain hanya untuk menerapkan fungsi yang diberikan, kita sebenarnya dapat langsung menyisipkan penerapan fungsi tersebut di tempat pemanggilan.
```
{-# INLINE foo #-}
{-# NOINLINE bar #-}

foo :: (a -> b -> c) -> a -> b -> c
foo f x y = f x y

bar :: (a -> b -> c) -> a -> b -> c
bar f x y = f x y

test1 :: Int
test1 = foo (+) 10 20

test2 :: Int
test2 = bar (+) 20 30
```
Jika kita melihat intinya, kita dapat melihat bahwa test1fungsi tersebut memang telah diperluas di tempat pemanggilan dan hanya melakukan penambahan di sana, bukan melalui pengalihan lain.
```
test1 :: Int
test1 =
  let {
    f :: Int -> Int -> Int
    f = + $fNumInt } in
  let {
    x :: Int
    x = I# 10 } in
  let {
    y :: Int
    y = I# 20 } in
  f x y

test2 :: Int
test2 = bar (+ $fNumInt) (I# 20) (I# 30)
```
Kasus yang ditandai dengan NOINLINEumumnya menunjukkan bahwa logika dalam fungsi tersebut menggunakan sesuatu seperti unsafePerformIOatau fungsi tidak lazim lainnya. Dalam kasus ini, inlining yang naif dapat menduplikasi efek di beberapa tempat pemanggilan di seluruh program, yang tidak diinginkan.  
Lihat:  
- Rahasia dari inliner Glasgow Haskell Compiler

__Primops__  
GHC memiliki banyak operasi primitif yang merupakan intrinsik yang terintegrasi ke dalam kompiler. Anda dapat memanggil fungsi-fungsi ini secara manual di dalam kode yang dioptimalkan, yang memungkinkan Anda untuk mencapai tingkat kinerja yang sama seperti yang dapat Anda capai di C atau dengan menulis kode assembly secara manual. Fungsi-fungsi ini adalah intrinsik yang terintegrasi ke dalam kompiler dan beroperasi pada tipe mesin yang tidak dikemas (unboxed).
```
(+#)        :: Int# -> Int# -> Int#
gtChar#     :: Char# -> Char# -> Int#
byteSwap64# :: Word# -> Word#
```
Tergantung pada pilihan generator kode dan arsitektur CPU, instruksi-instruksi ini akan dipetakan ke instruksi CPU tunggal di berbagai mesin.  
- Lihat ghc-prim  

__Intrinsik SIMD__  
GHC memiliki prosedur untuk menghasilkan kode yang menggunakan instruksi vektor SIMD saat menggunakan backend LLVM ( -fllvm). Misalnya, <8xfloat> dan berikut ini <8xdouble>digunakan secara internal oleh tipe data berikut yang diekspos oleh ghc-prim.  
- FloatX8#
- DoubleX8#

Dan operasi-operasi atas nilai-nilai ini dipetakan ke instruksi CPU tunggal yang bekerja dengan nilai-nilai massal, bukan nilai tunggal. Misalnya, menambahkan dua vektor:
```
-- Add two vectors element-wise.
plusDoubleX8# :: DoubleX8# -> DoubleX8# -> DoubleX8#
```
Misalnya:
```
{-# LANGUAGE BangPatterns #-}
{-# LANGUAGE MagicHash #-}
{-# LANGUAGE UnboxedTuples #-}
{-# OPTIONS_GHC -mavx #-}
{-# OPTIONS_GHC -msse #-}
{-# OPTIONS_GHC -msse2 #-}
{-# OPTIONS_GHC -msse4 #-}

import GHC.Exts
import GHC.Prim

data FloatX4 = FX4# FloatX4#

instance Show FloatX4 where
  show (FX4# f) = case unpackFloatX4# f of
    (# a, b, c, d #) -> show (F# a, F# b, F# c, F# d)

main :: IO ()
main = do
  let a = packFloatX4# (# 4.5#, 7.8#, 2.3#, 6.5# #)
  let b = packFloatX4# (# 8.2#, 6.3#, 4.7#, 9.2# #)
  let c = FX4# (broadcastFloatX4# 1.5#)
  print (FX4# a)
  print (FX4# (plusFloatX4# a b))
  print c
```
Saat Anda menghasilkan kode ini ke LLVM, Anda akan melihat bahwa GHC memang mengalokasikan nilai-nilai tersebut sebagai tipe vektor jika Anda menelusuri output assembly-nya.
```
  %XMM1_Var = alloca <4 x i32>, i32 1
  store <4 x i32> undef, <4 x i32>* %XMM1_Var, align 1
```
Dengan menggunakan instruksi SIMD asli, Anda dapat melakukan operasi vektorisasi tingkat rendah pada memori yang tidak dikemas, yang biasanya ditemukan dalam masalah komputasi numerik.  
Lihat: Operasi SIMD  

__Aturan Penulisan Ulang__  
Perhatikan komposisi dua fmap. Operasi ini memetakan sebuah fungsi gke sebuah daftar xs, lalu memetakan fungsi lain fke daftar hasil pemetaan tersebut. Hasilnya adalah dua kali penelusuran penuh pada daftar dengan panjang n.  
`map f (map g xs)`  

Ini setara dengan bentuk yang lebih efisien berikut yang menerapkan komposisi f dan g pada setiap elemen daftar, sehingga menghasilkan satu iterasi daftar saja. Untuk daftar yang besar, ini akan jauh lebih efisien.  
`map (f.g) xs`  

GHC adalah kompiler yang cerdas dan memungkinkan kita untuk menulis aturan khusus untuk mengubah AST program kita pada waktu kompilasi guna melakukan optimasi semacam ini. Aturan ini disebut aturan fusi dan banyak pustaka berkinerja tinggi menggunakannya untuk menghasilkan kode yang lebih optimal.  

Dengan menambahkan RULESpragma ke modul tempat mapdefinisi tersebut berlaku, kita dapat memberi tahu GHC untuk menulis ulang semua kasus double map ke bentuk yang lebih optimal di semua modul yang menggunakan definisi ini. Aturan diterapkan selama proses pengoptimalan dalam kompilasi GHC.  
`{-# RULES     "map/map"    forall f g xs.  map f (map g xs) = map (f.g) xs #-}`  

Penting untuk dicatat bahwa aturan penulisan ulang ini harus valid secara sintaksis dalam Haskell, tetapi GHC tidak menjamin bahwa aturan tersebut valid secara semantik. Sangat mudah untuk memperkenalkan aturan penulisan ulang yang menimbulkan bug halus dengan mendefinisikan ulang fungsi secara tidak masuk akal dan GHC akan dengan senang hati melakukan penulisan ulang. Berhati-hatilah saat melakukan optimasi semacam ini.  
- List Fusion

__Pustaka Boot__  
GHC sendiri dilengkapi dengan berbagai pustaka yang diperlukan untuk memulai kompiler dan melakukan kompilasi.  
- `array` — Struktur data array yang dapat diubah dan tidak dapat diubah.
- `base` — Pustaka dasar. Lihat `Base`.
- `binary` — Serialisasi biner ke `ByteString`.
- `bytestring` — Larik byte yang tidak dikemas.
- `Cabal` — Sistem pembangunan Cabal.
- `containers` — Struktur data default.
- `deepseq` — Mengevaluasi struktur data bersarang secara mendalam.
- `directory` — Penelusuran direktori dan file.
- `dist-haddock` — Utilitas pembangunan Haddock.
- `filepath` — Manipulasi jalur file.
- `ghc-boot` — Tipe data bersama untuk basis data paket GHC.
- `ghc-boot-th` — Tipe data bersama untuk GHC dan Template Haskell `iserv`.
- `ghc-compact` — Dukungan GHC untuk wilayah memori yang ringkas.
- `ghc-heap` — Pustaka C untuk tipe GC Haskell.
- `ghci` — Shell interaktif GHCi.
- `ghc-prim` — Operasi primitif bawaan GHC.
- `haskeline` — Pustaka Readline.
- `hpc` — Pelaporan cakupan kode.
- `integer-gmp` — Tipe data integer GMP untuk GHC.
- `libiserv` — Penerjemah eksternal untuk Template Haskell.
- `mtl` — Pustaka transformer Monad.
- `parsec` — Kombinator parser.
- `pretty` — Printer cantik.
- `process` — Utilitas proses sistem operasi.
- `stm` — Memori transaksi perangkat lunak.
- `template-haskell` — Metaprogramming untuk GHC.
- `terminfo` — Informasi terminal sistem.
- `text` — Larik karakter Unicode yang tidak dikemas.
- `time` — Waktu sistem.
- `transformers` — Pustaka transformer Monad.
- `unix` — Interaksi dengan sistem operasi Linux.
- `xhtml` — Utilitas pembuatan HTML.  

__Kamus__  
Bahasa Haskell mendefinisikan konsep Typeclass tetapi tidak bergantung pada bagaimana implementasinya dalam kompiler Haskell. Implementasi khusus GHC menggunakan tahapan yang disebut bagian terjemahan passing kamus dari fase elaborasi pemeriksa tipe yang menerjemahkan fungsi Core dengan batasan typeclass menjadi parameter implisit yang mana struktur mirip record yang berisi implementasi fungsi tersebut dilewatkan.
```
class Num a where
  (+) :: a -> a -> a
  (*) :: a -> a -> a
  negate :: a -> a
```
Kelas ini dapat dianggap sebagai implementasi yang setara dengan catatan fungsi berparameter berikut.
```
data DNum a = DNum (a -> a -> a) (a -> a -> a) (a -> a)

add (DNum a m n) = a
mul (DNum a m n) = m
neg (DNum a m n) = n

numDInt :: DNum Int
numDInt = DNum plusInt timesInt negateInt

numDFloat :: DNum Float
numDFloat = DNum plusFloat timesFloat negateFloat
```
```
+ :: forall a. Num a => a -> a -> a
+ = \ (@ a) (tpl :: Num a) ->
  case tpl of _ { D:Num tpl _ _ -> tpl }

* :: forall a. Num a => a -> a -> a
* = \ (@ a) (tpl :: Num a) ->
  case tpl of _ { D:Num _ tpl _ -> tpl }

negate :: forall a. Num a => a -> a
negate = \ (@ a) (tpl :: Num a) ->
  case tpl of _ { D:Num _ _ tpl -> tpl }
```
Num dan Ord memiliki terjemahan sederhana, tetapi untuk monad dengan variabel tipe eksistensial dalam tanda tangannya, satu-satunya cara untuk merepresentasikan kamus yang setara adalah dengan menggunakan RankNTypes. Selain itu, sebuah typeclass juga dapat menyertakan superclass yang akan disertakan dalam kamus typeclass dan diparameterisasi atas argumen yang sama, dan fungsi konstruktor superclass implisit dibuat untuk mengambil fungsi dari superclass untuk monad saat ini.
```
data DMonad m = DMonad
  { bind   :: forall a b. m a -> (a -> m b) -> m b
  , return :: forall a. a -> m a
  }
```
```
class (Functor t, Foldable t) => Traversable t where
  traverse :: Applicative f => (a -> f b) -> t a -> f (t b)
  traverse f = sequenceA . fmap f
```
```
data DTraversable t = DTraversable
  { dFunctorTraversable :: DFunctor t  -- superclass dictionary
  , dFoldableTraversable :: DFoldable t -- superclass dictionary
  , traverse :: forall a. Applicative f => (a -> f b) -> t a -> f (t b)
  }
```
Memang ini tidak jauh berbeda dari cara GHC mengimplementasikan typeclass. GHC menguraikannya menjadi fungsi proyeksi dan konstruktor data yang hampir identik dengan ini, dan diperluas menjadi argumen kamus untuk setiap batasan typeclass dari setiap fungsi polimorfik.  

__Spesialisasi__  
Overloading di Haskell biasanya tidak sepenuhnya gratis secara default, meskipun dengan optimasi yang disebut spesialisasi, biayanya dapat dibuat nol pada titik-titik tertentu dalam kode di mana kinerja sangat penting. Ini tidak diaktifkan secara default karena GHC bukanlah kompiler yang mengoptimalkan seluruh program dan sebagian besar optimasi (tidak semua) berhenti pada batas modul.  

Metode GHC dalam mengimplementasikan typeclass berarti bahwa kamus eksplisit diimplementasikan secara implisit di seluruh lokasi pemanggilan. Ini biasanya merupakan cara paling alami untuk mengimplementasikan fungsi ini karena mempertahankan kompilasi terpisah. Sebuah fungsi dapat dikompilasi secara independen dari tempat ia dideklarasikan, bukan dikompilasi ulang di setiap titik dalam program tempat ia dipanggil. Pengalihan kamus memungkinkan pemanggil untuk mengimplementasikan logika tipe ke lokasi pemanggilan di mana kemudian dapat digunakan di seluruh isi fungsi.  

Tentu saja ini berarti bahwa untuk mengakses fungsi typeclass tertentu, kita perlu melakukan proyeksi (mungkin beberapa kali) ke dalam struktur kamus untuk mengambil referensi fungsi tersebut. Runtime membuat proses ini sangat murah tetapi tidak sepenuhnya gratis.  

Namun, banyak kompiler C++ atau kompiler pengoptimalan seluruh program melakukan hal sebaliknya, mereka secara eksplisit menspesialisasikan setiap fungsi di tempat pemanggilan, mengganti fungsi yang kelebihan beban dengan implementasi spesifik tipenya. Kita dapat secara selektif mengaktifkan perilaku semacam ini menggunakan spesialisasi kelas.  
```
module Specialize (spec, nonspec, f) where

{-# SPECIALIZE INLINE f :: Double -> Double -> Double #-}

f :: Floating a => a -> a -> a
f x y = exp (x + y) * exp (x + y)

nonspec :: Float
nonspec = f (10 :: Float) (20 :: Float)

spec :: Double
spec = f (10 :: Double) (20 :: Double)
```
Non-spesialis
```
f :: forall a. Floating a => a -> a -> a
f =
  \ (@ a) ($dFloating :: Floating a) (eta :: a) (eta1 :: a) ->
    let {
      a :: Fractional a
      a = $p1Floating @ a $dFloating } in
    let {
      $dNum :: Num a
      $dNum = $p1Fractional @ a a } in
    * @ a
      $dNum
      (exp @ a $dFloating (+ @ a $dNum eta eta1))
      (exp @ a $dFloating (+ @ a $dNum eta eta1))
```
Dalam versi khusus, operasi typeclass ditempatkan langsung di lokasi pemanggilan dan hanyalah aritmatika tanpa pembungkus. Ini akan dipetakan ke serangkaian instruksi CPU sekuensial yang ketat dan kemungkinan besar merupakan kode yang sama yang dihasilkan oleh C.
```
spec :: Double
spec = D# (*## (expDouble# 30.0) (expDouble# 30.0))
```
Versi non-spesialisasi harus memproyeksikan ke dalam kamus typeclass ( $fFloatingFloat) sebanyak 6 kali dan kemungkinan akan melalui sekitar 25 cabang untuk melakukan operasi yang sama.
```
nonspec :: Float
nonspec =
  f @ Float $fFloatingFloat (F# (__float 10.0)) (F# (__float 20.0))
```
Untuk perulangan ketat pada tipe numerik, spesialisasi di tempat pemanggilan dapat menghasilkan peningkatan kinerja yang signifikan. Meskipun biaya pada waktu kompilasi seringkali tidak sepele dan ketika digunakan di banyak tempat pemanggilan fungsi, hal ini dapat memperlambat proses penyederhanaan GHC.  

Saran terbaik adalah membuat profil dan mencari penggunaan proyeksi kamus yang besar dalam perulangan yang ketat, lalu mengkhususkan dan menyisipkan kode di tempat-tempat tersebut.  

Penggunaan SPECIALISE INLINE pragma ini secara tidak sengaja dapat menyebabkan GHC menyimpang jika diterapkan pada fungsi rekursif, karena akan mencoba untuk melakukan spesialisasi secara tak terbatas.  

__Kompilasi Statis__  
Di Linux, program Haskell dapat dikompilasi menjadi biner mandiri yang ditautkan secara statis dan menyertakan runtime yang ditautkan secara statis di dalamnya.
```
$ ghc -O2 --make -static -optc-static -optl-static -optl-pthread Example.hs
$ file Example
Example: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), statically linked, for GNU/Linux 2.6.32, not stripped
$ ldd Example
        not a dynamic executable
```
Selain itu, ukuran file biner yang dihasilkan dapat dikurangi dengan menghilangkan simbol-simbol yang tidak diperlukan.  
`$ strip Example`  

upx juga dapat digunakan untuk mengompres ukuran file yang dapat dieksekusi lebih jauh lagi.  

__Tipe Tanpa Kotak__  
Tipe numerik umum di Haskell dapat dianggap sebagai tipe data aljabar biasa dengan argumen konstruktor khusus untuk nilai-nilai yang tidak dikemas (unboxed) yang mendasarinya. Biasanya tipe yang tidak dikemas dan proses unboxing eksplisit tidak digunakan dalam kode biasa, melainkan sudah terintegrasi ke dalam kompiler.
```
data Int = I# Int#

data Integer
  = S# Int#              -- Small integers
  | J# Int# ByteArray#   -- Large GMP integers

data Float = F# Float#
```
| Sintaksis | Tipe Primitif |
| :--- | :--- |
| `3#` | `GHC.Prim.Int#` |
| `3##` | `GHC.Prim.Word#` |
| `3.14#` | `GHC.Prim.Float#` |
| `3.14##` | `GHC.Prim.Double#` |
| `'c'#` | `GHC.Prim.Char#` |
| `"Haskell"##` | `GHC.Prim.Addr#` |  

Tipe yang tidak dikemas memiliki jenis #dan tidak akan pernah menyatukan variabel tipe dengan jenis *. Secara intuitif, tipe dengan jenis *menunjukkan tipe dengan representasi runtime yang seragam yang dapat digunakan secara polimorfik.  
- Diangkat - Dapat berisi istilah bawah, yang diwakili oleh penunjuk. ( Int, Any, (,))
- Tidak menyala - Tidak dapat memuat istilah terbawah, yang diwakili oleh nilai pada tumpukan. ( Int#, (#, #))
```
{-# LANGUAGE BangPatterns #-}
{-# LANGUAGE MagicHash #-}
{-# LANGUAGE UnboxedTuples #-}

import GHC.Exts
import GHC.Prim

ex1 :: Bool
ex1 = isTrue# (gtChar# a# b#)
  where
    !(C# a#) = 'a'
    !(C# b#) = 'b'

ex2 :: Int
ex2 = I# (a# +# b#)
  where
    !(I# a#) = 1
    !(I# b#) = 2

ex3 :: Int
ex3 = (I# (1# +# 2# *# 3# +# 4#))

ex4 :: (Int, Int)
ex4 = (I# (dataToTag# False), I# (dataToTag# True))
```
Fungsi untuk aritmatika bilangan bulat yang digunakan dalam Numtypeclass Inthanyalah pencocokan pola pada tipe ini untuk mengungkapkan nilai yang belum dikemas, melakukan aritmatika bawaan, dan kemudian melakukan pengemasan kembali Int.
```
plusInt :: Int -> Int -> Int
(I# x) `plusInt` (I# y) = I# (x +# y)
```
Di manakah (+#)fungsi tingkat rendah yang terintegrasi dalam GHC yang memetakan ke instruksi penjumlahan bilangan bulat intrinsik untuk CPU?
```
plusInt :: Int -> Int -> Int
plusInt a b = case a of {
    (I# a_) -> case b of {
      (I# b_) -> I# (+# a_ b_);
    };
};
```
Nilai runtime di Haskell secara default direpresentasikan secara seragam oleh sebuah StgClosure*struct yang dikemas (boxed struct) yang berisi beberapa nilai muatan (payload values), yang dapat berupa pointer ke nilai yang dikemas lainnya atau ke nilai literal yang tidak dikemas (unboxed literal values) yang sesuai dengan ukuran kata sistem dan disimpan langsung di dalam closure di memori. Tata letak kemasan dijelaskan oleh sebuah bitmap di header untuk closure yang menjelaskan nilai mana dalam muatan yang berupa pointer atau bukan pointer.  

Primop unpackClosure#dapat digunakan untuk mengekstrak informasi ini saat runtime dengan membaca bitmap pada closure.
```
{-# LANGUAGE MagicHash #-}
{-# LANGUAGE UnboxedTuples #-}

--{-# OPTIONS_GHC -O1 #-}

module Main where

import Foreign
import GHC.Base
import GHC.Exts

data Size
  = Size
      { ptrs :: Int,
        nptrs :: Int,
        size :: Int
      }
  deriving (Show)

unsafeSizeof :: a -> Size
unsafeSizeof a =
  case unpackClosure# a of
    (# x, ptrs, nptrs #) ->
      let header = sizeOf (undefined :: Int)
          ptr_c = I# (sizeofArray# ptrs)
          nptr_c = I# (sizeofByteArray# nptrs) `div` sizeOf (undefined :: Word)
          payload = I# (sizeofArray# ptrs +# sizeofByteArray# nptrs)
          size = header + payload
       in Size ptr_c nptr_c size

data A = A {-# UNPACK #-} !Int

data B = B Int

main :: IO ()
main = do
  print (unsafeSizeof (A 42))
  print (unsafeSizeof (B 42))
```
Sebagai contoh, tipe data dengan UNPACK pragma tersebut berisi 1 nilai non-pointer dan 0 nilai pointer.
```
data A = A {-# UNPACK #-} !Int
Size {ptrs = 0, nptrs = 1, size = 16}
```
Sedangkan tipe data packed default berisi 1 pointer dan 0 non-pointer.
```
data B = B Int
Size {ptrs = 1, nptrs = 0, size = 9}
```
Representasi penutupan untuk konstruktor data juga "ditandai" pada saat runtime dengan tag dari konstruktor spesifik tersebut. Namun, ini bukan tag tipe runtime karena tidak ada cara untuk memulihkan tipe dari tag tersebut karena semua konstruktor hanya menggunakan urutan (0, 1, 2, …). Tag tersebut digunakan untuk membedakan kasus dalam pencocokan pola. Fungsi bawaan dataToTag#dapat digunakan untuk mengambil tag untuk tipe data sembarang. Ini digunakan dalam beberapa kasus saat mendesugarisasi pencocokan pola.  
`dataToTag# :: a -> Int#`  

Misalnya:
```
-- data Bool = False | True
-- False ~ 0
-- True  ~ 1

a :: (Int, Int)
a = (I# (dataToTag# False), I# (dataToTag# True))
-- (0, 1)

-- data Ordering = LT | EQ | GT
-- LT ~ 0
-- EQ ~ 1
-- GT ~ 2

b :: (Int, Int, Int)
b = (I# (dataToTag# LT), I# (dataToTag# EQ), I# (dataToTag# GT))
-- (0, 1, 2)

-- data Either a b = Left a | Right b
-- Left ~ 0
-- Right ~ 1

c :: (Int, Int)
c = (I# (dataToTag# (Left 0)), I# (dataToTag# (Right 1)))
-- (0, 1)
```
Literal string yang disertakan dalam kode sumber juga diterjemahkan ke dalam beberapa operasi primop. Addr#Tipe dalam Haskell mewakili buffer statis yang berdekatan yang telah dialokasikan sebelumnya di heap Haskell yang dapat menampung sebuah char*urutan. Operasi ini unpackCString#dapat memindai buffer ini dan menggabungkannya menjadi daftar Char dari dalam Haskell.  
`unpackCString# :: Addr# -> [Char]`  

Hal ini dilakukan pada fase desugarer frontend awal, di mana literal diterjemahkan menjadi Addr#inline alih-alih rangkaian karakter Cons yang panjang. Jadi, "Hello World" kita diterjemahkan menjadi Core berikut:
```
-- print "Hello World"
print (unpackCString# "Hello World"#)
```
Lihat:  
- Nilai-nilai yang Tidak Dikemas sebagai Warga Negara Kelas Satu

__IO/ST__  
Baik monad IO maupun ST memiliki status khusus dalam runtime GHC dan memiliki implementasi yang sangat mirip. Keduanya ST asama IO a-sama mengirimkan tuple yang tidak dikemas (unboxed tuple) dengan bentuk:  
`(# token, a #)`  
Token tersebut RealWorld#"sangat magis" dan sebenarnya tidak berkembang menjadi kode apa pun saat dikompilasi, tetapi hanya dilewatkan melalui setiap ikatan monad IO atau ST dan memiliki beberapa properti unik dan tidak dapat diduplikasi untuk memastikan tindakan IO berurutan benar-benar berurutan. unsafePerformIOdapat dianggap sebagai operasi unik yang membuang token dunia dan mengambilnya a, dan seperti namanya, biasanya tidak aman.  

Abstraksi PrimMonadatas kedua monad ini dengan keluarga data terkait untuk token dunia atau thread ST, dan dapat digunakan untuk menulis operasi yang generik atas ST dan IO. Ini digunakan secara luas di dalam paket vektor untuk memungkinkan algoritma vektor ditulis secara generik baik di dalam IO maupun ST.
```
{-# LANGUAGE MagicHash #-}
{-# LANGUAGE UnboxedTuples #-}

import GHC.IO ( IO(..) )
import GHC.Prim ( State#, RealWorld )
import GHC.Base ( realWorld# )

instance  Monad IO  where
    m >> k    = m >>= \ _ -> k
    return    = returnIO
    (>>=)     = bindIO
    fail s    = failIO s

returnIO :: a -> IO a
returnIO x = IO $ \ s -> (# s, x #)

bindIO :: IO a -> (a -> IO b) -> IO b
bindIO (IO m) k = IO $ \ s -> case m s of (# new_s, a #) -> unIO (k a) new_s

thenIO :: IO a -> IO b -> IO b
thenIO (IO m) k = IO $ \ s -> case m s of (# new_s, _ #) -> unIO k new_s

unIO :: IO a -> (State# RealWorld -> (# State# RealWorld, a #))
unIO (IO a) = a
```
```
{-# LANGUAGE MagicHash #-}
{-# LANGUAGE UnboxedTuples #-}
{-# LANGUAGE TypeFamilies #-}

import GHC.IO ( IO(..) )
import GHC.ST ( ST(..) )
import GHC.Prim ( State#, RealWorld )
import GHC.Base ( realWorld# )

class Monad m => PrimMonad m where
  type PrimState m
  primitive :: (State# (PrimState m) -> (# State# (PrimState m), a #)) -> m a
  internal :: m a -> State# (PrimState m) -> (# State# (PrimState m), a #)

instance PrimMonad IO where
  type PrimState IO = RealWorld
  primitive = IO
  internal (IO p) = p

instance PrimMonad (ST s) where
  type PrimState (ST s) = s
  primitive = ST
  internal (ST p) = p
```

__ghc-heap-view__  
Melalui beberapa trik runtime yang rumit, kita sebenarnya dapat memeriksa StgClosurestruktur pada saat runtime menggunakan berbagai trik C dan Cmm untuk menyelidiki bidang representasi struktur pada saat runtime. Pustaka ini ghc-heap-viewdapat digunakan untuk mengintrospeksi hal-hal tersebut, meskipun sebenarnya tidak ada gunanya dalam kode sehari-hari, namun sangat membantu ketika mempelajari internal GHC untuk dapat memeriksa detail implementasi runtime dan mendapatkan informasi mentah yang mendasari semua tipe Haskell.  
```
{-# LANGUAGE MagicHash #-}

import GHC.Exts
import GHC.HeapView

import System.Mem

main :: IO ()
main = do
  -- Constr
  clo <- getClosureData $! ([1,2,3] :: [Int])
  print clo

  -- Thunk
  let thunk = id (1+1)
  clo <- getClosureData thunk
  print clo

  -- evaluate to WHNF
  thunk `seq` return ()

  -- Indirection
  clo <- getClosureData thunk
  print clo

  -- force garbage collection
  performGC

  -- Value
  clo <- getClosureData thunk
  print clo
```
Konstruktor (dalam hal ini konstruktor cons bertipe list) direpresentasikan oleh sebuah CONSTRclosure yang menyimpan dua pointer ke head dan tail. Bilangan bulat dalam argumen head adalah referensi statis ke angka yang telah dialokasikan sebelumnya dan kita melihat satu referensi statis dalam SRT (tabel referensi statis).
```
ConsClosure {
  info = StgInfoTable {
    ptrs = 2,
    nptrs = 0,
    tipe = CONSTR_2_0,
    srtlen = 1
  },
  ptrArgs = [0x000000000074aba8/1,0x00007fca10504260/2],
  dataArgs = [],
  pkg = "ghc-prim",
  modl = "GHC.Types",
  name = ":"
}
```
Kita juga dapat mengamati evaluasi dan pembaruan thunk dalam proses ( id (1+1)). Thunk awal hanyalah tipe thunk dengan penunjuk ke kode untuk mengevaluasinya menjadi suatu nilai.
```
ThunkClosure {
  info = StgInfoTable {
    ptrs = 0,
    nptrs = 0,
    tipe = THUNK,
    srtlen = 9
  },
  ptrArgs = [],
  dataArgs = []
}
```
Ketika dipaksa, nilai tersebut kemudian dievaluasi dan diganti dengan penutupan Indirection yang menunjuk ke nilai yang dihitung.
```
BlackholeClosure {
  info = StgInfoTable {
    ptrs = 1,
    nptrs = 0,
    tipe = BLACKHOLE,
    srtlen = 0
  },
  indirectee = 0x00007fca10511e88/1
}
```
Ketika pengumpul sampah penyalin melewati pengarahan tidak langsung, ia kemudian mengganti pengarahan tidak langsung tersebut dengan referensi ke nilai terhitung sebenarnya indirecteesehingga akses di masa mendatang tidak perlu lagi mengikuti penunjuk melalui penunjuk pengarahan tidak langsung untuk mendapatkan hasilnya.
```
ConsClosure {
  info = StgInfoTable {
    ptrs = 0,
    nptrs = 1,
    tipe = CONSTR_0_1,
    srtlen = 0
  },
  ptrArgs = [],
  dataArgs = [2],
  pkg = "integer-gmp",
  modl = "GHC.Integer.Type",
  name = "S#"
}
```

__STG__  
Setelah dikompilasi menjadi Core, sebuah program diterjemahkan ke dalam bentuk perantara yang sangat mirip yang dikenal sebagai STG (Spineless Tagless G-Machine), sebuah model mesin abstrak yang membuat semua kemalasan (laziness) menjadi eksplisit. Istilah "spineless" menunjukkan bahwa aplikasi fungsi dalam bahasa tersebut tidak memiliki kerangka (spine) atau aplikasi fungsi digabungkan menjadi urutan argumen. Currying masih ada dalam semantik karena informasi aritas disimpan dan fungsi yang diterapkan sebagian akan dievaluasi secara berbeda daripada fungsi yang jenuh.
```
-- Spine
f x y z = App (App (App f x) y) z

-- Spineless
f x y z = App f [x, y, z]
```
Semua pernyataan `let` dalam STG mengikat sebuah nama ke bentuk lambda . Bentuk lambda tanpa argumen adalah thunk, sedangkan bentuk lambda dengan argumen menunjukkan bahwa sebuah closure akan dialokasikan yang menangkap variabel-variabel yang disebutkan secara eksplisit.  

Thunk itu sendiri bersifat reentrant ( \r) atau updatable ( \u) yang menunjukkan bahwa thunk tersebut memberikan nilai ke stack atau dialokasikan di heap setelah frame pembaruan dievaluasi. Semua entri thunk berikutnya akan memberikan nilai yang sudah dihitung tanpa perlu melakukan pekerjaan yang sama lagi.  

Bentuk lambda juga menunjukkan tabel referensi statis, yaitu kumpulan referensi ke nilai-nilai yang dialokasikan di heap statis yang dirujuk oleh isi fungsi.  
Sebagai contoh, dengan mengaktifkannya -ddump-stgkita dapat melihat perluasan fungsi compose berikut.
```
-- Frontend
compose f g = \x -> f (g x)
```
```
-- Core
compose :: forall t t1 t2. (t1 -> t) -> (t2 -> t1) -> t2 -> t
compose =
  \ (@ t) (@ t1) (@ t2) (f :: t1 -> t) (g :: t2 -> t1) (x :: t2) ->
    f (g x)
```
```
-- STG
compose :: forall t t1 t2. (t1 -> t) -> (t2 -> t1) -> t2 -> t =
    \r [f g x] let { sat :: t1 = \u [] g x; } in  f sat;
SRT(compose): []
```
Untuk contoh yang lebih canggih, mari kita telusuri kompilasi fungsi faktorial.
```
-- Frontend
fac :: Int -> Int -> Int
fac a 0 = a
fac a n = fac (n*a) (n-1)
```
```
-- Core
Rec {
fac :: Int -> Int -> Int
fac =
  \ (a :: Int) (ds :: Int) ->
    case ds of wild { I# ds1 ->
    case ds1 of _ {
      __DEFAULT ->
        fac (* @ Int $fNumInt wild a) (- @ Int $fNumInt wild (I# 1));
      0 -> a
    }
    }
end Rec }
```
```
-- STG
fac :: Int -> Int -> Int =
    \r srt:(0,*bitmap*) [a ds]
        case ds of wild {
          I# ds1 ->
              case ds1 of _ {
                __DEFAULT ->
                    let {
                      sat :: Int =
                          \u srt:(1,*bitmap*) []
                              let { sat :: Int = NO_CCS I#! [1]; } in  - $fNumInt wild sat; } in
                    let { sat :: Int = \u srt:(1,*bitmap*) [] * $fNumInt wild a;
                    } in  fac sat sat;
                0 -> a;
              };
        };
SRT(fac): [fac, $fNumInt]
```
Perhatikan bahwa fungsi faktorial mengalokasikan dua thunk (cari \u) di dalam loop yang diperbarui saat dihitung. Fungsi ini juga menyertakan referensi statis ke dirinya sendiri (untuk rekursi) dan kamus untuk instance Numtypeclass di atas tipe Int.  

Sistem tipe pada sistem STG terdiri dari tipe-tipe berikut. Ukuran tipe-tipe ini bergantung pada ukuran pointer void*pada arsitektur.  
- `StgWord` — Tipe bilangan bulat sistem tak bertanda dengan ukuran kata.
- `StgPtr` — Tipe pointer dasar.
- `StgBool` — Bendera bit integer Boolean.
- `StgInt` — `Int#`.
- `StgChar` — `Char#`.
- `StgFloat` — `Float#`.
- `StgDouble` — `Double#`.
- `StgAddr` — `Addr#` (`void *` pointer).
- `StgStablePtr` — `StablePtr#`.
- `StgOffset` — Offset byte di dalam sebuah closure.
- `StgFunPtr` — Pointer ke fungsi C.
- `StgVolatilePtr` — Pointer ke kata volatil.

__Pekerja/Pembungkus__  
Dengan -O2mengaktifkan GHC, fungsi ini akan melakukan optimasi khusus yang dikenal sebagai transformasi Worker-Wrapper, yang akan membagi logika fungsi faktorial menjadi dua definisi. Worker akan beroperasi pada bilangan bulat mesin yang dialokasikan tanpa dikemas (unboxed) di stack, yang dikompilasi menjadi loop dalam yang ketat, sementara wrapper memanggil worker dan mengumpulkan hasil akhir loop serta mengemasnya kembali ke dalam nilai heap yang dikemas (boxed). Ini seringkali jauh lebih cepat daripada implementasi naif yang perlu mengemas dan membongkar bilangan bulat yang dikemas pada setiap iterasi.  
```
-- Worker
$wfac :: Int# -> Int# -> Int# =
    \r [ww ww1]
        case ww1 of ds {
          __DEFAULT ->
              case -# [ds 1] of sat {
                __DEFAULT ->
                    case *# [ds ww] of sat { __DEFAULT -> $wfac sat sat; };
              };
          0 -> ww;
        };
SRT($wfac): []

-- Wrapper
fac :: Int -> Int -> Int =
    \r [w w1]
        case w of _ {
          I# ww ->
              case w1 of _ {
                I# ww1 -> case $wfac ww ww1 of ww2 { __DEFAULT -> I# [ww2]; };
              };
        };
SRT(fac): []
```
Lihat:  
- Menulis Haskell Secepat C

__Pengkodean Z__  
Z-encoding adalah konvensi Haskell untuk menghasilkan nama yang dapat direpresentasikan dengan aman dalam bahasa target kompiler. Sederhananya, z-encoding mengubah nama banyak karakter simbolik menjadi urutan khusus karakter z.
| String | String yang dienkode Z |
| :--- | :--- |
| `foo` | `foo` |
| `z` | `zz` |
| `Z` | `ZZ` |
| `()` | `Z0T` |
| `(,)` | `Z2T` |
| `(,,)` | `Z3T` |
| `_` | `zu` |
| `(` | `ZL` |
| `)` | `ZR` |
| `:` | `ZC` |
| `#` | `zh` |
| `.` | `zi` |
| `(#,#)` | `Z2H` |
| `(->)` | `ZLzmzgZR` |  

Dengan cara ini, kita tidak perlu menghasilkan nama unik yang tidak dapat diidentifikasi untuk nama yang kaya karakter dan dapat dengan mudah menerjemahkannya menjadi sesuatu yang unik namun dapat diidentifikasi.  

Jadi, berikut beberapa contoh nama dari kode yang dihasilkan GHC:
| String yang dienkode Z | String yang Didekode |
| :--- | :--- |
| `ZCMain_main_closure` | `:Main_main_closure` |
| `base_GHCziBase_map_closure` | `base_GHC.Base_map_closure` |
| `base_GHCziInt_I32zh_con_info` | `base_GHC.Int_I32#_con_info` |
| `ghczmprim_GHCziTuple_Z3T_con_info` | `ghc-prim_GHC.Tuple_(,,)_con_info` |
| `ghczmprim_GHCziTypes_ZC_con_info` | `ghc-prim_GHC.Types_:_con_info` |  

__Cmm__  
Cmm adalah representasi perantara internal kompleks GHC yang memetakan langsung ke kode yang dihasilkan untuk target kompiler. Kode Cmm yang dihasilkan dari Haskell dikonversi CPS, semua fungsi tidak pernah mengembalikan nilai, mereka hanya memanggil frame berikutnya dalam tumpukan kelanjutan. Semua evaluasi fungsi berlangsung dengan melompat secara tidak langsung ke objek kode dengan argumennya yang ditempatkan pada tumpukan oleh pemanggil.  

Ini sangat berbeda dengan model evaluasi C, di mana nilai ditempatkan di tumpukan dan sebuah fungsi memberikan nilai ke tumpukan setelah mengembalikan nilai.  
Ada beberapa akhiran umum yang akan Anda lihat digunakan di semua closure dan nama fungsi:
| Simbol | Artinya |
| :--- | :--- |
| `0` | Tidak ada argumen |
| `p` | Penunjuk Pengumpulan Sampah |
| `n` | Ukuran kata non-penunjuk |
| `l` | 64-bit non-pointer (`long`) |
| `v` | Kosong |
| `f` | Mengambang |
| `d` | Ganda |
| `v16` | Vektor 16 byte |
| `v32` | Vektor 32 byte |
| `v64` | Vektor 64 byte |  

Register CMM  
Terdapat 10 register yang dijelaskan dalam model mesin. Sp adalah penunjuk ke bagian atas tumpukan, SpLim adalah penunjuk ke elemen terakhir dalam tumpukan. Hp adalah penunjuk heap, digunakan untuk alokasi dan pengumpulan sampah dengan HpLim sebagai batas heap saat ini.  

Register R1 selalu menyimpan penutupan aktif, dan register selanjutnya adalah argumen yang diteruskan dalam register. Fungsi dengan lebih dari 10 nilai akan meluap ke memori.  
- `Sp`
- `SpLim`
- `Hp`
- `HpLim`
- `HpAlloc`
- `R1`
- `R2`
- `R3`
- `R4`
- `R5`
- `R6`
- `R7`
- `R8`
- `R9`
- `R10`

Contoh  
Untuk memahami CMM, ada baiknya melihat kode yang dihasilkan oleh Haskell yang setara dan secara perlahan memahami kesetaraan dan pemetaan translasi mekanis satu sama lain.  
Secara umum, setiap definisi CMM terdiri dari dua bagian, yaitu tabel info dan kode entri . Tabel info memetakan langsung StgInfoTableke struct dan berisi berbagai field yang terkait dengan tipe closure, payload-nya, dan referensi. Objek kode adalah blok dasar kode yang dihasilkan yang sesuai dengan logika fungsi/konstruktor Haskell.  

Sebagai contoh paling sederhana, pertimbangkan konstruktor statis konstan. Sederhananya, sebuah fungsi yang menghasilkan nilai Unit. Dalam hal ini, fungsinya hanyalah sebuah konstruktor tanpa muatan (payload), dan dialokasikan secara statis.  
Mari kita pertimbangkan beberapa contoh untuk mengembangkan intuisi tentang tata letak CMM untuk program Haskell sederhana.  
Haskell:  
`unit = ()`  

Cmm:
```
[section "data" {
     unit_closure:
         const ()_static_info;
 }]
```
Pertimbangkan konstruktor statis dengan sebuah argumen.  
Haskell:
```
con :: Maybe ()
con = Just ()
```
Cmm:
```
[section "data" {
     con_closure:
         const Just_static_info;
         const ()_closure+1;
         const 1;
 }]
```
Pertimbangkan sebuah konstanta literal. Ini adalah nilai statis.  
Haskell:
```
lit :: Int
lit = 1
```
Cmm:
```
[section "data" {
     lit_closure:
         const I#_static_info;
         const 1;
 }]
```
Perhatikan fungsi identitas.  
Haskell:  
`id x = x`  

Cmm:
```
[section "data" {
     id_closure:
         const id_info;
 },
 id_info()
         { label: id_info
           rep:HeapRep static { Fun {arity: 1 fun_type: ArgSpec 5} }
         }
     ch1:
         R1 = R2;
         jump stg_ap_0_fast; // [R1]
 }]
```
Perhatikan fungsi konstan.  
Haskell:  
`constant x y = x`  

Cmm:
```
[section "data" {
     constant_closure:
         const constant_info;
 },
 constant_info()
         { label: constant_info
           rep:HeapRep static { Fun {arity: 2 fun_type: ArgSpec 12} }
         }
     cgT:
         R1 = R2;
         jump stg_ap_0_fast; // [R1]
 }]
```
Pertimbangkan sebuah fungsi di mana penerapan suatu fungsi (dengan aritas yang tidak diketahui) terjadi.  
Haskell:  
`compose f g x = f (g x)`  

Cmm:
```
[section "data" {
     compose_closure:
         const compose_info;
 },
 compose_info()
         { label: compose_info
           rep:HeapRep static { Fun {arity: 3 fun_type: ArgSpec 20} }
         }
     ch9:
         Hp = Hp + 32;
         if (Hp > HpLim) goto chd;
         I64[Hp - 24] = stg_ap_2_upd_info;
         I64[Hp - 8] = R3;
         I64[Hp + 0] = R4;
         R1 = R2;
         R2 = Hp - 24;
         jump stg_ap_p_fast; // [R1, R2]
     che:
         R1 = compose_closure;
         jump stg_gc_fun; // [R1, R4, R3, R2]
     chd:
         HpAlloc = 32;
         goto che;
 }]
```
Perhatikan sebuah fungsi yang bercabang menggunakan pencocokan pola:   
Haskell:  
```
match :: Either a a -> a
match x = case x of
  Left a -> a
  Right b -> b
```
Cmm:
```
[section "data" {
     match_closure:
         const match_info;
 },
 sio_ret()
         { label: sio_info
           rep:StackRep []
         }
     ciL:
         _ciM::I64 = R1 & 7;
         if (_ciM::I64 >= 2) goto ciN;
         R1 = I64[R1 + 7];
         Sp = Sp + 8;
         jump stg_ap_0_fast; // [R1]
     ciN:
         R1 = I64[R1 + 6];
         Sp = Sp + 8;
         jump stg_ap_0_fast; // [R1]
 },
 match_info()
         { label: match_info
           rep:HeapRep static { Fun {arity: 1 fun_type: ArgSpec 5} }
         }
     ciP:
         if (Sp - 8 < SpLim) goto ciR;
         R1 = R2;
         I64[Sp - 8] = sio_info;
         Sp = Sp - 8;
         if (R1 & 7 != 0) goto ciU;
         jump I64[R1]; // [R1]
     ciR:
         R1 = match_closure;
         jump stg_gc_fun; // [R1, R2]
     ciU: jump sio_info; // [R1]
 }]
```
__Makro__  
Cmm sendiri menggunakan banyak makro untuk mewakili berbagai konstruksi, yang sebagian besar didefinisikan dalam file header C eksternal. Berikut referensi singkat untuk tipe-tipe umum:
| Cmm | Deskripsi |
| :--- | :--- |
| `C_` | Karakter |
| `D_` | Ganda |
| `F_` | Mengambang |
| `W_` | Kata |
| `P_` | Pointer yang dikumpulkan sampahnya |
| `I_` | `int` |
| `L_` | Panjang |
| `FN_` | Penunjuk fungsi (tanpa argumen) |
| `EF_` | Penunjuk fungsi eksternal |
| `I8` | Bilangan bulat 8-bit |
| `I16` | Bilangan bulat 16-bit |
| `I32` | Bilangan bulat 32-bit |
| `I64` | Bilangan bulat 64-bit |  

Di dalam logika CMM terdapat beberapa fungsi yang umum dipanggil:  
- Sp_adj- Menyesuaikan penunjuk tumpukan.
- GET_ENTRY-
- ENTER-
- jump-
```
stg_init_finish
{
  jump StgReturn;
}

stg_init
{
  W_ next;
  Sp = W_[BaseReg + OFFSET_StgRegTable_rSp];
  next = W_[Sp];
  Sp_adj(1);
  jump next;
}
#define SIZEOF_W  8 /* or 4 depending on platform */
#define WDS(n) ((n)*SIZEOF_W)
#define Sp(n)  W_[Sp + WDS(n)]
#define Hp(n)  W_[Hp + WDS(n)]
#define Sp_adj(n) Sp = Sp + WDS(n)
#define Hp_adj(n) Hp = Hp + WDS(n)
```
Banyak penutupan yang telah ditentukan sebelumnya ( stg_ap_p_fast, dll.) itu sendiri dihasilkan secara mekanis dan kurang lebih memiliki bentuk yang sama (pernyataan switch besar pada tipe penutupan, frame pembaruan, penyesuaian tumpukan). Di dalam GHC terdapat file bernama GenApply.hsyang menghasilkan sebagian besar fungsi ini. Misalnya, output untuk stg_ap_p_fast.
```
stg_ap_p_fast
{   W_ info;
    W_ arity;
    if (GETTAG(R1)==1) {
        Sp_adj(0);
        jump %GET_ENTRY(R1-1) [R1,R2];
    }
    if (Sp - WDS(2) < SpLim) {
        Sp_adj(-2);
        W_[Sp+WDS(1)] = R2;
        Sp(0) = stg_ap_p_info;
        jump __stg_gc_enter_1 [R1];
    }
    R1 = UNTAG(R1);
    info = %GET_STD_INFO(R1);
    switch [INVALID_OBJECT .. N_CLOSURE_TYPES] (TO_W_(%INFO_TYPE(info))) {
        case FUN,
             FUN_1_0,
             FUN_0_1,
             FUN_2_0,
             FUN_1_1,
             FUN_0_2,
             FUN_STATIC: {
            arity = TO_W_(StgFunInfoExtra_arity(%GET_FUN_INFO(R1)));
            ASSERT(arity > 0);
            if (arity == 1) {
                Sp_adj(0);
                R1 = R1 + 1;
                jump %GET_ENTRY(UNTAG(R1)) [R1,R2];
            } else {
                Sp_adj(-2);
                W_[Sp+WDS(1)] = R2;
                if (arity < 8) {
                  R1 = R1 + arity;
                }
                BUILD_PAP(1,1,stg_ap_p_info,FUN);
            }
        }
        default: {
            Sp_adj(-2);
            W_[Sp+WDS(1)] = R2;
            jump RET_LBL(stg_ap_p) [];
        }
    }
}
```

__CMM Sebaris__  
Cmm yang ditulis tangan dapat dimasukkan ke dalam modul secara manual dengan terlebih dahulu mengkompilasinya melalui GHC menjadi sebuah objek dan kemudian menggunakan pemanggilan FFI khusus.
```
#include "Cmm.h"

factorial {
  entry:
      W_ n  ;
      W_ acc;
      n = R1 ;
      acc = n ;
      n = n - 1 ;
    
  for:
      if (n <= 0 ) {
          return(acc);
      } else {
          acc = acc * n  ;
          n = n - 1 ;
          goto for ;
      }
      return(0);
}
```
```
-- ghc -c factorial.cmm -o factorial.o
-- ghc factorial.o Example.hs -o Example

{-# LANGUAGE MagicHash #-}
{-# LANGUAGE UnliftedFFITypes #-}
{-# LANGUAGE GHCForeignImportPrim #-}
{-# LANGUAGE ForeignFunctionInterface #-}

module Main where

import GHC.Prim
import GHC.Word

foreign import prim "factorial" factorial_cmm  :: Word# -> Word#

factorial :: Word64 -> Word64
factorial (W64# n) =  W64# (factorial_cmm n)

main :: IO ()
main = print (factorial 5)
```

__Optimasi__  
GHC menggunakan serangkaian optimasi perakitan untuk menghasilkan kode yang lebih optimal.  

Tabel di Samping Kode  
GHC akan menempatkan tabel informasi untuk penutupan tingkat atas tepat di sebelah kode entri untuk objek dalam memori sehingga bidang dari tabel informasi dapat diakses dengan aritmatika pointer pada pointer fungsi ke kode itu sendiri. Tidak melakukan optimasi ini akan melibatkan penelusuran satu pointer lagi untuk sampai ke tabel informasi. Mengingat seberapa sering tabel informasi diakses, menggunakan optimasi tabel-di-sebelah-kode menghasilkan peningkatan kecepatan yang dapat diatasi.  

Penandaan Pointer  
Tergantung pada jenis closure yang terlibat, GHC akan menggunakan beberapa bit terakhir dalam pointer ke closure untuk menyimpan informasi yang dapat dibaca dari bit pointer itu sendiri sebelum melompat ke atau mengakses tabel info. Untuk thunk, ini bisa berupa informasi seperti apakah dievaluasi ke WHNF atau tidak, untuk konstruktor, ini berisi tag konstruktor (jika sesuai) untuk menghindari pencarian tabel info.  

Tergantung pada arsitekturnya, bit tag adalah 2 atau 3 bit terakhir dari sebuah pointer.
```
// 32 bit arch
TAG_BITS = 2

// 64-bit arch
TAG_BITS = 3
```
Hal ini paling sering terjadi di CMM melalui definisi makro berikut:
```
#define TAG_MASK ((1 << TAG_BITS) - 1)
#define UNTAG(p) (p & ~TAG_MASK)
#define GETTAG(p) (p & TAG_MASK)
```
Jadi, misalnya, di banyak fungsi yang telah dikompilasi sebelumnya, akan ada pengujian untuk mengetahui apakah penutupan aktif R1telah dievaluasi.
```
if (GETTAG(R1)==1) {
    Sp_adj(0);
    jump %GET_ENTRY(R1-1) [R1,R2];
}
```

__File Antarmuka__  
Selama kompilasi, GHC akan menghasilkan file antarmuka untuk setiap modul yang merupakan pengkodean biner dari simbol-simbol spesifik (fungsi, kelas tipe, dll.) yang diekspor oleh modul tersebut serta dependensi paket apa pun yang bergantung padanya. Ini pada dasarnya adalah bentuk serialisasi dari struktur ModGuts yang digunakan secara internal dalam kompiler. Struktur internal file ini dapat ditampilkan menggunakan flag --show-iface. Struktur pastinya berubah antar versi GHC.
```
$ ghc --show-iface let.hi
Magic: Wanted 33214052,
       got    33214052
Version: Wanted [7, 0, 8, 4],
         got    [7, 0, 8, 4]
Way: Wanted [],
     got    []
interface main:Main 7084
  interface hash: 1991c3e0edf3e849aeb53783fb616df2
  ABI hash: 0b7173fb01d2226a2e61df72371034ee
  export-list hash: 0f26147773230f50ea3b06fe20c9c66c
  orphan hash: 693e9af84d3dfcc71e640e005bdc5e2e
  flag hash: 9b3dfba8e3209c5b5c132a214b6b9bd3
  used TH splices: False
  where
exports:
  Main.main
module dependencies:
package dependencies: base* ghc-prim integer-gmp
orphans: base:GHC.Base base:GHC.Float base:GHC.Real
family instance modules: base:Data.Either base:Data.Monoid
                         base:Data.Type.Equality base:GHC.Generics
import  -/  base:GHC.Num 5e7786970581cacc802bf850d458a30b
import  -/  base:Prelude 74043f272d60acec1777d3461cfe5ef4
import  -/  base:System.IO cadd0efb01c47ddd8f52d750739fdbdf
import  -/  ghc-prim:GHC.Types dcba736fa3dfba12d307ab18354845d2
4cfa03293a8356d627c0c5fec26936e2
  main :: GHC.Types.IO ()
vectorised variables:
vectorised tycons:
vectorised reused tycons:
parallel variables:
parallel tycons:
trusted: safe-inferred
require own pkg trusted: False
```

__Sistem Runtime__  
Sistem runtime GHC merupakan bagian yang sangat besar dari kompiler. Kode tersebut terdiri dari sekitar 70.000 baris C dan Cmm. Sangat sulit untuk menjelaskan sebagian besar hal yang terjadi di dalam runtime secara ringkas. Lebih dari tiga dekade kerja telah dicurahkan untuk membuat sistem ini dan sistem ini cukup canggih. Sebagai gantinya, mari kita lihat struktur dasar dan beberapa modul intinya.  

Sumber informasi utama dan terpercaya untuk semua detail internal GHC adalah Komentar Wiki GHC yang ditulis oleh para pengelola kompiler:  

https://gitlab.haskell.org/ghc/ghc/wikis/commentary  

Di dalam pohon kode sumber GHC, sistem runtime mencakup beberapa modul. Sebagian besar logika runtime disimpan di folder includes, utilsdan rts.  
```
ghc-8.8.2
├── compiler
│   └── prelude
│       └── primops.txt.pp # Definitions of primops
├── compiler
├── includes
│   ├── rts                # Public interface for RTS
│   └── stg                # Definitions for STG langauge
├── utils
│   ├── genapply           # Generates Cmm closure application boilerplate
│   ├── genprimopcode      # Generates Primop builtin operations for GHC
│   └── deriveConstants    # Machine specific information about register and sizes
└── rts
    ├── hooks
    ├── linker
    ├── posix
    ├── sm
    └── win32
```
Antarmuka runtime tingkat atas diekspos melalui enam file header utama yang terdapat di dalam /includes folder tersebut.
```
includes
├── Cmm.h             # Defines Cmm types and macros
├── HsFFI.h           # Defines mapping between STG types and Haskell types, and FFI functions
├── MachDeps.h        # Defines types of of machine integer types and sizes
├── Rts.h             # Declares everything that the GHC RTS exposes externally
├── RtsAPI.h          # API for invoking Haskell functions via the RTS
└── STG.h             # Toplevel import for all STG types, control flow operations and memory layout
```
Folder ini stgberisi banyak makro yang digunakan dalam evaluasi STG serta tata letak memori dan pemetaan dari STG ke tipe mesin.
```
include/stg
├── DLL.h                 # Support for Windows DLLs
├── HaskellMachRegs.h     # Registers used in STG code
├── MachRegs.h            # Registers used in STG code
├── MiscClosures.h        # Type definitions for layout of STG closures
├── Prim.h                # Declarations of primops
├── Regs.h                # Registers for STG virtual machine
├── RtsMachRegs.h         # Registers for STG virtual machine
├── SMP.h                 # Declarations for multicore memory operations
├── Ticky.h               # Profiling tools
└── Types.h               # C Declarations of types used in STG
```
Folder ini storageberisi definisi format yang menentukan tata letak memori dari closure, InfoTable, spark, dll. sebagaimana direpresentasikan pada heap.
```
include/rts/storage
├── Block.h               # Block structure for the storage manager
├── ClosureMacros.h       # Macros for manipulating info tables of closures
├── Closures.h            # Type definitions for closures
├── ClosureTypes.h        # Definitions for closure metadata (arity, etc)
├── FunTypes.h            # Definitions of function argument types
├── GC.h                  # Type definitions for GC blocks, nursery, generations
├── Heap.h                # Introsepction for GHC heap
├── InfoTables.h          # Type definitinos for function info tables
├── MBlock.h              # Introspection for determining if points are on the GHC heap
└── TSO.h                 # Thread state objects
```
Di dalam utilsfolder pohon sumber GHC terdapat beberapa utilitas yang menghasilkan modul Cmm yang digunakan untuk mengkompilasi GHC. Ini adalah modul boilerplate yang mendefinisikan makro Cmm dalam hal tipe data Haskell yang didefinisikan dalam definisi Stgdi kompiler.  
- genprimop - Menghasilkan definisi primop bawaan.
- genapply - Menghasilkan logika masuk untuk memanipulasi tumpukan saat memasuki fungsi dengan berbagai aritas.
- deriveConstants - Menghasilkan file header yang berisi nilai konstanta (ukuran pointer, ukuran word, dll.) dari platform target.

Untuk genprimop, primops dihasilkan dari bahasa khusus domain yang ditentukan di primops.txt.ppmana mendefinisikan primops, aritas, sifat komutatif dan asosiatifnya, serta tipe mesin yang dioperasikannya. Contoh untuk penjumlahan bilangan bulat untuk ( +#) terlihat seperti:
```
primtype Int#

primop   IntAddOp    "+#"    Dyadic
   Int# -> Int# -> Int#
   with commutable = True
        fixity = infixl 6

primop   IntSubOp    "-#"    Dyadic   Int# -> Int# -> Int#
   with fixity = infixl 6
```
Untuk genapply ini menghasilkan semua definisi Cmm Apply.cmmuntuk memanipulasi tumpukan saat mengevaluasi penutupan. Misalnya, fungsi dengan aritas 2 ( ap) diterapkan pada 2 argumen pointer ( pp), kita akan melompat ke stg_ap_stk_ppdefinisi.
```
stg_ap_stk_pp
{   R3 = W_[Sp+WDS(1)];
    R2 = W_[Sp+WDS(0)];
    Sp_adj(2);
    jump %GET_ENTRY(UNTAG(R1)) [R1,R2,R3];
}
```
Konvensi untuk huruf tunggal ini dijelaskan oleh tipe data berikut Main.hsdalam genapply:
```
data ArgRep
  = N   -- non-ptr
  | P   -- ptr
  | V   -- void
  | F   -- float
  | D   -- double
  | L   -- long (64-bit)
  | V16 -- 16-byte (128-bit) vectors
  | V32 -- 32-byte (256-bit) vectors
  | V64 -- 64-byte (512-bit) vectors
```
Folder itu include/rtssendiri berisi semua file header publik untuk semua aspek runtime. Sebagian besar di antaranya disertakan dalam Rts.himpor tingkat atas.
```
include/rts
├── Adjustor.h            # Dynamically allocated code for Haskell closures to be viewed as C function pointers.
├── BlockSignals.h        # RTS signal handling
├── Bytecodes.h           # Bytecode definitions for GHCi
├── Config.h              # Runtime system settings (debug, profiling)
├── Constants.h           # Global constants
├── EventLogFormat.h      # Event log for profiling
├── EventLogWriter.h      # Event log for profiling
├── FileLock.h            # Filesystem file locking
├── Flags.h               # +RTS flag settings
├── GetTime.h             # System clock timers
├── Globals.h             # Data.Typeale and GHC.Conc storage utilities
├── Hpc.h                 # Haskell program coverage hooks
├── IOManager.h           # IO event loop
├── Libdw.h               # DWARF debugging
├── LibdwPool.h           # DWARF debugging
├── Linker.h              # Object linker
├── Main.h                # Defines hs_main entry point invoked by Main.main
├── Messages.h            # Runtime error logging
├── OSThreads.h           # Abstraction over operating system thread libraries
├── Parallel.h            # Defines newSpark primitive
├── PrimFloat.h           # Primitive floating point operations
├── Profiling.h           # Cost center profiling
├── Signals.h             # RTS signal handling
├── SpinLock.h            # Abstraction over system spin locks
├── StableName.h          # Interface for GHC.StableName objects
├── StablePtr.h           # Interface for GHC.Stable pointers which arent collected by GC
├── StaticPtrTable.h      # Declarations for Static Pointer Table
├── Threads.h             # Interface for thread scheduler
├── Ticky.h               # Profiling counter types
├── Time.h                # Time resolution and datatype settings for the runtime
├── Timer.h               # Timer for profiling
├── TTY.h                 # POSIX tty interface
├── Types.h               # RTS types, defines StgClosure StgInfoTable and StgTSO
└── Utils.h               # Misc utilities
```
Folder sistem runtime itu sendiri berisi beberapa modul yang ditulis dalam Cmm.
```
rts
├── Apply.cmm              # Application of closures
├── Compact.cmm            # Compact regions
├── Exception.cmm          # Async exception primitives
├── HeapStackCheck.cmm     # Heap and Stack failure checks
├── PrimOps.cmm            # Array, MVar, TVar, STM primitives
├── StgMiscClosures.cmm    # Entry code for closure types
├── StgStartup.cmm         # Code for starting, stopping and restarting threads
├── StgStdThunks.cmm       # Introspection and field selection of thunks
└── Updates.cmm            # Code up to update thunks, BlackHole handling.
```
Pustaka inti untuk pengumpul sampah yang digunakan dalam runtime disimpan di smsubfolder rtsdan berisi beberapa implementasi pengumpul sampah yang dapat digunakan untuk mengkompilasi program Haskell.
```
rts/sm
├── BlockAlloc.c           # GC block allocator
├── CNF.c                  # Compact normal forms, non-GCd structures
├── Compact.c              # Compacting garbage collector
├── Evac.c                 # Generational garbage collector:
├── GC.c                   # Generational garbage collector
├── MBlock.c               # Architecture-dependent functions for allocations
├── NonMoving.c            # Low-latency garbage collector
├── NonMovingMark.c        # Low-latency garbage collector mark algorithm
├── Sanity.c               # Sanity checking for heap and stack
├── Scav.c                 # Scavenger functions for generational GC
├── Storage.c              # GC storage manager
└── Sweep.c                # Mark and sweep algorithm for block allocator
```
Kode sumber untuk keseluruhan runtime rtsberisi sekitar 50 modul. Unit-unit logika inti dijelaskan secara singkat di bawah ini.
```
rts
├── Arena.c                     # Arena datatypes for garbage collector
├── ClosureFlags.c              # Definitions for types of closures
├── Disassembler.c              # Bytecode interpreter for GHCi
├── Globals.c                   # Runtime system global variables
├── Hash.c                      # GHCs hash table implementation
├── Heap.c                      # GHC heap definition
├── HsFFI.c                     # Foreign function interface
├── Interpreter.c               # Bytecode interpreter for GHCi
├── Linker.c                    # Object code linker
├── Printer.c                   # Heap value pretty printer
├── Profiling.c                 # Entry point for profiling functions
├── RtsAPI.c                    # API for invoking Haskell functions via the RTS
├── RtsMain.c                   # Entry point for runtime system
├── RtsStartup.c                # Main function for a standalone Haskell program.
├── RtsSymbolInfo.c             # RTS symbol table handling
├── RtsSymbols.c                # RTS symbol definitions
├── Schedule.c                  # Thread scheduler
├── Sparks.c                    # Spark pools for parallel runtime
├── StgCRun.c                   # Entry point for running STG functions from C
├── STM.c                       # Software transactional memory 
├── Task.c                      # Task managerw for parallel runtime
├── Threads.c                   # Core thread types and spawning functions
├── TopHandler.c                # RTS main thread handler
├── Weak.c                      # Handling of weak pointers and finalisation logic
└── WSDeque.c                   # Work-stealing deque data structure for parallel runtime
```
Sistem runtime itu sendiri juga memiliki tiga mode/cara operasi yang berbeda.  
- Vanilla - Runtime tanpa pengaturan tambahan. Single threaded.
- Berulir - Runtime terhubung menggunakan -threadedopsi tersebut.
- Pembuatan profil - Runtime dihubungkan menggunakan -profopsi tersebut.

Bendera spesifik dapat diperiksa dengan meneruskannya +RTS --infoke biner yang telah dikompilasi.
```
 [("GHC RTS", "YES")
 ,("GHC version", "8.6.5")
 ,("RTS way", "rts_v")
 ,("Build platform", "x86_64-unknown-linux")
 ,("Build architecture", "x86_64")
 ,("Build OS", "linux")
 ,("Build vendor", "unknown")
 ,("Host platform", "x86_64-unknown-linux")
 ,("Host architecture", "x86_64")
 ,("Host OS", "linux")
 ,("Host vendor", "unknown")
 ,("Target platform", "x86_64-unknown-linux")
 ,("Target architecture", "x86_64")
 ,("Target OS", "linux")
 ,("Target vendor", "unknown")
 ,("Word size", "64")
 ,("Compiler unregisterised", "NO")
 ,("Tables next to code", "YES")
 ]
```
Status runtime juga dapat ditanyakan saat runtime untuk statistik tentang heap, garbage collector, dan wall time. Ini getRTSStatsmenghasilkan dua tipe data dengan semua informasi yang dapat ditanyakan yang terdapat di dalam RTSStats dan GCDetails.
```
import GHC.Stats
getRTSStats :: IO RTSStats
```

__Pembuatan profil__  
__Kriteria__  
Criterion adalah alat benchmarking yang sadar statistik. Alat ini menyediakan pustaka yang memungkinkan kita untuk melakukan benchmarking fungsi individual berulang kali dan menguji distribusi waktu eksekusi untuk perilaku abnormal dan stabilitas. Jenis pengujian ini cukup umum untuk disertakan dalam pustaka yang perlu menguji bahwa pengenalan logika baru tidak mengakibatkan penurunan kinerja.  
Criterion beroperasi terutama dengan empat fungsi berikut.
```
whnf :: (a -> b) -> a -> Pure
nf :: NFData b => (a -> b) -> a -> Pure
nfIO :: NFData a => IO a -> IO ()
bench :: Benchmarkable b => String -> b -> Benchmark
```
Fungsi ini whnfmengevaluasi fungsi yang diterapkan pada argumen ake bentuk normal kepala lemah , sedangkan nfmengevaluasi fungsi yang diterapkan pada argumen asecara mendalam ke bentuk normal . Lihat Kemalasan .  

Fungsi tersebut benchmengambil sampel suatu fungsi berulang kali sesuai dengan konfigurasi tertentu untuk mengembangkan distribusi statistik dari waktu eksekusinya.
```
import Criterion.Main

-- Naive recursion for fibonacci numbers.
fib1 :: Int -> Int
fib1 0 = 0
fib1 1 = 1
fib1 n = fib1 (n -1) + fib1 (n -2)

-- Use the De Moivre closed form for fibonacci numbers.
fib2 :: Int -> Int
fib2 x = truncate $ (1 / sqrt 5) * (phi ^ x - psi ^ x)
  where
    phi = (1 + sqrt 5) / 2
    psi = (1 - sqrt 5) / 2

suite :: [Benchmark]
suite =
  [ bgroup
      "naive"
      [ bench "fib 10" $ whnf fib1 5,
        bench "fib 20" $ whnf fib1 10
      ],
    bgroup
      "de moivre"
      [ bench "fib 10" $ whnf fib2 5,
        bench "fib 20" $ whnf fib2 10
      ]
  ]

main :: IO ()
main = defaultMain suite
```
Laporan kriteria ini dapat dihasilkan dalam format CSV atau file HTML yang berisi grafik data.
```
$ runhaskell criterion.hs
warming up
estimating clock resolution...
mean is 2.349801 us (320001 iterations)
found 1788 outliers among 319999 samples (0.6%)
  1373 (0.4%) high severe
estimating cost of a clock call...
mean is 65.52118 ns (23 iterations)
found 1 outliers among 23 samples (4.3%)
  1 (4.3%) high severe

benchmarking de moivre/fib 20
mean: 8.082639 us, lb 8.018560 us, ub 8.350159 us, ci 0.950
std dev: 595.2161 ns, lb 77.46251 ns, ub 1.408784 us, ci 0.950
found 8 outliers among 100 samples (8.0%)
  4 (4.0%) high mild
  4 (4.0%) high severe
variance introduced by outliers: 67.628%
variance is severely inflated by outliers
```
Untuk menghasilkan halaman HTML yang berisi hasil benchmark yang diplot.
```
$ ghc -O2 --make criterion.hs
$ ./criterion -o bench.html
```

__EKG__  
EKG adalah alat pemantauan yang dapat memantau berbagai aspek runtime GHC bersamaan dengan proses yang sedang berjalan. Antarmuka untuk output dapat dilihat melalui antarmuka browser. Proses pemantauan dijalankan secara terpisah (dalam thread sistem) dari proses utama.
```
{-# Language OverloadedStrings #-}

import Control.Monad
import System.Remote.Monitoring

main :: IO ()
main = do
  ekg <- forkServer "localhost" 8000
  putStrLn "Started server on http://localhost:8000"
  forever $ getLine >>= putStrLn
```

__Pembuatan Profil RTS__  
Sistem runtime GHC dapat diminta untuk menampilkan informasi tentang alokasi dan persentase waktu eksekusi yang dihabiskan di berbagai bagian sistem runtime.
```
$ ./program +RTS -s

       1,939,784 bytes allocated in the heap
          11,160 bytes copied during GC
          44,416 bytes maximum residency (2 sample(s))
          21,120 bytes maximum slop
               1 MB total memory in use (0 MB lost due to fragmentation)

                                    Tot time (elapsed)  Avg pause  Max pause
  Gen  0         2 colls,     0 par    0.00s    0.00s     0.0000s    0.0000s
  Gen  1         2 colls,     0 par    0.00s    0.00s     0.0002s    0.0003s

  INIT    time    0.00s  (  0.00s elapsed)
  MUT     time    0.00s  (  0.01s elapsed)
  GC      time    0.00s  (  0.00s elapsed)
  EXIT    time    0.00s  (  0.00s elapsed)
  Total   time    0.01s  (  0.01s elapsed)

  %GC     time       5.0%  (7.1% elapsed)

  Alloc rate    398,112,898 bytes per MUT second

 Productivity  91.4% of total user, 128.8% of total elapsed
```
Produktivitas menunjukkan jumlah waktu yang dihabiskan selama eksekusi dibandingkan dengan waktu yang dihabiskan untuk pengumpulan sampah (garbage collection). Program yang dioptimalkan dengan baik dan bergantung pada CPU seringkali berada dalam kisaran produktivitas 90-99%.  

Selain itu, informasi profil fungsi individual dapat dihasilkan dengan mengkompilasi program menggunakan -profflag. Informasi yang dihasilkan kemudian dikeluarkan ke .proffile dengan nama yang sama dengan modul tersebut. Hal ini berguna untuk melacak titik-titik kritis (hotspot) dalam program.
```
$ ghc -O2 program.hs -prof -auto-all
$ ./program +RTS -p
$ cat program.prof
        Mon Oct 27 23:00 2014 Time and Allocation Profiling Report  (Final)

           program +RTS -p -RTS

        total time  =        0.01 secs   (7 ticks @ 1000 us, 1 processor)
        total alloc =   1,937,336 bytes  (excludes profiling overheads)

COST CENTRE MODULE           %time %alloc

CAF         Main             100.0   97.2
CAF         GHC.IO.Handle.FD   0.0    1.8


                                                      individual     inherited
COST CENTRE MODULE                  no.     entries  %time %alloc   %time %alloc

MAIN        MAIN                     42           0    0.0    0.7   100.0  100.0
 CAF        Main                     83           0  100.0   97.2   100.0   97.2
 CAF        GHC.IO.Encoding          78           0    0.0    0.1     0.0    0.1
 CAF        GHC.IO.Handle.FD         77           0    0.0    1.8     0.0    1.8
 CAF        GHC.Conc.Signal          74           0    0.0    0.0     0.0    0.0
 CAF        GHC.IO.Encoding.Iconv    69           0    0.0    0.0     0.0    0.0
 CAF        GHC.Show                 60           0    0.0    0.0     0.0    0.0
```

__Kompilator__  
Haskell secara luas dianggap sebagai yang terbaik di kelasnya untuk pembuatan kompiler dan ada banyak contoh bahasa pemrograman yang dikembangkan berdasarkan Haskell.  
Pengembangan kompiler sebagian besar terdiri dari proses mengubah representasi graf suatu program atau pohon sintaks abstrak menjadi representasi graf yang lebih sederhana sambil mempertahankan semantik bahasa tersebut. Banyak dari operasi ini dapat ditulis dengan cukup ringkas menggunakan mekanisme pencocokan pola Haskell.

Haskell sendiri juga memiliki tradisi akademis yang kaya dan sejumlah besar makalah akademis akan menggunakan Haskell sebagai bahasa implementasi yang digunakan untuk mendeskripsikan pemeriksa tipe, parser, atau ide kompilator baru lainnya.  
Selain itu, ekosistem Hackage memiliki beragam modul yang telah diabstraksikan oleh banyak individu dari kompiler mereka sendiri menjadi komponen yang dapat digunakan kembali. Modul-modul ini secara umum dibagi menjadi beberapa kategori:
- **Pustaka pengikat** — Pustaka untuk memanipulasi istilah kalkulus lambda dan melakukan substitusi yang menghindari penangkapan, penggantian nama alfa, dan reduksi beta.
- **Pembuatan nama** — Pembuatan nama baru untuk digunakan dalam tahapan kompilasi yang perlu menghasilkan nama yang tidak saling bertentangan.
- **Generator Kode** — Pustaka untuk menghasilkan representasi LLVM atau representasi assembly lainnya di akhir proses kompilasi.
- **Source Generators** — Pustaka untuk menghasilkan sintaks tekstual dari bahasa lain yang digunakan untuk melakukan penerjemahan dari sumber ke sumber.
- **Analisis Grafik** — Pustaka untuk melakukan analisis alur kontrol.
- **Pretty Printers** — Pustaka untuk mengubah pohon sintaks abstrak menjadi bentuk tekstual.
- **Generator Parser** — Pustaka untuk menghasilkan parser dan lexer dari deskripsi sintaksis tingkat tinggi.
- **Utilitas Penelusuran** — Pustaka untuk menulis sistem penelusuran dan penulisan ulang di berbagai tipe AST.
- **Generator REPL** — Pustaka untuk membangun antarmuka baris perintah untuk loop Baca-Evaluasi-Cetak.

__Tak Terikat__  
Beberapa pustaka tersedia untuk memekanisasi proses penulisan penangkapan dan substitusi nama, karena sebagian besar bersifat mekanis. Mungkin yang paling tangguh adalah unboundpustaka tersebut. Misalnya, kita dapat mengimplementasikan fungsi infer untuk sistem Hindley-Milner kecil di atas kalkulus lambda bertipe sederhana tanpa harus menulis sendiri mekanisme penangkapan dan substitusi nama tersebut.
```
{-# LANGUAGE TemplateHaskell #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE UndecidableInstances #-}
{-# LANGUAGE MultiParamTypeClasses #-}
{-# LANGUAGE OverloadedStrings #-}

module Infer where

import Data.String
import Data.Map (Map)
import Control.Monad.Error
import qualified Data.Map as Map

import qualified Unbound.LocallyNameless as NL
import Unbound.LocallyNameless hiding (Subst, compose)

data Type
  = TVar (Name Type)
  | TArr Type Type
  deriving (Show)

data Expr
  = Var (Name Expr)
  | Lam (Bind (Name Expr) Expr)
  | App Expr Expr
  | Let (Bind (Name Expr) Expr)
  deriving (Show)

$(derive [''Type, ''Expr])


instance IsString Expr where
    fromString = Var . fromString
instance IsString Type where
    fromString = TVar . fromString
instance IsString (Name Expr) where
    fromString = string2Name
instance IsString (Name Type) where
    fromString = string2Name

instance Eq Type where
    (==) = eqType

eqType :: Type -> Type -> Bool
eqType (TVar v1) (TVar v2) = v1 == v2
eqType _ _ = False

uvar :: String -> Expr
uvar x = Var (s2n x)

tvar :: String -> Type
tvar x = TVar (s2n x)

instance Alpha Type
instance Alpha Expr

instance NL.Subst Type Type where
  isvar (TVar v) = Just (SubstName v)
  isvar _ = Nothing

instance NL.Subst Expr Expr where
  isvar (Var v) = Just (SubstName v)
  isvar _ = Nothing

instance NL.Subst Expr Type where


data TypeError
  = UnboundVariable (Name Expr)
  | GenericTypeError
  deriving (Show)

instance Error TypeError where
  noMsg = GenericTypeError


type Env = Map (Name Expr) Type
type Constraint = (Type, Type)
type Infer = ErrorT TypeError FreshM

empty :: Env
empty = Map.empty

freshtv :: Infer Type
freshtv = do
  x <- fresh "_t"
  return $ TVar x

infer :: Env -> Expr -> Infer (Type, [Constraint])
infer env expr = case expr  of

  Lam b -> do
    (n,e) <- unbind b
    tv <- freshtv
    let env' = Map.insert n tv env
    (t, cs) <- infer env' e
    return (TArr tv t, cs)

  App e1 e2 -> do
     (t1, cs1) <- infer env e1
     (t2, cs2) <- infer env e2
     tv <- freshtv
     return (tv, (t1, TArr t2 tv) : cs1 ++ cs2)

  Var n -> do
     case Map.lookup n env of
        Nothing -> throwError $ UnboundVariable n
        Just t  -> return (t, [])

  Let b -> do
     (n, e) <- unbind b
     (tBody, csBody) <- infer env e
     let env' = Map.insert n tBody env
     (t, cs) <- infer env' e
     return (t, cs ++ csBody)
```

__Generik Tak Terikat__  
Baru-baru ini, unbound telah diporting untuk menggunakan GHC.Generics sebagai pengganti Template Haskell. API-nya pada dasarnya sama, jadi misalnya kalkulus lambda sederhana dapat ditulis sebagai:
```
{-# LANGUAGE DeriveGeneric #-}
{-# LANGUAGE DeriveDataTypeable #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE FlexibleContexts #-}
{-# LANGUAGE MultiParamTypeClasses #-}
{-# LANGUAGE ScopedTypeVariables #-}

module LC where

import Unbound.Generics.LocallyNameless
import Unbound.Generics.LocallyNameless.Internal.Fold (toListOf)

import GHC.Generics

import Data.Typeable (Typeable)
import Data.Set as S

import Control.Monad.Reader (Reader, runReader)

data Exp
  = Var (Name Exp)
  | Lam (Bind (Name Exp) Exp)
  | App Exp Exp
  deriving (Show, Generic, Typeable)

instance Alpha Exp

instance Subst Exp Exp where
  isvar (Var x) = Just (SubstName x)
  isvar _       = Nothing

fvSet :: (Alpha a, Typeable b) => a -> S.Set (Name b)
fvSet = S.fromList . toListOf fv

type M a = FreshM a

(=~) :: Exp -> Exp -> M Bool
e1 =~ e2 | e1 `aeq` e2 = return True
e1 =~ e2 = do
    e1' <- red e1
    e2' <- red e2
    if e1' `aeq` e1 && e2' `aeq` e2
      then return False
      else e1' =~ e2'

-- Reduction
red :: Exp -> M Exp
red (App e1 e2) = do
  e1' <- red e1
  e2' <- red e2
  case e1' of
    Lam bnd -> do
        (x, e1'') <- unbind bnd
        return $ subst x e2' e1''
    otherwise -> return $ App e1' e2'
red (Lam bnd) = do
   (x, e) <- unbind bnd
   e' <- red e
   case e of
     App e1 (Var y) | y == x && x `S.notMember` fvSet e1 -> return e1
     otherwise -> return (Lam (bind x e'))
red (Var x) = return $ (Var x)


x :: Name Exp
x = string2Name "x"

y :: Name Exp
y = string2Name "y"

z :: Name Exp
z = string2Name "z"

s :: Name Exp
s = string2Name "s"

lam :: Name Exp -> Exp -> Exp
lam x y = Lam (bind x y)

zero  = lam s (lam z (Var z))
one   = lam s (lam z (App (Var s) (Var z)))
two   = lam s (lam z (App (Var s) (App (Var s) (Var z))))
three = lam s (lam z (App (Var s) (App (Var s) (App (Var s) (Var z)))))

plus = lam x (lam y (lam s (lam z (App (App (Var x) (Var s)) (App (App (Var y) (Var s)) (Var z))))))

true = lam x (lam y (Var x))
false = lam x (lam y (Var y))
if_ x y z = (App (App x y) z)

main :: IO ()
main = do
  print $ lam x (Var x) `aeq` lam y (Var y)
  print $ not (lam x (Var y) `aeq` lam x (Var x))
  print $ lam x (App (lam y (Var x)) (lam y (Var y))) =~ (lam y (Var y))
  print $ lam x (App (Var y) (Var x)) =~ Var y
  print $ if_ true (Var x) (Var y) =~ Var x
  print $ if_ false (Var x) (Var y) =~ Var y
  print $ App (App plus one) two =~ three
```
Lihat:  
- unbound-generics

__Printer Cantik__  
Pretty adalah pustaka kombinator gaya Wadler-Leijen pertama, yang mengekspos serangkaian primitif sederhana untuk mencetak tipe data Haskell ke string lama secara terprogram. Anda mungkin tidak ingin menggunakan pustaka ini, tetapi pustaka ini menginspirasi sebagian besar pustaka yang muncul setelahnya. Ada banyak sekali pustaka pretty printing untuk Haskell.  
- Gaya Wadler-Leijen
  - `pretty`
  - `wl-print`
  - `wl-pprint-text`
  - `wl-pprint-ansiterm`
  - `wl-pprint-terminfo`
  - `wl-pprint-annotated`
  - `wl-pprint-console`
  - `ansi-pretty`
  - `terminal-ansi`
  - `ansi-wl-pprint`
- Modern
  - `prettyprinter`
  - `prettyprinter-ansi-terminal`
  - `prettyprinter-compat-annotated-wl-pprint`
  - `prettyprinter-compat-ansi-wl-pprint`
  - `prettyprinter-compat-wl-pprint`
  - `prettyprinter-convert-ansi-wl-pprint`
- Khusus
  - `layout`
  - `aeson-pretty`

Saat ini, sebaiknya hindari pretty printer dan gunakan standard prettyprinterlibrary yang menggabungkan sebagian besar fitur dari library-library sebelumnya ke dalam satu API modern yang seragam.  

__prettyprinter__  
Pretty printer adalah pustaka kombinator printer yang memungkinkan kita untuk menulis typeclass di atas tipe data untuk merendernya ke string dengan format yang beragam. Pustaka semacam ini muncul di mana-mana di mana Showinstance default tidak cukup untuk rendering.  

Antarmuka dasar untuk pustaka-pustaka ini diekspos sebagai sebuah Prettykelas yang secara monoidal menggabungkan berbagai dokumen. Operasi penambahan Monoid hanya menggabungkan dua dokumen, sementara berbagai kombinator tingkat yang lebih tinggi menambahkan elemen string tambahan ke dalam bahasa tersebut.  

Kelas ini Prettymemetakan nilai sembarang ke dalam Doctipe yang diberi anotasi dengan renderer.
```
data Doc ann

class Pretty a where
  pretty :: a -> Doc ann
  prettyList :: [a] -> Doc ann
```
Tipe tersebut Dockemudian dapat diubah menjadi sejumlah tipe string melalui algoritma tata letak. Metode bawaannya adalah Compact, Smartdan Pretty.
```
viaShow :: Show a => a -> Doc ann
layoutPretty :: LayoutOptions -> Doc ann -> SimpleDocStream ann
renderStrict :: SimpleDocStream ann -> Text
putDoc :: Doc ann -> IO ()
```
Kombinator umum ditunjukkan di bawah ini,
| Kombinator | Deskripsi |
| :--- | :--- |
| `<>` | Penggabungan |
| `<+>` | Penggabungan dengan spasi |
| `nest` | Menyusun dokumen dengan spasi |
| `group` | Menyusun teks dalam satu baris dengan menghapus jeda baris. |
| `align` | Menyusun dengan tingkat penestingan pada kolom saat ini. |
| `hang` | Menyusun tata letak dengan tingkat penestingan relatif terhadap baris pertama. |
| `indent` | Meningkatkan indentasi dengan jumlah tertentu |
| `list` | Menyusun daftar yang diberikan dengan tanda kurung kurawal dan koma. |
| `tupled` | Menyusun daftar yang diberikan dengan tanda kurung dan koma. |
| `hsep` | Menggabungkan daftar dokumen secara horizontal dengan pemisah. |
| `hcat` | Menggabungkan daftar dokumen secara horizontal |
| `vcat` | Menggabungkan daftar dokumen secara vertikal |
| `puncutate` | Menambahkan dokumen tertentu ke semua elemen dalam daftar dokumen. |
| `parens` | Dikelilingi oleh tanda kurung |
| `dquotes` | Dikelilingi oleh tanda kutip ganda |  

Sebagai contoh, bentuk cetak yang rapi dan umum dari kkombinator kalkulus lambda adalah:  
`\f g x . (f (g x))`  

Pustaka prettyprinter dapat digunakan untuk mencetak struktur data bersarang ke dalam bentuk yang lebih mudah dibaca manusia untuk tipe apa pun yang mengimplementasikan antarmuka tersebut Show. Misalnya, tampilan struktur untuk AST dari kombinator SK dengan antarmuka tersebut ppShow.
```
App
  (Lam
     "f" (Lam "g" (Lam "x" (App (Var "f") (App (Var "g") (Var "x"))))))
  (Lam "x" (Lam "y" (Var "x")))
```
Contoh lengkap pencetakan yang rapi dari kalkulus lambda ditunjukkan di bawah ini. Ini menggunakan Pretty kelas khusus untuk meneruskan nilai integral yang menunjukkan kedalaman ekspresi lambda. Sebagai alternatif, Prettykelas bawaan dapat digunakan untuk tipe data yang lebih sederhana.
```
{-# LANGUAGE FlexibleInstances #-}

import Data.Text.Prettyprint.Doc hiding (Pretty)
import Data.Text.Prettyprint.Doc.Render.Terminal

parensIf :: Bool -> Doc a -> Doc a
parensIf True = parens
parensIf False = id

type Name = String

data Expr
  = Var String
  | Lit Ground
  | App Expr Expr
  | Lam Name Expr
  deriving (Eq, Show)

data Ground
  = LInt Int
  | LBool Bool
  deriving (Show, Eq, Ord)

class Pretty p where
  ppr :: Int -> p -> Doc AnsiStyle

instance Pretty String where
  ppr _ = pretty

instance Pretty (Doc AnsiStyle) where
  ppr _ = id

instance Pretty Expr where
  ppr _ (Var x) = pretty x
  ppr _ (Lit (LInt a)) = pretty (show a)
  ppr _ (Lit (LBool b)) = pretty (show b)
  ppr p e@(App _ _) =
    let (f, xs) = viewApp e
     in let args = sep $ map (ppr (p + 1)) xs
         in parensIf (p > 0) $ ppr p f <+> args
  ppr p e@(Lam _ _) =
    let body = ppr (p + 1) (viewBody e)
     in let vars = map (ppr 0) (viewVars e)
         in parensIf (p > 0) $ pretty '\\' <> hsep vars <+> pretty "." <+> body

viewVars :: Expr -> [Name]
viewVars (Lam n a) = n : viewVars a
viewVars _ = []

viewBody :: Expr -> Expr
viewBody (Lam _ a) = viewBody a
viewBody x = x

viewApp :: Expr -> (Expr, [Expr])
viewApp (App e1 e2) = go e1 [e2]
  where
    go (App a b) xs = go a (b : xs)
    go f xs = (f, xs)

ppexpr :: Expr -> IO ()
ppexpr = render . ppr 0

render :: Pretty a => a -> IO ()
render a = putDoc (ppr 0 a)

s , k, example :: Expr
s = Lam "f" (Lam "g" (Lam "x" (App (Var "f") (App (Var "g") (Var "x")))))
k = Lam "x" (Lam "y" (Var "x"))
example = App s k

main :: IO ()
main = render s
```

__pretty-simple__  
pretty-simple adalah pustaka Haskell yang menampilkan instance Show dengan cara yang lebih cantik. Pustaka ini menyediakan fungsi-fungsi yang dapat langsung menggantikan show dan print.
```
pPrint :: (MonadIO m, Show a) => a -> m ()
pShow :: Show a => a -> Text
pPrintNoColor :: (MonadIO m, Show a) => a -> m ()
```
Contoh sederhana ditunjukkan di bawah ini.
```
import Text.Pretty.Simple

main :: IO ()
main = do
  pPrint [1 .. 25]
  pPrint [Just (1, "hello")]
```
Pretty-simple dapat digunakan sebagai printer GHCi default seperti yang ditunjukkan pada bagian .ghci.conf .  

__Haskeline__  
Haskeline adalah pustaka Haskell yang mengekspos readline lintas platform. Pustaka ini menyediakan monad yang dapat menerima input pengguna dari baris perintah dan memungkinkan pengguna untuk mengedit dan maju mundur pada baris input serta penyelesaian tab sederhana.
```
data InputT m a

runInputT :: Settings IO -> InputT IO a -> IO a
getInputLine :: String -> InputT IO (Maybe String)
outputStrLn :: MonadIO m => String -> InputT m ()
```
Contoh penggunaan sederhana ditunjukkan di bawah ini:
```
import Control.Monad.Trans
import System.Console.Haskeline

type Repl a = InputT IO a

process :: String -> IO ()
process = putStrLn

repl :: Repl ()
repl = do
  minput <- getInputLine "Repl> "
  case minput of
    Nothing -> outputStrLn "Goodbye."
    Just input -> (liftIO $ process input) >> repl

main :: IO ()
main = runInputT defaultSettings repl
```

__Balas__  
Beberapa rangkaian tugas dalam membangun antarmuka REPL baris perintah sangat umum sehingga menjadi bermanfaat untuk mengabstraksikannya ke dalam sebuah pustaka. Meskipun haskeline menyediakan API tingkat rendah yang masuk akal untuk berinteraksi dengan GNU readline, agak membosankan untuk mengimplementasikan logika penyelesaian tab dan logika perintah umum berulang kali. Untuk itu, Repline membantu membangun shell interaktif yang menyerupai perilaku default GHCi.
```
module Main where

import Control.Monad.Trans
import Data.List (isPrefixOf)
import System.Console.Repline
import System.Process (callCommand)

type Repl a = HaskelineT IO a

-- Evaluation : handle each line user inputs
cmd :: String -> Repl ()
cmd input = liftIO $ print input

-- Tab Completion: return a completion for partial words entered
completer :: Monad m => WordCompleter m
completer n = do
  let names = ["kirk", "spock", "mccoy"]
  return $ filter (isPrefixOf n) names

-- Commands
help :: [String] -> Repl ()
help args = liftIO $ print $ "Help: " ++ show args

say :: [String] -> Repl ()
say args = do
  _ <- liftIO $ callCommand $ "cowsay" ++ " " ++ (unwords args)
  return ()

options :: [(String, [String] -> Repl ())]
options =
  [ ("help", help), -- :help
    ("say", say) -- :say
  ]

ini :: Repl ()
ini = liftIO $ putStrLn "Welcome!"

repl :: IO ()
repl = evalRepl (pure ">>> ") cmd options Nothing (Word completer) ini

main :: IO ()
main = repl
```
Mencobanya. ( <TAB>menunjukkan penekanan tombol oleh pengguna)
```
$ cabal run simple
Welcome!
>>> <TAB>
kirk spock mccoy

>>> k<TAB>
kirk

>>> spam
"spam"

>>> :say Hello Haskell
 _______________
< Hello Haskell >
 ---------------
        \   ^__^
         \  (oo)\_______
            (__)\       )\/\
                ||----w |
                ||     ||
```
Lihat:  
- balasan

__LLVM__  
Haskell memiliki serangkaian binding LLVM yang kaya yang dapat menghasilkan kode dinamis LLVM dan JIT dari dalam runtime Haskell. Ini sangat berguna untuk membangun bahasa pemrograman dan kompiler kustom yang membutuhkan performa native. Pustaka llvm-hs adalah standar de facto untuk konstruksi kompiler di Haskell.  

Kita dapat terhubung secara efektif ke binding LLVM yang menyediakan JIT efisien yang dapat menghasilkan kode cepat dari runtime. Ini dapat berfungsi sebagai backend untuk interpreter, menghasilkan operasi SIMD cepat untuk aljabar linier, atau mengkompilasi representasi aliran data jaringan saraf ke dalam kode secepat C dari deskripsi dinamis logika di Haskell.  

Pustaka llvm-hs terbagi menjadi dua modul:  
- llvm-hs-pure- Tipe data Haskell murni
- llvm-hs- Pengikatan ke kerangka kerja C++ untuk optimasi dan JIT

Binding llvm-hsmemungkinkan kita untuk membangun pohon sintaks abstrak LLVM dengan memanipulasi berbagai tipe data Haskell. Semua tipe data ini dapat diserialisasi ke binding C++ untuk membangun pohon sintaks modul LLVM.  
```
import Control.Monad.Except
import Data.ByteString.Char8 as BS
import LLVM.AST
import qualified LLVM.AST as AST
import LLVM.AST.Global
import LLVM.Context
import LLVM.Module

int :: Type
int = IntegerType 32

defAdd :: Definition
defAdd =
  GlobalDefinition
    functionDefaults
      { name = Name "add",
        parameters =
          ( [ Parameter int (Name "a") [],
              Parameter int (Name "b") []
            ],
            False
          ),
        returnType = int,
        basicBlocks = [body]
      }
  where
    body =
      BasicBlock
        (Name "entry")
        [ Name "result"
            := Add
              False -- no signed wrap
              False -- no unsigned wrap
              (LocalReference int (Name "a"))
              (LocalReference int (Name "b"))
              []
        ]
        (Do $ Ret (Just (LocalReference int (Name "result"))) [])

module_ :: AST.Module
module_ =
  defaultModule
    { moduleName = "basic",
      moduleDefinitions = [defAdd]
    }

toLLVM :: AST.Module -> IO ()
toLLVM mod = withContext $ \ctx -> do
  llvm <- withModuleFromAST ctx mod moduleLLVMAssembly
  BS.putStrLn llvm

main :: IO ()
main = toLLVM module_
```
Ini akan menghasilkan modul LLVM berikut yang dapat dicetak dengan rapi:
```
; ModuleID = 'basic'
source_filename = "<string>"

define i32 @add(i32 %a, i32 %b) {
entry:
  %result = add i32 %a, %b
  ret i32 %result
}
```
Antarmuka alternatif menggunakan monad IRBuilder yang secara interaktif membangun AST LLVM menggunakan kombinator monadik.
```
{-# LANGUAGE OverloadedStrings #-}
{-# LANGUAGE RecursiveDo #-}

module Main where

import Data.Text.Lazy.IO as T
import LLVM.AST hiding (function)
import qualified LLVM.AST.Constant as C
import qualified LLVM.AST.Float as F
import qualified LLVM.AST.IntegerPredicate as P
import LLVM.AST.Type as AST
import LLVM.IRBuilder.Instruction
import LLVM.IRBuilder.Module
import LLVM.IRBuilder.Monad

simple :: Module
simple = buildModule "exampleModule" $ mdo
  function "f" [(AST.i32, "a")] AST.i32 $ \[a] -> mdo
    _entry <- block `named` "entry"
    cond <- icmp P.EQ a (ConstantOperand (C.Int 32 0))
    condBr cond ifThen ifElse
    ifThen <- block
    trVal <- add a (ConstantOperand (C.Int 32 0))
    br ifExit
    ifElse <- block `named` "if.else"
    flVal <- add a (ConstantOperand (C.Int 32 0))
    br ifExit
    ifExit <- block `named` "if.exit"
    r <- phi [(trVal, ifThen), (flVal, ifElse)]
    ret r
  function "plus" [(AST.i32, "x"), (AST.i32, "y")] AST.i32 $ \[x, y] -> do
    _entry <- block `named` "entry2"
    r <- add x y
    ret r

main :: IO ()
main = print simple
```
Lihat:  
- llvm-hs
- llvm-hs-pure
- llvm-hs-examples
- Tutorial Kaleidoskop
- llvm-hs Github

__Template Haskell__  
__Metaprogramming__  
Template Haskell adalah serangkaian abstraksi yang sangat ampuh, bahkan mungkin terlalu ampuh menurut sebagian orang. Secara efektif, ini memungkinkan kita untuk menjalankan kode sembarang pada waktu kompilasi untuk menghasilkan kode Haskell lainnya. Anda dapat melakukan beberapa hal yang benar-benar gila, seperti membaca dari sistem file atau melakukan panggilan jaringan yang memengaruhi cara kode Anda dikompilasi, sehingga menghasilkan kompilasi yang tidak deterministik.  

Meskipun dalam beberapa kasus ekstrem TH berguna, diperlukan kehati-hatian saat menggunakannya dalam lingkungan produksi. TemplateHaskell dapat menyebabkan waktu build Anda meningkat tanpa batas, memaksa Anda untuk mengurutkan semua definisi modul Anda secara manual, dan secara umum menghasilkan kode yang sulit dipelihara. Jika Anda mendapati diri Anda kembali menggunakan metaprogramming, tanyakan pada diri sendiri, apa yang salah dalam abstraksi saya sehingga satu-satunya pilihan saya adalah menulis kode yang menulis kode ?  

Pertimbangkan baik-baik sebelum mengaktifkan TemplateHaskell. Pertimbangkan solusi yang umum digunakan terlebih dahulu.  

__Kuasikuotasi__  
Quasiquotation memungkinkan kita untuk mengekspresikan blok sintaksis yang "dikutip" yang tidak harus berupa sintaksis bahasa induk, tetapi tidak seperti hanya menulis string yang sangat panjang, sintaksis tersebut diuraikan menjadi beberapa tipe data AST dalam bahasa induk. Yang penting, nilai-nilai dari bahasa induk dapat disuntikkan ke dalam bahasa kustom melalui logika yang dapat ditentukan pengguna, memungkinkan informasi mengalir antara kedua bahasa tersebut.  

Dalam praktiknya, quasiquotation dapat digunakan untuk mengimplementasikan bahasa khusus domain tertentu atau berintegrasi dengan bahasa umum lainnya sepenuhnya melalui pembuatan kode.  

Kita sudah melihat cara menulis parser Parsec, sekarang mari kita tulis quasiquoter untuknya.
```
{-# LANGUAGE QuasiQuotes #-}
{-# LANGUAGE TemplateHaskell #-}

module Quasiquote where

import Language.Haskell.TH
import Language.Haskell.TH.Syntax
import Language.Haskell.TH.Quote

import Text.Parsec
import Text.Parsec.String (Parser)
import Text.Parsec.Language (emptyDef)

import qualified Text.Parsec.Expr as Ex
import qualified Text.Parsec.Token as Tok

import Control.Monad.Identity

data Expr
  = Tr
  | Fl
  | Zero
  | Succ Expr
  | Pred Expr
  deriving (Eq, Show)

instance Lift Expr where
  lift Tr         = [| Tr |]
  lift Fl         = [| Tr |]
  lift Zero       = [| Zero |]
  lift (Succ a)   = [| Succ a |]
  lift (Pred a)   = [| Pred a |]

type Op = Ex.Operator String () Identity

lexer :: Tok.TokenParser ()
lexer = Tok.makeTokenParser emptyDef

parens :: Parser a -> Parser a
parens = Tok.parens lexer

reserved :: String -> Parser ()
reserved = Tok.reserved lexer

semiSep :: Parser a -> Parser [a]
semiSep = Tok.semiSep lexer

reservedOp :: String -> Parser ()
reservedOp = Tok.reservedOp lexer

prefixOp :: String -> (a -> a) -> Op a
prefixOp x f = Ex.Prefix (reservedOp x >> return f)

table :: [[Op Expr]]
table = [
    [ prefixOp "succ" Succ
    , prefixOp "pred" Pred
    ]
  ]

expr :: Parser Expr
expr = Ex.buildExpressionParser table factor

true, false, zero :: Parser Expr
true  = reserved "true" >> return Tr
false = reserved "false" >> return Fl
zero  = reservedOp "0" >> return Zero

factor :: Parser Expr
factor =
      true
  <|> false
  <|> zero
  <|> parens expr

contents :: Parser a -> Parser a
contents p = do
  Tok.whiteSpace lexer
  r <- p
  eof
  return r

toplevel :: Parser [Expr]
toplevel = semiSep expr

parseExpr :: String -> Either ParseError Expr
parseExpr s = parse (contents expr) "<stdin>" s

parseToplevel :: String -> Either ParseError [Expr]
parseToplevel s = parse (contents toplevel) "<stdin>" s

calcExpr :: String -> Q Exp
calcExpr str = do
  filename <- loc_filename `fmap` location
  case parse (contents expr) filename str of
    Left err -> error (show err)
    Right tag -> [| tag |]

calc :: QuasiQuoter
calc = QuasiQuoter calcExpr err err err
  where err = error "Only defined for values"
```
Mencobanya:
```
{-# LANGUAGE QuasiQuotes #-}

import Quasiquote

a :: Expr
a = [calc|true|]
-- Tr

b :: Expr
b = [calc|succ (succ 0)|]
-- Succ (Succ Zero)

c :: Expr
c = [calc|pred (succ 0)|]
-- Pred (Succ Zero)
```
Salah satu fitur yang sangat penting adalah kemampuan untuk mempertahankan informasi posisi sehingga kesalahan dalam bahasa yang disematkan dapat dilacak kembali ke baris sintaksis host.  

__kutipan bahasa-c__  
Tentu saja, karena kita dapat menyediakan parser sembarang untuk ekspresi yang dikutip, seseorang mungkin mempertimbangkan untuk menyematkan AST dari bahasa lain sepenuhnya. Misalnya C atau CUDA C.
```
hello :: String -> C.Func
hello msg = [cfun|

int main(int argc, const char *argv[])
{
    printf($msg);
    return 0;
}

|]
```
Dengan mengevaluasi ini, kita mendapatkan kembali representasi AST dari program C yang dikutip, yang dapat kita manipulasi atau cetak kembali menjadi kode C tekstual menggunakan pprfungsi.
```
Func
  (DeclSpec [] [] (Tint Nothing))
  (Id "main")
  DeclRoot
  (Params
     [ Param (Just (Id "argc")) (DeclSpec [] [] (Tint Nothing)) DeclRoot
     , Param
         (Just (Id "argv"))
         (DeclSpec [] [ Tconst ] (Tchar Nothing))
         (Array [] NoArraySize (Ptr [] DeclRoot))
     ]
     False)
  [ BlockStm
      (Exp
         (Just
            (FnCall
               (Var (Id "printf"))
               [ Const (StringConst [ "\"Hello Haskell!\"" ] "Hello Haskell!")
               ])))
  , BlockStm (Return (Just (Const (IntConst "0" Signed 0))))
  ]
```
Dalam contoh ini, kita hanya menyisipkan string Haskell yang diapit tanda kutip ganda ke dalam pernyataan printf, tetapi kita dapat meneruskan banyak nilai lain ke dan dari ekspresi yang dikutip, termasuk pengidentifikasi, angka, dan ekspresi yang dikutip lainnya yang mengimplementasikan Liftkelas tipe tersebut.  

__Kernel GPU__  
Sebagai contoh, jika sekarang kita ingin menghasilkan kode sumber kernel CUDA secara terprogram untuk dijalankan pada GPU, kita dapat beralih ke dialek C CUDA untuk menghasilkan kode C tersebut.
```
{-# LANGUAGE QuasiQuotes #-}
{-# LANGUAGE TemplateHaskell #-}

import qualified Language.C.Quote.CUDA as Cuda
import qualified Language.C.Syntax as C
import Text.PrettyPrint.Mainland
import Text.PrettyPrint.Mainland.Class (Pretty (..))

cuda_fun :: String -> Int -> Float -> C.Func
cuda_fun fn n a =
  [Cuda.cfun|

__global__ void $id:fn (float *x, float *y) {
  int i = blockIdx.x*blockDim.x + threadIdx.x;
  if ( i<$n ) { y[i] = $a*x[i] + y[i]; }
}

|]

cuda_driver :: String -> Int -> C.Func
cuda_driver fn n =
  [Cuda.cfun|

void driver (float *x, float *y) {
  float *d_x, *d_y;

  cudaMalloc(&d_x, $n*sizeof(float));
  cudaMalloc(&d_y, $n*sizeof(float));

  cudaMemcpy(d_x, x, $n, cudaMemcpyHostToDevice);
  cudaMemcpy(d_y, y, $n, cudaMemcpyHostToDevice);

  $id:fn<<<($n+255)/256, 256>>>(d_x, d_y);

  cudaFree(d_x);
  cudaFree(d_y);
  return 0;
}

|]

makeKernel :: String -> Float -> Int -> [C.Func]
makeKernel fn a n =
  [ cuda_fun fn n a,
    cuda_driver fn n
  ]

main :: IO ()
main = do
  let ker = makeKernel "saxpy" 2 65536
  mapM_ (putDocLn . ppr) ker
```
Dengan menjalankan ini, kita menghasilkan:
```
__global__ void saxpy(float* x, float* y)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;

    if (i < 65536) {
        y[i] = 2.0 * x[i] + y[i];
    }
}
int driver(float* x, float* y)
{
    float* d_x, * d_y;

    cudaMalloc(&d_x, 65536 * sizeof(float));
    cudaMalloc(&d_y, 65536 * sizeof(float));
    cudaMemcpy(d_x, x, 65536, cudaMemcpyHostToDevice);
    cudaMemcpy(d_y, y, 65536, cudaMemcpyHostToDevice);
    saxpy<<<(65536 + 255) / 256, 256>>>(d_x, d_y);
    return 0;
}
```
Salurkan output yang dihasilkan melalui NVidia CUDA Compiler nvcc -ptx -cuntuk mendapatkan PTX yang terkait dengan kode yang dihasilkan.  

__Template Haskell__  
Tentu saja, kasus paling berguna dari quasiquotation adalah kemampuan untuk menghasilkan kode Haskell secara prosedural dari dalam Haskell itu sendiri. template-haskellKerangka kerja ini menyediakan empat titik masuk untuk kutipan guna menghasilkan berbagai jenis deklarasi dan ekspresi Haskell.  
| Tipe | Kutipan semu | Kelas |
| :--- | :--- | :--- |
| `Q Exp` | `[e\| ... \|]` | ekspresi |
| `Q Pat` | `[p\| ... \|]` | pola |
| `Q Type` | `[t\| ... \|]` | tipe |
| `Q [Dec]` | `[d\| ... \|]` | deklarasi |  
```
data QuasiQuoter = QuasiQuoter
  { quoteExp  :: String -> Q Exp
  , quotePat  :: String -> Q Pat
  , quoteType :: String -> Q Type
  , quoteDec  :: String -> Q [Dec]
  }
```
Logika yang mengevaluasi, menyambung, dan mengintrospeksi nilai-nilai pada waktu kompilasi tertanam dalam monad Q, yang memiliki fungsi runQyang dapat digunakan untuk mengevaluasi konteksnya. Fungsi-fungsi monad ini tertanam secara mendalam dalam implementasi GHC.
```
runQ :: Quasi m => Q a -> m a
runIO :: IO a -> Q a
```
Seperti sebelumnya, TemplateHaskell menyediakan kemampuan untuk mengangkat nilai Haskell ke dalam kuantitas AST-nya di dalam ekspresi yang dikutip menggunakan kelas tipe Lift.
```
class Lift t where
  lift :: t -> Q Exp

instance Lift Integer where
  lift x = return (LitE (IntegerL x))

instance Lift Int where
  lift x= return (LitE (IntegerL (fromIntegral x)))

instance Lift Char where
  lift x = return (LitE (CharL x))

instance Lift Bool where
  lift True  = return (ConE trueName)
  lift False = return (ConE falseName)

instance Lift a => Lift (Maybe a) where
  lift Nothing  = return (ConE nothingName)
  lift (Just x) = liftM (ConE justName `AppE`) (lift x)

instance Lift a => Lift [a] where
  lift xs = do { xs' <- mapM lift xs; return (ListE xs') }
```
Dalam banyak kasus, Template Haskell dapat digunakan secara interaktif untuk mengeksplorasi bentuk AST dari berbagai sintaks Haskell.
```
λ: runQ [e| \x -> x |]
LamE [VarP x_2] (VarE x_2)

λ: runQ [d| data Nat = Z | S Nat |]
[DataD [] Nat_0 [] [NormalC Z_2 [],NormalC S_1 [(NotStrict,ConT Nat_0)]] []]

λ: runQ [p| S (S Z)|]
ConP Singleton.S [ConP Singleton.S [ConP Singleton.Z []]]

λ: runQ [t| Int -> [Int] |]
AppT (AppT ArrowT (ConT GHC.Types.Int)) (AppT ListT (ConT GHC.Types.Int))

λ: let g = $(runQ [| \x -> x |])

λ: g 3
3
```
Dengan menggunakan Language.Haskell.TH, kita dapat menyusun AST Haskell elemen demi elemen, tetapi tetap tunduk pada logika kustom kita sendiri untuk menghasilkan kode. Namun, ini bisa agak sulit karena bahasa sumber (disebut HsSyn) untuk Haskell sangat besar, terdiri dari sekitar 100 node dalam AST-nya, yang banyak di antaranya bergantung pada keadaan pragma bahasa.
```
-- builds the function (f = \(a,b) -> a)
f :: Q [Dec]
f = do
  let f = mkName "f"
  a <- newName "a"
  b <- newName "b"
  return [ FunD f [ Clause [TupP [VarP a, VarP b]] (NormalB (VarE a)) [] ] ]
my_id :: a -> a
my_id x = $( [| x |] )

main = print (my_id "Hello Haskell!")
```
Sebagai alat debugging, akan sangat berguna untuk dapat menampilkan informasi yang diwujudkan (reified information) untuk simbol tertentu secara interaktif; untuk melakukannya, ada sedikit trik sederhana.
```
{-# LANGUAGE QuasiQuotes #-}
{-# LANGUAGE TemplateHaskell #-}

import Language.Haskell.TH
import Text.Show.Pretty (ppShow)

introspect :: Name -> Q Exp
introspect n = do
  t <- reify n
  runIO $ putStrLn $ ppShow t
  [|return ()|]
λ: $(introspect 'id)
VarI
  GHC.Base.id
  (ForallT
     [ PlainTV a_1627405383 ]
     []
     (AppT (AppT ArrowT (VarT a_1627405383)) (VarT a_1627405383)))
  Nothing
  (Fixity 9 InfixL)


λ: $(introspect ''Maybe)
TyConI
  (DataD
     []
     Data.Maybe.Maybe
     [ PlainTV a_1627399528 ]
     [ NormalC Data.Maybe.Nothing []
     , NormalC Data.Maybe.Just [ ( NotStrict , VarT a_1627399528 ) ]
     ]
     [])
import Language.Haskell.TH

foo :: Int -> Int
foo x = x + 1

data Bar

fooInfo :: InfoQ
fooInfo = reify 'foo

barInfo :: InfoQ
barInfo = reify ''Bar
$( [d| data T = T1 | T2 |] )

main = print [T1, T2]
```
Penyambungan ditunjukkan oleh $(f)sintaks untuk tingkat ekspresi dan pada tingkat teratas hanya dengan memanggil fungsi templat Haskell. Menjalankan GHC -ddump-splicesmenunjukkan kode kita disambungkan pada lokasi spesifik dalam AST pada waktu kompilasi.
```
$(f)

template_haskell_show.hs:1:1: Splicing declarations
    f
  ======>
    template_haskell_show.hs:8:3-10
    f (a_a5bd, b_a5be) = a_a5bd
{-# LANGUAGE QuasiQuotes #-}
{-# LANGUAGE TemplateHaskell #-}

module Splice where

import Language.Haskell.TH
import Language.Haskell.TH.Syntax

spliceF :: Q [Dec]
spliceF = do
  let f = mkName "f"
  a <- newName "a"
  b <- newName "b"
  return [ FunD f [ Clause [VarP a, VarP b] (NormalB (VarE a)) [] ] ]

spliceG :: Lift a => a -> Q [Dec]
spliceG n = runQ [d| g a = n |]
{-# LANGUAGE TemplateHaskell #-}

import Splice

spliceF
spliceG "argument"

main = do
  print $ f 1 2
  print $ g ()
```
Pada titik penyambungan, semua variabel dan tipe yang digunakan harus berada dalam cakupan, sehingga harus muncul setelah deklarasinya di dalam modul. Akibatnya, kita seringkali harus secara mental mengurutkan kode kita secara topologis saat menggunakan TemplateHaskell sehingga deklarasi didefinisikan secara berurutan.  

Lihat: Template Haskell AST  

__Antikutipan__  
Dengan memperluas konsep kuotasi semu kita dari atas, sekarang kita memiliki mekanisme TemplateHaskell, kita dapat mengimplementasikan kelas logika yang sama yang digunakannya untuk memasukkan nilai Haskell dan mengambil nilai Haskell melalui pencocokan pola pada ekspresi templat.
```
{-# LANGUAGE QuasiQuotes #-}
{-# LANGUAGE TemplateHaskell #-}
{-# LANGUAGE DeriveDataTypeable #-}

module Antiquote where

import Data.Generics
import Language.Haskell.TH
import Language.Haskell.TH.Quote

import Text.Parsec
import Text.Parsec.String (Parser)
import Text.Parsec.Language (emptyDef)

import qualified Text.Parsec.Expr as Ex
import qualified Text.Parsec.Token as Tok

data Expr
  = Tr
  | Fl
  | Zero
  | Succ Expr
  | Pred Expr
  | Antiquote String
  deriving (Eq, Show, Data, Typeable)

lexer :: Tok.TokenParser ()
lexer = Tok.makeTokenParser emptyDef

parens :: Parser a -> Parser a
parens = Tok.parens lexer

reserved :: String -> Parser ()
reserved = Tok.reserved lexer

identifier :: Parser String
identifier = Tok.identifier lexer

semiSep :: Parser a -> Parser [a]
semiSep = Tok.semiSep lexer

reservedOp :: String -> Parser ()
reservedOp = Tok.reservedOp lexer

oper s f assoc = Ex.Prefix (reservedOp s >> return f)

table = [ oper "succ" Succ Ex.AssocLeft
        , oper "pred" Pred Ex.AssocLeft
        ]

expr :: Parser Expr
expr = Ex.buildExpressionParser [table] factor

true, false, zero :: Parser Expr
true  = reserved "true" >> return Tr
false = reserved "false" >> return Fl
zero  = reservedOp "0" >> return Zero

antiquote :: Parser Expr
antiquote = do
  char '$'
  var <- identifier
  return $ Antiquote var

factor :: Parser Expr
factor = true
      <|> false
      <|> zero
      <|> antiquote
      <|> parens expr

contents :: Parser a -> Parser a
contents p = do
  Tok.whiteSpace lexer
  r <- p
  eof
  return r

parseExpr :: String -> Either ParseError Expr
parseExpr s = parse (contents expr) "<stdin>" s


class Expressible a where
  express :: a -> Expr

instance Expressible Expr where
  express = id

instance Expressible Bool where
  express True = Tr
  express False = Fl

instance Expressible Integer where
  express 0 = Zero
  express n = Succ (express (n - 1))


exprE :: String -> Q Exp
exprE s = do
  filename <- loc_filename `fmap` location
  case parse (contents expr) filename s of
    Left err -> error (show err)
    Right exp -> dataToExpQ (const Nothing `extQ` antiExpr) exp

exprP :: String -> Q Pat
exprP s = do
  filename <- loc_filename `fmap` location
  case parse (contents expr) filename s of
    Left err -> error (show err)
    Right exp -> dataToPatQ (const Nothing `extQ` antiExprPat) exp

-- antiquote RHS
antiExpr :: Expr -> Maybe (Q Exp)
antiExpr (Antiquote v) = Just embed
  where embed = [| express $(varE (mkName v)) |]
antiExpr _ = Nothing

-- antiquote LHS
antiExprPat :: Expr -> Maybe (Q Pat)
antiExprPat (Antiquote v) = Just $ varP (mkName v)
antiExprPat _ = Nothing

mini :: QuasiQuoter
mini = QuasiQuoter exprE exprP undefined undefined
{-# LANGUAGE QuasiQuotes #-}

import Antiquote

-- extract
a :: Expr -> Expr
a [mini|succ $x|] = x

b :: Expr -> Expr
b [mini|succ $x|] = [mini|pred $x|]

c :: Expressible a => a -> Expr
c x = [mini|succ $x|]

d :: Expr
d = c (8 :: Integer)
-- Succ (Succ (Succ (Succ (Succ (Succ (Succ (Succ Zero)))))))

e :: Expr
e = c True
-- Succ Tr
```

__Keluarga Tipe Bertemplat__  
Sama seperti pada level nilai, kita dapat membangun konstruksi level tipe dengan menyusun AST-nya.
```
Type          AST
----------    ----------
t1 -> t2      ArrowT `AppT` t2 `AppT` t2
[t]           ListT `AppT` t
(t1,t2)       TupleT 2 `AppT` t1 `AppT` t2
```
Sebagai contoh, pertimbangkan bahwa aritmatika tingkat tipe masih agak tidak lengkap di GHC 7.6, tetapi seringkali ada kasus di mana rentang angka tingkat tipe bukanlah himpunan lengkap bilangan bulat, melainkan himpunan angka yang terbatas. Kita dapat mendefinisikan operasi dengan keluarga tipe alih-alih menggunakan definisi induktif (yang seringkali membutuhkan pembuktian manual) dan cukup menghitung seluruh domain argumen ke keluarga tipe dan memetakannya ke beberapa hasil yang dihitung pada waktu kompilasi.   

Sebagai contoh, operator modulus akan sulit diimplementasikan pada tingkat tipe, tetapi sebagai gantinya kita dapat menggunakan enumFamilyfungsi untuk menyisipkan tipe keluarga yang hanya menghitung semua kemungkinan pasangan angka hingga kedalaman yang diinginkan.
```
module EnumFamily where
import Language.Haskell.TH

enumFamily :: (Integer -> Integer -> Integer)
           -> Name
           -> Integer
           -> Q [Dec]
enumFamily f bop upper = return decls
  where
    decls = do
      i <- [1..upper]
      j <- [2..upper]
      return $ TySynInstD bop (rhs i j)

    rhs i j = TySynEqn
      [LitT (NumTyLit i), LitT (NumTyLit j)]
      (LitT (NumTyLit (i `f` j)))
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE TemplateHaskell #-}
{-# LANGUAGE TypeFamilies #-}

import Data.Proxy
import EnumFamily
import GHC.TypeLits hiding (Mod)

type family Mod (m :: Nat) (n :: Nat) :: Nat

type family Add (m :: Nat) (n :: Nat) :: Nat

type family Pow (m :: Nat) (n :: Nat) :: Nat

enumFamily mod ''Mod 10

enumFamily (+) ''Add 10

enumFamily (^) ''Pow 10

a :: Integer
a = natVal (Proxy :: Proxy (Mod 6 4))

-- 2

b :: Integer
b = natVal (Proxy :: Proxy (Pow 3 (Mod 6 4)))
-- 9

--    enumFamily mod ''Mod 3
--  ======>
--    template_typelevel_splice.hs:7:1-14
--    type instance Mod 2 1 = 0
--    type instance Mod 2 2 = 0
--    type instance Mod 2 3 = 2
--    type instance Mod 3 1 = 0
--    type instance Mod 3 2 = 1
--    type instance Mod 3 3 = 0
--    ...
```
Dalam praktiknya, GHC tampaknya tidak masalah dengan deklarasi type-family yang sangat besar, meskipun waktu kompilasi mungkin sedikit meningkat sebagai akibatnya.  
Pustaka singleton juga menyediakan cara untuk mengotomatiskan proses ini dengan memungkinkan kita menulis deklarasi yang tampaknya berada pada level nilai di dalam quasiquoter dan kemudian mempromosikan logika tersebut ke level tipe. Misalnya, jika kita ingin menulis fungsi map pada level nilai dan level tipe untuk HList kita, biasanya ini akan melibatkan banyak kode berulang, tetapi sekarang dapat dinyatakan dengan sangat ringkas.
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE FlexibleContexts #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE GADTs #-}
{-# LANGUAGE KindSignatures #-}
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE QuasiQuotes #-}
{-# LANGUAGE StandaloneDeriving #-}
{-# LANGUAGE TemplateHaskell #-}
{-# LANGUAGE TypeFamilies #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE TypeSynonymInstances #-}
{-# LANGUAGE UndecidableInstances #-}

import Data.Singletons
import Data.Singletons.TH

$( promote
     [d|
       map :: (a -> b) -> [a] -> [b]
       map _ [] = []
       map f (x : xs) = f x : map f xs
       |]
 )

infixr 5 :::

data HList (ts :: [*]) where
  Nil :: HList '[]
  (:::) :: t -> HList ts -> HList (t ': ts)

-- TypeLevel
-- MapJust :: [*] -> [Maybe *]
type MapJust xs = Map Maybe xs

-- Value Level
-- mapJust :: [a] -> [Maybe a]
mapJust :: HList xs -> HList (MapJust xs)
mapJust Nil = Nil
mapJust (x ::: xs) = Just x ::: mapJust xs

type A = [Bool, String, Double, ()]

a :: HList A
a = True ::: "foo" ::: 3.14 ::: () ::: Nil

example1 :: HList (MapJust A)
example1 = mapJust a

-- example1 reduces to example2 when expanded
example2 :: HList [Maybe Bool, Maybe String, Maybe Double, Maybe ()]
example2 = Just True ::: Just "foo" ::: Just 3.14 ::: Just () ::: Nil
```

__Kelas Tipe Template__  
Mungkin penggunaan Template Haskell yang paling umum adalah pembuatan instance type-class secara otomatis. Bayangkan jika kita ingin menulis kelas Pretty printing sederhana untuk struktur data datar yang menurunkan metode ppr berdasarkan nama konstruktor dalam AST, kita dapat menulis instance sederhana.
```
{-# LANGUAGE QuasiQuotes #-}
{-# LANGUAGE TemplateHaskell #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE FlexibleContexts #-}

module Class where

import Language.Haskell.TH

class Pretty a where
  ppr :: a -> String

normalCons :: Con -> Name
normalCons (NormalC n _) = n

getCons :: Info -> [Name]
getCons cons = case cons of
    TyConI (DataD    _ _ _ tcons _) -> map normalCons tcons
    con -> error $ "Can't derive for:" ++ (show con)

pretty :: Name -> Q [Dec]
pretty dt = do
  info <- reify dt
  Just cls <- lookupTypeName "Pretty"
  let datatypeStr = nameBase dt
  let cons = getCons info
  let dtype = mkName (datatypeStr)
  let mkInstance xs =
        InstanceD
        []                              -- Context
        (AppT
          (ConT cls)                    -- Instance
          (ConT dtype))                 -- Head
        [(FunD (mkName "ppr") xs)]      -- Methods
  let methods = map cases cons
  return $ [mkInstance methods]

-- Pattern matches on the ``ppr`` method
cases :: Name -> Clause
cases a = Clause [ConP a []] (NormalB (LitE (StringL (nameBase a)))) []
```
Dalam file terpisah, panggil instance yang bagus di tingkat atas, dan dengan --ddump-splicejika kita ingin melihat instance kelas yang telah digabungkan.
```
{-# LANGUAGE QuasiQuotes #-}
{-# LANGUAGE TemplateHaskell #-}

import Class

data PlatonicSolid
  = Tetrahedron
  | Cube
  | Octahedron
  | Dodecahedron
  | Icosahedron

pretty ''PlatonicSolid

main :: IO ()
main = do
  putStrLn (ppr Octahedron)
  putStrLn (ppr Dodecahedron)
```

__String Multibaris__  
Haskell tidak memiliki dukungan bahasa untuk literal string multi-baris, meskipun kita dapat meniru hal ini dengan menggunakan quasiquoter. Literal String yang dihasilkan kemudian dikonversi menggunakan toString menjadi tipe hasil apa pun yang diinginkan.
```
{-# LANGUAGE TemplateHaskell #-}

module Multiline (s) where

import Data.String
import Language.Haskell.TH.Quote

s :: QuasiQuoter
s = QuasiQuoter
  { quoteExp  = (\a -> [|fromString a|]) . trim
  , quotePat  = \_ -> fail "illegal raw string QuasiQuote"
  , quoteType = \_ -> fail "illegal raw string QuasiQuote"
  , quoteDec  = \_ -> fail "illegal raw string QuasiQuote"
  }

trim :: String -> String
trim ('\n':xs) = xs
trim xs = xs
```
Di modul terpisah, kita kemudian dapat mengaktifkan Quasiquotes dan menyematkan string tersebut.
```
{-# LANGUAGE QuasiQuotes #-}

import Multiline (s)
import qualified Data.Text as T

foo :: T.Text
foo = [s|
This
is
my
multiline
string
|]
```

__File Jalur__  
Seringkali diperlukan untuk menyematkan hash versi Git spesifik dari sebuah build di dalam file yang dapat dieksekusi. Dengan menggunakan git-embed, kompiler akan secara efektif menjalankan perintah baris perintah untuk mengambil informasi versi dari repositori Git CWD dan menggunakan Template Haskell untuk mendefinisikan penyematan informasi ini pada saat kompilasi. Hal ini seringkali berguna untuk menyematkan --version informasi dalam antarmuka baris perintah ke program atau layanan Anda.  

Contoh ini juga menggunakan Paths_pkgnamemodul Cabal selama waktu kompilasi yang berisi beberapa fungsi untuk menanyakan jalur target dan file data yang disertakan untuk proyek Cabal. Ini dapat disertakan dalam exposed-modulespaket agar dapat diakses langsung oleh proyek, jika tidak, secara otomatis ditempatkan di other-modules.
```
version :: Version
getBinDir :: IO FilePath 
getLibDir :: IO FilePath 
getDataDir :: IO FilePath
getLibexecDir :: IO FilePath
getSysconfDir :: IO FilePath
getDataFileName :: FilePath -> IO FilePath
```
Berikut contoh penggunaan untuk menanyakan metadata Git ke dalam biner yang telah dikompilasi dari sebuah proyek menggunakan git-embed paket ini:
```
{-# LANGUAGE TemplateHaskell #-}

import Git.Embed
import Data.Version
import Paths_myprog

gitRev :: String
gitRev = $(embedGitShortRevision)

gitBranch :: String
gitBranch = $(embedGitBranch)

ver :: String
ver = showVersion Paths_myprog.version
```

__Kategori__  
__Apakah saya perlu mempelajari Teori Kategori?__  
Jawaban singkat: Tidak . Sebagian besar ide teori kategori sebenarnya tidak dapat diterapkan pada penulisan kode Haskell.  

Jawaban panjangnya: Sebenarnya tidak mutlak diperlukan untuk mempelajarinya, tetapi memang hanya sedikit hal dalam hidup yang mutlak diperlukan. Mempelajari topik baru dan cara berpikir baru tentang masalah hanya akan memperkaya pemikiran Anda dan memberi Anda cara berpikir baru tentang kode dan abstraksi. Teori kategori tidak akan pernah membantu Anda menulis aplikasi web dengan lebih baik, tetapi mungkin memberi Anda wawasan tentang masalah yang bersifat aljabar. Sebagian kecil programmer Haskell menganut filosofi bahwa teori kategori dapat menjadi inspirasi untuk abstraksi tertentu, tetapi sebagian besar tidak.  

Pemahaman tentang aljabar abstrak, dan konvensi untuk membahas struktur aljabar dan penalaran persamaan dengan hukum sangat penting untuk Haskell modern dan kita akan membahas hal-hal ini hingga ke beberapa teori kategori dasar.  

__Aljabar Abstrak__  
Teori aljabar yang diajarkan di tingkat yang lebih tinggi menggeneralisasi gagasan aritmatika untuk beroperasi pada struktur yang lebih umum daripada bilangan sederhana. Struktur ini disebut himpunan dan merupakan gagasan yang sangat luas tentang cara-cara umum untuk menggambarkan kelompok objek matematika yang dapat disamakan dan dikelompokkan. Di atas himpunan-himpunan ini kita dapat mendefinisikan cara-cara menggabungkan dan mengoperasikan elemen-elemen himpunan tersebut. Gagasan aritmatika yang digeneralisasi ini dijelaskan dalam istilah operasi dan . Operasi yang membawa elemen-elemen suatu himpunan ke himpunan yang sama dikatakan tertutup dalam himpunan tersebut. Ketika membahas operasi, kita menggunakan konvensi:  
- Properti - Predikat yang melekat pada nilai dan operasi atas suatu himpunan.
- Operasi Biner - Operasi yang memetakan dua elemen.
- Operasi Unary - Operasi yang memetakan satu elemen tunggal.
- Konstanta - Nilai spesifik dengan properti spesifik dalam suatu himpunan.
- Relasi - Pasangan elemen dalam suatu himpunan.

Operasi biner adalah generalisasi dari operasi seperti perkalian dan penjumlahan. Operasi ini memetakan dua elemen dari suatu himpunan ke elemen lain dari himpunan tersebut. Operasi uner memetakan satu elemen dari suatu himpunan ke satu elemen tunggal dari himpunan tersebut. Operasi ternary memetakan tiga elemen. Operasi tingkat yang lebih tinggi biasanya tidak diberi nama khusus.  

Konstanta adalah elemen spesifik dari suatu himpunan, yang menggeneralisasi nilai-nilai seperti 0 dan 1 yang memiliki hukum spesifik terkait dengan operasi yang didefinisikan pada himpunan tersebut.  

Sifat-sifat tertentu muncul begitu sering sehingga kita biasanya menyebut sifat-sifat tersebut dengan istilah aljabar. Istilah-istilah ini diambil dari konsep aljabar abstrak yang setara. Beberapa hukum aljabar umum didefinisikan dalam tabel di bawah ini.  

Asosiativitas  
Persamaan:  

a  × ( b  ×  c ) = ( a  ×  b ) ×  c  

Haskell:  
`a `op` (b `op` c) = (a `op` b) `op` c  `

Predikat Haskell:
```
associative :: Eq a => (a -> a -> a) -> a -> a -> a -> Bool
associative op x y z  =  (x `op` y) `op` z == x `op` (y `op` z)
```
Komutativitas  
Persamaan:  

a  ×  b  =  b  ×  a  

Haskell:  
`a `op` b = b `op` a`  

Predikat Haskell:
```
commutative :: Eq a => (b -> b -> a) -> b -> b -> Bool
commutative op x y  =  x `op` y == y `op` x
```
Satuan  
Persamaan:  

a  ×  e  =  a  

e  ×  a  =  a  

Haskell:
```
a `op` e = a
e `op` a = a
```
Predikat Haskell:
```
leftIdentity :: Eq a => (b -> a -> a) -> b -> a -> Bool
leftIdentity op y x  =  y `op` x == x

rightIdentity :: Eq a => (a -> b -> a) -> b -> a -> Bool
rightIdentity op y x  =  x `op` y == x

identity :: Eq a => (a -> a -> a) -> a -> a -> Bool
identity op x y  =  leftIdentity op x y &&  rightIdentity op x y
```
Inversi  
Persamaan:  

a  − 1  ×  a  =  e  

a  ×  a  − 1  =  e  

Haskell:  
```
(inv a) `op` a = e
a `op` (inv a) = e
```
Predikat Haskell:
```
leftInverse :: Eq a => (b -> b -> a) -> (b -> b) -> a -> b -> Bool
leftInverse op inv y x  =  inv x `op` x == y

rightInverse :: Eq a => (b -> b -> a) -> (b -> b) -> a -> b -> Bool
rightInverse op inv y x  =  x `op` inv x == y

inverse :: Eq a => (b -> b -> a) -> (b -> b) -> a -> b -> Bool
inverse op inv y x  =  leftInverse op inv y x && rightInverse op inv y x
```
Nol  
Persamaan:  

a  × 0 = 0  

0 ×  a  = 0  

Haskell
```
a `op` e = e
e `op` a = e
```
Predikat Haskell:
```
leftZero :: Eq a => (a -> a -> a) -> a -> a -> Bool
leftZero  =  flip . rightIdentity

rightZero :: Eq a => (a -> a -> a) -> a -> a -> Bool
rightZero  =  flip . leftIdentity

zero :: Eq a => (a -> a -> a) -> a -> a -> Bool
zero op x y  =  leftZero op x y  &&  rightZero op x y
```
Linearitas  

Persamaan:  

f ( x  +  y ) =  f ( x ) +  f ( y )

Haskell:  
`f (x `op` y) = f x `op` f y`  

Predikat Haskell:
```
linear :: Eq a => (a -> a) -> (a -> a -> a) -> a -> a -> Bool
linear f (#) x y = f (x # y) == ((f x) # (f y))
```
Idempotensi  
Persamaan:  

f ( f ( x )) =  f ( x )  

f (f x) = f x  

Predikat Haskell:
```
idempotent :: Eq a => (a -> a) -> a -> Bool
idempotent f x = f (f x)
```
Distributivitas  
Persamaan:  

a  × ( b  +  c ) = ( a  ×  b ) + ( a  ×  c )  

( b  +  c ) ×  a  = ( b  ×  a ) + ( c  ×  a )  

Haskell:
```
a `f` (b `g` c) = (a `f` b) `g` (a `f` c)
(b `g` c) `f` a = (b `f` a) `g` (c `f` a)
```
Predikat Haskell:
```
leftDistributive :: Eq a => (a -> b -> a) -> (a -> a -> a) -> b -> a -> a -> Bool
leftDistributive ( # ) op x y z  =  (y `op` z) # x == (y # x) `op` (z # x)

rightDistributive :: Eq a => (b -> a -> a) -> (a -> a -> a) -> b -> a -> a -> Bool
rightDistributive ( # ) op x y z  =  x # (y `op` z) == (x # y) `op` (x # z)

distributivity :: Eq a => (a -> a -> a) -> (a -> a -> a) -> a -> a -> a -> Bool
distributivity op op' x y z = op (op' x y) z == op' (op x z) (op y z)
                           && op x (op' y z) == op' (op x y) (op x z)
```                           
Antikomutativitas  
Persamaan:  

a  ×  b  = ( b  ×  a )  − 1  

Haskell:  

a `op` b = inv (b `op` a)  

Predikat Haskell:
```
anticommutative :: Eq a => (a -> a) -> (a -> a -> a) -> a -> a -> Bool
anticommutative inv op x y  =  x `op` y == inv (y `op` x)
```
Homomorfisme  
Persamaan:  

f ( x  ×  y ) =  f ( x ) +  f ( y )  

Haskell:  

f (a `op0` b) = (f a) `op1` (f b)  

Predikat Haskell:
```
homomorphism :: Eq a =>
   (b -> a) -> (b -> b -> b) -> (a -> a -> a) -> b -> b -> Bool
homomorphism f op0 op1 x y  =  f (x `op0` y) == f x `op1` f y
```
Kombinasi dari sifat-sifat ini pada berbagai fungsi memunculkan sistem relasi tingkat tinggi yang berulang kali muncul dalam pemrograman fungsional, dan setelah kita mengenalinya, kita dapat melakukan abstraksi di atasnya. Misalnya, monoid adalah kombinasi dari sebuah unit dan sebuah operasi asosiatif tunggal pada suatu himpunan nilai.  

Anda akan sering melihat notasi ini dalam bentuk tupel. Di mana suatu himpunan S(disebut pembawa ) akan diperkaya dengan berbagai operasi dan elemen yang tertutup terhadap himpunan tersebut. Misalnya, semigrup adalah himpunan yang dilengkapi dengan operasi biner tertutup asosiatif. Jika Anda menambahkan elemen identitas eke semigrup, Anda akan mendapatkan monoid.  
| Struktur | Notasi |
| :--- | :--- |
| Semigroup | `(S, •)` |
| Monoid | `(S, •, e)` |
| Monad | `(S, μ, η)` |  

__Kategori__  
Struktur paling dasar adalah kategori yang merupakan struktur aljabar dari objek ( Obj) dan morfisme ( Hom) dengan struktur bahwa morfisme tersusun secara asosiatif dan adanya morfisme identitas untuk setiap objek. Sebuah kategori didefinisikan sepenuhnya berdasarkan:  
- Elemen
- Morfisme
- Operasi Komposisi

Morfisme f yang ditulis sebagai f  :  x  →  y adalah abstraksi dari konsep aljabar homomorfisme. Morfisme ini merupakan panah antara dua objek dalam kategori x dan y yang masing-masing disebut domain dan kodomain . Himpunan semua morfisme antara dua elemen x dan y yang diberikan disebut himpunan hom dan ditulis Hom( x ,  y ) .  

Dalam Haskell, dengan polimorfisme jenis yang diaktifkan, kita dapat menuliskan kategori umum yang diparameterisasi oleh variabel tipe "c" untuk kategori. Ini adalah contoh Haskkategori tipe Haskell dengan fungsi antar tipe sebagai morfisme.
```
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE TypeSynonymInstances #-}

import Prelude hiding ((.), id)

-- Morphisms
type (a ~> b) c = c a b

class Category (c :: k -> k -> *) where
  id :: (a ~> a) c
  (.) :: (y ~> z) c -> (x ~> y) c -> (x ~> z) c

type Hask = (->)

instance Category Hask where
  id x = x
  (f . g) x = f (g x)
```
Kategori menarik karena menunjukkan berbagai sifat komposisi dan cara di mana berbagai elemen dalam kategori dapat disusun dan ditulis ulang sambil tetap mempertahankan beberapa invarian tentang program tersebut.  

Beberapa orang yang cerewet dan menyebalkan terkadang mempermasalahkan hal ini karena dianggap bukan "kategori yang sebenarnya" sebab semua nilai Haskell berpotensi dihuni oleh tipe dasar yang melanggar beberapa aturan komposisi. Ini sebagian besar hanya kritik kecil yang tidak penting, dan demi diskusi, kita akan mempertimbangkan "Haskell ideal" yang tidak memiliki sifat ini.  

__Isomorfisme__  
Dua objek dalam suatu kategori dikatakan isomorfik jika kita dapat membangun suatu morfisme dengan invers dua sisi yang mengubah struktur suatu objek ke bentuk lain dan kembali ke dirinya sendiri ketika diinverskan.
```
f  :: a -> b
f' :: b -> a
```
Sehingga:
```
f  . f' = id
f' . f  = id
```
Sebagai contoh, tipe Either () adan Maybe abersifat isomorfik.
```
{-# LANGUAGE ExplicitForAll #-}

data Iso a b = Iso { to :: a -> b, from :: b -> a }

f :: forall a. Maybe a -> Either () a
f (Just a) = Right a
f Nothing  = Left ()

f' :: forall a. Either () a -> Maybe a
f' (Left _)  = Nothing
f' (Right a) = Just a

iso :: Iso (Maybe a) (Either () a)
iso = Iso f f'

data V = V deriving Eq

ex1 = f  (f' (Right V)) == Right V
ex2 = f' (f  (Just V))  == Just V

data Iso a b = Iso { to :: a -> b, from :: b -> a }

instance Category Iso where
  id = Iso id id
  (Iso f f') . (Iso g g') = Iso (f . g) (g' . f')
```

__Dualitas__  
Salah satu ide sentralnya adalah gagasan dualitas, yaitu membalikkan beberapa struktur internal menghasilkan struktur baru dengan himpunan teorema "cermin". Dual dari suatu kategori membalikkan arah morfisme yang membentuk kategori C Op .
```
import Control.Category
import Prelude hiding ((.), id)

newtype Op a b = Op (b -> a)

instance Category Op where
  id = Op id
  (Op f) . (Op g) = Op (g . f)
```
Lihat:  
- Dualitas untuk Haskell

__Functor__  
Functor adalah pemetaan antara objek dan morfisme kategori yang mempertahankan identitas dan komposisi.
```
{-# LANGUAGE MultiParamTypeClasses #-}
{-# LANGUAGE TypeSynonymInstances #-}

import Control.Category
import Prelude hiding (Functor, fmap, id)

class (Category c, Category d) => Functor c d t where
  fmap :: c a b -> d (t a) (t b)

type Hask = (->)

instance Functor Hask Hask [] where
  fmap f [] = []
  fmap f (x : xs) = f x : (fmap f xs)
  
fmap id ≡ id
fmap (a . b) ≡ (fmap a) . (fmap b)
```

__Transformasi Alami__  
Transformasi alami adalah pemetaan antar fungsi yang invarian terhadap pertukaran urutan komposisi morfisme.  
`type Nat f g = forall a. f a -> g a`  

Sehingga untuk transformasi alami hkita memiliki:  
`fmap f . h ≡ h . fmap f`  

Contoh paling sederhana adalah antara tipe ( f = List) dan ( ).g = Maybe
```
headMay :: forall a. [a] -> Maybe a
headMay []     = Nothing
headMay (x:xs) = Just x
```
Terlepas dari bagaimana kita mengejarnya safeHead, kita akan sampai pada hasil yang sama.
```
fmap f (headMay xs) ≡ headMay (fmap f xs)
fmap f (headMay [])
= fmap f Nothing
= Nothing

headMay (fmap f [])
= headMay []
= Nothing
fmap f (headMay (x:xs))
= fmap f (Just x)
= Just (f x)

headMay (fmap f (x:xs))
= headMay [f x]
= Just (f x)
```
Atau pertimbangkan Functor (->).
```
f :: (Functor t)
  => (->) a b
  -> (->) (t a) (t b)
f = fmap

g :: (b -> c)
  -> (->) a b
  -> (->) a c
g = (.)

c :: (Functor t)
  => (b -> c)
  -> (->) (t a) (t b)
  -> (->) (t a) (t c)
c = f . g
f . g x = c x . g
```
Sebagian besar kekuatan ekspresif tipe Haskell berasal dari fakta menarik bahwa, dengan beberapa catatan, fungsi polimorfik Haskell merupakan transformasi alami.  

Lihat: Anda Bisa Mendefinisikan Transformasi Alami  

__Kategori Kleisli__  
Komposisi Kleisli (yaitu Ikan Kleisli) didefinisikan sebagai:
```
(>=>) :: Monad m => (a -> m b) -> (b -> m c) -> a -> m c
f >=> g ≡ \x -> f x >>= g

(<=<) :: Monad m => (b -> m c) -> (a -> m b) -> a -> m c
(<=<) = flip (>=>)
```
Hukum monad yang dinyatakan dalam kategori Kleisli dari sebuah monad mdinyatakan jauh lebih simetris sebagai satu hukum asosiatif dan dua hukum identitas.
```
(f >=> g) >=> h ≡ f >=> (g >=> h)
return >=> f ≡ f
f >=> return ≡  f
```
Sederhananya, hukum monad di atas hanyalah hukum kategori dalam kategori Kleisli.
```
{-# LANGUAGE TypeOperators #-}
{-# LANGUAGE ExplicitForAll #-}

import Control.Monad
import Control.Category
import Prelude hiding ((.))

-- Kleisli category
newtype Kleisli m a b = K (a -> m b)

-- Kleisli morphisms ( a -> m b )
type (a :~> b) m = Kleisli m a b

instance Monad m => Category (Kleisli m) where
  id            = K return
  (K f) . (K g) = K (f <=< g)


just :: (a :~> a) Maybe
just = K Just

left :: forall a b. (a :~> b) Maybe -> (a :~> b) Maybe
left f = just . f

right :: forall a b. (a :~> b) Maybe -> (a :~> b) Maybe
right f = f . just
```
Misalnya, Justhanyalah sebuah morfisme identitas dalam kategori Kleisli dari Maybemonad.
```
Just >=> f ≡ f
f >=> Just ≡ f
```

__Kategori Monoidal__  
Di atas struktur kategori dasar, terdapat objek tingkat lebih tinggi lainnya yang dapat dibangun untuk memperkaya kategori dengan operasi tambahan.  
- **Bifunctor** — Functor yang domainnya merupakan hasil perkalian dua kategori.
- **Kategori monoidal** — Kategori yang memiliki hasil perkalian tensor dan objek satuan.
- **Kategori monoidal terjalin** — Kategori yang memiliki hasil perkalian tensor dan operasi braid yang menukar elemen dalam hasil perkalian tensor tersebut.
- **Kategori monoidal Cartesian** — Kategori monoidal dengan hasil perkalian biner dan diagonal.
- **Kategori tertutup Cartesian** — Kategori monoidal dengan objek terminal, hasil perkalian biner, dan objek eksponensial.  
```
{-# LANGUAGE FlexibleContexts #-}
{-# LANGUAGE FlexibleInstances #-}
{-# LANGUAGE FunctionalDependencies #-}

import Prelude hiding ((.))

class Category k where
  id :: k a a
  (.) :: k b c -> k a b -> k a c

class Category k => Bifunctor k p where
  bimap :: k a b -> k a' b' -> k (p a a') (p b b')

class Bifunctor k p => Associative k p where
  associate :: k (p (p a b) c) (p a (p b c))
  coassociate :: k (p a (p b c)) (p (p a b) c)

class Associative k p => Monoidal k p i | k p -> i where
  idl :: k (p i a) a
  idr :: k (p a i) a
  coidl :: k a (p i a)
  coidr :: k a (p a i)

class Braided k p where
  braid :: k (p a b) (p b a)

class (Monoidal k prod i, Braided k prod) => Cartesian k prod i | k -> prod i where
  fst :: k (prod a b) a
  snd :: k (prod a b) b
  diag :: k a (prod a a)
  (&&&) :: k a b -> k a c -> k a (prod b c)
  f &&& g = (f `bimap` g) . diag

class Cartesian k p i => CCC k p i e | k -> p i e where
  apply :: k (p (e a b) a) b
  curry :: k (p a b) c -> k a (e b c)
  uncurry :: k a (e b c) -> k (p a b) c
```
Contoh menara ini adalah dengan Hasksebagai (->)eksponensial, (,)sebagai hasil perkalian, dan ()sebagai objek satuan.
```
type Hask = (->)

instance Category (->) where
  id = Prelude.id
  (.) = (Prelude..)
 
instance Bifunctor (->) (,) where
  bimap f g = \(a,b) -> (f a,g b)
 
instance Associative (->) (,) where
  associate ((a,b),c) = (a,(b,c))
  coassociate (a,(b,c)) = ((a,b),c)
 
instance Monoidal (->) (,) () where
  idl ((),a) = a
  idr (a,()) = a
  coidl a = ((),a)
  coidr a = (a,())
 
instance Braided (->) (,) where
  braid (a,b) = (b,a)
 
instance Cartesian (->) (,) () where
  fst = Prelude.fst
  snd = Prelude.snd
  diag x = (x,x)

instance CCC (->) (,) () (->) where
  apply (f,a) = f a
  curry = Prelude.curry
  uncurry = Prelude.uncurry
```

__Sumber Daya Lebih Lanjut__  
Teori kategori adalah cabang matematika yang lengkap dan harus dipelajari secara independen dari Haskell dan pemrograman. Teks klasik yang relevan adalah "Category Theory" karya Awodey. Teks ini mengasumsikan latar belakang matematika tingkat sarjana.  
- Teori Kategori, Awodey

Dari perspektif pemrograman, terdapat beberapa kuliah dan sumber daya yang berorientasi pada pemrograman fungsional:  
- Teori Kategori untuk Programmer (PDF)
- Kuliah Teori Kategori untuk Programmer
- Dasar-dasar Teori Kategori

---
## Attribute  

- Konsepnya fokus pada GHC, ghcup, Cabal (new-build, dist-newstyle, PVP), Stack (stack.yaml, Stackage), Hpack (package.yaml), base, Prelude
  

---
## Example  
1. Instalasi & pindah versi GHC dengan ghcup Sesuai bagian __ghcup__ untuk memasang toolchain serta memilih versi kompiler di PATH:
```
curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh
source ~/.ghcup/env
ghcup install ghc 8.6.5
ghcup set ghc 8.8.1
ghcup install cabal
```
2. Sesuai bagian __Cabal__, dengan pemisahan exposed-modules, main-is, dan Test-Suite:
```
name:               mylibrary
version:            0.1
cabal-version:      >= 1.10
build-type:         Simple

library
    exposed-modules:
      Library.ExampleModule1
      Library.ExampleModule2
    build-depends:
      base >= 4 && < 5
    default-language: Haskell2010
    ghc-options: -O2 -Wall -fwarn-tabs

executable "example"
    build-depends:
        base >= 4 && < 5,
        mylibrary == 0.1
    default-language: Haskell2010
    main-is: Main.hs

Test-Suite test
  type: exitcode-stdio-1.0
  main-is: Test.hs
  default-language: Haskell2010
  build-depends:
      base >= 4 && < 5,
      mylibrary == 0.1
```
3. Mengambil paket lokal dari Git di cabal.project atau stack.yaml
```
packages: .

source-repository-package
    type: git
    location: https://github.com/hvr/HsYAML.git
    tag: e70cf0c171c9a586b62b3f75d72f1591e4e6aaa1
```
4. Sesuai bagian __Batasan Versi__ (batas bawah inklusif, batas atas mayor berikutnya, serta pengecekan versi GHC):
```
build-depends:
  base                >= 4.6  && <4.14,
  containers          >= 0.5  && <0.7,
  text                >= 1.2  && <1.3

if !impl(ghc >= 8.0)
  Build-Depends: fail >= 4.9 && <4.10
```
5. Sesuai bagian __Hpack__ agar tidak perlu menulis ulang daftar dependensi di banyak bagian:
```
name        : example
version     : 0.1.0
ghc-options : -Wall

dependencies:
  - base >= 4.9 && < 5
  - protolude
  - text

library:
  source-dirs: src
  exposed-modules:
    - Example

executable:
  main: Main.hs
  source-dirs: exe
  dependencies:
    - example

tests:
  spec:
    main: Test.hs
    source-dirs:
      - test
      - src
    dependencies:
      - example
      - tasty
      - tasty-hunit
```

---
## Security and Privacy  

Tidak ada

---
## Technical Summary  
- Manajemen paket: Cabal (new-build sejak 3.0) memakai store ter-hash di ~/.cabal/store, sedangkan Stack memakai snapshot/resolver Stackage dan extra-deps.
- Meta-konfigurasi & versi: Hpack menghasilkan .cabal dari package.yaml; PVP mengatur batas versi (>= dan < mayor berikutnya) serta cabal-bounds.
- Perubahan base: Kompatibilitas lintas versi dipengaruhi AMP, MFP, dan SMP; Prelude aktif otomatis kecuali NoImplicitPrelude.

---
## Spesifications  
- Arsitektur GHC: Linux (x86, x86_64, PowerPC), NetBSD (x86, PowerPC), OpenBSD x86, FreeBSD x86, macOS X Intel/PowerPC, Windows x86_64.
- Dependensi sistem Linux GHC: build-essential, libgmp-dev, libffi-dev, libncurses-dev, libtinfo5.
- Berkas konfigurasi: *.cabal, cabal.project, cabal.config, stack.yaml, package.yaml, .hlint.yaml, .ghci.

---
## Compability

| Alat / Komponen | Cocok? | Keterangan singkat |
| :--- | :--- | :--- |
| GHC + `ghcup` | Ya | Jalur utama pasang dan pindah versi GHC/Cabal. |
| Cabal & Stack | Bersyarat | Bisa berdampingan di level paket, tapi beda alur lock/resolver. |
| Hpack (`package.yaml`) | Ya | Nyambung ke Cabal dan Stack buat generate `.cabal`. |
| Git remote (`cabal.project` / `stack.yaml`) | Ya | Bisa tarik dependensi dari commit atau tag tertentu. |

---
## Reference  
- Haskell.org. (n.d.). Documentation. https://www.haskell.org/documentation/  

  



