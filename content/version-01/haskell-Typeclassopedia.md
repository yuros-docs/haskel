---
date: 2026-12-28T09:00:00+07:00
title: Typeclassopedia
group: 3D  
sorts: 59  
terms: "programing"
owner: Syah Bandan Nuzi
description: Description of the Haskell programming language, Typeclassopedia
---

## General  
## 8. __Typeclassopedia__

__Abstrak__  
Pustaka standar Haskell memiliki sejumlah kelas tipe dengan landasan aljabar atau teori kategori. Menjadi seorang peretas Haskell yang mahir membutuhkan keakraban yang mendalam dengan semuanya, namun memperoleh keakraban ini seringkali melibatkan penelusuran setumpuk tutorial, posting blog, arsip milis, dan log IRC.  

Tujuan dokumen ini adalah untuk menjadi titik awal bagi mahasiswa Haskell yang ingin memahami dengan baik kelas tipe standarnya. Inti dari setiap kelas tipe diperkenalkan, disertai contoh, komentar, dan referensi yang luas untuk bacaan lebih lanjut.  

__Pendahuluan__  
Pernahkah Anda memiliki pemikiran-pemikiran berikut?  
- Apa sih monoid itu, dan apa bedanya dengan mon a d?
- Akhirnya aku berhasil menemukan cara menggunakan Parsec dengan notasi do, dan seseorang menyarankan agar aku menggunakan sesuatu yang disebut Applicativesebagai gantinya. Eh, apa itu?
- Seseorang di saluran IRC #haskell menggunakan (***), dan ketika saya meminta Lambdabot untuk memberi tahu saya tipenya, ia mencetak omong kosong yang menakutkan yang bahkan tidak muat dalam satu baris! Kemudian seseorang menggunakan fmap fmap fmapdan otak saya meledak.
- Ketika saya bertanya bagaimana melakukan sesuatu yang menurut saya sangat rumit, orang-orang mulai mengetik hal-hal seperti itu zip.ap fmap.(id &&& wtf), dan yang menakutkan adalah, itu berhasil! Pokoknya, saya pikir orang-orang itu pasti robot karena tidak mungkin ada orang yang bisa memikirkan hal itu dalam dua detik tanpa berpikir panjang.

Jika Anda pernah mengalaminya, jangan ragu lagi! Anda pun dapat menulis dan memahami kode Haskell yang ringkas, elegan, dan sesuai dengan gaya penulisan Haskell yang umum, sebaik para ahli lainnya.  
Ada dua kunci menuju kebijaksanaan seorang peretas Haskell yang ahli:  
1. Pahami jenis-jenisnya
2. Dapatkan intuisi mendalam untuk setiap kelas tipe dan hubungannya dengan kelas tipe lainnya, yang didukung oleh pemahaman dengan banyak contoh.

Pentingnya yang pertama tidak bisa dilebih-lebihkan; mahasiswa yang sabar mempelajari tanda tangan tipe akan mengungkap banyak rahasia mendalam. Sebaliknya, siapa pun yang tidak mengetahui tipe dalam kode mereka akan ditakdirkan untuk ketidakpastian abadi. “Hmm, tidak bisa dikompilasi ... mungkin saya akan menambahkan di fmapsini ... tidak, mari kita lihat ... mungkin saya perlu yang lain (.)di suatu tempat? ... um ...”

Kunci kedua memperoleh intuisi mendalam, yang didukung oleh contoh—juga penting, tetapi jauh lebih sulit untuk dicapai. Tujuan utama dokumen ini adalah untuk menuntun Anda menuju perolehan intuisi tersebut. Namun Tidak ada jalan pintas menuju Haskell. —Euclid  

Dokumen ini hanya dapat menjadi titik awal, karena intuisi yang baik berasal dari kerja keras, bukan dari mempelajari metafora yang tepat . Siapa pun yang membaca dan memahami semuanya masih akan memiliki perjalanan yang berat di depan—tetapi terkadang titik awal yang baik dapat membuat perbedaan besar.  

Perlu dicatat bahwa ini bukan tutorial Haskell; diasumsikan bahwa pembaca sudah familiar dengan dasar-dasar Haskell, termasuk standar Prelude, sistem tipe, tipe data, dan kelas tipe.  

Satu catatan lagi sebelum kita mulai. Ejaan asli dari "type class" adalah dua kata, seperti yang dibuktikan oleh, misalnya, Laporan Bahasa Haskell 2010 , makalah-makalah awal tentang kelas tipe seperti Type classes in Haskell dan Type classes: an exploration of the design space , dan sejarah Haskell karya Hudak dkk . Namun, seperti yang sering terjadi pada frasa dua kata yang banyak digunakan, frasa tersebut mulai muncul sebagai satu kata ("typeclass") atau, jarang, dengan tanda hubung ("type-class"). Ketika saya menggunakan sudut pandang preskriptif, saya lebih menyukai "type class", tetapi menyadari (setelah beralih ke sudut pandang deskriptif) bahwa mungkin tidak banyak yang dapat saya lakukan tentang hal itu.  

Contoh-contoh dari List dan Maybe mengilustrasikan kelas tipe ini dengan contoh sederhana menggunakan List dan Maybe. Sekarang kita mulai dengan kelas tipe paling sederhana dari semuanya: Functor.  

__Fungsi__  
Kelas Functor( haddock ) adalah kelas tipe paling dasar dan umum di pustaka Haskell. Intuisi sederhananya adalah bahwa haddock Functormewakili semacam "wadah", beserta kemampuan untuk menerapkan fungsi secara seragam ke setiap elemen dalam wadah tersebut. Misalnya, sebuah list adalah wadah elemen, dan kita dapat menerapkan fungsi ke setiap elemen list menggunakan `apply()` map. Sebagai contoh lain, pohon biner juga merupakan wadah elemen, dan tidak sulit untuk menemukan cara menerapkan fungsi secara rekursif ke setiap elemen dalam pohon.

Intuisi lain adalah bahwa a Functormewakili semacam "konteks komputasi". Intuisi ini umumnya lebih bermanfaat, tetapi lebih sulit untuk dijelaskan, justru karena sifatnya yang sangat umum. Beberapa contoh selanjutnya akan membantu memperjelas Functorsudut pandang -sebagai-konteks.

Pada akhirnya, a Functorhanyalah apa yang didefinisikan; tidak diragukan lagi ada banyak contoh Functoryang tidak sepenuhnya sesuai dengan intuisi di atas. Siswa yang bijak akan memfokuskan perhatian mereka pada definisi dan contoh, tanpa terlalu bergantung pada metafora tertentu. Intuisi akan datang, seiring waktu, dengan sendirinya.

__Definisi__  
Berikut adalah deklarasi kelas tipe untuk Functor:
```
kelas Functor f di mana 
  fmap :: (a -> b) -> fa -> fb 

  (<$) :: a -> fb -> fa 
  (<$) = fmap . const
```
Functordiekspor oleh Prelude, jadi tidak diperlukan impor khusus untuk menggunakannya. Perhatikan bahwa (<$)operator disediakan untuk kenyamanan, dengan implementasi default dalam hal fmap; itu disertakan dalam kelas hanya untuk memberi Functorkesempatan pada instance untuk menyediakan implementasi yang lebih efisien daripada default. Untuk memahami Functor, maka kita benar-benar perlu memahami fmap.

Pertama, kata " f aand" f bdalam tanda tangan tipe untuk fmapmemberi tahu kita bahwa fbukanlah tipe konkret seperti Int; ini adalah semacam fungsi tipe yang mengambil tipe lain sebagai parameter. Lebih tepatnya, jenis dari haruslah f. * -> *Misalnya, Maybeadalah tipe seperti itu dengan jenis * -> *: Maybebukanlah tipe konkret dengan sendirinya (yaitu, tidak ada nilai dari tipe Maybe), tetapi membutuhkan tipe lain sebagai parameter, seperti Maybe Integer. Jadi tidak masuk akal untuk mengatakan instance Functor Integer, tetapi mungkin masuk akal untuk mengatakan instance Functor Maybe.

Sekarang perhatikan tipe dari fmap: ia menerima fungsi apa pun dari ake b, dan nilai bertipe f a, dan menghasilkan nilai bertipe f b. Dari sudut pandang kontainer, tujuannya adalah fmapmenerapkan fungsi ke setiap elemen kontainer, tanpa mengubah struktur kontainer. Dari sudut pandang konteks, tujuannya adalah fmapmenerapkan fungsi ke suatu nilai tanpa mengubah konteksnya. Mari kita lihat beberapa contoh spesifik.

Akhirnya, kita dapat memahami (<$): alih-alih menerapkan fungsi pada nilai-nilai sebuah kontainer/konteks, ia hanya menggantinya dengan nilai yang diberikan. Ini sama dengan menerapkan fungsi konstan, sehingga (<$)dapat diimplementasikan dalam bentuk fmap.

__Instansi__
∗ Ingatlah bahwa []memiliki dua arti dalam Haskell: dapat mewakili daftar kosong, atau, seperti di sini, dapat mewakili konstruktor tipe daftar (diucapkan "list-of"). Dengan kata lain, tipe [a](list-of- a) juga dapat ditulis [] a.  

∗ Anda mungkin bertanya mengapa kita membutuhkan fungsi terpisah map. Mengapa tidak menghapus saja mapfungsi khusus daftar yang ada, dan mengganti namanya fmapmenjadi map? Nah, itu pertanyaan yang bagus. Argumen yang biasa diberikan adalah bahwa seseorang yang baru belajar Haskell, ketika menggunakannya mapsecara tidak benar, akan lebih suka melihat kesalahan tentang daftar daripada tentang Functors.  

Seperti yang telah disebutkan sebelumnya, konstruktor daftar []adalah sebuah funktor ∗ ; kita dapat menggunakan fungsi daftar standar mapuntuk menerapkan fungsi ke setiap elemen daftar ∗ . MaybeKonstruktor tipe juga merupakan sebuah funktor, yang mewakili sebuah kontainer yang mungkin menampung satu elemen. Fungsi tersebut fmap gtidak berpengaruh pada Nothing(tidak ada elemen yang gdapat diterapkan), dan hanya berlaku gpada elemen tunggal di dalam sebuah Just. Atau, dalam interpretasi konteks, funktor daftar mewakili konteks pilihan nondeterministik; yaitu, sebuah daftar dapat dianggap mewakili nilai tunggal yang dipilih secara nondeterministik dari beberapa kemungkinan (elemen-elemen daftar). Demikian pula, funktor Maybemewakili konteks dengan kemungkinan kegagalan. Contoh-contoh ini adalah:
```
instance Functor [] where 
  fmap :: (a -> b) -> [a] -> [b] 
  fmap _ [] = [] 
  fmap g (x:xs) = gx : fmap g xs 
  -- atau kita bisa saja mengatakan fmap = map 

instance Functor Maybe where 
  fmap :: (a -> b) -> Maybe a -> Maybe b 
  fmap _ Nothing = Nothing 
  fmap g (Just a) = Just (ga)
```
Sebagai catatan tambahan, dalam kode Haskell yang umum, Anda akan sering melihat huruf fdigunakan untuk mewakili baik tipe Functormaupun fungsi. Dalam dokumen ini, fhanya mewakili Functortipe, dan gatau hselalu mewakili fungsi, tetapi Anda harus menyadari potensi kebingungan. Dalam praktiknya, apa fyang diwakili oleh harus selalu jelas dari konteksnya, dengan memperhatikan apakah itu bagian dari tipe atau bagian dari kode.  

Terdapat Functorcontoh lain juga di pustaka standar:  
- Either eadalah sebuah contoh dari Functor; Either e amewakili sebuah kontainer yang dapat berisi nilai bertipe a, atau nilai bertipe e(seringkali mewakili semacam kondisi kesalahan). Ini mirip dengan Maybedalam hal mewakili kemungkinan kegagalan, tetapi juga dapat membawa beberapa informasi tambahan tentang kegagalan tersebut.  
- ((,) e)mewakili sebuah kontainer yang menyimpan "anotasi" bertipe ebersama dengan nilai sebenarnya yang dimilikinya. Mungkin akan lebih jelas jika ditulis sebagai (e,), dengan analogi bagian operator seperti (1+), tetapi sintaks tersebut tidak diizinkan dalam tipe (meskipun diizinkan dalam ekspresi dengan TupleSectionsekstensi yang diaktifkan). Namun, Anda tentu dapat menganggapnya sebagai (e,).  
- ((->) e)(yang dapat dianggap sebagai (e ->); lihat di atas), tipe fungsi yang mengambil nilai tipe esebagai parameter, adalah Functor. Sebagai wadah, (e -> a)mewakili himpunan nilai (mungkin tak terbatas) dari a, yang diindeks oleh nilai e. Atau, dan lebih bermanfaat, ((->) e)dapat dianggap sebagai konteks di mana nilai tipe etersedia untuk dikonsultasikan secara baca saja. Inilah juga mengapa ((->) e)kadang-kadang disebut sebagai monad pembaca ; lebih lanjut tentang ini nanti.  
- IOadalah sebuah Functor; sebuah nilai bertipe IO amewakili komputasi yang menghasilkan nilai bertipe ayang mungkin memiliki efek I/O. Jika mmenghitung nilai xsambil menghasilkan beberapa efek I/O, maka fmap g makan menghitung nilai g xsambil menghasilkan efek I/O yang sama.  
- Banyak tipe standar dari pustaka kontainer (seperti Tree, Map, dan Sequence) adalah contoh dari Functor. Pengecualian yang penting adalah Set, yang tidak dapat dijadikan Functordi Haskell (meskipun tentu saja merupakan functor matematika) karena memerlukan Ordbatasan pada elemen-elemennya; fmapharus berlaku untuk semua tipe adan b. Namun, Set(dan tipe data terbatas serupa lainnya) dapat dijadikan contoh dari generalisasi yang sesuai dari Functor, baik dengan menjadikan adan bsebagai argumen untuk Functorkelas tipe itu sendiri , atau dengan menambahkan batasan terkait .

__Hukum__  
Sejauh menyangkut bahasa Haskell itu sendiri, satu-satunya persyaratan untuk menjadi sebuah functor Functoradalah implementasi dari fmapdengan tipe yang tepat. FunctorNamun, setiap instance yang masuk akal juga akan memenuhi hukum functor , yang merupakan bagian dari definisi functor matematika. Ada dua:
```
fmap id = id 
fmap (g . h) = (fmap g) . (fmap h)
```
Bersama-sama, hukum-hukum ini memastikan bahwa hal tersebut fmap gtidak mengubah struktur wadah, hanya elemen-elemennya saja. Secara ekuivalen, dan lebih sederhana, hukum-hukum ini memastikan bahwa hal tersebut fmap gmengubah suatu nilai tanpa mengubah konteksnya ∗ .

Hukum pertama menyatakan bahwa memetakan fungsi identitas ke setiap item dalam sebuah wadah tidak berpengaruh. Hukum kedua menyatakan bahwa memetakan komposisi dua fungsi ke setiap item dalam sebuah wadah sama dengan memetakan satu fungsi terlebih dahulu, lalu memetakan fungsi yang lain.  
Sebagai contoh, kode berikut adalah contoh yang "valid" Functor(tipe datanya lolos pengecekan), tetapi melanggar hukum functor. Apakah Anda mengerti alasannya?  
```
-- Instance Functor Jahat 
instance Functor [] di mana 
  fmap :: (a -> b) -> [a] -> [b] 
  fmap _ [] = [] 
  fmap g (x:xs) = gx : gx : fmap g xs
```
Haskell mana pun yang mumpuni akan menolak kode ini sebagai sesuatu yang mengerikan dan menjijikkan.

Berbeda dengan beberapa kelas tipe lain yang akan kita temui, suatu tipe tertentu memiliki paling banyak satu instance valid dari Functor. Hal ini dapat dibuktikan melalui teorema bebas untuk tipe fmap. Bahkan, GHC dapat secara otomatis menurunkan Functor instance untuk banyak tipe data.  

Argumen serupa juga menunjukkan bahwa setiap Functorcontoh yang memenuhi hukum pertama ( fmap id = id) secara otomatis akan memenuhi hukum kedua juga. Secara praktis, ini berarti bahwa hanya hukum pertama yang perlu diperiksa (biasanya dengan induksi yang sangat sederhana) untuk memastikan bahwa suatu Functorcontoh valid. ∗ 

∗ Secara teknis, hukum-hukum ini menjadikan fdan fmapbersama-sama sebuah endofunctor pada Hask , kategori tipe Haskell (mengabaikan ⊥ , yang merupakan pengganggu). Lihat Wikibook: Teori kategori .  
∗ Sebenarnya, jika seq/ undefineddipertimbangkan, dimungkinkan untuk memiliki implementasi yang memenuhi hukum pertama tetapi tidak memenuhi hukum kedua. Komentar selanjutnya di bagian ini harus dipertimbangkan dalam konteks di mana seqdan undefineddikecualikan.  

__Intuisi__  
Ada dua cara mendasar untuk memikirkan hal ini fmap. Cara pertama telah disebutkan: ia mengambil dua parameter, sebuah fungsi dan sebuah kontainer, dan menerapkan fungsi tersebut "di dalam" kontainer, menghasilkan kontainer baru. Alternatifnya, kita dapat memikirkan hal ini fmapsebagai penerapan fungsi pada suatu nilai dalam suatu konteks (tanpa mengubah konteks tersebut).

Sama seperti semua fungsi Haskell lainnya yang memiliki “lebih dari satu parameter”, fungsi fmapini sebenarnya dikurikan : fungsi ini sebenarnya tidak mengambil dua parameter, tetapi mengambil satu parameter dan mengembalikan sebuah fungsi. Untuk penekanan, kita dapat menulis fmaptipe fungsi dengan tanda kurung tambahan: fmap :: (a -> b) -> (f a -> f b). Ditulis dalam bentuk ini, jelas bahwa fmapfungsi ini mengubah fungsi “normal” ( g :: a -> b) menjadi fungsi yang beroperasi di atas kontainer/konteks ( fmap g :: f a -> f b). Transformasi ini sering disebut sebagai lift ; fmap“mengangkat” sebuah fungsi dari “dunia normal” ke dalam “ fdunia”.

__Fungsi utilitas__  
Terdapat beberapa Functorfungsi terkait lainnya yang dapat diimpor dari Data.Functormodul tersebut.  
- (<$>)didefinisikan sebagai sinonim untuk fmap. Ini memungkinkan gaya infiks yang bagus yang mencerminkan ($)operator untuk penerapan fungsi. Misalnya, f $ 3menerapkan fungsi fke 3, sedangkan f <$> [1,2,3]menerapkannya fke setiap anggota daftar.  
- ($>) :: Functor f => f a -> b -> f bhanyalah sebuah angka flip (<$), dan terkadang bisa berguna. Untuk membedakannya, Anda bisa mengingat hal itu (<$)dan ($>)menunjuk ke nilai yang akan dipertahankan.  
- void :: Functor f => f a -> f ()adalah spesialisasi dari (<$), yaitu void x = () <$ x. Ini dapat digunakan dalam kasus di mana suatu komputasi menghitung suatu nilai tetapi nilai tersebut harus diabaikan.

__Bacaan lebih lanjut__  
Titik awal yang baik untuk membaca tentang teori kategori di balik konsep functor adalah halaman wikibook Haskell yang sangat bagus tentang teori kategori .

__Aplikasi__  
Sebagai tambahan yang relatif baru dalam jajaran kelas tipe standar Haskell, functor aplikatif mewakili abstraksi yang berada di antara Functordan Monaddalam ekspresivitas, yang pertama kali dijelaskan oleh McBride dan Paterson. Judul makalah klasik mereka, Applicative Programming with Effects , memberikan petunjuk tentang intuisi yang dimaksudkan di balik Applicativekelas tipe ini. Ia merangkum jenis komputasi "berefek" tertentu dengan cara yang murni secara fungsional, dan mendorong gaya pemrograman "aplikatif". Apa sebenarnya arti hal-hal ini akan kita lihat nanti.

__Definisi__  
Ingatlah bahwa Functormemungkinkan kita untuk mengangkat fungsi "normal" ke fungsi pada konteks komputasi. Tetapi fmaptidak memungkinkan kita untuk menerapkan fungsi yang berada dalam konteks itu sendiri ke nilai dalam konteks. Applicativememberi kita alat seperti itu, (<*>)(diucapkan secara beragam sebagai "apply", "app", atau "splat"). Ia juga menyediakan metode, pure, untuk menyematkan nilai dalam konteks default, "bebas efek". Berikut adalah deklarasi kelas tipe untuk Applicative, seperti yang didefinisikan dalam Control.Applicative:
```
class Functor f => Applicative f Where 
  pure :: a -> fa 
  infixl 4 <*>, *>, <* 
  (<*>) :: f (a -> b) -> fa -> fb 

  (*>) :: fa -> fb -> fb 
  a1 *> a2 = (id <$ a1) <*> a2 

  (<*) :: fa -> fb -> fa 
  (<*) = liftA2 const
```
Perhatikan bahwa setiap Applicativejuga harus berupa Functor. Bahkan, seperti yang akan kita lihat, fmapdapat diimplementasikan menggunakan Applicativemetode-metode tersebut, sehingga setiap Applicativeadalah sebuah functor, suka atau tidak suka; Functorbatasan tersebut memaksa kita untuk jujur.

(*>)dan (<*)disediakan untuk kemudahan, jika suatu contoh tertentu Applicativedapat memberikan implementasi yang lebih efisien, tetapi disediakan dengan implementasi default. Untuk informasi lebih lanjut tentang operator ini, lihat bagian tentang fungsi utilitas di bawah ini.

∗ Ingatlah bahwa ($)ini hanyalah penerapan fungsi: f $ x = f x.  
Seperti biasa, sangat penting untuk memahami tanda tangan tipe. Pertama, pertimbangkan (<*>): cara terbaik untuk memikirkannya adalah dengan memperhatikan bahwa tipe (<*>)mirip dengan tipe ($) ∗ , tetapi dengan semuanya terbungkus dalam f. Dengan kata lain, (<*>)hanyalah penerapan fungsi dalam konteks komputasi. Tipe (<*>)juga sangat mirip dengan tipe fmap; satu-satunya perbedaan adalah parameter pertama adalah f (a -> b), sebuah fungsi dalam konteks, bukan fungsi "normal" (a -> b).

pure menerima nilai dari tipe apa pun a, dan mengembalikan konteks/wadah dari tipe tersebut f a. Tujuannya adalah untuk puremenciptakan semacam wadah "default" atau konteks "bebas efek". Faktanya, perilaku puresangat dibatasi oleh hukum yang harus dipenuhinya bersamaan dengan (<*>). Biasanya, untuk implementasi tertentu dari , (<*>)hanya ada satu kemungkinan implementasi dari pure.

(Perlu dicatat bahwa versi sebelumnya dari Typeclassopedia menjelaskan puredalam konteks kelas tipe Pointed, yang masih dapat ditemukan dalam pointedpaket tersebut . Namun, konsensus saat ini adalah bahwa hal itu Pointedsebenarnya tidak terlalu berguna. Untuk penjelasan yang lebih rinci, lihat Mengapa bukan Pointed? )  

__Hukum__  
∗ Lihat haddock untuk Aplikasi dan pemrograman Aplikasi dengan efek  

Secara tradisional, ada empat hukum yang Applicativeharus dipenuhi oleh suatu instansi ∗ . Dalam beberapa hal, semuanya berkaitan dengan memastikan bahwa pureinstansi tersebut layak disebut demikian:  
- Hukum identitas:  
`id murni <*> v = v`

- Homomorfisme:
`f murni <*> x murni = (fx) murni`  
Secara intuitif, menerapkan fungsi yang tidak memiliki efek pada argumen yang tidak memiliki efek dalam konteks yang memiliki efek sama dengan hanya menerapkan fungsi tersebut pada argumen dan kemudian menyuntikkan hasilnya ke dalam konteks dengan pure.

- Interchange:  
`u <*> y murni = murni (\f -> fy) <*> u`  
Secara intuitif, ini berarti bahwa ketika mengevaluasi penerapan fungsi yang memiliki efek pada argumen murni, urutan evaluasi fungsi dan argumennya tidak menjadi masalah.  
- Komposisi:  
`u <*> (v <*> w) = murni (.) <*> u <*> v <*> w`  
Hukum ini adalah yang paling sulit untuk dipahami secara intuitif. Dalam beberapa hal, hukum ini mengungkapkan semacam sifat asosiatif dari (<*>). Pembaca mungkin hanya ingin meyakinkan diri sendiri bahwa hukum ini benar secara tipe.

Jika dianggap sebagai aturan penulisan ulang dari kiri ke kanan, hukum homomorfisme, pertukaran, dan komposisi sebenarnya merupakan algoritma untuk mengubah ekspresi apa pun yang menggunakan puredan (<*>)menjadi bentuk kanonik hanya dengan satu penggunaan puredi awal dan hanya kemunculan bersarang kiri dari (<*>). Komposisi memungkinkan pengasosiasian ulang (<*>); pertukaran memungkinkan pemindahan kemunculan ke purekiri; dan homomorfisme memungkinkan penggabungan beberapa kemunculan yang berdekatan puremenjadi satu.

Ada juga hukum yang mengatur bagaimana Applicativeseharusnya berhubungan dengan Functor:  
`fmap gx = g murni <*> x` 

Pernyataan tersebut mengatakan bahwa memetakan fungsi murni gke suatu konteks xsama dengan pertama-tama menyuntikkan gke dalam konteks dengan pure, dan kemudian menerapkannya ke xdengan (<*>). Dengan kata lain, kita dapat menguraikannya fmapmenjadi dua operasi yang lebih atomik: penyuntikan ke dalam konteks, dan penerapan di dalam konteks. Karena (<$>)merupakan sinonim untuk fmap, hukum di atas juga dapat dinyatakan sebagai:  
`g <$> x = pure g <*> x.`  

__Instansi__  
Sebagian besar tipe standar yang merupakan contoh dari Functorjuga merupakan contoh dari Applicative.  
Maybedapat dengan mudah dijadikan contoh dari Applicative; menulis contoh seperti itu diserahkan sebagai latihan bagi pembaca.  

Konstruktor tipe list []sebenarnya dapat dijadikan instance Applicativedengan dua cara; pada dasarnya, ini bergantung pada apakah kita ingin menganggap list sebagai koleksi elemen yang terurut, atau sebagai konteks yang mewakili banyak hasil dari komputasi nondeterministik (lihat Wadler's How to replace failure by a list of successes ).

Mari kita pertimbangkan terlebih dahulu dari sudut pandang koleksi. Karena hanya ada satu instance dari kelas tipe tertentu untuk tipe tertentu, satu atau kedua instance daftar Applicativeperlu didefinisikan untuk sebuah newtypewrapper; kebetulan, instance komputasi nondeterministik adalah default, dan instance koleksi didefinisikan dalam hal yang newtypedisebut ZipList. Instance ini adalah:
```
newtype ZipList a = ZipList { getZipList :: [a] } 

instance Applicative ZipList where 
  pure :: a -> ZipList a 
  pure = undefined -- exercise 

  (<*>) :: ZipList (a -> b) -> ZipList a -> ZipList b 
  (ZipList gs) <*> (ZipList xs) = ZipList (zipWith ($) gs xs)
```
Untuk menerapkan daftar fungsi ke daftar input dengan (<*>), kita cukup mencocokkan fungsi dan input secara elemen demi elemen, dan menghasilkan daftar output yang dihasilkan. Dengan kata lain, kita "menggabungkan" daftar tersebut dengan penerapan fungsi, ($); oleh karena itu namanya ZipList.  
Contoh lain Applicativeuntuk daftar, berdasarkan sudut pandang komputasi nondeterministik, adalah:
```
instance Applicative [] where 
  pure :: a -> [a] 
  pure x = [x] 

  (<*>) :: [a -> b] -> [a] -> [b] 
  gs <*> xs = [ gx | g <- gs, x <- xs ]
```
Alih-alih menerapkan fungsi pada input secara berpasangan, kami menerapkan setiap fungsi pada semua input secara berurutan, dan mengumpulkan semua hasilnya dalam sebuah daftar.

Sekarang kita dapat menulis komputasi nondeterministik dengan gaya yang alami. Untuk menambahkan angka 3secara 4deterministik, tentu saja kita dapat menulis (+) 3 4. Tetapi misalkan, alih-alih 3kita memiliki komputasi nondeterministik yang mungkin menghasilkan 2, 3, atau 4; maka kita dapat menulis  
`murni (+) <*> [2,3,4] <*> murni 4`  
atau, lebih tepatnya,  
`(+) <$> [2,3,4] <*> murni 4.` 

Ada beberapa Applicativecontoh lain juga:  
- IOadalah sebuah contoh dari Applicative, dan berperilaku persis seperti yang Anda bayangkan: untuk mengeksekusi m1 <*> m2, pertama- m1tama dieksekusi, menghasilkan sebuah fungsi f, kemudian m2dieksekusi, menghasilkan sebuah nilai x, dan akhirnya nilai tersebut f xdikembalikan sebagai hasil dari eksekusi m1 <*> m2.  
- ((,) a)adalah sebuah Applicative, selama amerupakan sebuah contoh dari Monoid( bagian Monoid ). aNilai-nilai tersebut diakumulasikan secara paralel dengan komputasi.
- Modul ini Applicativemendefinisikan Constkonstruktor tipe; sebuah nilai dari tipe tersebut Const a bhanya berisi sebuah a. Ini adalah sebuah instance dari Applicativeuntuk setiap Monoid a; instance ini menjadi sangat berguna jika dikaitkan dengan hal-hal seperti Foldable( bagian Foldable ).  
- Tipe baru WrappedMonaddan WrappedArrowmembuat setiap instance dari Monad( bagian Monad ) atau Arrow( bagian Arrow ) masing-masing menjadi instance dari Applicative; seperti yang akan kita lihat ketika kita mempelajari kelas tipe tersebut, keduanya secara ketat lebih ekspresif daripada Applicative, dalam arti bahwa Applicativemetode dapat diimplementasikan dalam hal metode mereka.

__Intuisi__  
Makalah McBride dan Paterson memperkenalkan notasi tersebut  
$$[\![\, g \; x_1 \; x_2 \cdots x_n \,]\!]$$ untuk menunjukkan penerapan fungsi dalam konteks komputasi. Jika masing-masing $x_i$ memiliki tipe $f \; t_i$ untuk suatu *applicative functor* $f$, dan $g$ memiliki tipe $t_1 \to t_2 \to \dots \to t_n \to t$, maka seluruh ungkapan $[\![\, g \; x_1 \cdots x_n \,]\!]$ memiliki tipe $f \; t$.
Anda dapat menganggap ini sebagai penerapan fungsi pada beberapa argumen yang "berpengaruh" (*effectful*). Dalam pengertian ini, notasi kurung siku ganda merupakan generalisasi dari `fmap`, yang memungkinkan kita menerapkan fungsi pada satu argumen di dalam suatu konteks.  

Mengapa kita perlu `Applicative` mengimplementasikan generalisasi dari `fmap`? Misalkan kita memakai `fmap` untuk menerapkan $g$ pada parameter pertama $x_1$. Maka kita mendapat sesuatu bertipe $f \; (t_2 \to \dots \to t)$, tetapi di titik ini kita terjebak: kita tidak bisa menerapkan fungsi-di-dalam-konteks tersebut ke argumen berikutnya hanya dengan `fmap`. Namun, justru `(<*>)` yang memungkinkan kita melakukannya.  

Ini menunjukkan terjemahan yang tepat dari notasi ideal:  
$$[\![\, g \; x_1 \; x_2 \cdots x_n \,]\!]$$  

ke dalam Haskell, yaitu:  
`g <$> x1 <*> x2 <*> ... <*> xn`  

Mengingat bahwa Control.Applicativedefinisi tersebut (<$>)merupakan singkatan infiks yang mudah digunakan untuk fmap. Inilah yang dimaksud dengan "gaya aplikatif"—komputasi yang berdampak masih dapat dijelaskan dalam hal penerapan fungsi; satu-satunya perbedaan adalah kita harus menggunakan operator khusus (<*>)untuk penerapan, bukan sekadar penjajaran sederhana.  

Perhatikan bahwa ini purememungkinkan penyertaan argumen "tidak berpengaruh" di tengah aplikasi yang umum digunakan, seperti  
`g <$> x1 <*> x2 murni <*> x3`  

yang memiliki tipe f d, diberikan  
```
g :: a -> b -> c -> d 
x1 :: fa 
x2 :: b 
x3 :: fc
```
Tanda kurung ganda umumnya dikenal sebagai "tanda kurung idiom", karena memungkinkan penulisan aplikasi fungsi "idiomatik", yaitu aplikasi fungsi yang terlihat normal tetapi memiliki makna khusus dan non-standar (ditentukan oleh contoh Applicativepenggunaan tertentu). Tanda kurung idiom tidak didukung oleh GHC, tetapi didukung oleh Strathclyde Haskell Enhancement , sebuah preprocessor yang (di antara banyak hal lainnya) menerjemahkan tanda kurung idiom ke dalam penggunaan standar (<$>)dan (<*>). Hal ini dapat menghasilkan kode yang jauh lebih mudah dibaca ketika banyak menggunakan Applicative.

Selain itu, sejak GHC 8, ApplicativeDoekstensi ini memungkinkan g <$> x1 <*> x2 <*> ... <*> xnpenulisan dengan gaya yang berbeda:
```
lakukan v1 <- x1 
   v2 <- x2 
   ... 
   vn <- xn 
   murni (g v1 v2 ... vn)
```
Lihat bagian Bacaan Lebih Lanjut di bawah ini serta pembahasan tentang notasi do di bagian Monad untuk informasi lebih lanjut.  

__Fungsi utilitas__  
Control.Applicativemenyediakan beberapa fungsi utilitas yang bekerja secara umum dengan Applicativeinstance apa pun.  
- liftA :: Applicative f => (a -> b) -> f a -> f bIni seharusnya sudah familiar; tentu saja, ini sama dengan fmap(dan karenanya juga sama dengan (<$>)), tetapi dengan tipe yang lebih ketat. Ini mungkin ada untuk memberikan paralel dengan liftA2dan liftA3, tetapi tidak ada alasan Anda perlu menggunakannya.  
- liftA2 :: Applicative f => (a -> b -> c) -> f a -> f b -> f cMengangkat fungsi 2 argumen agar beroperasi dalam konteks tertentu Applicative. Ketika liftA2diterapkan sepenuhnya, seperti pada liftA2 f arg1 arg2, biasanya lebih baik menggunakan f <$> arg1 <*> arg2. Namun, liftA2dapat berguna dalam situasi di mana ia diterapkan sebagian. Misalnya, seseorang dapat mendefinisikan sebuah Numinstance untuk Maybe Integerdengan mendefinisikan (+) = liftA2 (+)dan seterusnya.  
- Ada liftA3tetapi tidak liftAnuntuk yang lebih besar n.  
- (*>) :: Applicative f => f a -> f b -> f bmengurutkan efek dari dua Applicativeperhitungan, tetapi mengabaikan hasil dari perhitungan pertama. Misalnya, jika m1, m2 :: Maybe Int, maka m1 *> m2adalah Nothingsetiap kali m1atau m2adalah Nothing; tetapi jika tidak, nilainya akan sama dengan m2.  
- Demikian pula, (<*) :: Applicative f => f a -> f b -> f aia mengurutkan efek dari dua perhitungan, tetapi hanya menyimpan hasil dari perhitungan pertama, membuang hasil dari perhitungan kedua. Sama seperti (<$)dan ($>), untuk memahami (<*)dan (*>)dengan benar, ingatlah bahwa keduanya menunjuk ke nilai-nilai yang akan disimpan.  
- (<**>) :: Applicative f => f a -> f (a -> b) -> f bmirip dengan (<*>), tetapi komputasi pertama menghasilkan nilai yang diberikan sebagai masukan ke fungsi yang dihasilkan oleh komputasi kedua. Perhatikan bahwa ini tidak sama dengan flip (<*>), karena efeknya dilakukan dalam urutan yang berlawanan. Hal ini dapat diamati pada Applicativeinstance apa pun dengan efek non-komutatif, seperti instance untuk daftar: (<**>) [1,2] [(+5),(*10)]menghasilkan hasil yang berbeda dari (flip (<*>))pada argumen yang sama.  
- when :: Applicative f => Bool -> f () -> f ()mengeksekusi komputasi secara bersyarat, menghasilkan nilai argumen kedua jika pengujiannya benar True, dan nilai pure ()jika pengujiannya salah False.  
- unless :: Applicative f => Bool -> f () -> f ()mirip dengan when, tetapi dengan pengujian yang dinegasikan.  
- Fungsi ini guarddigunakan untuk menangani contoh-contoh Alternative(sebuah perluasan Applicativeuntuk menggabungkan gagasan kegagalan dan pilihan), yang dibahas di bagian tentang Alternativedan teman-temannya.

__Formulasi alternatif__  
Formulasi alternatif yang setara dari Applicativediberikan oleh
```
kelas Functor f => Monoidal f di mana 
  unit :: f () 
  (**) :: fa -> fb -> f (a,b)
```
Secara intuitif, ini menyatakan bahwa funktor monoidal ∗ adalah funktor yang memiliki semacam "bentuk default" dan yang mendukung semacam operasi "penggabungan". puredan (<*>)setara dalam kekuatan dengan unitdan (**)(lihat Latihan di bawah). Secara lebih teknis, idenya adalah bahwa fmempertahankan "struktur monoidal" yang diberikan oleh konstruktor pasangan (,)dan tipe unit (). Hal ini dapat dilihat lebih jelas lagi jika kita menulis ulang tipe unitdan (**)sebagai
```
  unit' :: () -> f () 
  (**') :: (fa, fb) -> f (a, b)
```
Selain itu, agar layak disebut "monoidal" (lihat bagian tentang Monoid ), contoh-contoh dari Monoidalharus memenuhi hukum-hukum berikut, yang tampaknya jauh lebih mudah dipahami daripada Applicativehukum-hukum tradisional:  
- Identitas kiri ∗ :
`satuan ** v ≅ v`

- Identitas kanan:
`u ** unit ≅ u`

- Asosiativitas:
`u ** (v ** w) ≅ (u ** v) ** w`

Hal ini ternyata setara dengan Applicativehukum-hukum pada umumnya. Dalam konteks teori kategori, kita juga membutuhkan hukum naturalitas:
- Kealamian:
`fmap (g *** h) (u ** v) = fmap gu ** fmap hv`  
Namun dalam konteks Haskell, ini adalah teorema bebas.  

Sebagian besar bagian ini diambil dari postingan blog oleh Edward Z. Yang ; lihat postingan aslinya untuk informasi lebih lanjut.  

__Bacaan lebih lanjut__  
Makalah asli McBride dan Paterson adalah harta karun informasi dan contoh, serta beberapa perspektif tentang hubungan antara Applicativeteori kategori dan teori teori teori lainnya. Pemula mungkin akan kesulitan untuk membaca seluruh makalah, tetapi makalah ini sangat beralasan—bahkan pemula pun akan dapat memperoleh sesuatu dari membaca sejauh yang mereka mampu.

∗ Diperkenalkan oleh makalah sebelumnya yang kemudian digantikan oleh pemrograman reaktif fungsional tarik-dorong (Push-pull functional reactive programming).  

Conal Elliott adalah salah satu pendukung terbesar dari Applicative. Misalnya, pustaka Pan untuk citra fungsional dan pustaka reaktif untuk pemrograman reaktif fungsional (FRP) ∗ memanfaatkannya secara signifikan; blognya juga berisi banyak contoh penggunaan Applicative. Berdasarkan karya McBride dan Paterson, Elliott juga membangun pustaka TypeCompose , yang mewujudkan pengamatan (di antara yang lain) bahwa Applicativetipe bersifat tertutup di bawah komposisi; oleh karena itu, Applicativeinstance sering kali dapat diturunkan secara otomatis untuk tipe kompleks yang dibangun dari tipe yang lebih sederhana.

Meskipun pustaka parsing Parsec ( paper ) awalnya dirancang untuk digunakan sebagai monad, dalam kasus penggunaan yang paling umum, sebuah Applicativeinstance dapat digunakan dengan sangat efektif; postingan blog Bryan O'Sullivan adalah titik awal yang baik. Jika kekuatan ekstra yang diberikan oleh Monadtidak diperlukan, biasanya lebih baik menggunakan Applicativesebagai gantinya.

Beberapa contoh bagus lainnya yang Applicativemenggunakan teknologi ini antara lain pustaka ConfigFile dan HSQL serta pustaka formlets.  
Tulisan Gershom Bazerman memuat banyak wawasan tentang aplikatif.  
Ekstensi tersebut ApplicativeDodijelaskan di halaman wiki ini , dan lebih detail lagi dalam makalah Simposium Haskell ini .  

__Monad__  
Bisa dipastikan bahwa jika Anda membaca ini, Anda pernah mendengar tentang monad—meskipun sangat mungkin Anda belum pernah mendengarnya Applicativesebelumnya, atau Arrow, atau bahkan Monoid. Mengapa monad begitu penting di Haskell? Ada beberapa alasan.  
- Haskell memang secara khusus memberikan perhatian khusus pada monad dengan menjadikannya kerangka kerja untuk membangun operasi I/O.  
- Haskell juga memberikan perhatian khusus pada monad dengan menyediakan sintaksis khusus untuk ekspresi monadik: notasi do-notation. (Mulai GHC 8, donotasi -notation juga dapat digunakan dengan Applicative, tetapi notasi tersebut pada dasarnya masih terkait dengan monad.)  
- Monadtelah ada lebih lama daripada model komputasi abstrak lainnya seperti Applicativeatau Arrow.  
- Semakin banyak tutorial monad yang ada, semakin sulit orang berpikir bahwa monad itu sendiri, dan semakin banyak tutorial monad baru yang ditulis oleh orang-orang yang mengira mereka akhirnya "memahami" monad ( kekeliruan tutorial monad ).

Saya serahkan kepada Anda untuk menilai sendiri apakah alasan-alasan ini masuk akal.  Pada akhirnya, terlepas dari semua kehebohan, Monadini hanyalah kelas tipe lainnya. Mari kita lihat definisinya.  

__Definisi__  
Sesuai dengan GHC 8.8, Monaddidefinisikan sebagai:
```
kelas Applicative m => Monad m di mana 
  return :: a -> ma 
  (>>=) :: ma -> (a -> mb) -> mb 
  (>>) :: ma -> mb -> mb 
  m >> n = m >>= \_ -> n
```
(Sebelum GHC 7.10, karena alasan historis, Applicativebukanlah superkelas dari Monaddan sebelum GHC 8.8 Monadmemiliki metode tambahan fail.)  
Kelas Monadtipe diekspor oleh Prelude, bersama dengan beberapa instance standar. Namun, banyak fungsi utilitas ditemukan di Control.Monad.  

Mari kita periksa metode-metode dalam Monadkelas ini satu per satu. Tipe dari returnseharusnya terlihat familiar; sama dengan pure. Memang, return adalah pure , tetapi dengan nama yang kurang tepat. (Kurang tepat, karena seseorang yang berasal dari latar belakang pemrograman imperatif mungkin berpikir bahwa returnmirip dengan kata kunci C atau Java dengan nama yang sama, padahal sebenarnya kemiripannya sangat minim.) Karena alasan historis, kita masih memiliki kedua nama tersebut, tetapi keduanya harus selalu menunjukkan nilai yang sama (walaupun ini tidak dapat dipaksakan). Demikian pula, (>>)seharusnya sama dengan (*>)dari Applicative. Ada kemungkinan bahwa returndan (>>)pada akhirnya akan dihapus dari Monadkelas: lihat proposal Monad of No Return .  

Kita dapat melihat bahwa ini (>>)adalah versi khusus dari (>>=), dengan implementasi default yang diberikan. Ini hanya disertakan dalam deklarasi kelas tipe agar instance spesifik dari Monaddapat mengganti implementasi default dari (>>)dengan yang lebih efisien, jika diinginkan. Selain itu, perhatikan bahwa meskipun _ >> n = nakan menjadi implementasi yang benar secara tipe dari (>>), itu tidak akan sesuai dengan semantik yang dimaksud: tujuannya adalah bahwa m >> nmengabaikan hasil dari m, tetapi tidak efeknya .

Satu-satunya hal yang benar-benar menarik untuk diperhatikan—dan yang membuatnya Monadjauh lebih kuat daripada Applicative—adalah (>>=), yang sering disebut bind.  
Kita bisa menghabiskan waktu cukup lama untuk membahas intuisi di baliknya (>>=)—dan memang akan kita lakukan. Tapi pertama-tama, mari kita lihat beberapa contoh.  

__Instansi__  
Sekalipun Anda tidak memahami intuisi di balik Monadkelas tersebut, Anda tetap dapat membuat instance-nya hanya dengan melihat ke mana tipe-tipe tersebut mengarahkan Anda. Anda mungkin akan terkejut menemukan bahwa ini sebenarnya sangat membantu dalam memahami intuisinya; setidaknya, ini akan memberi Anda beberapa contoh konkret untuk dicoba saat Anda membaca lebih lanjut tentang Monadkelas tersebut secara umum. Beberapa contoh pertama berasal dari standar Prelude; contoh-contoh lainnya berasal dari transformers paket.  
- Contoh paling sederhana dari Monadadalah Identity, yang dijelaskan dalam postingan blog Dan Piponi yang sangat direkomendasikan tentang The Trivial Monad . Meskipun "sepele", ini adalah pengantar yang bagus untuk Monadkelas tipe, dan berisi beberapa latihan bagus untuk mengasah otak Anda.  
- Contoh paling sederhana berikutnya dari Monadadalah Maybe. Kita sudah tahu cara menulis return/ pureuntuk Maybe. Jadi bagaimana kita menulis (>>=)? Nah, mari kita pikirkan tipenya. Dengan mengkhususkan untuk Maybe, kita memiliki
`(>>=) :: Mungkin a -> (a -> Mungkin b) -> Mungkin b.`
Jika argumen pertama dari (>>=)adalah Just x, maka kita memiliki sesuatu bertipe a(yaitu, x), yang dapat kita terapkan argumen kedua—menghasilkan Maybe b, yang persis seperti yang kita inginkan. Bagaimana jika argumen pertama dari (>>=)adalah Nothing? Dalam hal ini, kita tidak memiliki apa pun yang dapat kita terapkan a -> Maybe bfungsi tersebut, jadi hanya ada satu hal yang dapat kita lakukan: yield Nothing. Contoh ini adalah:
```
instance Monad Maybe where 
  return :: a -> Maybe a 
  return = Just 

  (>>=) :: Maybe a -> (a -> Maybe b) -> Maybe b 
  (Just x) >>= g = gx 
  Nothing >>= _ = Nothing
```
Kita sudah bisa mendapatkan sedikit intuisi tentang apa yang terjadi di sini: jika kita membangun komputasi dengan menggabungkan sejumlah fungsi dengan (>>=), begitu salah satu dari fungsi tersebut gagal, seluruh komputasi akan gagal (karena Nothing >>= fadalah Nothing, tidak peduli apa pun f). Seluruh komputasi hanya berhasil jika semua fungsi penyusunnya secara individual berhasil. Jadi Maybemonad memodelkan komputasi yang mungkin gagal.  
- Instance Monaduntuk konstruktor daftar []mirip dengan Applicativeinstance-nya; lihat latihan di bawah ini.  
- Tentu saja, IOkonstruktornya terkenal sebagai sebuah Monad, tetapi implementasinya agak ajaib, dan bahkan mungkin berbeda dari satu kompiler ke kompiler lainnya. Perlu ditekankan bahwa IOmonad adalah satu-satunya monad yang ajaib. Ia memungkinkan kita untuk membangun, dengan cara yang sepenuhnya murni, nilai-nilai yang mewakili komputasi yang mungkin memiliki efek samping. Nilai khusus main, dengan tipe IO (), diambil oleh runtime dan benar-benar dieksekusi, menghasilkan efek nyata. Setiap monad lainnya murni secara fungsional, dan tidak memerlukan dukungan kompiler khusus. Kita sering berbicara tentang nilai-nilai monadik sebagai "komputasi yang memiliki efek samping", tetapi ini karena beberapa monad memungkinkan kita untuk menulis kode seolah-olah memiliki efek samping, padahal sebenarnya monad tersebut menyembunyikan mekanisme yang memungkinkan efek samping yang tampak ini diimplementasikan dengan cara yang murni secara fungsional.  
- Seperti yang disebutkan sebelumnya, ((->) e)dikenal sebagai monad pembaca , karena menggambarkan komputasi di mana nilai bertipe etersedia sebagai lingkungan hanya baca. Control.Monad.ReaderModul ini menyediakan Reader e atipe, yang hanyalah newtypepembungkus yang nyaman di sekitar (e -> a), bersama dengan Monadinstance yang sesuai dan beberapa Readerfungsi utilitas khusus seperti ask(mengambil lingkungan), asks(mengambil fungsi dari lingkungan), dan local(menjalankan subkomputasi di bawah lingkungan yang berbeda).  
- Modul ini Control.Monad.Writermenyediakan Writermonad, yang memungkinkan informasi dikumpulkan saat komputasi berlangsung. Writer w aisomorfik dengan (a,w), di mana nilai keluaran adibawa bersama dengan anotasi atau "log" bertipe w, yang harus merupakan instance dari Monoid(lihat bagian Monoid ); fungsi khusus tellmelakukan pencatatan.  
- Modul ini Control.Monad.Statemenyediakan State s atipe , sebuah newtypepembungkus di sekitar s -> (a,s). Sesuatu bertipe State s amewakili komputasi yang memiliki status yang menghasilkan sebuah atetapi dapat mengakses dan memodifikasi status tipe tersebut sdi sepanjang prosesnya. Modul ini juga menyediakan Statefungsi utilitas khusus seperti get(membaca status saat ini), gets(membaca fungsi dari status saat ini), put(menimpa status), dan modify(menerapkan fungsi ke status).  
- Modul ini Control.Monad.Contmenyediakan Contmonad, yang merepresentasikan komputasi dalam gaya penerusan kelanjutan (continuation-passing). Monad ini dapat digunakan untuk menangguhkan dan melanjutkan komputasi, serta untuk mengimplementasikan transfer kontrol non-lokal, co-routine, dan struktur kontrol kompleks lainnya—semuanya dengan cara yang murni secara fungsional. ContMonad ini disebut sebagai "induk dari semua monad" karena sifat-sifat universalnya.

__Intuisi__  
Mari kita perhatikan lebih dekat tipe dari (>>=). Intuisi dasarnya adalah bahwa ia menggabungkan dua komputasi menjadi satu komputasi yang lebih besar. Argumen pertama, m a, adalah komputasi pertama. Namun, akan membosankan jika argumen kedua hanyalah m b; maka tidak akan ada cara bagi komputasi untuk berinteraksi satu sama lain (sebenarnya, ini persis seperti situasi dengan Applicative). Jadi, argumen kedua untuk (>>=)memiliki tipe a -> m b: sebuah fungsi dengan tipe ini, dengan hasil komputasi pertama, dapat menghasilkan komputasi kedua untuk dijalankan. Dengan kata lain, x >>= kadalah komputasi yang menjalankan x, dan kemudian menggunakan hasil dari xuntuk memutuskan komputasi mana yang akan dijalankan kedua, menggunakan output dari komputasi kedua sebagai hasil dari keseluruhan komputasi.  

∗ Sebenarnya, karena Haskell memungkinkan rekursi umum, seseorang dapat secara rekursif membangun tata bahasa tak terbatas , dan karenanya Applicative(bersama dengan Alternative) sudah cukup untuk menguraikan bahasa kontekstual apa pun dengan alfabet terbatas. Lihat Menguraikan bahasa kontekstual dengan Applicative .  

Secara intuitif, kemampuan untuk menggunakan output dari komputasi sebelumnya untuk memutuskan komputasi apa yang akan dijalankan selanjutnya inilah yang membuat Monadlebih ampuh daripada Applicative. Struktur komputasi Applicativetetap, sedangkan struktur komputasi Monaddapat berubah berdasarkan hasil sementara. Ini juga berarti bahwa parser yang dibangun menggunakan Applicativeantarmuka hanya dapat mengurai bahasa bebas konteks; untuk mengurai bahasa sensitif konteks, Monaddiperlukan antarmuka. ∗

Untuk melihat peningkatan kekuatan Monaddari sudut pandang yang berbeda, mari kita lihat apa yang terjadi jika kita mencoba mengimplementasikannya (>>=)dalam hal fmap, pure, dan (<*>). Kita diberikan nilai xbertipe m a, dan fungsi kbertipe a -> m b, jadi satu-satunya hal yang dapat kita lakukan adalah menerapkannya kke x. Tentu saja kita tidak dapat menerapkannya secara langsung; kita harus menggunakan fmapuntuk mengangkatnya di atas m. Tetapi apa tipe dari fmap k? Nah, itu adalah m a -> m (m b). Jadi setelah kita menerapkannya ke x, kita akan mendapatkan sesuatu bertipe m (m b)—tetapi sekarang kita terjebak; yang sebenarnya kita inginkan adalah m b, tetapi tidak ada cara untuk mendapatkannya dari sini. Kita dapat menambahkan m menggunakan pure, tetapi kita tidak memiliki cara untuk menggabungkan beberapa mmenjadi satu.

* Anda mungkin mendengar beberapa orang mengklaim bahwa definisi dalam hal return, fmap, dan joinadalah "definisi matematika" dan definisi dalam hal returndan (>>=)adalah sesuatu yang spesifik untuk Haskell. Padahal, kedua definisi tersebut sudah dikenal di komunitas matematika jauh sebelum Haskell mengadopsi monad.  
Kemampuan untuk menggabungkan beberapa m's persis sama dengan kemampuan yang disediakan oleh fungsi join :: m (m a) -> m a, dan seharusnya tidak mengherankan jika definisi alternatif dari Monaddapat diberikan dalam bentuk join:
```
kelas Applicative m => Monad'' m di mana 
  gabungan :: m (ma) -> ma
```
Faktanya, definisi kanonik monad dalam teori kategori adalah dalam hal return, fmap, dan join(sering disebut
η, T, dan μ (dalam literatur matematika). Haskell menggunakan formulasi alternatif dengan (>>=)alih-alih joinkarena lebih mudah menggunakan ∗ . Namun, terkadang lebih mudah untuk memikirkan Monadcontoh dalam hal join, karena ini adalah operasi yang lebih "atomik". (Misalnya, join untuk monad daftar hanyalah concat.)  

__Fungsi utilitas__  
Modul ini Control.Monadmenyediakan sejumlah besar fungsi utilitas yang praktis, yang semuanya dapat diimplementasikan dalam bentuk Monadoperasi dasar ( returndan (>>=)khususnya). Kita telah melihat salah satunya, yaitu . Kami juga menyebutkan beberapa fungsi penting lainnya di sini; mengimplementasikan fungsi utilitas ini sendiri merupakan latihan yang baik. Untuk panduan yang lebih detail tentang fungsi-fungsi ini, dengan komentar dan contoh kode, lihat turjoin Henk-Jan van Tuyl.  
- liftM :: Monad m => (a -> b) -> m a -> m bIni seharusnya sudah familiar; tentu saja, memang begitu adanya fmap. Fakta bahwa kita memiliki keduanya fmapadalah liftMkonsekuensi dari fakta bahwa Monadkelas tipe tidak memerlukan sebuah Functorinstance sampai baru-baru ini, meskipun secara matematis, setiap monad adalah sebuah functor. Jika Anda menggunakan GHC 7.10 atau yang lebih baru, Anda harus menghindari penggunaan liftMdan cukup gunakan fmapsaja.  
- ap :: Monad m => m (a -> b) -> m a -> m bjuga harus dipahami: ini setara dengan (<*>), yang membenarkan klaim bahwa Monadantarmuka ini secara tegas lebih kuat daripada Applicative. Kita dapat menjadikan apa pun Monadsebagai contoh dari Applicativedengan mengatur pure = returndan (<*>) = ap.  
- sequence :: Monad m => [m a] -> m [a]mengambil daftar komputasi dan menggabungkannya menjadi satu komputasi yang mengumpulkan daftar hasilnya. Sekali lagi, ini merupakan suatu kebetulan historis bahwa sequenceada Monadbatasan, karena sebenarnya hanya dapat diimplementasikan dalam bentuk Applicative(lihat latihan di akhir bagian Fungsi Utilitas untuk Aplikatif). Perhatikan bahwa tipe sebenarnya dari sequencelebih umum, dan bekerja pada apa pun Traversableselain hanya daftar; lihat bagian tentangTraversable .  
- replicateM :: Monad m => Int -> m a -> m [a]hanyalah kombinasi dari replicatedan sequence.  
- mapM :: Monad m => (a -> m b) -> [a] -> m [b]Fungsi ini memetakan argumen pertamanya ke argumen kedua, dan sequencehasilnya. forMFungsi ini hanya mapMberupa fungsi dengan argumen yang dibalik; fungsi ini disebut demikian forMkarena memodelkan forloop umum: daftar [a]menyediakan indeks loop, dan fungsi a -> m bmenentukan "badan" loop untuk setiap indeks. Sekali lagi, fungsi-fungsi ini sebenarnya bekerja pada apa pun Traversable, bukan hanya daftar, dan fungsi-fungsi ini juga dapat didefinisikan dalam istilah Applicative, bukan Monad: analog dari mapMuntuk Applicativedisebut traverse.  
- (=<<) :: Monad m => (a -> m b) -> m a -> m bhanyalah (>>=)kebalikan dari argumen yang ada; terkadang arah ini lebih nyaman karena lebih sesuai dengan penerapan fungsi.  
- (>=>) :: Monad m => (a -> m b) -> (b -> m c) -> a -> m cIni agak mirip dengan komposisi fungsi, tetapi dengan tambahan mpada tipe hasil setiap fungsi, dan argumennya ditukar. Kita akan membahas lebih lanjut tentang operasi ini nanti. Ada juga varian yang dibalik, (<=<).
- Banyak dari fungsi-fungsi ini juga memiliki varian yang diberi "garis bawah", seperti sequence_dan mapM_; varian-varian ini mengabaikan hasil komputasi yang diberikan sebagai argumen, dan hanya menggunakannya untuk efek sampingnya.  

Fungsi monadik lainnya yang terkadang berguna meliputi filterM, zipWithM, foldM, dan forever.  

__Hukum__  
Ada beberapa hukum yang Monadharus dipenuhi oleh suatu contoh (lihat juga halaman wiki Hukum Monad ). Presentasi standarnya adalah:  
```
kembalikan a >>= k = ka 
m >>= kembalikan = m 
m >>= (\x -> kx >>= h) = (m >>= k) >>= h
```
Hukum pertama dan kedua menyatakan bahwa returnberperilaku baik: jika kita memasukkan nilai ake dalam konteks monadik dengan return, dan kemudian mengikat ke k, itu sama dengan menerapkan kke asejak awal; jika kita mengikat komputasi mke return, tidak ada yang berubah. Hukum ketiga pada dasarnya mengatakan bahwa (>>=)bersifat asosiatif, kurang lebih.  

∗ Saya lebih suka menyebut operator ini sebagai “ikan”.  

Namun, penyajian hukum-hukum di atas, terutama yang ketiga, dirusak oleh asimetri (>>=). Sulit untuk melihat hukum-hukum tersebut dan memahami apa yang sebenarnya mereka katakan. Saya lebih menyukai versi hukum yang jauh lebih elegan, yang dirumuskan dalam bentuk (>=>) ∗ . Ingat bahwa (>=>)“menggabungkan” dua fungsi bertipe a -> m bdan b -> m c. Anda dapat menganggap sesuatu bertipe a -> m b(kira-kira) sebagai fungsi dari ake byang mungkin juga memiliki semacam efek dalam konteks yang sesuai dengan m. (>=>)memungkinkan kita untuk menggabungkan “fungsi-fungsi yang memiliki efek” ini, dan kita ingin mengetahui sifat apa (>=>)yang dimiliki . Hukum-hukum monad yang dirumuskan ulang dalam bentuk (>=>)adalah:  
```
kembali >=> g = g 
g >=> kembali = g 
(g >=> h) >=> k = g >=> (h >=> k)
```
Ah, jauh lebih baik! Hukum-hukum tersebut hanya menyatakan bahwa returnadalah identitas dari (>=>), dan bahwa (>=>)bersifat asosiatif ∗ .  
Terdapat pula formulasi hukum monad dalam bentuk fmap, return, dan join; untuk pembahasan formulasi ini, lihat halaman wikibook Haskell tentang teori kategori.  

__donotasi__  
Notasi khusus Haskell domendukung "gaya imperatif" pemrograman dengan menyediakan sintaksis yang lebih ringkas untuk rangkaian ekspresi monadik. Asal mula notasi ini terletak pada kesadaran bahwa sesuatu seperti ini a >>= \x -> b >> c >>= \y -> d dapat ditulis lebih mudah dibaca dengan menempatkan komputasi berurutan pada baris terpisah:
```
a >>= \x -> 
b >> 
c >>= \y -> 
d
```
Ini menekankan bahwa komputasi keseluruhan terdiri dari empat komputasi a, b, c, dan d, dan bahwa xterikat pada hasil dari a, dan yterikat pada hasil dari c( b, c, dan ddiperbolehkan merujuk ke x, dan ddiperbolehkan merujuk ke yjuga). Dari sini tidak sulit untuk membayangkan notasi yang lebih baik:
```
lakukan { x <- a 
   ; b 
   ; y <- c 
   ; d 
   }
```
(Tanda kurung kurawal dan titik koma dapat dihilangkan; parser Haskell menggunakan layout untuk menentukan di mana tanda kurung tersebut harus disisipkan.) Diskusi ini seharusnya memperjelas bahwa donotasi hanyalah gula sintaksis. Bahkan, doblok diterjemahkan secara rekursif ke dalam operasi monad (hampir) seperti ini:
```
                  melakukan e → e 
       melakukan { e; stmts } → e >> lakukan { stmts } 
  lakukan { v <- e; stmts } → e >>= \v -> do { stmts } 
do { biarkan menyatakan; stmts} → biarkan deklarasi dilakukan { stmts }
```
Ini belum sepenuhnya menjelaskan keseluruhan cerita, karena vbisa jadi itu adalah pola dan bukan variabel. Misalnya, kita bisa menulis
```
lakukan (x:xs) <- foo 
   bar x
```
Namun , apa yang terjadi jika foodaftarnya kosong? Ada sebuah instance untuk , dan fungsi dalam instance tersebut akan digunakan sebagai nilai untuk ekspresi -. Lihat juga pembahasan tentang dan di bagian tentang kelas monoidal lainnya . MonadFail[]failMonadFaildoMonadPlusMonadZero

Catatan terakhir tentang intuisi: donotasi sangat condong ke sudut pandang "konteks komputasi" daripada sudut pandang "wadah", karena notasi pengikatan x <- mmenunjukkan "mengekstraksi" satu elemen xdan mmelakukan sesuatu dengannya. Namun, mdapat mewakili semacam wadah, seperti daftar atau pohon; arti dari x <- msepenuhnya bergantung pada implementasi (>>=). Misalnya, jika madalah daftar, x <- msebenarnya berarti bahwa xakan mengambil setiap nilai dari daftar secara berurutan.

__ApplicativeDo__
Terkadang, kekuatan penuh dari Monadtidak diperlukan untuk menghilangkan gula dodari notasi. Misalnya,
```
lakukan x <- foo1 
   y <- foo2 
   z <- foo3 
   kembalikan (gxyz)
```
Biasanya akan diurai menjadi foo1 >>= \x -> foo2 >>= \y -> foo3 >>= \z -> return (g x y z), tetapi ini setara dengan g <$> foo1 <*> foo2 <*> foo3. Dengan ApplicativeDoekstensi yang diaktifkan (sejak GHC 8.0), GHC berusaha keras untuk menguraikan doblok menggunakan Applicativeoperasi di mana pun memungkinkan. Ini terkadang dapat menghasilkan peningkatan efisiensi, bahkan untuk tipe yang juga memiliki Monadinstance, karena secara umum Applicativekomputasi dapat dijalankan secara paralel, sedangkan komputasi monadik mungkin tidak. Misalnya, pertimbangkan
```
g :: Int -> Int -> M Int 

-- Ini bisa jadi mahal 
bar, baz :: M Int 

foo :: M Int 
foo = do 
  x <- bar 
  y <- baz 
  gxy
```
fooHal ini jelas bergantung pada Monadcontoh dari M, karena efek yang dihasilkan oleh keseluruhan komputasi mungkin bergantung (melalui g) pada Intkeluaran dari bardan baz. Meskipun demikian, dengan ApplicativeDodiaktifkan, foodapat diuraikan sebagai  
`gabung (g <$> bar <*> baz)`  

yang memungkinkan bardan bazdapat dihitung secara paralel, karena setidaknya keduanya tidak saling bergantung.  
Ekstensi tersebut ApplicativeDo dijelaskan di halaman wiki ini , dan lebih detail lagi dalam makalah Simposium Haskell ini.  

__QualifiedDo__  
Proposal GHC #216 menambahkan ekstensi QualifiedDo, yang tersedia di GHC 9.0.1.  
Saat -XQualifiedDodiaktifkan, sintaks tersebut [modid.]domenjadi tersedia, di mana modidmewakili nama modul tertentu.  
Pernyataan tersebut x <- usekarang menggunakan (modid.>>=). Misalnya  
`M.do { x <- u; stmts }`  
seperti menulis (tanpa ekstensi baru)  
`u M.>>= \x -> M.do { stmts }`  
Metode monad lainnya juga dibahas, lihat proposal untuk detail lebih lanjut.

__Bacaan lebih lanjut__  
Philip Wadler adalah orang pertama yang mengusulkan penggunaan monad untuk menyusun program fungsional. Makalahnya masih merupakan pengantar yang mudah dipahami untuk subjek ini.  

∗ Semua Tentang Monad , Monad sebagai kontainer , Memahami monad , Cara Monadik , Anda Bisa Saja Menemukan Monad! (Dan Mungkin Anda Sudah Memilikinya.) , ada monster di Haskell saya!, Memahami Monad. Sungguh. , Monad dalam 15 menit: Backtracking dan Maybe , Monad sebagai komputasi , Monad Praktis  
Tentu saja, ada banyak tutorial monad dengan kualitas yang beragam ∗ .  

Beberapa yang terbaik antara lain Monads as containers dan Monads as computation karya Cale Gibbard; All About Monads karya Jeff Newbern , panduan komprehensif dengan banyak contoh; dan You Could Have Invented Monads! karya Dan Piponi , yang menampilkan latihan-latihan hebat. Jika Anda hanya ingin tahu cara menggunakannya IO, Anda dapat melihat Introduction to IO . Bahkan ini hanyalah sebagian kecil; timeline tutorial monad adalah daftar yang lebih lengkap. (Semua tutorial monad ini telah memicu parodi seperti think of a monad ... serta jenis reaksi balik lainnya seperti Monads! (and Why Monad Tutorials Are All Awful) atau Abstraction, intuition, and the “monad tutorial fallacy” .)

Referensi monad bagus lainnya yang tidak selalu berupa tutorial meliputi ulasan fungsi-fungsi dalam oleh Henk-Jan van Tuyl , panduan lapanganControl.Monad oleh Dan Piponi , artikel Tim Newsham berjudul What's a Monad?, dan artikel unggulan Chris Smith berjudul Why Do Monads Matter?. Terdapat juga banyak postingan blog yang telah ditulis tentang berbagai aspek monad; kumpulan tautan dapat ditemukan di bawah Artikel blog/Monad .

Untuk bantuan dalam membangun monad dari awal, dan untuk mendapatkan "penyematan mendalam" dari operasi monad yang cocok untuk digunakan, misalnya, dalam mengkompilasi bahasa khusus domain, lihat paket operasional Apfelmus .  

Salah satu keunikan kelas Monaddan sistem tipe Haskell adalah tidak mungkin untuk secara langsung mendeklarasikan Monadinstance untuk tipe yang memerlukan batasan kelas pada datanya, bahkan jika tipe tersebut merupakan monad dari sudut pandang matematika. Misalnya, Data.Setmemerlukan Ordbatasan pada datanya, sehingga tidak dapat dengan mudah dijadikan instance dari Monad. Solusi untuk masalah ini pertama kali dijelaskan oleh Eric Kidd , dan kemudian dibuat menjadi pustaka bernama rmonad oleh Ganesh Sittampalam dan Peter Gavin.

Ada banyak alasan bagus untuk menghindari donotasi; beberapa bahkan menganggapnya berbahaya.  
Monad dapat digeneralisasikan dengan berbagai cara; untuk penjelasan tentang salah satu kemungkinannya, lihat makalah Robert Atkey tentang monad berparameter , atau Beyond Monads karya Dan Piponi.  

Bagi mereka yang cenderung pada teori kategori, monad dapat dilihat sebagai monoid ( Dari Monoid ke Monad ) dan juga sebagai operator penutupan ( Triple dan Penutupan ). Artikel Derek Elkins dalam edisi ke-13 Monad.Reader berisi uraian tentang landasan teori kategori dari beberapa Monadcontoh standar, seperti Statedan Cont. Jonathan Hill dan Keith Clarke memiliki makalah awal yang menjelaskan hubungan antara monad sebagaimana muncul dalam teori kategori dan sebagaimana digunakan dalam pemrograman fungsional . Ada juga halaman web oleh Oleg Kiselyov yang menjelaskan sejarah monad IO.  
Tautan ke lebih banyak makalah penelitian terkait monad dapat ditemukan di bawah Makalah penelitian/Monad dan panah.  

__MonadFail__  
Beberapa monad mendukung gagasan kegagalan , tanpa harus mendukung gagasan pemulihan yang disarankan oleh MonadPlus, dan mungkin termasuk mekanisme pelaporan kesalahan primitif. Gagasan ini diungkapkan oleh yang relatif tidak berprinsip MonadFail. Sejak GHC 8.8, failmetode dari MonadFaildigunakan untuk kegagalan pencocokan pola dalam dopengikatan. Tetapi ada banyak monad, seperti Reader, State, Writer, RWST, dan Contyang sama sekali tidak mendukung failmetode yang sah, sehingga mereka tidak memiliki MonadFailinstance.  
Lihat proposal MonadFail untuk mengetahui sejarah failmetode ini.  

__Definisi__  
```
kelas Monad m => MonadFail m di mana 
  fail :: String -> ma
```
__Hukum__  
`gagal s >>= m = gagal s`  

__Transformator Monad__  
Seringkali kita ingin menggabungkan dua monad menjadi satu: misalnya, untuk memiliki komputasi yang memiliki status dan nondeterministik ( State+ []), atau komputasi yang mungkin gagal dan dapat berkonsultasi dengan lingkungan hanya baca ( Maybe+ Reader), dan sebagainya. Sayangnya, monad tidak dapat digabungkan sebaik functor aplikatif (alasan lain untuk menggunakan Applicativejika Anda tidak membutuhkan kekuatan penuh yang Monaddiberikannya), tetapi beberapa monad dapat digabungkan dengan cara tertentu.  

__Transformator monad standar__  
Pustaka transformer menyediakan sejumlah transformer monad standar . Setiap transformer monad menambahkan kemampuan/fitur/efek tertentu pada monad yang sudah ada.  
- IdentityTadalah transformer identitas, yang memetakan monad ke (sesuatu yang isomorfik dengan) dirinya sendiri. Ini mungkin tampak tidak berguna pada pandangan pertama, tetapi berguna karena alasan yang sama dengan idfungsi tersebut -- ia dapat diteruskan sebagai argumen ke hal-hal yang diparameterisasi di atas transformer monad arbitrer, ketika Anda sebenarnya tidak menginginkan kemampuan tambahan apa pun.  
- StateTmenambahkan status baca-tulis.  
- ReaderTmenambahkan lingkungan hanya baca.  
- WriterTmenambahkan log hanya-tulis.  
- RWSTdengan mudah menggabungkan ReaderT, WriterT, dan StateTmenjadi satu.  
- MaybeTmenambah kemungkinan kegagalan.  
- ErrorTmenambahkan kemungkinan kegagalan dengan tipe sembarang untuk merepresentasikan kesalahan.
- ListTmenambahkan nondeterminisme (namun, lihat pembahasan ListTdi bawah).  
- ContTmenambahkan penanganan kelanjutan  

Misalnya, StateT s Maybeadalah sebuah contoh dari Monad; komputasi tipe StateT s Maybe adapat gagal, dan memiliki akses ke keadaan mutable tipe s. Transformator monad dapat ditumpuk berkali-kali. Satu hal yang perlu diingat saat menggunakan transformator monad adalah urutan komposisi itu penting. Misalnya, ketika sebuah StateT s Maybe akomputasi gagal, keadaan berhenti diperbarui (bahkan, keadaan tersebut hilang begitu saja); di sisi lain, keadaan sebuah MaybeT (State s) akomputasi dapat terus dimodifikasi bahkan setelah komputasi "gagal". Ini mungkin tampak terbalik, tetapi itu benar. Transformator monad membangun monad komposit "dari dalam ke luar"; MaybeT (State s) aisomorfik dengan s -> (Maybe a, s). (Lambdabot memiliki @unmtlperintah yang sangat penting yang dapat Anda gunakan untuk "membongkar" tumpukan transformator monad dengan cara ini.) Secara intuitif, monad menjadi "lebih mendasar" semakin jauh Anda masuk ke dalam tumpukan, dan efek monad dalam "memiliki prioritas" atas efek monad luar. Tentu saja, ini hanya sekadar penjelasan umum, dan jika Anda tidak yakin dengan urutan yang tepat untuk beberapa monad yang ingin Anda gabungkan, tidak ada pengganti untuk menggunakan @unmtlatau sekadar mencoba berbagai opsi yang ada.

__Definisi dan hukum__  
Semua transformer monad harus mengimplementasikan MonadTranskelas tipe yang didefinisikan dalam Control.Monad.Trans.Class:
```
kelas MonadTrans t di mana 
  lift :: Monad m => ma -> tma
```
Hal ini memungkinkan komputasi sembarangan dalam monad dasar muntuk "diangkat" menjadi komputasi dalam monad yang telah ditransformasikan t m. (Perhatikan bahwa penerapan tipe berasosiasi ke kiri, sama seperti penerapan fungsi, jadi t m a = (t m) a.)  
liftharus memenuhi hukum
```
lift . return = return 
lift (m >>= f) = lift m >>= (lift . f)
```
yang secara intuitif menyatakan bahwa mengubah liftkomputasi m amenjadi t m akomputasi dengan cara yang "masuk akal", yang mengirimkan returndan ke (>>=)dan .mreturn(>>=)t m  

__Kelas tipe Transformer dan gaya "kemampuan"__  
∗ Satu-satunya masalah dengan skema ini adalah jumlah instance yang dibutuhkan meningkat secara kuadratik seiring bertambahnya jumlah transformator monad standar—tetapi karena kumpulan transformator monad standar saat ini tampaknya memadai untuk sebagian besar kasus penggunaan umum, ini mungkin bukan masalah besar.  

Terdapat juga kelas tipe (yang disediakan oleh mtlpaket ) untuk operasi setiap transformer. Misalnya, MonadStatekelas tipe menyediakan metode khusus status getdan put, memungkinkan Anda untuk menggunakan metode ini dengan mudah tidak hanya dengan State, tetapi juga dengan monad apa pun yang merupakan instance dari MonadState—termasuk MaybeT (State s), StateT s (ReaderT r IO), dan seterusnya. Kelas tipe serupa ada untuk Reader, Writer, Cont, IO, dan lainnya ∗.

Kelas tipe ini memiliki dua tujuan. Pertama, kelas ini menghilangkan (sebagian besar) kebutuhan untuk menggunakan secara eksplisit lift, memberikan cara yang diarahkan tipe untuk secara otomatis menentukan jumlah panggilan yang tepat ke lift. Cukup menulis putakan secara otomatis diterjemahkan menjadi lift . put, lift . lift . put, atau sesuatu yang serupa tergantung pada tumpukan monad konkret yang Anda gunakan.  

Kedua, mereka memberi Anda lebih banyak fleksibilitas untuk beralih antara tumpukan monad konkret yang berbeda. Misalnya, jika Anda menulis algoritma berbasis keadaan, jangan menulis
```
foo :: State Int Char 
foo = modify (*2) >> return 'x'
```
tetapi lebih tepatnya
```
foo :: MonadState Int m => m Char 
foo = modify (*2) >> return 'x'
```
Nah, jika di kemudian hari Anda menyadari perlu memperkenalkan kemungkinan kegagalan, Anda mungkin beralih dari State Intke MaybeT (State Int). Tipe versi pertama dari fooperlu dimodifikasi untuk mencerminkan perubahan ini, tetapi versi kedua dari foomasih dapat digunakan apa adanya.

Namun, gaya "berbasis kemampuan" semacam ini ( misalnya, menentukan bahwa fooini berlaku untuk monad apa pun dengan "kemampuan state") dengan cepat menemui masalah ketika Anda mencoba untuk meningkatkannya secara naif: misalnya, bagaimana jika Anda perlu mempertahankan dua state independen? Kerangka kerja untuk memecahkan masalah ini dan masalah terkait dijelaskan oleh Schrijvers dan Olivera ( Monads, zippers and views: virtualizing the monad stack, ICFP 2011 ) dan diimplementasikan dalam Monatronpaket .

__Menggabungkan monad__  
Apakah komposisi dua monad selalu menghasilkan monad? Seperti yang telah disinggung sebelumnya, jawabannya adalah tidak.  
Karena Applicativefunctor tertutup terhadap komposisi, masalahnya pasti terletak pada join. Memang, misalkan mdan nadalah monad sembarang; untuk membuat monad dari komposisi mereka, kita perlu dapat mengimplementasikan  
`gabung :: m (n (m (na))) -> m (na)`  

Namun, tidak jelas bagaimana hal ini dapat dilakukan secara umum. Metode joinuntuk mtidak membantu, karena kedua kemunculan mtidak bersebelahan (dan demikian pula untuk n).  
Namun, salah satu situasi di mana hal itu dapat dilakukan adalah jika n terdistribusi atas m, yaitu, jika ada fungsi  
`distribusi :: n (ma) -> m (na)`  

memenuhi hukum tertentu. Lihat Jones dan Duponcheel ( Composing Monads ); lihat juga bagian tentang Traversable .  
Untuk pembahasan dan analisis yang jauh lebih mendalam mengenai kegagalan monad untuk tertutup di bawah komposisi, lihat pertanyaan ini di StackOverflow .

__Bacaan lebih lanjut__  
Sebagian besar pustaka monad transformer (awalnya mtl, sekarang terbagi antara mtldan transformers), termasuk Reader, Writer, State, dan monad lainnya, serta kerangka kerja monad transformer itu sendiri, terinspirasi oleh makalah klasik Mark Jones, Functional Programming with Overloading and Higher-Order Polymorphism . Makalah ini masih sangat layak dibaca—dan sangat mudah dipahami—setelah hampir lima belas tahun.  

Lihat pesan milis Edward Kmett untuk deskripsi sejarah dan hubungan antar paket monad transformer ( mtl, transformers, monads-fd, monads-tf).  

Terdapat dua referensi yang sangat baik tentang monad transformer. Buku Martin Grabmüller, Monad Transformers Step by Step , memberikan deskripsi menyeluruh, dengan contoh-contoh yang berjalan, tentang cara menggunakan monad transformer untuk membangun komputasi dengan berbagai efek secara elegan. Artikel Cale Gibbard tentang cara menggunakan monad transformer lebih praktis, menjelaskan cara menyusun kode menggunakan monad transformer agar penulisan kode menjadi semudah mungkin. Tempat lain yang bagus untuk memulai mempelajari monad transformer adalah postingan blog oleh Dan Piponi .

Transformator ListTdari transformerspaket tersebut hadir dengan peringatan bahwa ListT mhanya merupakan monad ketika mbersifat komutatif , yaitu, ketika ma >>= \a -> mb >>= \b -> foosetara dengan mb >>= \b -> ma >>= \a -> foo(yaitu urutan m efek tidak penting). Untuk salah satu penjelasannya, lihat postingan blog Dan Piponi "Mengapa bukan ListT []monad" . Untuk contoh lainnya, serta desain untuk versi ListTyang tidak memiliki masalah ini, lihat ListTdilakukan dengan benar .

Ada cara alternatif untuk menyusun monad, menggunakan koproduk, seperti yang dijelaskan oleh Lüth dan Ghani . Metode ini menarik tetapi belum (atau mungkin belum?) digunakan secara luas. Untuk alternatif yang lebih baru, lihat Extensible Effects: An Alternative to Monad Transformers karya Kiselyov dkk . 

__MonadFix__  
Catatan: MonadFixdisertakan di sini untuk kelengkapan (dan karena menarik) tetapi tampaknya tidak banyak digunakan. Melewatkan bagian ini pada pembacaan pertama tidak masalah (dan mungkin bahkan disarankan).  

__do rec notasi__  
Kelas ini MonadFixmenjelaskan monad yang mendukung operasi titik tetap khusus mfix :: (a -> m a) -> m a, yang memungkinkan keluaran komputasi monadik didefinisikan melalui rekursi (yang memiliki efek). Hal ini didukung di GHC oleh notasi "recursive do" khusus, yang diaktifkan oleh -XRecursiveDoflag. Di dalam sebuah doblok, seseorang dapat memiliki blok bersarang rec, seperti ini:  
```
lakukan { x <- foo 
   ; rek { y <- baz 
         ; z <- batang 
         ; bob 
         } 
   ; w <- frob 
   }
```
Biasanya (jika kita menggunakan dosebagai pengganti recpada contoh di atas), yakan berada dalam cakupan di bardan bobtetapi tidak di baz, dan zhanya akan berada dalam cakupan di . Namun, bobdengan , dan keduanya berada dalam cakupan di ketiga , , dan . Sebuah blok analog dengan blok seperti . recyzbazbarbobreclet
```
let { y = baz 
    ; z = bar 
    } 
in bob
```
Karena, di Haskell, setiap variabel yang terikat dalam sebuah letblok berada dalam cakupan di seluruh blok tersebut. (Dari sudut pandang ini, doblok normal Haskell analog dengan let*konstruksi Scheme.)

Untuk apa fitur seperti itu dapat digunakan? Salah satu contoh yang memotivasi yang diberikan dalam makalah asli yang menjelaskan MonadFix(lihat di bawah) adalah pengkodean deskripsi sirkuit. Sebuah baris dalam doblok seperti  
`x <- gerbang yz`  

menjelaskan sebuah gerbang yang kabel inputnya diberi label ydan zdan kabel outputnya diberi label x. Namun, banyak (sebagian besar?) rangkaian yang berguna melibatkan semacam loop umpan balik, sehingga tidak mungkin untuk menuliskannya dalam doblok -normal (karena beberapa kabel harus disebutkan sebagai input sebelum dicantumkan sebagai output). Menggunakan recblok memecahkan masalah ini.  

__Contoh dan intuisi__  
Tentu saja, tidak setiap monad mendukung pengikatan rekursif semacam itu. Namun, seperti yang disebutkan di atas, cukup memiliki implementasi yang mfix :: (a -> m a) -> m amemenuhi beberapa hukum. Mari kita coba mengimplementasikan mfixuntuk Maybemonad tersebut. Artinya, kita ingin mengimplementasikan sebuah fungsi.  
`mungkinPerbaiki :: (a -> Mungkin a) -> Mungkin a`  

∗ Sebenarnya, fiximplementasinya sedikit berbeda karena alasan efisiensi; tetapi definisi yang diberikan setara dan lebih sederhana untuk tujuan saat ini.Mari kita pikirkan sejenak tentang implementasi ∗ dari non-monadik fix :: (a -> a) -> a:  
`tetapkan f = f (tetapkan f)`  

Terinspirasi oleh fix, upaya pertama kami dalam mengimplementasikan maybeFixmungkin akan seperti ini:
```
maybeFix :: (a -> Maybe a) -> Maybe a 
maybeFix f = maybeFix f >>= f
```
Ini memiliki tipe yang tepat. Namun, sepertinya ada yang salah: tidak ada hal khusus di sini tentang Maybe; maybeFixsebenarnya memiliki tipe yang lebih umum Monad m => (a -> m a) -> m a. Tapi bukankah kita baru saja mengatakan bahwa tidak semua monad mendukung mfix?  

Jawabannya adalah meskipun implementasi ini maybeFixmemiliki tipe yang tepat, ia tidak memiliki semantik yang dimaksud. Jika kita memikirkan bagaimana cara (>>=)kerja monad Maybe(dengan mencocokkan pola pada argumen pertamanya untuk melihat apakah itu Nothingatau Just), kita dapat melihat bahwa definisi ini maybeFixsama sekali tidak berguna: ia hanya akan melakukan rekursi tanpa henti, mencoba memutuskan apakah akan mengembalikan Nothingatau Just, tanpa pernah sekalipun melirik ke arah f.

Kuncinya adalah berasumsi bahwa itu maybeFixakan kembali Just, dan melanjutkan hidup!
```
maybeFix :: (a -> Maybe a) -> Maybe a 
maybeFix f = ma 
  where ma = f (fromJust ma)
```
Ini berarti bahwa hasil dari maybeFixadalah ma, dan dengan asumsi bahwa ma = Just x, maka hasil tersebut didefinisikan (secara rekursif) sama dengan f x.  

Mengapa ini tidak apa-apa? Bukankah ini fromJusthampir sama buruknya dengan unsafePerformIO? Nah, biasanya, ya. Ini hampir satu-satunya situasi di mana hal itu dibenarkan! Hal menarik yang perlu diperhatikan adalah bahwa maybeFix tidak akan pernah mengalami crash -- meskipun tentu saja, mungkin gagal untuk berhenti. Satu-satunya cara kita bisa mendapatkan crash adalah jika kita mencoba mengevaluasi fromJust maketika kita tahu bahwa ma = Nothing. Tetapi bagaimana kita bisa tahu ma = Nothing? Karena madidefinisikan sebagai f (fromJust ma), maka ekspresi ini pasti telah dievaluasi menjadi Nothing-- dalam hal ini tidak ada alasan bagi kita untuk mengevaluasi fromJust ma sejak awal!

Untuk melihat hal ini dari sudut pandang lain, kita dapat mempertimbangkan tiga kemungkinan. Pertama, jika fmenghasilkan output Nothingtanpa melihat argumennya, maka maybeFix fjelas akan mengembalikan Nothing. Kedua, jika fselalu menghasilkan Just x, di mana xbergantung pada argumennya, maka rekursi dapat berjalan dengan bermanfaat: fromJust maakan dapat mengevaluasi menjadi x, sehingga memberikan fkembali output ke sebagai input. Ketiga, jika fmencoba menggunakan argumennya untuk memutuskan apakah akan menghasilkan Justatau Nothing, maka maybeFix ftidak akan berhenti: mengevaluasi fargumen membutuhkan evaluasi mauntuk melihat apakah itu Just, yang membutuhkan evaluasi f (fromJust ma), yang membutuhkan evaluasi ma, ... dan seterusnya.

Terdapat juga contoh untuk MonadFixdaftar (yang bekerja secara analog dengan contoh untuk Maybe), untuk ST, dan untuk IO. Contoh untukIO sangat menarik: ia membuat yang baru (kosong) MVar, segera membaca isinya menggunakan unsafeInterleaveIO(yang menunda pembacaan sebenarnya secara bertahap hingga nilai tersebut dibutuhkan), menggunakan isi MVaruntuk menghitung nilai baru, yang kemudian ditulis kembali ke MVar. Hampir tampak, secara menakutkan, bahwa mfixmengirimkan nilai kembali ke masa lalu melalui MVar-- meskipun tentu saja yang sebenarnya terjadi adalah pembacaan ditunda cukup lama (melalui unsafeInterleaveIO) untuk memulai proses.  

__mdosintaks__  
Contoh di awal bagian ini juga dapat ditulis
```
mdo { x <- foo 
    ; kamu <- baz 
    ; z <- batang 
    ; bob 
    ; w <- frob 
    }
```
yang akan diterjemahkan ke dalam contoh aslinya (dengan asumsi, misalnya, bardan bobmengacu pada y). Perbedaannya adalah mdoakan menganalisis kode untuk menemukan blok rekursif minimal, yang akan ditempatkan dalam recblok, sedangkan recblok diuraikan langsung menjadi panggilan ke mfixtanpa analisis lebih lanjut.  

__Bacaan lebih lanjut__  
Untuk informasi lebih lanjut (seperti aturan desugaring yang tepat untuk recblok), lihat makalah lokakarya Haskell tahun 2002 karya Levent Erkök dan John Launchbury, A Recursive do for Haskell , atau untuk detail lengkapnya, tesis Levent Erkök, Value Recursion in Monadic Computations . (Perhatikan, saat membaca, bahwa MonadFixsebelumnya disebut MonadRec.) Anda juga dapat membaca bagian manual pengguna GHC tentang notasi do rekursif .

__Semigroup__  
Semigrup adalah sebuah himpunan $S$ bersama dengan operasi biner $\oplus$ yang menggabungkan elemen-elemen dari $S$. Operator $\oplus$ tersebut harus bersifat asosiatif (yaitu, $(a \oplus b) \oplus c = a \oplus (b \oplus c)$, untuk setiap $a, b, c \in S$).

Sebagai contoh, bilangan asli jika dijumlahkan membentuk semigrup: jumlah dari dua bilangan asli mana pun adalah bilangan asli, dan $(a + b) + c = a + (b + c)$ untuk setiap bilangan asli $a$, $b$, dan $c$. Bilangan bulat di bawah perkalian juga membentuk semigrup, seperti halnya bilangan bulat (atau bilangan rasional, atau bilangan riil) di bawah $\max$ atau $\min$. Nilai Boolean di bawah konjungsi dan disjungsi, daftar di bawah konkatenasi, fungsi dari suatu himpunan ke dirinya sendiri di bawah komposisi ... Semigrup muncul di mana-mana, begitu Anda tahu di mana mencarinya.  

__Definisi__  
Mulai versi 4.9 dari basepaket ini (yang disertakan dengan GHC 8.0), semigrup didefinisikan dalam Data.Semigroupmodul tersebut. (Jika Anda bekerja dengan versi base sebelumnya, atau ingin menulis pustaka yang mendukung versi base sebelumnya, Anda dapat menggunakan semigroupspaket ini.)  

Definisi kelas Semigrouptipe ( haddock ) adalah sebagai berikut:
```
class Semigroup a where 
  (<>) :: a -> a -> a 

  sconcat :: NonEmpty a -> a 
  sconcat (a :| as) = ​​go a as where 
    go b (c:cs) = b <> go c cs 
    go b [] = b 

  stimes :: Integral b => b -> a -> a 
  stimes = ...
```
Metode yang benar-benar penting adalah (<>), yang mewakili operasi biner asosiatif. Dua metode lainnya memiliki implementasi default dalam bentuk (<>), dan disertakan dalam kelas tipe jika beberapa instance dapat memberikan implementasi yang lebih efisien daripada default.  

sconcat mengurangi daftar tak kosong menggunakan (<>). Untuk sebagian besar kasus, ini sama dengan foldr1 (<>), tetapi bisa berupa waktu konstan untuk semigrup idempoten.  

stimes nsetara dengan (tetapi terkadang jauh lebih efisien daripada) sconcat . replicate n. Definisi default-nya menggunakan perkalian dengan penggandaan (juga dikenal sebagai eksponensiasi dengan pengkuadratan). Untuk banyak semigrup, ini merupakan optimasi penting; untuk beberapa, seperti daftar, ini sangat buruk dan harus diganti.  
Lihat dokumentasi haddock untuk informasi lebih lanjut tentang sconcatdan stimes.

__Hukum__  
Satu-satunya hukum adalah bahwa itu (<>)harus asosiatif:  
`(x <> y) <> z = x <> (y <> z)`  

__Monoid__  
Banyak semigrup memiliki elemen khusus $e$ yang mana operasi biner $\oplus$ adalah identitas, yaitu $e \oplus x = x \oplus e = x$ untuk setiap elemen $x$. Semigrup dengan elemen identitas seperti itu disebut monoid.  

__Definisi__  
Definisi Monoidkelas tipe (didefinisikan dalam Data.Monoid; haddock ) adalah:
```
kelas Monoid a di mana 
  mempty :: a 
  mappend :: a -> a -> a 

  mconcat :: [a] -> a 
  mconcat = foldr mappend mempty
```
Nilai tersebut memptymenentukan elemen identitas monoid, dan mappend merupakan operasi biner. Definisi default untuk mconcat "mengurangi" daftar elemen dengan menggabungkannya semua dengan mappend, menggunakan lipatan kanan. Ini hanya ada di Monoidkelas agar instance tertentu memiliki opsi untuk menyediakan implementasi alternatif yang lebih efisien; biasanya, Anda dapat mengabaikannya dengan aman mconcatsaat membuat Monoidinstance, karena definisi default-nya akan berfungsi dengan baik.

Metode-metode tersebut Monoiddiberi nama yang agak kurang tepat; metode-metode tersebut terinspirasi oleh instance daftar dari Monoid, di mana memang mempty = []dan mappend = (++), tetapi ini menyesatkan karena banyak monoid tidak ada hubungannya dengan penambahan (lihat Komentar dari OCaml Hacker Brian Hurt di milis Haskell-cafe). Situasi ini sedikit diperbaiki oleh (<>), yang disediakan sebagai alias untuk mappend.

Perhatikan bahwa (<>)alias untuk mappendkonflik dengan Semigroupmetode dengan nama yang sama. Karena alasan ini, Data.Semigroupmengekspor ulang sebagian besar Data.Monoid; untuk menggunakan semigrup dan monoid bersama-sama, cukup impor Data.Semigroup, dan pastikan semua tipe Anda memiliki instance Semigroupdan Monoid(dan bahwa (<>) = mappend).  

__Hukum__  
Tentu saja, setiap Monoidcontoh sebenarnya harus berupa monoid dalam pengertian matematika, yang menyiratkan hukum-hukum berikut:
```
mempty `mappend` x = x 
x `mappend` mempty = x 
(x `mappend` y) `mappend` z = x `mappend` (y `mappend` z)
```

__Instansi__  
Ada beberapa Monoidcontoh menarik yang didefinisikan di dalamnya Data.Monoid.  
- [a]adalah sebuah Monoid, dengan mempty = []dan mappend = (++). Tidak sulit untuk memeriksa bahwa (x ++ y) ++ z = x ++ (y ++ z)untuk setiap daftar x, y, dan z, dan bahwa daftar kosong adalah identitasnya: [] ++ x = x ++ [] = x.  
- Seperti yang telah disebutkan sebelumnya, kita dapat membuat monoid dari tipe numerik apa pun baik dalam penjumlahan maupun perkalian. Namun, karena kita tidak dapat memiliki dua instance untuk tipe yang sama, Data.Monoidmaka disediakan dua newtypepembungkus, Sumdan Product, dengan Monoidinstance yang sesuai.
```
> getSum (mconcat . map Sum $ [1..5]) 
15 
> getProduct (mconcat . map Product $ [1..5]) 
120
```
Kode contoh ini tentu saja konyol; kita bisa saja menulis  
- sum [1..5]dan product [1..5]. Meskipun demikian, contoh-contoh ini berguna dalam konteks yang lebih umum, seperti yang akan kita lihat di bagian tentangFoldable.  
- Any dan Allmerupakan newtypepembungkus yang menyediakan Monoidcontoh untuk Bool(masing-masing di bawah disjungsi dan konjungsi).  
- Ada tiga contoh untuk Maybe: contoh dasar yang mengangkat Monoidcontoh untuk amenjadi contoh untuk Maybe a, dan dua newtypepembungkus Firstdan Lastuntuk yang mappendmemilih item non- pertama (atau terakhir) Nothing.  
- Endo aadalah pembungkus newtype untuk fungsi a -> a, yang membentuk monoid di bawah komposisi.  
- Ada beberapa cara untuk "meningkatkan" Monoidinstance ke instance dengan struktur tambahan. Kita telah melihat bahwa sebuah instance untuk adapat ditingkatkan ke instance untuk Maybe a. Ada juga instance tuple: jika adan badalah instance dari Monoid, maka begitu juga (a,b), menggunakan operasi monoid untuk adan bdengan cara berpasangan yang jelas. Terakhir, jika aadalah Monoid, maka begitu juga tipe fungsi e -> auntuk setiap e; khususnya, g `mappend` hadalah fungsi yang menerapkan gdan hpada argumennya dan kemudian menggabungkan hasilnya menggunakan Monoidinstance yang mendasarinya untuk a. Ini bisa sangat berguna dan elegan (lihat contoh ).  
- Tipe ini Ordering = LT | EQ | GTadalah Monoid, yang didefinisikan sedemikian rupa sehingga mconcat (zipWith compare xs ys)menghitung urutan leksikografis dari xsdan ys(jika xsdan ysmemiliki panjang yang sama). Secara khusus, mempty = EQ, dan mappenddievaluasi ke argumen non-paling kirinya EQ(atau EQjika kedua argumen adalah EQ). Ini dapat digunakan bersama dengan instance fungsi untuk Monoidmelakukan beberapa hal cerdas ( contoh ).  
- Terdapat juga Monoidcontoh untuk beberapa struktur data standar di pustaka kontainer ( haddock ), termasuk Map, Set, dan Sequence.

Monoid juga digunakan untuk mengaktifkan beberapa instance kelas tipe lainnya. Seperti yang telah disebutkan sebelumnya, kita dapat menggunakan Monoiduntuk membuat ((,) e)instance dari Applicative:  
```
instance Monoid e => Applicative ((,) e) where 
  pure :: Monoid e => a -> (e,a) 
  pure x = (mempty, x) 

  (<*>) :: Monoid e => (e,a -> b) -> (e,a) -> (e,b) 
  (u, f) <*> (v, x) = (u `mappend` v, fx)
```
Monoiddapat digunakan dengan cara yang sama untuk membuat ((,) e)instance dari Monadjuga; ini dikenal sebagai monad penulis . Seperti yang telah kita lihat, Writerdan WriterTmasing-masing adalah pembungkus dan transformator newtype untuk monad ini.  
Monoidjuga memainkan peran kunci dalam Foldablekelas tipe (lihat bagian Foldable ).

__Bacaan lebih lanjut__  
Monoid mendapat cukup banyak perhatian pada tahun 2009, ketika sebuah postingan blog oleh Brian Hurt mengeluhkan fakta bahwa nama-nama banyak kelas tipe Haskell ( Monoidkhususnya) diambil dari matematika abstrak. Hal ini menghasilkan diskusi panjang di Haskell-cafe yang memperdebatkan poin tersebut dan membahas monoid secara umum.  

∗ Semoga namanya abadi selamanya.  

Namun, hal ini dengan cepat diikuti oleh beberapa postingan blog tentang Monoid ∗ . Pertama, Dan Piponi menulis postingan pengantar yang bagus, Haskell Monoids and their Uses . Ini dengan cepat diikuti oleh Monoids and Finger Trees karya Heinrich Apfelmus , sebuah penjelasan yang mudah dipahami tentang makalah klasik Hinze dan Paterson tentang pohon jari 2-3 , yang menggunakan dengan sangat cerdas Monoiduntuk mengimplementasikan struktur data yang elegan dan generik. Dan Piponi kemudian menulis dua artikel menarik tentang penggunaan Monoids (dan pohon jari): Fast Incremental Regular Expressions dan Beyond Regular Expressions

Dalam konteks yang serupa, artikel David Place tentang peningkatan Data.Mapuntuk menghitung lipatan inkremental (lihat Monad Reader edisi 11 ) juga merupakan contoh yang baik tentang penggunaan Monoiduntuk menggeneralisasi struktur data.

Beberapa contoh Monoidpenggunaan menarik lainnya termasuk membangun kombinator pengurutan daftar yang elegan , mengumpulkan informasi yang tidak terstruktur , menggabungkan distribusi probabilitas , dan serangkaian postingan brilian oleh Chung-Chieh Shan dan Dylan Thurston yang menggunakan Monoids untuk memecahkan teka-teki kombinatorial yang sulit secara elegan (diikuti oleh bagian 2 , bagian 3 , bagian 4 ).  

Seaneh apa pun kedengarannya, monad sebenarnya dapat dilihat sebagai semacam monoid, dengan joinberperan sebagai operasi biner dan returnberperan sebagai identitas; lihat postingan blog Dan Piponi  

__Kegagalan dan pilihan: Alternative, MonadPlus, ArrowPlus__  
Beberapa kelas ( Applicative, Monad, Arrow) memiliki subkelas "monoidal", yang dimaksudkan untuk memodelkan komputasi yang mendukung "kegagalan" dan "pilihan" (dalam pengertian yang sesuai).  

__Definisi__  
Kelas Alternativetipe ( haddock ) diperuntukkan bagi Applicativefunctor yang juga memiliki struktur monoid:  
```
kelas Applicative f => Alternative f di mana 
  kosong :: fa 
  (<|>) :: fa -> fa -> fa 

  beberapa :: fa -> f [a] 
  banyak :: fa -> f [a]
```
Intuisi dasarnya adalah bahwa emptymewakili semacam "kegagalan", dan (<|>)mewakili pilihan di antara alternatif. (Namun, intuisi ini tidak sepenuhnya menangkap nuansa yang mungkin; lihat bagian tentang Hukum di bawah.) Tentu saja, (<|>)harus asosiatif dan emptyharus menjadi elemen identitasnya. Instance dari Alternativeharus mengimplementasikan emptydan (<|>); somedan manymemiliki implementasi default tetapi disertakan dalam kelas karena implementasi khusus mungkin lebih efisien daripada default.  
Definisi default dari somedan manypada dasarnya diberikan oleh  
```
beberapa v = (:) <$> v <*> banyak v 
banyak v = beberapa v <|> murni []
```
(meskipun karena suatu alasan, pada kenyataannya keduanya tidak didefinisikan melalui rekursi timbal balik). Intuisinya adalah bahwa keduanya terus berjalan v, mengumpulkan hasilnya ke dalam sebuah daftar, sampai gagal; some vmembutuhkan vkeberhasilan setidaknya sekali, sedangkan many vtidak membutuhkan keberhasilan sama sekali. Artinya, manymewakili 0 atau lebih pengulangan v, sedangkan somemewakili 1 atau lebih pengulangan. Perhatikan bahwa somedan manytidak masuk akal untuk semua contoh Alternative; hal ini akan dibahas lebih lanjut di bawah ini.  

Demikian pula, MonadPlus( haddock ) adalah untuk Monads dengan struktur monoid:  
```
kelas Monad m => MonadPlus m di mana 
  mzero :: ma 
  mplus :: ma -> ma -> ma
```
Terakhir, ArrowZerodan ArrowPlus( haddock ) mewakili Arrows ( lihat di bawah ) dengan struktur monoid:  
```
class Arrow arr => ArrowZero arr where 
  zeroArrow :: b `arr` c 

class ArrowZero arr => ArrowPlus arr where 
  (<+>) :: (b `arr` c) -> (b `arr` c) -> (b `arr` c)
```

__Instansi__  
Meskipun dokumen ini biasanya membahas hukum sebelum menyajikan contoh kasus, untuk Alternativedan teman-temannya, ada baiknya melakukan hal sebaliknya, karena ada beberapa kontroversi mengenai hukum-hukum tersebut dan akan sangat membantu jika kita memiliki beberapa contoh konkret dalam pikiran ketika membahasnya. Kita sebagian besar berfokus pada Alternativedi bagian ini dan bagian selanjutnya; sekarang karena Applicativemerupakan superkelas dari Monad, tidak ada alasan untuk menggunakan MonadPluslagi, dan ArrowPlusagak kurang jelas.  
- Maybeadalah sebuah contoh dari Alternative, di mana emptyadalah Nothingdan operator pilihan (<|>)menghasilkan argumen pertamanya ketika adalah Just, dan jika tidak menghasilkan argumen keduanya. Oleh karena itu, melipat daftar Maybedengan (<|>)(yang dapat dilakukan dengan asumdari Data.Foldable) menghasilkan Nothingnilai bukan pertama dalam daftar (atau Nothingjika tidak ada).  
- []adalah sebuah contoh, dengan emptydiberikan oleh daftar kosong, dan (<|>)sama dengan (++). Perlu dicatat bahwa ini identik dengan Monoidcontoh untuk [a], sedangkan contoh Alternativedan Monoiduntuk Maybeberbeda: Monoidcontoh untuk Maybe amembutuhkan Monoidcontoh untuk a, dan secara monoidal menggabungkan nilai-nilai yang terkandung ketika disajikan dengan dua Just.

Mari kita pikirkan perilaku somedan manyuntuk Maybedan []. Untuk Maybe, kita memiliki some Nothing = (:) <$> Nothing <*> many Nothing = Nothing <*> many Nothing = Nothing. Oleh karena itu kita juga memiliki many Nothing = some Nothing <|> pure [] = Nothing <|> pure [] = pure [] = Just []. Membosankan. Tetapi bagaimana dengan menerapkan somedan manyke Just? Faktanya, some (Just a)dan many (Just a)keduanya adalah yang terbawah! Masalahnya adalah karena Just aselalu "berhasil", rekursi tidak akan pernah berakhir. Secara teori hasilnya "seharusnya" berupa daftar tak terbatas [a,a,a,...]tetapi bahkan tidak dapat mulai menghasilkan elemen apa pun dari daftar ini, karena tidak ada cara bagi (<*>)operator untuk menghasilkan keluaran apa pun sampai ia tahu bahwa hasil dari panggilan ke manyakan menjadi Just.

Anda dapat memahami perilakunya []sendiri, tetapi pada akhirnya akan cukup mirip: somemenghasilkan manyhasil yang membosankan ketika diterapkan pada daftar kosong, dan menghasilkan nilai terendah ketika diterapkan pada daftar yang tidak kosong.

Pada akhirnya, somedan manyini hanya masuk akal jika digunakan dengan semacam Applicativeinstance "stateful", di mana suatu tindakan v, ketika dijalankan beberapa kali, dapat berhasil dalam jumlah terbatas dan kemudian gagal. Misalnya, parser memiliki perilaku ini, dan memang, parser adalah contoh awal yang memotivasi metode somedan many; lebih lanjut tentang ini di bawah.  
- Sejak GHC 8.0 (yaitu, base-4.9), ada sebuah instance untuk Alternative. IOmelempar emptypengecualian I/O, dan (<|>)bekerja dengan terlebih dahulu menjalankan argumen sebelah kirinya; jika argumen sebelah kiri melempar pengecualian I/O, (<|>)menangkap pengecualian tersebut dan kemudian memanggil argumen keduanya. (Perhatikan bahwa jenis pengecualian lain tidak ditangkap.) Ada cara lain yang jauh lebih baik untuk menangani kesalahan I/O, tetapi ini adalah cara cepat dan sederhana yang mungkin berfungsi untuk program sederhana sekali pakai, seperti ekspresi yang diketik pada prompt GHCi. Misalnya, jika Anda ingin membaca isi file tetapi menggunakan beberapa isi default jika file tidak ada, Anda cukup menulis readFile "somefile.txt" <|> return "default file contents".  
- ConcurrentlyDari asyncpaket tersebut terdapat sebuah Alternativeinstance, yang mana c1 <|> c2balapan c1dilakukan c2secara paralel, dan mengembalikan hasil dari mana pun yang selesai lebih dulu. emptyIni sesuai dengan aksi yang berjalan selamanya tanpa mengembalikan nilai.  
- Hampir semua tipe parser (misalnya dari parsec, megaparsec, trifecta, ...) memiliki sebuah Alternativeinstance, di mana emptyadalah kegagalan parsing tanpa syarat, dan (<|>)adalah pilihan yang condong ke kiri. Artinya, p1 <|> p2pertama-tama mencoba parsing dengan p1, dan jika p1gagal maka ia mencoba p2sebagai gantinya.
  
somedan manybekerja sangat baik dengan tipe parser yang memiliki sebuah Applicativeinstance: jika padalah sebuah parser, maka some pakan mengurai satu atau lebih kemunculan berurutan dari p(yaitu akan mengurai sebanyak pmungkin kemunculan dari dan kemudian berhenti), dan many pmengurai nol atau lebih kemunculan.

__Hukum__  
Tentu saja, contoh-contoh tersebut Alternativeharus memenuhi hukum monoid.
```
kosong <|> x = x 
x <|> kosong = x 
(x <|> y) <|> z = x <|> (y <|> z)
```
Dokumentasi untuk somedan manymenyatakan bahwa keduanya seharusnya menjadi "solusi terkecil" (yaitu terkecil dalam urutan parsial keterdefinisian) terhadap definisi default yang saling rekursif dan menjadi ciri khasnya. Namun, hal ini kontroversial , dan mungkin tidak benar-benar dipikirkan dengan matang.  

Karena Alternativemerupakan subkelas dari Applicative, pertanyaan yang wajar adalah, "bagaimana seharusnya emptydan (<|>)berinteraksi dengan (<*>)dan pure?"  
Hampir semua orang setuju dengan hukum nol kiri (meskipun lihat pembahasan tentang hukum nol kanan di bawah):  
`kosong <*> f = kosong`  

Namun, setelah ini barulah mulai agak rumit. Ternyata ada beberapa hukum lain yang mungkin bisa ditambahkan, dan setiap kasus memenuhi hukum yang berbeda.  
- Nol Kanan :  
Hukum lain yang jelas adalah  
`f <*> kosong = kosong`  
Hukum ini dipenuhi oleh sebagian besar kasus; namun, hukum ini tidak dipenuhi oleh IO. Setelah efek dalam fdieksekusi, tidak ada cara untuk membatalkannya jika kita kemudian menemukan pengecualian. Sekarang pertimbangkan Backwardstransformator aplikatif dari transformerspaket tersebut. Jika fadalah Applicative, maka juga Backwards f; ia bekerja dengan cara yang sama tetapi melakukan tindakan argumen ke (<*>)dalam urutan terbalik. Ada juga sebuah instance Alternative f => Alternative (Backwards f). Jika beberapa f(seperti IO) memenuhi nol kiri tetapi tidak nol kanan , maka Backwards fmemenuhi nol kanan tetapi tidak nol kiri ! Jadi bahkan hukum nol kiri pun patut dicurigai. Intinya adalah bahwa mengingat keberadaan , Backwardskita tidak dapat mengutamakan satu arah atau arah lainnya.  

- Distribusi Kiri :  
`(a <|> b) <*> c = (a <*> c) <|> (b <*> c)`  
Hukum distributivitas ini dipenuhi oleh []dan Maybe, seperti yang dapat Anda verifikasi. Namun, hukum ini tidak dipenuhi oleh IOatau sebagian besar parser. Alasannya adalah adan bdapat memiliki efek yang memengaruhi eksekusi c, dan sisi kiri mungkin gagal sementara sisi kanan berhasil.  
Sebagai contoh, pertimbangkan IO, dan anggaplah aselalu berhasil dieksekusi, tetapi cmelempar pengecualian I/O setelah adijalankan. Secara konkret, katakanlah, amungkin memastikan bahwa file tertentu tidak ada (menghapusnya jika ada atau tidak melakukan apa pun jika tidak ada), dan kemudian cmencoba membaca file tersebut. Dalam hal ini, (a <|> b) <*> cpertama-tama akan menghapus file tersebut, mengabaikan bkarena aberhasil, dan kemudian melempar pengecualian ketika cmencoba membaca file tersebut. Di sisi lain, bmungkin memastikan bahwa file yang sama memang ada. Dalam hal ini (a <*> c) <|> (b <*> c)akan berhasil: setelah (a <*> c)melempar pengecualian, pengecualian tersebut akan ditangkap oleh (<|>), dan kemudian (b <*> c)akan dicoba.  

Hukum ini tidak berlaku untuk parser karena alasan yang serupa: (a <|> b) <*> charus "berkomitmen" untuk melakukan parsing dengan aatau bsebelum menjalankan c, sedangkan (a <*> c) <|> (b <*> c)memungkinkan backtracking jika a <*> cgagal. Dalam kasus khusus di mana aberhasil tetapi cgagal setelah atetapi tidak setelah b, ini dapat memberikan hasil yang berbeda. Misalnya, anggaplah adan csama-sama mengharapkan untuk melihat dua tanda bintang, tetapi bmengharapkan untuk melihat hanya satu. Jika hanya ada tiga tanda bintang dalam input, b <*> cakan berhasil sedangkan a <*> ctidak akan berhasil.  

- Distribusi yang Tepat :  
`a <*> (b <|> c) = (a <*> b) <|> (a <*> c)`  
Hukum ini tidak dipenuhi oleh banyak contoh, tetapi tetap layak untuk dibahas. Secara khusus, hukum ini masih dipenuhi oleh Maybe. Namun, hukum ini tidak dipenuhi oleh, misalnya, daftar. Masalahnya adalah hasilnya muncul dalam urutan yang berbeda. Misalnya, misalkan a = [(+1), (*10)], b = [2], dan c = [3]. Maka sisi kiri menghasilkan [3,4,20,30], sedangkan sisi kanan adalah [3,20,4,30].  

IOjuga tidak memenuhi hukum tersebut, karena, misalnya, amungkin hanya berhasil pada eksekusi kedua(<|>) kalinya. Di sisi lain, parser mungkin memenuhi atau tidak memenuhi hukum ini, tergantung pada bagaimana mereka menangani backtracking. Parser yang dengan sendirinya melakukan backtracking penuh akan memenuhi hukum tersebut; tetapi untuk banyak pustaka kombinator parser, hal ini tidak berlaku, karena alasan efisiensi. Misalnya, parsec gagal memenuhi hukum ini: jika aberhasil saat mengonsumsi beberapa input, dan kemudian bgagal tanpa mengonsumsi input apa pun, maka sisi kiri mungkin berhasil sementara sisi kanan gagal: setelah (a <*> b)gagal, sisi kanan mencoba untuk berjalan kembali atanpa melakukan backtracking pada input ayang dikonsumsi oleh parser asli.  

- Tangkapan Kiri :  
`(a murni) <|> x = a murni`  
Secara intuitif, hukum ini menyatakan bahwa pureharus selalu mewakili komputasi yang "berhasil". Hukum ini dipenuhi oleh Maybe, IO, dan parser. Namun, hukum ini tidak dipenuhi oleh list, karena list mengumpulkan semua kemungkinan hasil: hal ini sesuai dengan [a] ++ x == [a]yang jelas salah.

Jadi, inilah situasinya: kita memiliki banyak contoh Alternative(dan MonadPlus), dengan setiap contoh memenuhi sebagian dari hukum-hukum ini. Terlebih lagi, subsetnya tidak selalu sama , sehingga tidak ada kumpulan hukum "standar" yang jelas untuk dipilih. Setidaknya untuk saat ini, kita hanya perlu menerima situasi ini. Saat menggunakan contoh tertentu dari Alternativeatau MonadPlus, ada baiknya mempertimbangkan dengan cermat hukum mana yang dipenuhinya.

__Fungsi utilitas__  
Ada beberapa Alternativefungsi utilitas khusus yang perlu disebutkan:  
`penjaga :: Alternatif f => Bool -> f ()`  

Memeriksa kondisi yang diberikan, dan mengevaluasi pure ()apakah kondisi tersebut terpenuhi, dan emptyjika tidak, bernilai false. Ini dapat digunakan untuk membuat titik kegagalan bersyarat di tengah komputasi, di mana komputasi hanya akan berlanjut jika kondisi tertentu terpenuhi.  

`Opsional :: Alternatif f => fa -> f (Mungkin a)`  

mereifikasi potensi kegagalan ke dalam Maybetipe: yaitu, optional xmerupakan komputasi yang selalu berhasil, mengembalikan nilai Nothingjika xgagal dan mengembalikan nilai Just ajika xberhasil menghasilkan a. Ini berguna, misalnya, dalam konteks parser, di mana ia sesuai dengan produksi yang dapat terjadi nol atau satu kali.

__Bacaan lebih lanjut__  
Dahulu ada sebuah kelas tipe bernama yang MonadZerohanya berisi mzero, yang mewakili monad dengan kegagalan. Notasi do- memerlukan beberapa konsep kegagalan untuk menangani pencocokan pola yang gagal. Sayangnya, MonadZerotelah dihapus dan digantikan dengan penambahan fail metode ke Monadkelas tersebut. Jika kita beruntung, suatu hari nanti MonadZeroakan dipulihkan, dan failakan dibuang ke tempat sampah yang seharusnya (lihat proposal reformasi MonadPlus ). Idenya adalah bahwa setiap doblok - yang menggunakan pencocokan pola (dan karenanya dapat gagal) akan memerlukan MonadZerobatasan; jika tidak, hanya Monadbatasan yang diperlukan.  

Pengantar yang bagus untuk MonadPluskelas tipe ini, dengan contoh-contoh penggunaannya yang menarik, adalah MonadPlus karya Doug Auclair: What a Super Monad! di Monad.Reader edisi 11 .  

Penggunaan menarik lainnya MonadPlusdapat ditemukan dalam Christiansen et al, All Sorts of Permutations , dari ICFP 2016.  
Paket logict mendefinisikan sebuah tipe dengan instance yang menonjol Alternativedan MonadPlusdapat digunakan untuk secara efisien menghitung kemungkinan yang tunduk pada batasan, yaitu pemrograman logika; ini seperti monad list yang ditingkatkan.  

__Dapat dilipat__  
Kelas Foldableyang didefinisikan dalam Data.Foldable modul ( haddock ) ini mengabstraksi kontainer yang dapat "dilipat" menjadi nilai ringkasan. Hal ini memungkinkan operasi pelipatan tersebut ditulis dengan cara yang tidak bergantung pada kontainer.  

__Definisi__  
Definisi dari Foldabletype class adalah:  
```
class Foldable t where 
  fold :: Monoid m => tm -> m 
  foldMap :: Monoid m => (a -> m) -> ta -> m 
  foldr :: (a -> b -> b) -> b -> ta -> b 
  foldr' :: (a -> b -> b) -> b -> ta -> b 
  foldl :: (b -> a -> b) -> b -> ta -> b 
  foldl' :: (b -> a -> b) -> b -> ta -> b 
  foldr1 :: (a -> a -> a) -> ta -> a 
  foldl1 :: (a -> a -> a) -> ta -> a 
  toList :: ta -> [a] 
  null :: ta -> Bool 
  length :: ta -> Int 
  elem :: Eq a => a -> ta -> Bool 
  maximum :: Ord a => ta -> a 
  minimum :: Ord a => ta -> a 
  sum :: Num a => ta -> a 
  product :: Num a => ta -> a
```
Ini mungkin terlihat rumit, tetapi sebenarnya, untuk membuat sebuah Foldableinstance Anda hanya perlu mengimplementasikan satu metode: pilihan Anda antara foldMapatau foldr. Semua metode lainnya memiliki implementasi default dalam hal ini, dan disertakan dalam kelas jika implementasi yang lebih efisien dapat disediakan.  

__Contoh dan kasus__  
Tipe dari fungsi ini foldMapseharusnya menjelaskan dengan jelas apa yang seharusnya dilakukan: diberikan cara untuk mengkonversi data dalam sebuah kontainer menjadi sebuah Monoid(sebuah fungsi a -> m) dan sebuah kontainer berisi a( t a), foldMap fungsi ini menyediakan cara untuk mengulang seluruh isi kontainer, mengkonversi semua amenjadi mdan menggabungkan semua mdengan mappend. Kode berikut menunjukkan dua contoh: implementasi sederhana dari foldMapuntuk daftar, dan contoh pohon biner yang disediakan oleh Foldabledokumentasi.
```
instance Foldable [] where 
  foldMap :: Monoid m => (a -> m) -> [a] -> m 
  foldMap g = mconcat . map g 

data Tree a = Empty | Leaf a | Node (Tree a) a (Tree a) 

instance Foldable Tree where 
  foldMap :: Monoid m => (a -> m) -> Tree a -> m 
  foldMap f Empty = mempty 
  foldMap f (Leaf x) = fx 
  foldMap f (Node lkr) = foldMap fl `mappend` fk `mappend` foldMap fr
```
Modul ini Foldablejuga menyediakan contoh untuk Maybedan Array; selain itu, banyak struktur data yang terdapat dalam pustaka kontainer standar (misalnya, Map, Set, Tree, dan Sequence) menyediakan contohnya sendiri Foldable.

__Lipatan turunan__  
Dengan diberikan sebuah instance dari Foldable, kita dapat menulis fungsi generik yang tidak bergantung pada kontainer, seperti:  
```
-- Hitung ukuran kontainer apa pun. 
containerSize :: Foldable f => fa -> Int 
containerSize = getSum . foldMap (const (Sum 1)) 

-- Hitung daftar elemen kontainer yang memenuhi predikat. 
filterF :: Foldable f => (a -> Bool) -> fa -> [a] 
filterF p = foldMap (\a -> if pa then [a] else []) 

-- Dapatkan daftar semua String dalam kontainer yang menyertakan 
-- huruf a. 
aStrings :: Foldable f => f String -> [String] 
aStrings = filterF (elem 'a')
```
Modul ini Foldablejuga menyediakan sejumlah besar lipatan yang telah ditentukan sebelumnya. Sebelumnya, lipatan-lipatan ini merupakan versi umum dari Preludefungsi dengan nama yang sama yang hanya bekerja pada daftar; tetapi sejak GHC 7.10 , versi umum itu sendiri sekarang diekspor dari Prelude: misalnya, concat, concatMap, and, or, any, all, sum, product, maximum( By), minimum( By), elem, notElem, dan find. Misalnya, sebelum GHC 7.10, lengthdulunya memiliki tipe length :: [a] -> Int; sekarang memiliki tipe Foldable t => t a -> Int(dan sebenarnya sama dengan containerSizefungsi yang ditunjukkan di atas).  

Fungsi penting lainnya toListjuga disediakan, yang mengubah Foldablestruktur apa pun menjadi daftar elemen-elemennya dalam urutan kiri-kanan; cara kerjanya adalah dengan melipat menggunakan monoid daftar.  

Terdapat juga fungsi generik yang bekerja dengan Applicativeatau Monadinstance untuk menghasilkan semacam komputasi dari setiap elemen dalam sebuah kontainer, dan kemudian melakukan semua efek samping dari komputasi tersebut, membuang hasilnya: traverse_, sequenceA_, dan lainnya. Hasilnya harus dibuang karena Foldable kelas tersebut terlalu lemah untuk menentukan apa yang harus dilakukan dengannya: secara umum, kita tidak dapat menjadikan instance Applicativeatau sembarang Monadmenjadi Monoid, tetapi kita dapat menjadikan m ()menjadi Monoiduntuk setiap m. Jika kita memiliki Applicativeatau Monaddengan struktur monoid—yaitu, Alternativeatau MonadPlus—maka kita dapat menggunakan fungsi asumatau msum, yang juga dapat menggabungkan hasilnya. Konsultasikan Foldabledokumentasi untuk detail lebih lanjut tentang fungsi-fungsi ini.

Perhatikan bahwa Foldableoperasi selalu melupakan struktur kontainer yang dilipat. Jika kita mulai dengan kontainer bertipe t auntuk beberapa Foldable t, maka ttidak akan pernah muncul dalam tipe keluaran dari operasi apa pun yang didefinisikan dalam Foldablemodul. Seringkali ini persis seperti yang kita inginkan, tetapi terkadang kita ingin dapat menelusuri kontainer secara generik sambil mempertahankan strukturnya—dan inilah yang Traversabledisediakan oleh kelas ini, yang akan dibahas di bagian selanjutnya.

__Fungsi utilitas__  
- asum :: (Alternative f, Foldable t) => t (f a) -> f amengambil sebuah kontainer berisi komputasi dan menggabungkannya menggunakan (<|>).  
- sequenceA_ :: (Applicative f, Foldable t) => t (f a) -> f ()mengambil sebuah wadah berisi komputasi dan menjalankannya secara berurutan, membuang hasilnya (yaitu, hasilnya hanya digunakan untuk efeknya). Karena hasilnya dibuang, wadah tersebut hanya perlu berupa Foldable. (Bandingkan dengan sequenceA :: (Applicative f, Traversable t) => t (f a) -> f (t a), yang membutuhkan Traversablebatasan yang lebih kuat agar dapat merekonstruksi wadah hasil yang memiliki bentuk yang sama dengan wadah aslinya.)  
- traverse_ :: (Applicative f, Foldable t) => (a -> f b) -> t a -> f ()Menerapkan fungsi yang diberikan ke setiap elemen dalam wadah yang dapat dilipat dan mengurutkan efeknya (tetapi membuang hasilnya).  
- for_sama dengan traverse_tetapi dengan argumen yang dibalik. Ini setara secara moral dengan perulangan "foreach" dalam bahasa imperatif.  
- Karena alasan historis, ada juga varian dari semua hal di atas dengan Monadbatasan yang terlalu ketat (-seperti): msumsama dengan asumyang dikhususkan untuk MonadPlus, dan sequence_, mapM_, dan forM_masing-masing merupakan Monadspesialisasi dari sequenceA_, traverse_, dan for_.

__Dapat dilipat sebenarnya tidak__  
Istilah umum "fold" sering digunakan untuk merujuk pada konsep yang lebih teknis yaitu katamorfisme . Secara intuitif, jika diberikan cara untuk meringkas "satu tingkat struktur" (di mana subistilah rekursif telah digantikan dengan ringkasannya), sebuah katamorfisme dapat meringkas seluruh struktur rekursif. Penting untuk disadari bahwa Foldabletidak sesuai dengan katamorfisme, tetapi dengan sesuatu yang lebih lemah. Secara khusus, Foldablehanya memungkinkan pengamatan urutan penelusuran kiri-kanan elemen dalam suatu struktur, bukan struktur itu sendiri. Dengan kata lain, setiap penggunaan Foldabledapat diekspresikan dalam bentuk toList. Misalnya, folditu sendiri setara dengan mconcat . toList.

Ini cukup untuk banyak tugas, tetapi tidak semuanya. Misalnya, pertimbangkan untuk mencoba menghitung kedalaman suatu elemen Tree: meskipun kita berusaha sekuat tenaga, tidak ada cara untuk mengimplementasikannya menggunakan Foldable. Namun, hal itu dapat diimplementasikan sebagai katamorfisme.  

__Bacaan lebih lanjut__  
Kelas ini Foldablebermula dari makalah McBride dan Paterson yang memperkenalkan Applicative, meskipun telah dikembangkan lebih lanjut dari bentuk yang ada dalam makalah tersebut.  
Salah satu contoh penggunaan menarik dari Foldable(serta Traversable) dapat ditemukan dalam makalah Janis Voigtländer yang berjudul Bidirectionalization for free! .  

Untuk informasi lebih lanjut mengenai hubungan antara fold, foldMap, dan foldr, lihat foldr terbuat dari monoid .  

Terdapat cukup banyak kontroversi di komunitas Haskell mengenai proposal untuk mengintegrasikan Foldable(dan Traversable) lebih erat ke dalam Prelude , yang dikenal sebagai FTP. Beberapa kontroversi berpusat pada Foldablecontoh-contoh seperti yang ada untuk ((,) a), yang, bersama dengan tipe umum untuk fungsi seperti length :: Foldable t => t a -> Int, memungkinkan seseorang untuk mendapatkan hasil yang tampaknya tidak masuk akal seperti length (2,3) = 1. Berikut adalah presentasi humoris yang menyindir situasi tersebut.  

__Definisi__  
Tipe Traversablekelas, yang didefinisikan dalam Data.Traversable modul ( haddock ), adalah:
```
kelas (Functor t, Foldable t) => Traversable t di mana 
  traverse :: Applicative f => (a -> fb) -> ta -> f (tb) 
  sequenceA :: Applicative f => t (fa) -> f (ta) 
  mapM :: Monad m => (a -> mb) -> ta -> m (tb) 
  sequence :: Monad m => t (ma) -> m (ta)
```
Seperti yang Anda lihat, setiap Traversablejuga merupakan sebuah Foldable Functor. Untuk membuat sebuah Traversableinstance, cukup dengan mengimplementasikan traverseatau sequenceA; metode-metode lainnya semuanya memiliki implementasi default dalam hal ini. Perhatikan bahwa mapMdan sequencehanya ada karena alasan historis; terutama sekarang karena Applicativemerupakan superkelas dari Monad, keduanya tidak lebih dari salinan traversedan sequenceA, masing-masing, tetapi dengan tipe yang lebih ketat.  

__Intuisi__  
Metode utama dari Traversablekelas ini adalah traverse, yang memiliki tipe sebagai berikut:
`traverse :: Aplikatif f => (a -> fb) -> ta -> f (tb)`  

Hal ini membawa kita untuk melihat Traversablesebagai generalisasi dari Functor. traverseadalah sebuah "fungsi yang memiliki efek fmap": ia memungkinkan kita untuk memetakan struktur tipe t a, menerapkan fungsi ke setiap elemen tipe auntuk menghasilkan struktur baru tipe t b; tetapi di sepanjang jalan fungsi tersebut mungkin memiliki beberapa efek (yang ditangkap oleh fungsi aplikatif f).  
Sebagai alternatif, kita dapat mempertimbangkan sequenceAfungsi tersebut. Perhatikan tipenya:  
`sequenceA :: Aplikatif f => t (fa) -> f (ta)`  

Ini menjawab pertanyaan mendasar: kapan kita dapat mengkomutasikan dua funktor? Misalnya, dapatkah kita mengubah pohon daftar menjadi daftar pohon?  

Kemampuan untuk menyusun dua monad sangat bergantung pada kemampuan untuk mengkomutasikan funktor. Secara intuitif, jika kita ingin membangun monad gabungan M a = m (n a)dari monad mdan n, maka untuk dapat mengimplementasikan join :: M (M a) -> M a, yaitu join :: m (n (m (n a))) -> m (n a), kita harus dapat mengkomutasikan melewati nuntuk mmendapatkan m (m (n (n a))), dan kemudian kita dapat menggunakan joinuntuk mdan nuntuk menghasilkan sesuatu dengan tipe m (n a). Lihat makalah Mark Jones untuk detail lebih lanjut.

Ternyata, dengan adanya Functorbatasan pada tipe tersebut t, traversedan sequenceAkeduanya setara dalam kekuatan: salah satunya dapat diimplementasikan berdasarkan yang lainnya.  

__Contoh dan kasus__  
Apa contoh dari sebuah Traversableinstance? Kode berikut menunjukkan contoh instance untuk Treetipe yang sama yang digunakan sebagai contoh di Foldablebagian sebelumnya. Sangat bermanfaat untuk membandingkan instance ini dengan Functorinstance untuk Tree, yang juga ditampilkan.  
```
data Tree a = Empty | Leaf a | Node (Tree a) a (Tree a) 

instance Traversable Tree where 
  traverse :: Applicative f => (a -> fb) -> Tree a -> f (Tree b) 
  traverse g Empty = pure Empty 
  traverse g (Leaf x) = Leaf <$> gx 
  traverse g (Node lxr) = Node <$> traverse gl 
                                 <*> gx 
                                 <*> traverse gr 

instance Functor Tree where 
  fmap :: (a -> b) -> Tree a -> Tree b 
  fmap g Empty = Empty 
  fmap g (Leaf x) = Leaf $ gx 
  fmap g (Node lxr) = Node (fmap gl) 
                                 (gx) 
                                 (fmap gr)
```
Seharusnya jelas bahwa instance Traversabledan Functoruntuk Treesecara struktural identik; satu-satunya perbedaan adalah bahwa Functor instance melibatkan penerapan fungsi normal, sedangkan penerapan dalam Traversableinstance terjadi dalam Applicativekonteks, menggunakan (<$>)dan (<*>). Pola yang sama akan berlaku untuk tipe apa pun.  

Setiap Traversablefunctor juga merupakan Foldable, dan sebuah Functor. Kita dapat melihat ini tidak hanya dari deklarasi kelas, tetapi juga dari fakta bahwa kita dapat mengimplementasikan metode dari kedua kelas hanya dengan menggunakan Traversable metode-metode tersebut.

Pustaka standar menyediakan sejumlah Traversablecontoh, termasuk contoh untuk [], ZipList, Maybe, ((,) e), Sum, Product, Either e, Map, Tree, dan Sequence. Perlu dicatat bahwa Setbukan Traversable, meskipun itu adalah Foldable.  

__Hukum__  
Setiap contoh dari Traversableharus memenuhi dua hukum berikut, di mana Identityadalah funktor identitas (sebagaimana didefinisikan dalam Data.Functor.Identitymodul dari transformerspaket), dan Composemembungkus komposisi dua funktor (sebagaimana didefinisikan dalam Data.Functor.Compose):  
1. traverse Identity = Identity  
2. traverse (Compose . fmap g . f) = Compose . fmap (traverse g) . traverse f

Hukum pertama pada dasarnya menyatakan bahwa traversal tidak dapat menghasilkan efek sembarangan. Hukum kedua menjelaskan bagaimana melakukan dua traversal secara berurutan dapat diringkas menjadi satu traversal tunggal.  
Selain itu, misalkan etaadalah sebuah " Applicativemorfisme", yaitu,  
`eta :: forall af g. (Aplikatif f, Aplikatif g) => fa -> ga`  

dan etamempertahankan Applicativeoperasi: eta (pure x) = pure xdan eta (x <*> y) = eta x <*> eta y. Kemudian, berdasarkan parametrisitas, setiap contoh yang Traversablememenuhi kedua hukum di atas juga akan memenuhi eta . traverse f = traverse (eta . f).  

__Bacaan lebih lanjut__  
Kelas ini Traversablejuga bermula dari makalah McBride dan PatersonApplicative , dan dijelaskan lebih rinci dalam Gibbons dan Oliveira, The Essence of the Iterator Pattern , yang juga berisi banyak referensi ke karya terkait.

Traversablemerupakan komponen inti dari koleksi lensa Edward Kmett . Menonton ceramah Edward tentang subjek ini adalah cara yang sangat direkomendasikan untuk mendapatkan wawasan yang lebih baik tentang Traversable, Foldable, Applicative, dan banyak hal lainnya.

Untuk referensi mengenai hukum-hukum tersebut , lihat postingan milisTraversable Russell O'Connor (dan utas selanjutnya), serta makalah karya Jaskelioff dan Rypacek ini untuk diskusi yang lebih mendalam. Daniel Mlot juga memiliki postingan blog yang sangat bagus yang menjelaskan bagaimana hal itu muncul dengan mempertimbangkan varian dari kategori Kleisli biasa dari sebuah monad, yang juga memberikan pencerahan tentang asal-usul hukum-hukum tersebut. TraversableTraversable

Artikel blog ini oleh Will Fancher menunjukkan cara menggunakan, Traversablebersama dengan pilihan yang cerdas, Applicativeuntuk mengurutkan Traversablekontainer apa pun secara efisien.  

__Bifunctor__  
Ingat bahwa a Functoradalah tipe dari jenis * -> *di mana seseorang dapat "memetakan" sebuah fungsi pada parameter tipe. (Either e)adalah Functor(dengan fmap :: (a -> b) -> Either e a -> Either e b), seperti halnya ((,) e). Tetapi ada sesuatu yang aneh dan asimetris tentang kedua contoh ini: pada prinsipnya, tidak ada alasan mengapa kita tidak dapat memetakan pada ealih-alih a, misalnya, seperti ini: lmap :: (e -> e') -> Either e a -> Either e' a. Pengamatan ini mengarah langsung ke definisi Bifunctor, sebuah kelas untuk tipe dari jenis * -> * -> *di mana seseorang dapat memetakan secara fungsional pada kedua parameter tipe.  

__Definisi__  
Berikut adalah deklarasi kelas tipe untuk Bifunctor, yang didefinisikan dalam Data.Bifunctor(karena base-4.8, yang hadir bersama GHC 7.10):  
```
kelas Bifunctor p di mana 
  bimap :: (a -> b) -> (c -> d) -> pac -> pbd 

  pertama :: (a -> b) -> pac -> pbc 
  kedua :: (b -> c) -> pab -> pac
```
Kita dapat menyimpulkan dari fakta bahwa metode ini pditerapkan pada dua argumen tipe bahwa jenisnya pastilah * -> * -> *. Metode paling mendasar dari Bifunctorkelas ini adalah bimap, yang memungkinkan pemetaan atas kedua argumen tipe sekaligus. Misalnya,  
`bimap (+1) panjang (4, [1,2,3]) = (5,3)`  

firstdan secondjuga disediakan untuk pemetaan hanya pada satu argumen tipe dalam satu waktu. Seseorang diharuskan untuk mendefinisikan salah satu dari bimap, atau keduanya firstdan second, karena definisi default disediakan untuk masing-masing dalam kaitannya dengan yang lain, yaitu:  
```
bimap fg = first f . second g 

first f = bimap f id 
second g = bimap id g
```

__Hukum__  
Hukum untuk Bifunctorsepenuhnya analog dengan hukum untuk Functor. Pertama, pemetaan dengan fungsi identitas seharusnya tidak berpengaruh:  
```
bimap id id = id 
first id = id 
second id = id
```
Kedua, pemetaan dengan komposisi harus sama dengan komposisi peta:
```
bimap (f . g) (h . i) = bimap fh . bimap gi 

first (f . g) = first f . first g 
second (f . g) = second f . second g
```
Hukum komposisi ini sebenarnya didapatkan "secara cuma-cuma" (yaitu, melalui parametrisitas) setelah hukum identitas terpenuhi. Kita juga dapat memeriksa bahwa implementasi default dari firstdan secondakan memenuhi hukum yang diperlukan jika dan hanya jika bimapdemikian, dan sebaliknya.  
Ada satu hukum tambahan yang berkaitan dengan bimap, first, dan second, yaitu,  
`bimap fg = f pertama . g kedua`  

Namun, hukum ini akan berlaku secara otomatis jika seseorang hanya mendefinisikan bimap, atau hanya firstdan second, menggunakan implementasi default untuk yang lainnya. Jadi Anda hanya perlu khawatir tentang hukum ini jika karena alasan tertentu ( misalnya efisiensi) Anda mendefinisikan ketiga metode tersebut secara manual.

Orang mungkin bertanya-tanya tentang hukum simetris bimap f g = second g . first f; ternyata, begitu syarat tersebut bimap f g = first f . second gterpenuhi, versi simetrisnya juga mengikuti dari parametrisitas .

Singkatnya, ada banyak hukum yang dapat dinyatakan, tetapi sebagian besar hukum tersebut secara otomatis mengikuti definisi default atau dari parametrisitas. Misalnya, jika Anda hanya mendefinisikan bimap, maka satu-satunya hukum yang perlu Anda periksa adalah bimap id id = id; semua hukum lainnya muncul secara otomatis. Demikian pula, jika Anda hanya mendefinisikan firstdan second, Anda hanya perlu memeriksa bahwa first id = iddan second id = id. 

__Instansi__  
- (,)dan Eithermerupakan contoh-contoh yang terbukti dengan cara yang jelas.  
- Beberapa konstruktor tuple yang lebih besar juga merupakan instance; misalnya, instance untuk (,,)pemetaan atas dua komponen terakhir, membiarkan komponen pertama tetap utuh. Mengapa seseorang ingin menggunakan ini masih belum jelas.  
- Nilai bertipe Const a b(yang akan dibahas lebih lanjut di bagian selanjutnya) hanya terdiri dari nilai bertipe a; bimap f gmemetakan fke adan mengabaikan g.

__Kategori__  
Categorymerupakan tambahan yang relatif baru pada pustaka standar Haskell. Ia menggeneralisasi gagasan komposisi fungsi ke "morfisme" umum.

∗ GHC 7.6.1 mengubah aturannya mengenai tipe dan variabel tipe. Sekarang, operator apa pun pada tingkat tipe diperlakukan sebagai konstruktor tipe, bukan variabel tipe ; sebelum GHC 7.6.1 dimungkinkan untuk menggunakan (~>)alih-alih `arr`. Untuk informasi lebih lanjut, lihat diskusi di milis GHC-users . Untuk pendekatan baru terhadap notasi panah yang bagus yang berfungsi dengan GHC 7.6.1, lihat pesan ini dan juga pesan ini dari Edward Kmett, meskipun untuk kesederhanaan saya tidak mengadopsinya di sini.   

Definisi kelas Categorytipe (dari Control.Category; haddock ) ditunjukkan di bawah ini. Untuk memudahkan pembacaan, perhatikan bahwa saya telah menggunakan variabel tipe infix `arr`, sejajar dengan konstruktor tipe fungsi infix (->). ∗ Sintaks ini bukan bagian dari Haskell 2010. Definisi kedua yang ditunjukkan adalah yang digunakan dalam pustaka standar. Untuk sisa dokumen ini, saya akan menggunakan konstruktor tipe infix `arr`untuk Categoryserta Arrow.
```
class Category arr where 
  id :: a `arr` a 
  (.) :: (b `arr` c) -> (a `arr` b) -> (a `arr` c) 

-- Hal yang sama, dengan konstruktor tipe normal (awalan) 
class Category cat where 
  id :: cat aa 
  (.) :: cat bc -> cat ab -> cat ac
```
Perhatikan bahwa sebuah instance dari Categoryharus berupa tipe yang menerima dua argumen tipe, yaitu sesuatu yang berjenis * -> * -> *. Akan sangat membantu jika kita membayangkan variabel tipe catdigantikan oleh konstruktor fungsi (->): memang, dalam hal ini kita mendapatkan kembali fungsi identitas iddan operator komposisi fungsi yang sudah kita kenal (.)yang didefinisikan dalam standar Prelude.

Tentu saja, Categorymodul ini menyediakan contoh persis seperti itu Categoryuntuk (->). Tetapi modul ini juga menyediakan contoh lain, seperti yang ditunjukkan di bawah ini, yang seharusnya sudah familiar dari pembahasan hukum sebelumnya Monad. Kleisli m a b, seperti yang didefinisikan dalam Control.Arrowmodul, hanyalah newtypepembungkus di sekitar a -> m b.
```
newtype Kleisli mab = Kleisli { runKleisli :: a -> mb } 

instance Monad m => Category (Kleisli m) where 
  id :: Kleisli maa 
  id = Kleisli return 

  (.) :: Kleisli mbc -> Kleisli mab -> Kleisli mac 
  Kleisli g . Kleisli h = Kleisli (h >=> g)
```
Satu-satunya hukum yang Categoryharus dipenuhi oleh instance adalah bahwa instance tersebut idharus merupakan identitas dari (.), dan (.)harus bersifat asosiatif. Ini mirip dengan monoid, kecuali bahwa, tidak seperti monoid, tidak sembarang dua nilai dapat dikomposisikan dengan (.)---tipe keduanya harus cocok.

Terakhir, Categorymodul ini mengekspor dua operator tambahan: (<<<), yang merupakan sinonim untuk (.), dan (>>>), yang merupakan (.)dengan argumen yang dibalik. (Pada versi pustaka sebelumnya, operator ini didefinisikan sebagai bagian dari Arrowkelas.)

__Bacaan lebih lanjut__  
Nama kelas Categoryini agak menyesatkan, karena Categorykelas ini tidak dapat merepresentasikan kategori sembarang, tetapi hanya kategori yang objeknya merupakan objek dari Hask, kategori tipe Haskell. Untuk pembahasan kategori yang lebih umum dalam Haskell, lihat paket category-extras . Untuk informasi lebih lanjut tentang teori kategori secara umum, lihat halaman wikibook Haskell yang sangat bagus , buku baru Steve Awodey , buku Benjamin Pierce berjudul Basic category theory for computer scientists , atau catatan kuliah teori kategori Barr dan Wells . Postingan blog Benjamin Russell juga merupakan sumber motivasi dan tautan teori kategori yang baik. Anda tentu tidak perlu mengetahui teori kategori apa pun untuk menjadi programmer Haskell yang sukses dan produktif, tetapi hal itu memang membantu untuk memahami teori dasar Haskell secara lebih mendalam.

__Panah__  
Kelas ini Arrowmewakili abstraksi komputasi lain, serupa dengan Monaddan Applicative. Namun, tidak seperti Monad dan Applicative, yang tipenya hanya mencerminkan outputnya, tipe Arrowkomputasi mencerminkan input dan outputnya. Panah menggeneralisasi fungsi: jika arradalah sebuah instance dari Arrow, nilai bertipe b `arr` cdapat dianggap sebagai komputasi yang mengambil nilai bertipe bsebagai input, dan menghasilkan nilai bertipe csebagai output. Dalam (->)instance Arrowini, hanyalah fungsi murni; namun, secara umum, panah dapat mewakili semacam komputasi yang "berpengaruh".

__Definisi__  
Definisi kelas Arrowtipe, dari Control.Arrow( haddock ), adalah:
```
class Category arr => Arrow arr where 
  arr :: (b -> c) -> (b `arr` c) 
  first :: (b `arr` c) -> ((b, d) `arr` (c, d)) 
  second :: (b `arr` c) -> ((d, b) `arr` (d, c)) 
  (***) :: (b `arr` c) -> (b' `arr` c') -> ((b, b') `arr` (c, c')) 
  (&&&) :: (b `arr` c) -> (b `arr` c') -> (b `arr` (c, c'))
```
∗ Pada versi paket base sebelum versi 4, tidak ada Categorykelas, dan Arrowkelas tersebut menyertakan operator komposisi panah (>>>). Kelas ini juga menyertakan puresebagai sinonim untuk arr, tetapi ini dihapus karena bertentangan dengan puredari Applicative.  

Hal pertama yang perlu diperhatikan adalah Categorybatasan kelas, yang berarti kita mendapatkan panah identitas dan komposisi panah secara cuma-cuma: diberikan dua panah g :: b `arr` cdan h :: c `arr` d, kita dapat membentuk komposisinya g >>> h :: b `arr` d ∗ .  

Sebagaimana seharusnya sudah menjadi pola yang umum, satu-satunya metode yang harus didefinisikan saat menulis instance baru dari Arrowadalah arrdan first; metode lainnya memiliki definisi default berdasarkan hal tersebut, tetapi disertakan dalam Arrowkelas sehingga dapat ditimpa dengan implementasi yang lebih efisien jika diinginkan.  

Perhatikan bahwa firstdan secondbertentangan dengan metode dengan nama yang sama dari Data.Bifunctor. Jika Anda ingin menggunakan keduanya karena alasan tertentu, Anda perlu mengimpor salah satu atau keduanya yang memenuhi syarat. Dahulu, umum untuk mengimpor Control.Arrowhanya untuk mendapatkan (->)instance untuk digunakan dalam mengedit pasangan menggunakan firstatau second; sekarang disarankan untuk mengimpor Data.Bifunctoruntuk tujuan ini sebagai gantinya. (Perhatikan bahwa untuk (->)instance Arrowdan (,)instance Bifunctor, firstdan seconddikhususkan ke tipe yang sama.)  

__Intuisi
Mari kita lihat setiap metode panah secara berg बारी. Halaman web Ross Paterson tentang panah memiliki diagram yang bagus yang dapat membantu membangun intuisi.  
- Fungsi ini arrmengambil fungsi apa pun b -> cdan mengubahnya menjadi panah yang digeneralisasi b `arr` c. arrMetode ini membenarkan klaim bahwa panah menggeneralisasi fungsi, karena menyatakan bahwa kita dapat memperlakukan fungsi apa pun sebagai panah. Panah tersebut dimaksudkan untuk arr gbersifat "murni" dalam arti hanya melakukan perhitungan gdan tidak memiliki "efek" (apa pun arti "efek" untuk jenis panah tertentu).  
- Metode ini firstmengubah panah apa pun dari bke cmenjadi panah dari (b,d)ke (c,d). Idenya adalah bahwa first gmenggunakan guntuk memproses elemen pertama dari sebuah tuple, dan membiarkan elemen kedua melewatinya tanpa perubahan. Untuk instance fungsi dari Arrow, tentu saja, first g (x,y) = (g x, y).  
- Fungsi secondini mirip dengan first, tetapi dengan elemen-elemen tupel yang ditukar. Bahkan, fungsi ini dapat didefinisikan dengan menggunakan firstfungsi bantu swap, yang didefinisikan oleh swap (x,y) = (y,x).  
- Operator ini (***)adalah “komposisi paralel” panah: ia mengambil dua panah dan menggabungkannya menjadi satu panah pada tupel, yang memiliki perilaku panah pertama pada elemen pertama tupel, dan perilaku panah kedua pada elemen kedua. Cara mengingatnya adalah bahwa g *** hmerupakan hasil perkalian (oleh karena itu *) dari gdan h. Untuk instance fungsi Arrow, kita mendefinisikan (g *** h) (x,y) = (g x, h y). Implementasi default dari (***)adalah dalam bentuk first, second, dan komposisi panah sekuensial (>>>). Pembaca mungkin juga ingin memikirkan bagaimana mengimplementasikan firstdan seconddalam bentuk (***).  
- Operator ini (&&&)adalah “komposisi fanout” dari panah: ia mengambil dua panah gdan hdan mengubahnya menjadi panah baru g &&& hyang memberikan inputnya sebagai input untuk gdan h, mengembalikan hasilnya sebagai tuple. Cara mengingatnya adalah bahwa g &&& hia melakukan g dan h (oleh karena itu &) pada inputnya. Untuk fungsi, kita mendefinisikan (g &&& h) x = (g x, h x).

__Instansi__  
Pustaka itu Arrowsendiri hanya menyediakan dua Arrowcontoh, yang keduanya telah kita lihat: (->), konstruktor fungsi normal, dan Kleisli m, yang mengubah fungsi bertipe a -> m bmenjadi Arrowuntuk sembarang Monad m. Contoh-contoh tersebut adalah:
```
instance Arrow (->) where 
  arr :: (b -> c) -> (b -> c) 
  arr g = g 

  first :: (b -> c) -> ((b,d) -> (c,d)) 
  first g (x,y) = (gx, y) 

newtype Kleisli mab = Kleisli { runKleisli :: a -> mb } 

instance Monad m => Arrow (Kleisli m) where 
  arr :: (b -> c) -> Kleisli mbc 
  arr f = Kleisli (return . f) 

  first :: Kleisli mbc -> Kleisli m (b,d) (c,d) 
  first (Kleisli f) = Kleisli (\ ~(b,d) -> do c <- fb 
                                              return (c,d) )
```

__Hukum__  
∗ Lihat John Hughes: Generalising monads to arrows ; Sam Lindley, Philip Wadler, Jeremy Yallop: The arrow calculus ; Ross Paterson: Programming with Arrows.  
Ada cukup banyak hukum yang Arrowharus dipenuhi oleh contoh-contoh berikut ∗ :
```
                       arr id = id 
                  arr (h . g) = arr g >>> arr h 
                first (arr g) = arr (g *** id) 
              first (g >>> h) = first g >>> first h 
   first g >>> arr (id *** h) = arr (id *** h) >>> first g 
          first g >>> arr fst = arr fst >>> g 
first (first g) >>> arr assoc = arr assoc >>> first g 

assoc ((x,y),z) = (x,(y,z))
```
Perlu dicatat bahwa versi hukum ini sedikit berbeda dari hukum yang diberikan dalam dua referensi pertama di atas, karena beberapa hukum sekarang telah tercakup dalam hukum yang Categorybaru (khususnya, persyaratan bahwa idmerupakan panah identitas dan bahwa (>>>)bersifat asosiatif). Hukum yang ditunjukkan di sini mengikuti hukum dalam buku Paterson, Programming with Arrows, yang menggunakan Categorykelas tersebut.

∗ Kecuali jika rasa kantuk yang disebabkan oleh teori kategori adalah hal yang Anda sukai.  

Pembaca disarankan untuk tidak terlalu khawatir dengan Arrow hukum-hukum ∗ , karena tidak penting untuk memahaminya agar dapat memprogram dengan panah. Ada juga hukum-hukum yang harus dipenuhi oleh ArrowChoice, ArrowApply, dan ArrowLoopcontoh-contoh lainnya; pembaca yang tertarik dapat merujuk pada Paterson: Programming with Arrows.  
__ArrowChoice__  
Komputasi yang dibangun menggunakan Arrowkelas ini, seperti halnya komputasi yang dibangun menggunakan Applicativekelas lain, cenderung kurang fleksibel: struktur komputasi sudah tetap sejak awal, dan tidak ada kemampuan untuk memilih antara jalur eksekusi alternatif berdasarkan hasil sementara. ArrowChoiceKelas ini menyediakan kemampuan tersebut:  
```
kelas Panah arr => ArrowChoice arr di mana 
  kiri :: (b `arr` c) -> (Baik bd `arr` Baik cd) 
  kanan :: (b `arr` c) -> (Baik db `arr` Baik dc) 
  (+++) :: (b `arr` c) -> (b' `arr` c') -> (Baik b b' `arr` Baik c c') 
  (|||) :: (b `arr` d) -> (c `arr` d) -> (Baik bc `arr` d)
```
Perbandingan antara ArrowChoicedan Arrowakan mengungkapkan kesamaan yang mencolok antara left, right, (+++), (|||)dan first, second, (***), (&&&), masing-masing. Memang, keduanya bersifat dual: first, second, (***), dan (&&&)semuanya beroperasi pada tipe produk (tuple), dan left, right, (+++), dan (|||)adalah operasi yang sesuai pada tipe penjumlahan. Secara umum, operasi-operasi ini menciptakan panah yang inputnya diberi label Leftatau Right, dan dapat memilih cara bertindak berdasarkan label-label ini.  
- Jika gadalah panah dari bke c, maka left gadalah panah dari Either b dke Either c d. Pada input yang diberi tag Left, left gpanah tersebut memiliki perilaku g; pada input yang diberi tag Right, panah tersebut berperilaku sebagai identitas.  
- Fungsi tersebut right, tentu saja, merupakan bayangan cermin dari left. Panah tersebut right gmemiliki perilaku yang sama gpada input yang diberi tag Right.
- Operator ini (+++)melakukan “multiplexing”: g +++ hberperilaku seperti gpada input yang diberi tag Left, dan seperti hpada input yang diberi tag Right. Tag tetap dipertahankan. (+++)Operator ini adalah penjumlahan (oleh karena itu +) dari dua panah, sama seperti (***)perkaliannya.  
- Operatornya (|||)adalah “merge” atau “fanin”: tanda panahnya g ||| hberperilaku seperti gpada input yang diberi tag Left, dan hpada input yang diberi tag Right, tetapi tag tersebut dibuang (oleh karena itu, gdan hharus memiliki tipe output yang sama). Cara mengingatnya adalah bahwa g ||| hmelakukan g atau h pada inputnya.

Kelas ini ArrowChoicememungkinkan komputasi untuk memilih di antara sejumlah jalur eksekusi terbatas, berdasarkan hasil sementara. Jalur eksekusi yang mungkin harus diketahui sebelumnya, dan dirakit secara eksplisit dengan (+++)atau (|||). Namun, terkadang dibutuhkan lebih banyak fleksibilitas: kita ingin dapat menghitung panah dari hasil sementara, dan menggunakan panah yang dihitung ini untuk melanjutkan komputasi. Inilah kekuatan yang diberikan kepada kita oleh ArrowApply.  

__PanahTerapkan__  
Kelas tipe tersebut ArrowApplyadalah:  
```
kelas Arrow arr => ArrowApply arr di mana 
  app :: (b `arr` c, b) `arr` c
```
Jika kita telah menghitung sebuah panah sebagai keluaran dari beberapa perhitungan sebelumnya, maka appmemungkinkan kita untuk menerapkan panah tersebut ke sebuah masukan, menghasilkan keluarannya sebagai keluaran dari app. Sebagai latihan, pembaca mungkin ingin menggunakan appuntuk mengimplementasikan versi "curried" alternatif, app2 :: b `arr` ((b `arr` c) `arr` c).

Gagasan untuk dapat menghitung komputasi baru ini mungkin terdengar familiar: inilah yang (>>=)dilakukan oleh operator pengikatan monadik. Seharusnya tidak terlalu mengejutkan bahwa ArrowApplydan Monadpersis setara dalam kekuatan ekspresif. Secara khusus, Kleisli mdapat dijadikan contoh dari ArrowApply, dan setiap contoh dari ArrowApplydapat dijadikan Monad(melalui newtypepembungkus ArrowMonad). Sebagai latihan, pembaca mungkin ingin mencoba mengimplementasikan contoh-contoh ini:
```
class Arrow arr => ArrowApply arr where 
  app :: (b `arr` c, b) `arr` c 

instance Monad m => ArrowApply (Kleisli m) where 
  app :: Kleisli m (Kleisli mbc, b) c 
  app = -- latihan 

newtype ArrowApply a => ArrowMonad ab = ArrowMonad (a () b) 

instance ArrowApply a => Monad (ArrowMonad a) where 
  return :: b -> ArrowMonad ab 
  return = -- latihan 

  (>>=) :: ArrowMonad aa -> (a -> ArrowMonad ab) -> ArrowMonad ab 
  (ArrowMonad a) >>= k = -- latihan
```

__ArrowLoop__  
Kelas tipe tersebut ArrowLoopadalah:  
```
kelas Arrow a => ArrowLoop a di mana 
  loop :: a (b, d) (c, d) -> abc 

jejak :: ((b,d) -> (c,d)) -> b -> c 
jejak fb = let (c,d) = f (b,d) in c
```
Ini menjelaskan panah yang dapat menggunakan rekursi untuk menghitung hasil, dan digunakan untuk menyederhanakan reckonstruksi dalam notasi panah (dijelaskan di bawah).  

Jika dilihat secara terpisah, jenis loopmetode ini tampaknya tidak banyak memberi tahu kita. Namun, tujuannya adalah generalisasi dari trace fungsi yang juga ditunjukkan. dKomponen keluaran panah pertama dimasukkan kembali sebagai inputnya sendiri. Dengan kata lain, panah loop gdiperoleh dengan secara rekursif "memperbaiki" komponen kedua dari input ke g.

Agak sulit untuk memahami apa traceyang dilakukan fungsi ini. Bagaimana bisa dmuncul di sisi kiri dan kanan let? Nah, ini adalah sifat malas Haskell. Tidak ada ruang di sini untuk penjelasan lengkap; pembaca yang tertarik disarankan untuk mempelajari fixfungsi standar, dan membaca tutorial panah Paterson.  

__Notasi panah__  
Pemrograman langsung dengan kombinator panah bisa jadi sulit, terutama saat menulis komputasi kompleks yang perlu mempertahankan referensi simultan ke sejumlah hasil perantara. Tanpa kombinator panah, hasil perantara tersebut harus disimpan dalam tuple bersarang, dan programmer harus mengingat hasil perantara mana yang berada di komponen mana, dan untuk menukar, mengasosiasikan ulang, dan secara umum mengubah tuple sesuai kebutuhan. Masalah ini dipecahkan oleh notasi panah khusus yang didukung oleh GHC, mirip dengan donotasi untuk monad, yang memungkinkan nama diberikan kepada hasil perantara saat membangun komputasi panah. Contoh panah yang diimplementasikan menggunakan notasi panah, diambil dari Paterson, adalah:  
```
class ArrowLoop arr => ArrowCircuit arr where 
  delay :: b -> (b `arr` b) 

counter :: ArrowCircuit arr => Bool `arr` Int 
counter = proc reset -> do 
            rec output <- idA -< if reset then 0 else next next 
                <- delay 0 -< output + 1 
            idA -< output
```
Panah ini dimaksudkan untuk mewakili rangkaian penghitung yang didefinisikan secara rekursif dengan jalur reset.  

Tidak ada cukup ruang di sini untuk penjelasan lengkap tentang notasi panah; pembaca yang tertarik dapat merujuk pada makalah Paterson yang memperkenalkan notasi tersebut , atau tutorialnya yang lebih baru yang menyajikan versi yang disederhanakan.  

__Bacaan lebih lanjut__  
Titik awal yang sangat baik bagi mahasiswa yang mempelajari panah adalah halaman web panah , yang berisi pengantar dan banyak referensi. Beberapa makalah penting tentang panah meliputi makalah asli Hughes yang memperkenalkan panah, Generalising monads to arrows , dan makalah Paterson tentang notasi panah .

Baik Hughes maupun Paterson kemudian menulis tutorial yang mudah dipahami dan ditujukan untuk khalayak yang lebih luas: Paterson: Programming with Arrows dan Hughes: Programming with Arrows .

Meskipun tujuan Hughes dalam mendefinisikan Arrowkelas tersebut adalah untuk menggeneralisasi Monads, dan telah dikatakan bahwa Arrowterletak “di antara Applicativedan Monad” dalam hal kekuatan, keduanya tidak dapat dibandingkan secara langsung. Hubungan yang tepat tetap membingungkan hingga dianalisis oleh Lindley, Wadler, dan Yallop , yang juga menciptakan kalkulus panah baru, berdasarkan kalkulus lambda, yang secara signifikan menyederhanakan penyajian hukum panah (lihat Kalkulus panah ). Ada juga pengertian teknis yang tepat di mana Arrowdapat dilihat sebagai irisan dari ApplicativedanCategory .

Beberapa contohnya Arrowtermasuk Yampa , Haskell XML Toolkit , dan pustaka GUI fungsional Grapefruit .  
Beberapa perluasan pada panah telah dieksplorasi; misalnya, panah yang BiArrowdikembangkan oleh Alimarine dkk. ( "There and Back Again: Arrows for Invertible Programming" ), untuk komputasi dua arah, bukan satu arah.

Wiki Haskell memiliki tautan ke banyak makalah penelitian tambahan yang berkaitan dengan Arrows .  

__Comonad__  
Tipe kelas terakhir yang akan kita periksa adalah Comonad. ComonadKelas ini merupakan dual kategorikal dari Monad; artinya, Comonadmirip dengan Monad tetapi dengan semua panah fungsi dibalik. Sebenarnya kelas ini tidak ada dalam pustaka standar Haskell, tetapi telah digunakan dalam beberapa kesempatan yang menarik baru-baru ini, jadi kami menyertakannya di sini untuk melengkapi informasi.  

__Definisi__  
Tipe Comonadkelas, yang didefinisikan dalam Control.Comonadmodul pustaka comonad , adalah:
```
class Functor w => Comonad w where 
  extract :: wa -> a 

  duplicate :: wa -> w (wa) 
  duplicate = extend id 

  extend :: (wa -> b) -> wa -> wb 
  extend f = fmap f . duplicate
```
Seperti yang Anda lihat, extractadalah dual dari return, duplicateadalah dual dari join, dan extendadalah dual dari (=<<). Definisi Comonadagak berlebihan, memberikan pilihan kepada programmer apakah akan mengimplementasikan extend atau duplicate; operasi lainnya kemudian memiliki implementasi default.

Contoh prototipe dari sebuah Comonadinstance adalah:
```
-- Aliran data malas tak terbatas 
Stream a = Cons a (Stream a) 

-- 'duplicate' seperti fungsi daftar 'tails' 
-- 'extend' menghitung Stream baru dari yang lama, di mana elemen 
-- pada posisi n dihitung sebagai fungsi dari semua yang ada dari 
-- posisi n dan seterusnya dalam instance Stream lama 
Comonad Stream di mana 
  extract :: Stream a -> a 
  extract (Cons x _) = x 

  duplicate :: Stream a -> Stream (Stream a) 
  duplicate s@(Cons x xs) = Cons s (duplicate xs) 

  extend :: (Stream a -> b) -> Stream a -> Stream b 
  extend gs@(Cons x xs) = Cons (gs) (extend g xs) 
                       -- = fmap g (duplicate s)
```

__Bacaan lebih lanjut__  
Dan Piponi menjelaskan dalam sebuah postingan blog apa hubungan antara automata seluler dan komonad . Dalam postingan blog lain, Conal Elliott telah meneliti formulasi komonad dari pemrograman reaktif fungsional . Postingan blog Sterling Clover, Komonad dalam kehidupan sehari-hari, menjelaskan hubungan antara komonad dan ritsleting, dan bagaimana komonad dapat digunakan untuk mendesain sistem menu untuk situs web.

Uustalu dan Vene memiliki sejumlah makalah yang mengeksplorasi ide-ide terkait komonad dan pemrograman fungsional:  
- Konsep Komputasi Komonadik
- Bentuk dual dari substitusi adalah dekorasi ulang (Juga tersedia sebagai ps.gz. )
- Koaljabar rekursif dari komonad
- Skema rekursi dari komonad
- Intisari Pemrograman Aliran Data .

Buku Gabriel Gonzalez, Comonads are objects , menyoroti kesamaan antara comonad dan pemrograman berorientasi objek.  
Paket transformator komonad berisi transformator komonad.

__Ucapan Terima Kasih__  
Ucapan terima kasih khusus kepada semua orang yang mengajari saya tentang kelas tipe standar Haskell dan membantu saya mengembangkan intuisi yang baik untuk kelas-kelas tersebut, khususnya Jules Bean (quicksilver), Derek Elkins (ddarius), Conal Elliott (conal), Cale Gibbard (Cale), David House, Dan Piponi (sigfpe), dan Kevin Reid (kpreid).

Saya juga berterima kasih kepada banyak orang yang telah memberikan banyak sekali masukan dan saran yang bermanfaat pada draf pertama Typeclassopedia: David Amos, Kevin Ballard, Reid Barton, Doug Beardsley, Joachim Breitner, Andrew Cave, David Christiansen, Gregory Collins, Mark Jason Dominus, Conal Elliott, Yitz Gale, George Giorgidze, Steven Grady, Travis Hartwell, Steve Hicks, Philip Hölzenspies, Edward Kmett, Eric Kow, Serge Le Huitouze, Felipe Lessa, Stefan Ljungstrand, Eric Macaulay, Rob MacAulay, Simon Meier, Eric Mertens, Tim Newsham, Russell O'Connor, Conrad Parker, Walt Rorie-Baety, Colin Ross, Tom Schrijvers, Aditya Siram, C. Smith, Martijn van Steenbergen, Joe Thornber, Jared Updike, Rob Vollmert, Andrew Wagner, Louis Wasserman, dan Ashley Yakeley, serta beberapa orang yang hanya saya kenal melalui nama mereka. Nama pengguna IRC: b_jonas, maltem, tehgeekmeister, dan ziman. Saya pasti telah melupakan beberapa nama tanpa sengaja, yang sama sekali tidak mengurangi rasa terima kasih saya.

Terakhir, saya ingin mengucapkan terima kasih kepada Wouter Swierstra atas kerja fantastisnya dalam menyunting Monad.Reader, dan kepada istri saya Joyia atas kesabarannya selama proses penulisan Typeclassopedia.

__Tentang penulis__  
Brent Yorgey ( blog , beranda ) adalah (per November 2011) mahasiswa doktoral tahun keempat di kelompok bahasa pemrograman di Universitas Pennsylvania . Ia menikmati mengajar, membuat EDSL, memainkan fuga Bach, merenungkan teori kategori, dan memasak makanan lezat bertema lambda untuk para penghuni #haskell.  

---
## Attribute  
- Fokus utama pada ruang lingkup global vs user, jalur penyimpanan GHC/Cabal, metadata package.conf.d, ABI hash (*.hi), basis data kustom, penghapusan paket, jebakan sudo cabal install, dan konfigurasi awal .cabal/config

## Example  
1. Mengecek daftar paket yang terdaftar di metadata GHC beserta id (ABI hash) dan dependensinya.
```
ghc-pkg list
ghc-pkg describe network
ghc-pkg field network id
ghc-pkg field network depends
```
2. Membuat basis data paket tambahan (sandbox manual) dan mengompilasi Main.hs memakai DB tersebut.  
```
mkdir /database1
ghc-pkg --package-db=/database1 recache
ghc -package-db=/database1 Main.hs
```
3. Mengatur urutan prioritas tumpukan DB secara eksplisit atau mematikan DB user.
```
ghc -clear-package-db -global-package-db -package-db=/database1 -user-package-db Main.hs
cabal configure --package-db=clear --package-db=global --package-db=/database1
```
4. Menghapus paket secara aman dengan melepas metadata dulu sebelum menghapus file, serta mereset metadata user di .ghc.  
```
ghc-pkg unregister binary-search-0.0
rm -rf $HOME/.cabal/lib/binary-search-0.0/ghc-6.12.3
rm -rf $HOME/.ghc/arch-ghcversion
```
5. Mengaktifkan profiling pustaka dan dokumentasi lokal sejak awal di .cabal/config agar tidak perlu pasang ulang massal nanti.
```
library-profiling: True
documentation: True
```

---
## Security and Privacy

Tidak ada

---
## Technical Summary
- Cakupan modul: Membahas Functor dan Applicative (beserta perumusannya sebagai Monoidal) sebagai abstraksi aljabar/teori kategori di antara container dan konteks komputasi berefek.
- Mekanisme Functor: Menggunakan fmap :: (a -> b) -> f a -> f b (sinonim infiks (<$>)) dan (<$) untuk mengubah nilai di dalam struktur tanpa mengubah bentuk atau konteksnya.

---
## Spesifications  
- Kelas tipe inti: Functor (Prelude / Data.Functor) dan Applicative (Control.Applicative), keduanya mensyaratkan konstruktor tipe ber-kind * -> *.
- Hukum Functor: Identitas (fmap id = id) dan komposisi (fmap (g . h) = fmap g . fmap h).

---
## Compability  

| Alat / Komponen | Cocok? | Keterangan singkat |
| :--- | :--- | :--- |
| GHC + `ghc-pkg` | Ya | Acuan metadata dan pemeriksaan ABI hash paket pustaka. |
| `package-db` kustom | Bersyarat | Bisa ditumpuk, tetapi urutan dan flag antar-alat tidak seragam. |
| `cabal install` + paket distro | Kurang | Rawan konflik hash, shadowing, dan bypass registrasi global. |
| `sudo cabal install` | Kurang | Mengarah ke direktori `user` milik `root`. |  

---
## Reference  
- Haskell.org. (n.d.). Documentation. https://www.haskell.org/documentation/  






























