---
date: 2026-12-28T09:00:00+07:00
title: Pustaka Hierarkis Haskell
group: 3D
sorts: 60
terms: "programing"
owner: Syah Bandan Nuzi
description: Description of the Haskell programming language, Haskell Hierarchical Libraries
---

## General
## 9. Pustaka Hierarkis Haskell
---
### Control.Applicative

Modul ini menjelaskan struktur perantara antara `Functor` dan `Monad` (secara teknis, *lax monoidal functor* yang kuat). Dibandingkan dengan `Monad`, antarmuka ini tidak memiliki kekuatan penuh dari operasi pengikatan `(>>=)`, tetapi:

* Memiliki lebih banyak instance.
* Sudah cukup untuk banyak kegunaan, misalnya *parsing* bebas-konteks atau kelas `Traversable`.
* Instance dapat melakukan analisis komputasi sebelum dieksekusi, sehingga memungkinkan optimasi bersama.

Antarmuka ini diperkenalkan untuk *parser* oleh Niklas Röjemo karena memungkinkan lebih banyak berbagi daripada antarmuka monadik. Penamaannya sebagian besar didasarkan pada karya *parsing* oleh Doaitse Swierstra. Untuk detail lebih lanjut, lihat *Applicative Programming with Effects* karya Conor McBride dan Ross Paterson.

__Kelas `Applicative`__

haskell
class Functor f => Applicative (f :: Type -> Type) where
  pure   :: a -> f a
  (<*>)  :: f (a -> b) -> f a -> f b
  liftA2 :: (a -> b -> c) -> f a -> f b -> f c
  (*>)   :: f a -> f b -> f b
  (<*)   :: f a -> f b -> f a
  {-# MINIMAL pure, ((<*>) | liftA2) #-}

Functor dengan aplikasi yang menyediakan operasi untuk:  
- Menyematkan ekspresi murni (pure).
- Mengurutkan komputasi dan menggabungkan hasilnya (<*> dan liftA2).

Definisi minimal harus menyertakan pure serta <*> atau liftA2. Jika keduanya didefinisikan, perilakunya harus sama dengan definisi bawaan:  
```
(<*>) = liftA2 id
liftA2 f x y = f <$> x <*> y
```
Hukum Applicative yang wajib dipenuhi:  
- Identitas: pure id <*> v = v
- Komposisi: pure (.) <*> u <*> v <*> w = u <*> (v <*> w)
- Homomorfisme: pure f <*> pure x = pure (f x)
- Interchange: u <*> pure y = pure ($ y) <*> u

Definisi bawaan metode lainnya:
```
u *> v = (id <$ u) <*> v
u <* v = liftA2 const u v
```
Konsekuensi terhadap Functor:  
- fmap f x = pure f <*> x  
- Jika f juga merupakan Monad, maka:  
  - pure = return  
  - m1 <*> m2 = m1 >>= (\x1 -> m2 >>= (\x2 -> return (x1 x2)))  
  - (*>) = (>>)

__Metode__  
- pure :: a -> f a — Mengangkat nilai ke dalam struktur.  
- (<*>) :: f (a -> b) -> f a -> f b (infixl 4) — Aplikasi berurutan.  
- liftA2 :: (a -> b -> c) -> f a -> f b -> f c — Mengangkat fungsi biner menjadi aksi (menjadi metode typeclass sejak base-4.10.0.0).  
- (*>) :: f a -> f b -> f b (infixl 4) — Mengurutkan aksi dan mengabaikan hasil argumen pertama.  
- (<*) :: f a -> f b -> f a (infixl 4) — Mengurutkan aksi dan mengabaikan hasil argumen kedua.
  
__Instance Utama__  
Maybe, [], IO, STM, ZipList (menggabungkan elemen per posisi lewat zipWithN), (,) a (bila Monoid a), (->) r, Either e, Const m (bila Monoid m), Proxy, Product, Sum, Compose, Ap, Alt, WrappedMonad, WrappedArrow.  

Kelas Alternative
```
class Applicative f => Alternative (f :: Type -> Type) where
  empty  :: f a
  (<|>)  :: f a -> f a -> f a
  some   :: f a -> f [a]
  many   :: f a -> f [a]
  {-# MINIMAL empty, (<|>) #-}
```
Monoid pada funktor aplikatif. Jika didefinisikan, some dan many merupakan solusi terkecil dari:  
```
some v = (:) <$> v <*> many v
many v = some v <|> pure []
```
__Metode__  
- empty :: f a — Identitas untuk <|> (empty <|> a == a dan a <|> empty == a).
- (<|>) :: f a -> f a -> f a (infixl 3) — Operasi biner asosiatif.
- some :: f a -> f [a] — Satu atau lebih.
- many :: f a -> f [a] — Nol atau lebih.

__Instance Utama__  
- Maybe (memilih Just paling kiri atau Nothing), [] (penggabungan daftar), IO (hasil aksi pertama tanpa exception; empty melempar exception), STM (retry), ZipList, Proxy, Ap, Alt, Product, Compose, WrappedMonad, WrappedArrow.
  
__Tipe Bantu (Newtypes)__  
- Const a (b :: k) — Membungkus nilai konstan a dengan konstruktor Const { getConst :: a }; Applicative tersedia bila Monoid a.
- WrappedMonad m a — Membungkus Monad menjadi Applicative/Alternative lewat WrapMonad { unwrapMonad :: m a }.
- WrappedArrow a b c — Membungkus Arrow lewat WrapArrow { unwrapArrow :: a b c }.
- ZipList a — Daftar dengan Applicative berbasis zipping (getZipList :: [a]).

__Fungsi Utilitas__  
- (<$>) :: Functor f => (a -> b) -> f a -> f b (infixl 4) — Sinonim infiks untuk fmap (analogi ($) pada Functor).
- (<$) :: Functor f => a -> f b -> f a (infixl 4) — Mengganti semua nilai dalam struktur dengan nilai yang sama (bawaan: fmap . const).
- (<**>) :: Applicative f => f a -> f (a -> b) -> f b (infixl 4) — Varian <*> dengan urutan evaluasi efek mengikuti argumen kiri ke kanan.
- liftA :: Applicative f => (a -> b) -> f a -> f b — Mengangkat fungsi uner ke aksi (liftA f a = pure f <*> a).
- liftA3 :: Applicative f => (a -> b -> c -> d) -> f a -> f b -> f c -> f d — Mengangkat fungsi terner ke aksi.
- optional :: Alternative f => f a -> f (Maybe a) — Satu atau tidak ada (memodelkan komputasi yang boleh gagal).
- asum :: (Foldable t, Alternative f) => t (f a) -> f a — Menggabungkan kumpulan aksi memakai <|> (generalisasi msum ke Alternative).

__5 contoh__
1. Menggabungkan beberapa nilai yang bisa saja gagal (Nothing) tanpa perlu nested case atau do-block monadik:
```
import Control.Applicative (liftA2)

data User = User { name :: String, age :: Int } deriving (Show)

parseNonEmpty :: String -> Maybe String
parseNonEmpty "" = Nothing
parseNonEmpty s  = Just s

parseAge :: Int -> Maybe Int
parseAge n | n >= 0    = Just n
           | otherwise = Nothing

makeUser :: String -> Int -> Maybe User
makeUser rawName rawAge =
  User <$> parseNonEmpty rawName <*> parseAge rawAge
```
2. Berbeda dari [] biasa (yang membuat kombinasi kartesius), ZipList menyandingkan elemen indeks ke-$i$ antar-daftar:
```
import Control.Applicative (ZipList(..))

prices, discounts :: [Double]
prices    = [10000, 25000, 40000]
discounts = [0.1,   0.2,   0.05]

finalPrices :: [Double]
finalPrices = getZipList $ (\p d -> p * (1 - d)) <$> ZipList prices <*> ZipList discounts
-- Hasil: [9000.0, 20000.0, 38000.0]
```
3. Berguna untuk logging, pembersihan resource, atau mengambil nilai balik dari tengah urutan aksi:
```
import Control.Applicative ((<*))

readConfig :: IO String
readConfig =
  putStrLn "Memuat konfigurasi..." *> readFile "config.txt" <* putStrLn "Selesai."
```
4. Mencoba beberapa sumber nilai secara berurutan sampai ada yang berhasil:
```
import Control.Applicative ((<|>))
import Data.Foldable (asum)

lookupEnvFallback :: Maybe String -> Maybe String -> Maybe String -> Maybe String
lookupEnvFallback a b c = asum [a, b, c]
-- Atau langsung: a <|> b <|> c
```
5. Memudahkan penggabungan dua hasil komputasi yang saling independen (ketergantungan antar-langkah tidak ada):
```
import Control.Applicative (liftA2)

readPairSum :: IO Int
readPairSum = liftA2 (+) (readLn :: IO Int) (readLn :: IO Int)
```
---
### Control.Monad  
Modul ini memuat kelas `Functor`, `Monad`, `MonadFail`, dan `MonadPlus` beserta operasi-operasi utilitas untuk menyusun dan menggeneralisasi komputasi monadik.

Kelas Inti  
`Functor`  
```
haskell
class Functor (f :: Type -> Type) where
  fmap :: (a -> b) -> f a -> f b
  (<$) :: a -> f b -> f a
```
Memetakan fungsi (a -> b) ke dalam struktur f a menjadi f b sambil menjaga struktur. Hukum wajib: identitas fmap id == id dan komposisi fmap (f . g) == fmap f . fmap g. Untuk tipe berparameter ganda (seperti Either), fmap hanya memetakan parameter terakhir; (<$) mengganti semua nilai dengan konstanta (bawaan: fmap . const). Instance utama: Maybe, [], IO, STM, ZipList, Either a, (,) a, (->) r, Const m, Proxy, Product, Sum, WrappedMonad, WrappedArrow.  
```
class Applicative m => Monad (m :: Type -> Type) where
  (>>=)  :: m a -> (a -> m b) -> m b
  (>>)   :: m a -> m b -> m b
  return :: a -> m a
  {-# MINIMAL (>>=) #-}
```
Merepresentasikan tipe data abstrak dari aksi yang dapat dirangkai dengan notasi do. Hukum wajib: identitas kiri return a >>= k = k a, identitas kanan m >>= return = m, dan asosiatif m >>= (\x -> k x >>= h) = (m >>= k) >>= h. Relasi dengan Applicative: pure = return, m1 <*> m2 = m1 >>= (\x1 -> m2 >>= (\x2 -> return (x1 x2))), (*>) = (>>), dan fmap f xs = xs >>= return . f. Metode: (>>=) (infixl 1, bind / flatMap, setara join . fmap f), (>>) (infixl 1, urutkan aksi dan abaikan hasil pertama), dan return (historis; seharusnya sama dengan pure). Instance utama: Maybe, [], IO, STM, Either e, (,) a, (->) r, Proxy, Product, Sum, WrappedMonad, WrappedArrow.  

__MonadFail & MonadPlus__  
- MonadFail: menyediakan fail :: HasCallStack => String -> m a untuk kegagalan pencocokan pola dalam blok do (hukum: fail s >>= f = fail s; sebaiknya bukan error). Instance utama: Maybe, [], IO, Ap.
- MonadPlus ((Alternative m, Monad m)): menyediakan mzero :: m a (identitas mplus, bawaan empty; memenuhi mzero >>= f = mzero dan v >> mzero = mzero) dan mplus :: m a -> m a -> m a (asosiatif, bawaan <|>). Instance utama: Maybe, [], IO, STM, Proxy, Product, Ap, Alt.

__Konvensi Penamaan__  
- Akhiran M: fungsi dalam kategori Kleisli (menambahkan konstruktor m pada hasil, mis. filterM).
- Akhiran _: mengubah hasil (m a) menjadi (m ()) (mis. sequence_ / mapM_).
- Awalan m: generalisasi fungsi ke bentuk monadik (mis. mfilter).

__Fungsi Utilitas__  
- Traversal & urutan: mapM, mapM_, forM, forM_, sequence, sequence_.
- Komposisi & pengikatan: (=<<) (infixr 1, kebalikan >>=), (>=>) (infixr 1, komposisi Kleisli kiri ke kanan), (<=<) (infixr 1, komposisi Kleisli kanan ke kiri), forever, void.
- Generalisasi daftar: join :: Monad m => m (m a) -> m a (meratakan satu lapis monad), msum (lipat dengan <|>), mfilter, filterM, mapAndUnzipM, zipWithM, zipWithM_, foldM (kiri ke kanan, sama dengan foldlM), foldM_, replicateM, replicateM_.
- Kondisional: guard :: Alternative f => Bool -> f () (pure () bila True, empty bila False), when, unless.
- Pengangkatan & ketatnya evaluasi: liftM, liftM2, liftM3, liftM4, liftM5, ap (return f ap x1 ...), serta (<$!>) :: Monad m => (a -> b) -> m a -> m b (infixl 4, versi ketat dari <$>).

(Daftar instance boilerplate seperti Generic, Data, Typeable, Eq, Ord, Show, Read, Rep, artefak auto-translate seperti gagal → fail / gabung → join / urutan → sequence, serta bagian Contoh kosong dibuang.)

__5 contoh__
1. Berbeda dari Applicative, langkah kedua di sini benar-benar memakai nilai dari langkah pertama untuk menentukan aksi berikutnya:
```
lookupUser :: String -> Maybe Int
lookupUser "syah" = Just 1251170109
lookupUser _      = Nothing

lookupQuota :: Int -> Maybe Int
lookupQuota 1251170109 = Just 50
lookupQuota _        = Nothing

getUserQuota :: String -> Maybe Int
getUserQuota username =
  lookupUser username >>= lookupQuota
```
2. Menyusun fungsi-fungsi yang mengembalikan nilai monadik (a -> m b) dari kiri ke kanan tanpa perlu variabel perantara:
```
import Control.Monad ((>=>))

parsePositive :: Int -> Maybe Int
parsePositive n | n > 0     = Just n
                | otherwise = Nothing

halfEven :: Int -> Maybe Int
halfEven n | even n    = Just (n `div` 2)
           | otherwise = Nothing

pipeline :: Int -> Maybe Int
pipeline = parsePositive >=> halfEven
```
3. Menyaring daftar menggunakan predikat yang menghasilkan m Bool (misalnya konfirmasi IO atau pengecekan Maybe):
```
import Control.Monad (filterM)

keepSmall :: Int -> Maybe Bool
keepSmall x = Just (x < 10)

smallNumbers :: Maybe [Int]
smallNumbers = filterM keepSmall [3, 15, 7, 22, 1]
-- Hasil: Just [3, 7, 1]
```
4. Melipat daftar sambil meneruskan akumulator yang dibungkus monad (sekaligus bisa menghentikan/menggagalkan proses di tengah):
```
import Control.Monad (foldM)

safeAdd :: Int -> Int -> Maybe Int
safeAdd acc x
  | acc + x > 100 = Nothing
  | otherwise     = Just (acc + x)

sumUnder100 :: [Int] -> Maybe Int
sumUnder100 = foldM safeAdd 0
```
5. Menggabungkan penjagaan kondisi dengan perulangan aksi berurutan yang hasilnya tidak perlu disimpan:
```
import Control.Monad (forM_, guard, when)

printValidScores :: [Int] -> IO ()
printValidScores scores = do
  when (null scores) (putStrLn "Daftar nilai kosong.")
  forM_ scores $ \s -> do
    guard (s >= 0 && s <= 100)
    putStrLn ("Nilai valid: " ++ show s)
```
---
### Control.Concurrent  

Modul ini menyediakan antarmuka konkurensi ringan (*green threads*) di Haskell, komunikasi antar-thread berbasis `MVar` (dan abstraksi di `Control.Concurrent.MVar`, `Chan`, `QSem`, `QSemN`), serta dukungan *bound threads* dan catatan runtime GHC.

__Operasi Dasar & Kontrol Thread__  
- `ThreadId` (`Eq`, `Ord`, `Show`): *handle* abstrak thread; menyimpannya mencegah thread di-*garbage-collect* sampai dilepas.
- `myThreadId :: IO ThreadId` — Mengambil ID thread aktif.
- `forkIO :: IO () -> IO ThreadId` — Membuat thread ringan tidak terikat; mewarisi status *mask* induk dan tidak melempar balik *exception* ke induk (pertimbangkan `async`).
- `forkFinally :: IO a -> (Either SomeException a -> IO ()) -> IO ThreadId` — Menjalankan *callback* saat thread berakhir (dengan *asynchronous exceptions* dimasker).
- `forkIOWithUnmask :: ((forall a. IO a -> IO a) -> IO ()) -> IO ThreadId` — Memberi fungsi `unmask` khusus untuk thread anak.
- `killThread :: ThreadId -> IO ()` (`throwTo tid ThreadKilled`) & `throwTo :: Exception e => ThreadId -> e -> IO ()` — Mengirim *exception* secara sinkron/atomik ke *safe point* target (alokasi memori).
- `yield :: IO ()` — Meminta peralihan konteks ke thread lain.
- `threadDelay :: Int -> IO ()`, `threadWaitRead`, `threadWaitWrite`, `threadWaitReadSTM`, `threadWaitWriteSTM` — Menunggu waktu atau kesiapan I/O deskriptor (`Fd`).

__Afinitas & *Bound Threads* (GHC `-threaded`)__  
- **Afinitas CPU**: `forkOn`, `forkOnWithUnmask`, `getNumCapabilities`, `setNumCapabilities` (`+RTS -N`), `threadCapability`.
- **Thread terikat (*bound*)**: `forkOS`, `forkOSWithUnmask`, `rtsSupportsBoundThreads`, `isCurrentThreadBound`, `runInBoundThread`, `runInUnboundThread` — Diperlukan untuk FFI yang bergantung pada *thread-local storage* OS (mis. OpenGL); `main` selalu terikat.
- **Referensi lemah**: `mkWeakThreadId :: ThreadId -> IO (Weak ThreadId)` — Agar thread tetap bisa terdeteksi `BlockedIndefinitelyOn*`.

__Perilaku Runtime GHC__  
- **OS threads & I/O**: Tanpa `-threaded`, panggilan *foreign* memblokir runtime; dengan `-threaded`, *worker thread* menjaga thread lain tetap jalan.
- **Terminasi**: Proses selesai saat thread utama berakhir (thread anak bersifat *daemon*); gunakan `MVar` / `forkFinally` untuk menunggu anak.
- **Pre-emption & deadlock**: *Pre-emptive* berbasis alokasi dan *tick* (bawaan 20 ms, `-i<n>`); deteksi *deadlock* oleh GC hanya untuk *debugging* (bisa berinteraksi dengan finalizer/`StablePtr`).

*(Artefak auto-translate seperti `Benang Terikat`, `Pra-emption`, `Kebuntuan`, `hasil`, `fork Akhirnya`, dan `utama` sudah dibersihkan.)*  

__5 contoh__
1. Membuat worker ringan yang mencetak status berkala tanpa menghentikan alur utama:
```
import Control.Concurrent (forkIO, threadDelay)

heartbeat :: IO ()
heartbeat = do
  _ <- forkIO $ do
    threadDelay 500000 -- 0.5 detik
    putStrLn "Worker: masih jalan..."
  putStrLn "Main: lanjut kerja"
  threadDelay 1000000 -- 1 detik
```
2. Karena thread di GHC bersifat daemon (mati saat main selesai), forkFinally membantu memberi sinyal selesai walau terjadi exception:
```
import Control.Concurrent (forkFinally, newEmptyMVar, putMVar, takeMVar)

runTask :: IO ()
runTask = do
  done <- newEmptyMVar
  _ <- forkFinally (putStrLn "Menghitung data...") (\_ -> putMVar done ())
  takeMVar done
  putStrLn "Selesai menunggu worker."
```
3. Mengirim exception asinkron ke thread target saat batas waktu terlewati:
```
import Control.Concurrent (forkIO, killThread, threadDelay)
import Control.Exception (AsyncException(ThreadKilled), catch)

runWithTimeout :: IO ()
runWithTimeout = do
  tid <- forkIO $
    (threadDelay 5000000 >> putStrLn "Selesai")
      `catch` (\ThreadKilled -> putStrLn "Dibatalkan karena timeout.")
  threadDelay 300000
  killThread tid
```
4. Memeriksa ID thread aktif lalu menyerahkan giliran CPU ke thread lain yang siap:
```
import Control.Concurrent (forkIO, myThreadId, yield)

demoYield :: IO ()
demoYield = do
  _ <- forkIO $ do
    tid <- myThreadId
    putStrLn ("Thread B: " ++ show tid)
  putStrLn "Thread A: yield dulu"
  yield
  putStrLn "Thread A: kembali jalan"
```
5. Berguna saat mengecek konfigurasi +RTS -N atau memastikan apakah kode sedang berjalan di bound thread:
```
import Control.Concurrent (forkOn, getNumCapabilities, isCurrentThreadBound, threadDelay)

checkRuntime :: IO ()
checkRuntime = do
  caps <- getNumCapabilities
  boundNow <- isCurrentThreadBound
  putStrLn ("Capabilities: " ++ show caps ++ ", main bound: " ++ show boundNow)
  _ <- forkOn 0 $ do
    b <- isCurrentThreadBound
    putStrLn ("ForkOn 0 bound: " ++ show b)
  threadDelay 200000
```
---
### Data.List (`base-4.22.1.0`)  

Modul inti untuk operasi *single-linked list* (`[a]` / `List a`, dibangun dengan `(:)` dan `[]`). Cocok untuk *traversal* berurutan, bukan akses acak $O(1)$.

__Operasi Dasar & Transformasi__  
- **Dasar**: `(++)` (`infixr 5`, gabung daftar), `uncons`, `unsnoc`, `singleton`, `null`, `length`, `compareLength` (berhenti di batas `n`). *Hindari fungsi parsial* (`head`, `tail`, `last`, `init`, `(!!)` → pakai pencocokan pola, `uncons`, `unsnoc`, `drop 1`, `!?`, atau `Data.List.NonEmpty`).
- **Transformasi**: `map`, `reverse`, `intersperse`, `intercalate`, `transpose`, `subsequences`, `permutations`.  

__Lipatan, Pemindaian & Generator__  
- **Lipatan (`Foldable`)**: `foldl` (malas, rawan *thunk* & tak berhingga), `foldl'` (ketat ke WHNF), `foldl1`/`foldl1'` (parsial), `foldr` (bisa bekerja pada daftar tak hingga bila *lazy* di kanan), `foldr1` (parsial).
- **Lipatan khusus**: `concat`, `concatMap`, `and`, `or`, `any`, `all`, `sum`, `product`, `maximum`, `minimum`.
- **Scan & peta**: `scanl`, `scanl'`, `scanl1`, `scanr`, `scanr1`, `mapAccumL`, `mapAccumR`.
- **Tak hingga & unfold**: `iterate`, `iterate'`, `repeat`, `replicate`, `cycle`, `unfoldr`.

__Subdaftar, Predikat, Pencarian & Zip__  
- **Subdaftar**: `take`, `drop`, `splitAt`, `takeWhile`, `dropWhile`, `dropWhileEnd`, `span`, `break`, `stripPrefix`, `group`, `inits`, `inits1`, `tails`, `tails1`.
- **Predikat & cari**: `isPrefixOf`, `isSuffixOf`, `isInfixOf`, `isSubsequenceOf`, `elem`, `notElem`, `lookup`, `find`, `filter`, `partition`, `!?`, `elemIndex`, `elemIndices`, `findIndex`, `findIndices`.
- **Zip**: `zip`, `zip3`–`zip7`, `zipWith`, `zipWith3`–`zipWith6` (mendukung *list fusion* terbatas).

*(Metadata Haddock, instance boilerplate `Generic`/`Data`/`Typeable`/`Eq`/`Ord`/`Show`/`Read`/`Rep`, serta artefak auto-translate seperti `peta`, `balik`, `panjang`, `daftar karakter`, dan `mengkompres` sudah dibuang.)*

__5 contoh__
1. Menghindari crash saat daftar kosong dibanding memakai head, tail, atau (!!):
```
import Data.List (uncons, unsnoc, (!?))

summarizeList :: [Int] -> String
summarizeList xs = case (uncons xs, unsnoc xs, xs !? 1) of
  (Just (h, _), Just (_, l), secondElem) ->
    "Awal: " ++ show h ++ ", Akhir: " ++ show l ++ ", Kedua: " ++ show secondElem
  _ -> "Daftar kosong"
```
2. Menghindari penumpukan thunk saat mereduksi data besar:
```
import Data.List (foldl')

runningTotal :: [Int] -> Int
runningTotal = foldl' (+) 0
```
3. Berguna untuk parsing sederhana seperti memisahkan prefix perintah atau spasi awal:
```
import Data.List (break, stripPrefix)

parseCommand :: String -> Maybe (String, String)
parseCommand line = do
  rest <- stripPrefix "CMD:" line
  let (cmd, args) = break (== ' ') rest
  pure (cmd, drop 1 args)
```
4. Memadatkan elemen berulang yang bersebelahan dan menggabungkannya dengan pemisah:
```
import Data.List (group, intercalate)

compressRuns :: Eq a => [a] -> [(a, Int)]
compressRuns xs = map (\g -> (head g, length g)) (group xs)

joinTags :: [String] -> String
joinTags = intercalate ", "
```
5. Membuat deret berpola dan menggabungkan beberapa daftar secara paralel:
```
import Data.List (zipWith3)

powersOfTwo :: Int -> [Int]
powersOfTwo n = take n (iterate (* 2) 1)

mergeRows :: [String] -> [Int] -> [Double] -> [String]
mergeRows = zipWith3 (\name qty price -> name ++ ": " ++ show (fromIntegral qty * price))
```
---
### Data.ByteString (`bytestring-0.12.2.0`)  

Vektor byte 8-bit (`Word8`) ketat yang disimpan dalam *pinned memory* (`ForeignPtr`), efisien untuk data besar dan *interop* C; disarankan diimpor `qualified` (mis. `import qualified Data.ByteString as B`) dan menyusun bagian besar lewat `Data.ByteString.Builder`.  

__Tipe & Catatan Memori__  
- `ByteString` / `StrictByteString`: array byte `Word8` ketat; hati-hati `IsString` (`fromString`) memotong karakter multi-byte menjadi oktet mentah.
- **Fragmentasi heap**: karena *pinned* (tidak dipindah GC), menyimpan potongan kecil dalam jangka panjang bisa memicu fragmentasi—pertimbangkan `ShortByteString` (*unpinned*).
- **Konversi**: `empty`, `singleton` ($O(1)$), `pack`, `unpack` ($O(n)$), `fromStrict` ($O(1)$), `toStrict` ($O(n)$, mahal), `fromFilePath`, `toFilePath`.

__Operasi Dasar, Transformasi & Lipatan__  
- **Dasar**: `cons` ($O(n)$), `snoc` ($O(n)$), `append` ($O(n)$), `uncons` ($O(1)$), `unsnoc` ($O(1)$), `null` ($O(1)$), `length` ($O(1)$). Hindari fungsi parsial (`head`, `last`, `tail`, `init`).
- **Transformasi & lipatan**: `map`, `reverse`, `intersperse`, `intercalate`, `transpose`, `foldl`, `foldl'` (ketat di akumulator), `foldl1`/`foldl1'`, `foldr`, `foldr'`, `foldr1`/`foldr1'`, `concat`, `concatMap`, `any`, `all`, `maximum`, `minimum`.
- **Scan, peta & generator**: `scanl`, `scanl1`, `scanr`, `scanr1`, `mapAccumL`, `mapAccumR`, `replicate`, `unfoldr`, `unfoldrN`.

__Substring, Pencarian, Zip, FFI & I/O__  
- **Substring & pemecahan**: `take`, `takeEnd`, `drop`, `dropEnd`, `splitAt`, `takeWhile`, `takeWhileEnd`, `dropWhile`, `dropWhileEnd`, `span`, `spanEnd`, `break`, `breakEnd`, `group`, `groupBy`, `inits`, `tails`, `initsNE`, `tailsNE`, `stripPrefix`, `stripSuffix`, `split`, `splitWith`, `breakSubstring` (semua pemecahan berbasis *slice* tanpa salinan).
- **Predikat & cari**: `isPrefixOf`, `isSuffixOf`, `isInfixOf`, `isValidUtf8`, `elem`, `notElem`, `find`, `filter`, `partition`, `index`, `indexMaybe`, `(!?)`, `elemIndex`, `elemIndices`, `elemIndexEnd`, `findIndex`, `findIndices`, `findIndexEnd`, `count`.
- **Zip & urut**: `zip`, `zipWith`, `packZipWith`, `unzip`, `sort` (*counting sort*).
- **FFI / tingkat rendah**: `copy` (melepas referensi ke *buffer* besar), `packCString`, `packCStringLen`, `useAsCString`, `useAsCStringLen` (salinan sementara; jangan disimpan setelah selesai).
- **I/O**: `getLine` / `hGetLine` (*deprecated* sejak `0.12`, arahkan ke `Data.ByteString.Char8`), `getContents`, `putStr`, `interact`, `readFile`, `writeFile`, `appendFile`, `hGetContents`, `hGet`, `hGetSome`, `hGetNonBlocking`, `hPut`, `hPutNonBlocking`.

*(Header lisensi/maintainer, `Source#`, `Since:`, instance boilerplate `Eq`/`Ord`/`Data`/`Read`/`Show`/`NFData`/`Monoid`/`Semigroup`, serta artefak auto-translate pada bagian akhir dibuang.)*

__5 contoh__  
1. Cocok untuk parsing log atau CSV berukuran besar tanpa menyalin substring berulang:
```
import qualified Data.ByteString as B

parsePrefixedLines :: B.ByteString -> [B.ByteString]
parsePrefixedLines raw =
  [ rest
  | line <- B.split 10 raw -- 10 = '\n'
  , Just rest <- [B.stripPrefix (B.pack [76, 79, 71, 58]) line] -- "LOG:"
  ]
```
2. Memastikan payload biner aman sebelum didekode lebih lanjut:
```
import qualified Data.ByteString as B

isValidPngHeader :: B.ByteString -> Bool
isValidPngHeader bs =
  B.isValidUtf8 bs && B.isPrefixOf (B.pack [137, 80, 78, 71]) bs
```
3. Menghindari penumpukan thunk saat menganalisis buffer byte:
```
import qualified Data.ByteString as B
import Data.Word (Word8)

byteStats :: B.ByteString -> (Int, Int)
byteStats bs =
  let newlines = B.count 10 bs
      totalSum = B.foldl' (\acc w -> acc + fromIntegral w) (0 :: Int) bs
  in (newlines, totalSum)
```
4. Menghindari heap retention saat hanya sebagian kecil data dari file besar yang perlu disimpan lama:
```
import qualified Data.ByteString as B

keepSmallHeader :: B.ByteString -> B.ByteString
keepSmallHeader big = B.copy (B.take 16 big)
```
5. Mengolah berkas biner langsung dan meneruskannya ke fungsi yang butuh pointer CString sementara:
```
import qualified Data.ByteString as B
import Foreign.C.String (CString)

consumeCString :: CString -> IO Int
consumeCString _ = pure 0

processBinaryFile :: FilePath -> FilePath -> IO Int
processBinaryFile src dst = do
  content <- B.readFile src
  B.writeFile dst content
  B.useAsCString content consumeCString
```
---
### Data.Map

Re-ekspor antarmuka malas (*lazy*) dari `Data.Map.Lazy` untuk struktur `Map k v` (kamus/pemetaan kunci `k` ke nilai `v` berbasis pohon biner seimbang ukuran/bobot, ketat pada kunci dan malas pada nilai). Disarankan diimpor `qualified` (mis. `import qualified Data.Map as Map`) agar tidak bentrok dengan `Prelude`.  

__Catatan Penting & Alternatif__
- **Syarat kunci**: `Ord k` harus sah (urutan total); kunci dengan `k1 == k2` dianggap identik.
- **Batas ukuran**: tidak boleh melebihi `maxBound :: Int` (pelanggaran tidak terdeteksi / *undefined behavior*).
- **Alternatif**: pakai `Data.IntMap.Lazy` untuk kunci `Int`, atau `Data.HashMap.Lazy` (`unordered-containers`) jika urutan tidak diperlukan dan kunci tepercaya; gunakan `Data.Map.Strict` bila perlu memaksa nilai saat penyisipan.

__Kompleksitas Waktu__  
- Operasi tunggal (`lookup`, `insert`, `delete`): $O(\log n)$.
- Operasi himpunan biner (`union`, `intersection`, `difference`): $O(m \log(n/m + 1))$ dengan $m \le n$.

*(Referensi makalah/URL, kutipan `Peta`/`impor ... yang memenuhi syarat`, dan artefak auto-translate dibuang.)*

__5 contoh__  
1. Menyimpan pemetaan kunci ke nilai dan mengecek keberadaannya tanpa risiko error:
```
import qualified Data.Map as Map

nimCatalog :: Map.Map String String
nimCatalog = Map.fromList
  [ ("1251170109", "Syah Bandan Nuzi")
  , ("1251170001", "Ahmad Yasik Hayes")
  ]

findStudent :: String -> Maybe String
findStudent nim = Map.lookup nim nimCatalog
```
2. Menambahkan entri baru atau menggabungkan nilai jika kuncinya sudah ada (misalnya menghitung frekuensi):
```
import qualified Data.Map as Map

countWords :: [String] -> Map.Map String Int
countWords = foldr (\w acc -> Map.insertWith (+) w 1 acc) Map.empty
```
3. Mengubah nilai pada map sambil mempertahankan kunci, lalu menyaring entri tertentu:
```
import qualified Data.Map as Map

highScores :: Map.Map String Int -> Map.Map String Int
highScores scores =
  Map.filterWithKey (\_ v -> v >= 80) (Map.map (+ 5) scores)
```
4. Menggabungkan dua konfigurasi atau membandingkan data lama dan baru:
```
import qualified Data.Map as Map

mergeConfig :: Map.Map String String -> Map.Map String String -> Map.Map String String
mergeConfig defaultCfg overrideCfg =
  Map.unionWith (\_override def -> _override) overrideCfg defaultCfg

removedKeys :: Map.Map String Int -> Map.Map String Int -> Map.Map String Int
removedKeys oldMap newMap = Map.difference oldMap newMap
```
5. Mengambil isi map dalam urutan kunci menaik atau menghapus satu kunci:
```
import qualified Data.Map as Map

exportSorted :: Map.Map String Int -> [(String, Int)]
exportSorted = Map.toAscList . Map.delete "draft"
```
---
### Data.Text

Implementasi teks Unicode yang padat, cepat, dan efisien dalam waktu/ruang; disarankan diimpor `qualified` (mis. `import qualified Data.Text as T`) agar tidak bentrok dengan `Prelude`. Untuk normalisasi, regex, atau lokal penuh, gunakan `text-icu`.  

__Catatan Inti__  
- **Ketat vs malas**: `Data.Text` (`Text` / `StrictText`, panjang `Int`) memuat seluruh teks di memori; `Data.Text.Lazy` (panjang `Int64`) mengalirkan *chunk* ketat untuk data besar.
- **Unicode & validasi**: berisi urutan nilai skalar Unicode (bukan *surrogate* `U+D800`–`U+DFFF`, bukan grafem); titik kode tidak valid diganti karakter pengganti `U+FFFD` (``).
- **Fusion**: sejak `text-1.3` tidak lagi implisit; gunakan `Data.Text.Internal.Fusion` bila perlu kontrol eksplisit.

__Konstruksi, Pencocokan Pola & Operasi Dasar__  
- **Buat & ubah**: `pack`, `unpack`, `singleton`, `empty`, `cons`, `snoc`, `append`, `map`, `intersperse`, `intercalate`, `transpose`, `reverse`, `replace`.
- **Pola & akses**: `Empty`, `(:<)`, `(:>)`, `uncons`, `unsnoc`, `null`, `length`, `compareLength` (*short-circuit*). Hindari fungsi parsial (`head`, `tail`, `last`, `init`).
- **Kapitalisasi & perataan**: `toCaseFold` (perbandingan *case-insensitive*), `toLower`, `toUpper`, `toTitle` (tidak peka lokal), `justifyLeft`, `justifyRight`, `center`.

__Lipatan, Pemindaian & Pemotongan__  
- **Lipatan & cek**: `foldl`, `foldl'`, `foldl1`, `foldl1'`, `foldr`, `foldr'`, `foldr1`, `foldr1'`, `foldlM'`, `concat`, `concatMap`, `any`, `all`, `maximum`, `minimum`, `isAscii`.
- **Scan, peta & generator**: `scanl`, `scanl1`, `scanr`, `scanr1`, `mapAccumL`, `mapAccumR`, `replicate`, `unfoldr`, `unfoldrN`.
- **Substring & pemisah**: `take`, `takeEnd`, `drop`, `dropEnd`, `takeWhile`, `takeWhileEnd`, `dropWhile`, `dropWhileEnd`, `dropAround`, `strip`, `stripStart`, `stripEnd`, `splitAt`, `breakOn`, `breakOnEnd`, `break`, `span`, `spanM`, `spanEndM`, `group`, `groupBy`, `inits`, `initsNE`, `tails`, `tailsNE`, `splitOn`, `split`, `chunksOf`, `lines`, `words`, `unlines`, `unwords`.
- **Predikat & pola**: `isPrefixOf`, `isSuffixOf`, `isInfixOf`, `stripPrefix`, `stripSuffix`, `commonPrefix`.

*(Metadata `Sumber#`, `Sejak:`, instance boilerplate, contoh doktrin, serta artefak auto-translate seperti `paket`, `membongkar`, `ke Bawah`, `ke Atas`, `pusat`, dan `kata-kata tak berwujud` dibuang.)*

__5 contoh__
1. Membersihkan spasi berlebih dan membandingkan teks Unicode secara konsisten:
```
{-# LANGUAGE OverloadedStrings #-}
import qualified Data.Text as T

sameLabel :: T.Text -> T.Text -> Bool
sameLabel a b = T.toCaseFold (T.strip a) == T.toCaseFold (T.strip b)
```
2. Cocok untuk mengolah log atau CSV berbasis teks tanpa kembali ke String:
```
{-# LANGUAGE OverloadedStrings #-}
import qualified Data.Text as T

parseCsvLine :: T.Text -> [T.Text]
parseCsvLine = map T.strip . T.splitOn "," . T.replace "\r" ""
```
3. Memotong prefix atau suffix hanya jika benar-benar cocok:
```
{-# LANGUAGE OverloadedStrings #-}
import qualified Data.Text as T

unwrapBrackets :: T.Text -> Maybe T.Text
unwrapBrackets t = do
  inner <- T.stripPrefix "[" t
  T.stripSuffix "]" inner
```
4. Merapikan output tabel teks dengan panjang tetap:
```
{-# LANGUAGE OverloadedStrings #-}
import qualified Data.Text as T

formatRow :: T.Text -> Int -> T.Text
formatRow label score =
  T.justifyLeft 16 ' ' label <> T.justifyRight 4 ' ' (T.pack (show score))
```
5. Menghitung metrik karakter tanpa penumpukan thunk dan mengecek apakah teks murni ASCII:
```
{-# LANGUAGE OverloadedStrings #-}
import qualified Data.Text as T

textSummary :: T.Text -> (Bool, Int, Int)
textSummary t =
  let asciiOnly = T.isAscii t
      totalLen  = T.length t
      spaces    = T.foldl' (\acc c -> if c == ' ' then acc + 1 else acc) 0 t
  in (asciiOnly, totalLen, spaces)
```
---
### Foreign.Ptr

Modul FFI untuk pointer bertipe ke data eksternal (`Ptr`), pointer fungsi (`FunPtr`), dan tipe integral konversi alamat tanpa kehilangan data (`IntPtr`, `WordPtr`); biasanya diimpor lewat `Foreign`.

__Pointer Data (`Ptr a`)__  
- **Representasi & operasi**: `Ptr a` menunjuk ke objek/array eksternal (sering memakai `Storable`); `nullPtr` (alamat kosong), `castPtr`, `plusPtr` (offset byte), `alignPtr` (kelipatan perataan idempoten), `minusPtr` (`p2 == p1 `plusPtr` (p2 `minusPtr` p1)`).

__Pointer Fungsi (`FunPtr a`)__ 
- **Representasi & operasi**: menunjuk ke fungsi asing/callback dengan tipe argumen & hasil yang dapat di-*marshal* (atau `IO ()`); `nullFunPtr`, `castFunPtr`, `castFunPtrToPtr`, `castPtrToFunPtr` (hanya pada arsitektur dengan ruang alamat data & fungsi yang sama).
- **Stub & memori**: impor statis (`foreign import ccall "stdlib.h &free"`), `wrapper` (callback Haskell ke `FunPtr` — wajib dilepas dengan `freeHaskellFunPtr` agar tidak bocor), dan `dynamic` (`FunPtr` ke fungsi Haskell).

__Konversi Integral (`IntPtr` & `WordPtr`)__
- `IntPtr` (`IntPtr Int`, setara C99 `intptr_t`): `ptrToIntPtr`, `intPtrToPtr`.
- `WordPtr` (`WordPtr Word`, setara C99 `uintptr_t`): `ptrToWordPtr`, `wordPtrToPtr`.

*(Instance boilerplate seperti `Generic`, `Data`, `Eq`, `Ord`, `Show`, `Read`, `Bits`, `Storable`, `URec`, `UAddr`, serta artefak auto-translate seperti `Dapat disimpan` dan `melemparkan` dibuang.)*

__5 contoh__  
1. Menghindari dereferensi alamat nol saat menerima hasil dari fungsi C:
```
import Foreign.Ptr (Ptr, nullPtr)

checkPtr :: Ptr a -> String
checkPtr p
  | p == nullPtr = "Pointer kosong (NULL)"
  | otherwise    = "Pointer valid: " ++ show p
```
2. Berguna saat membaca record berurutan di memori mentah:
```
import Foreign.Ptr (Ptr, minusPtr, plusPtr)

recordOffset :: Ptr a -> Ptr b -> Int
recordOffset endPtr startPtr = endPtr `minusPtr` startPtr

stepBytes :: Ptr a -> Int -> Ptr b
stepBytes basePtr offset = basePtr `plusPtr` offset
```
3. Memastikan alamat memenuhi syarat alignment (misalnya kelipatan 8 byte):
```
import Foreign.Ptr (Ptr, alignPtr)

align8 :: Ptr a -> Ptr a
align8 p = alignPtr p 8
```
4. Berguna untuk logging alamat atau interop dengan intptr_t / uintptr_t di C:
```
import Foreign.Ptr (IntPtr, Ptr, WordPtr, castPtr, ptrToIntPtr, wordPtrToPtr)
import Data.Word (Word8)

addrAsInt :: Ptr a -> IntPtr
addrAsInt = ptrToIntPtr

reconstructBytePtr :: WordPtr -> Ptr Word8
reconstructBytePtr = wordPtrToPtr
```
5. Pola dasar untuk wrapper FFI agar stub Haskell tidak bocor memori:
```
import Foreign.Ptr (FunPtr, freeHaskellFunPtr, nullFunPtr)

cleanupCallback :: FunPtr a -> IO ()
cleanupCallback cb
  | cb == nullFunPtr = pure ()
  | otherwise      = freeHaskellFunPtr cb
```
---
### System.Process.Environment.OsString (`process-1.6.30.0`)

Utilitas lingkungan proses berbasis `OsString` (tersedia sejak `process-1.6.26.0`) untuk menangani argumen dan variabel lingkungan secara aman lintas-OS tanpa kehilangan representasi asli.

__Fungsi__  
- `getArgs :: IO [OsString]` — Mengambil argumen baris perintah sebagai `OsString`.
- `getEnv :: OsString -> IO (Maybe OsString)` — Mengambil nilai satu variabel lingkungan bila ada.
- `getEnvironment :: IO [(OsString, OsString)]` — Mengambil seluruh pasangan `(nama, nilai)` variabel lingkungan.

*(Header navigasi Haddock, `Sumber#`, `Sejak:`, dan footer versi dibuang.)*

__5 contoh__  
1. Mengambil argumen sebagai [OsString] tanpa kehilangan encoding asli path atau karakter khusus OS:
```
import System.Process.Environment.OsString (getArgs)
import System.OsString (OsString)

inspectArgs :: IO [OsString]
inspectArgs = do
  args <- getArgs
  putStrLn ("Jumlah argumen: " ++ show (length args))
  pure args
```
2. Mengecek variabel seperti HOME atau PATH dan memberi cadangan jika tidak diatur:
```
{-# LANGUAGE QuasiQuotes #-}
import Data.Maybe (fromMaybe)
import System.OsString (OsString, os)
import System.Process.Environment.OsString (getEnv)

getEditorOrDefault :: IO OsString
getEditorOrDefault = do
  mEditor <- getEnv [os|EDITOR|]
  pure (fromMaybe [os|nano|] mEditor)
```
3. Menentukan direktori konfigurasi tanpa mengonversi path ke String yang berisiko merusak nama folder non-UTF-8:
```
{-# LANGUAGE QuasiQuotes #-}
import System.OsString (OsString, os)
import System.Process.Environment.OsString (getEnv)

lookupConfigDir :: IO (Maybe OsString)
lookupConfigDir = getEnv [os|XDG_CONFIG_HOME|]
```
4. Mengambil seluruh (nama, nilai) environment lalu menyaring variabel dengan awalan tertentu:
```
{-# LANGUAGE QuasiQuotes #-}
import qualified System.OsString as OS
import System.Process.Environment.OsString (getEnvironment)

getGhcEnvVars :: IO [(OS.OsString, OS.OsString)]
getGhcEnvVars = do
  envs <- getEnvironment
  pure [ pair | pair@(k, _) <- envs, [OS.os|GHC|] `OS.isPrefixOf` k ]
```
5. Audit cepat kondisi proses saat program dijalankan:
```
import System.Process.Environment.OsString (getArgs, getEnvironment)

auditProcessEnv :: IO ()
auditProcessEnv = do
  args <- getArgs
  envs <- getEnvironment
  putStrLn ("Args: " ++ show (length args) ++ ", Env vars: " ++ show (length envs))
```
--- 
### Debug.Trace  

Modul utilitas untuk *debugging* ala `printf` dan *eventlog profiling* (khususnya di GHC). **Tidak untuk kode produksi** karena melanggar transparansi referensial (`trace*` murni mengevaluasi pesan secara penuh sebelum mencetak ke `stderr`/konsol debug Windows).

__Penelusuran (`stderr`)__  
- **Nilai & ekspresi**: `trace` (cetak pesan lalu kembalikan argumen kedua), `traceId` (kembalikan pesan), `traceShow` / `traceShowId`, `traceWith`, `traceShowWith`, `traceStack` (tumpukan panggilan jika dikompilasi dengan `-prof` / `-fprof-auto*`).
- **Konteks efek**: `traceIO` (terurut dengan `IO`), `traceM`, `traceShowM` (di `Applicative`/`do`; hati-hati reduksi *thunk* pada `Applicative`, pertimbangkan `liftIO . traceIO` di `MonadIO`), `putTraceMsg` (*deprecated*, pakai `traceIO`).

__Pelacakan *Eventlog* & Penanda Fase (GHC)__  
- **Eventlog**: `traceEvent`, `traceEventWith`, `traceEventIO`, `flushEventLog` — memancarkan peristiwa ke *eventlog* bila diaktifkan saat *runtime* (pada SMP GHC, *thunk* murni bisa memicu duplikat).
- **Penanda fase**: `traceMarker`, `traceMarkerIO` — menandai batas fase eksekusi di profil; string pesan tetap dievaluasi meski *profiling* mati.

*(Header/footer Haddock, `Sumber#`, `Sejak:`, contoh doktrin, serta artefak auto-translate seperti `jejak` → `trace` dan `Tampilkan` → `Show` dibuang.)*

__5 contoh__  
1. Mencetak nilai variabel sementara di dalam ekspresi murni tanpa mengubah tanda tangan tipe fungsinya:
```
import Debug.Trace (trace, traceShow)

discountedPrice :: Double -> Double -> Double
discountedPrice price rate =
  let cut = traceShow ("rate", rate) (price * rate)
  in trace ("Potongan: " ++ show cut) (price - cut)
```
2. Cocok untuk mengecek ukuran atau isi data di tengah pipeline fungsi tanpa perlu let:
```
import Debug.Trace (traceShowId, traceShowWith)

processScores :: [Int] -> Int
processScores xs =
  sum . traceShowId . filter (>= 75) . traceShowWith length $ xs
```
3. Memudahkan debugging langkah demi langkah pada monad seperti Maybe atau Either:
```
import Debug.Trace (traceM, traceShowM)

computeStep :: Int -> Maybe Int
computeStep n = do
  traceM "Mulai perhitungan"
  let doubled = n * 2
  traceShowM doubled
  if doubled > 10 then Just doubled else Nothing
```
4. Memastikan pesan log tercetak sesuai urutan eksekusi IO lainnya:
```
import Debug.Trace (traceIO)

runPipeline :: IO ()
runPipeline = do
  traceIO "[DEBUG] Membuka berkas konfigurasi"
  putStrLn "Aplikasi berjalan..."
  traceIO "[DEBUG] Selesai"
```
5. Menandai batas fase eksekusi saat menganalisis performa dengan +RTS -l (eventlog):
```
import Debug.Trace (flushEventLog, traceMarkerIO)

profiledJob :: IO ()
profiledJob = do
  traceMarkerIO "START_PHASE_PARSE"
  putStrLn "Memproses data..."
  traceMarkerIO "END_PHASE_PARSE"
  flushEventLog
```
---
### Distribution.Simple  

Antarmuka CLI untuk sistem *build* Simple pada skrip `Setup.hs` Cabal (menangani `configure`, `build`, `install`, `register`, dll.); re-ekspor `Distribution.Package`, `Distribution.Version`, `Distribution.License`, `Distribution.Simple.Compiler`, dan `Language.Haskell.Extension`.

__Titik Masuk & *Hooks*__
- **Titik masuk standar**: `defaultMain :: IO ()`, `defaultMainNoRead :: GenericPackageDescription -> IO ()`, `defaultMainArgs :: [String] -> IO ()`.
- **Kustomisasi (`UserHooks`, `Args = [String]`)**: menyediakan *hook* siklus hidup (`pre*`, `*Hook`, `post*` untuk `Conf`, `Build`, `Repl`, `Clean`, `Copy`, `Inst`, `Reg`, `Unreg`, `Hscolour`, `Haddock`, `Test`, `Bench`), `readDesc`, `hookedPreProcessors`, dan `hookedPrograms` (antarmuka *hooks* masih dapat berubah antar-rilis).
- **Varian *hooks***: `defaultMainWithHooks`, `defaultMainWithHooksArgs`, `defaultMainWithHooksNoRead`, `defaultMainWithHooksNoReadArgs`, serta `defaultMainWithSetupHooks` / `defaultMainWithSetupHooksArgs` (sejak `Cabal-2.2.0.0`).

__Set *Hooks* Bawaan__  
- `simpleUserHooks`: konfigurasi *build* standar.
- `autoconfUserHooks` & `autoconfSetupHooks`: menjalankan `./configure` pada `postConf` dan membaca `*.buildinfo` pada *pre-hooks* (kecuali `preConf`).
- `emptyUserHooks`: *hooks* kosong tanpa aksi.

*(Artefak auto-translate seperti `Distribusi.Sederhana`, `Set kait standar`, dan `bangku uji` dibuang.)*

__5 contoh__
1. Pola paling umum untuk Setup.hs saat paket tidak membutuhkan kustomisasi build:
```
import Distribution.Simple (defaultMain)

main :: IO ()
main = defaultMain
```
2. Berguna saat ingin memicu perintah Cabal tertentu secara terprogram tanpa membaca argv:
```
import Distribution.Simple (defaultMainArgs)

runBuildOnly :: IO ()
runBuildOnly = defaultMainArgs ["build", "--only-dependencies"]
```
3. Dipakai bila paket bergantung pada skrip ./configure untuk menghasilkan *.buildinfo:
```
import Distribution.Simple (autoconfUserHooks, defaultMainWithHooks)

main :: IO ()
main = defaultMainWithHooks autoconfUserHooks
```
4. Menyisipkan langkah tambahan di siklus kompilasi tanpa mengganti logika utama simpleUserHooks:
```
import Distribution.Simple (UserHooks(..), defaultMainWithHooks, simpleUserHooks)

main :: IO ()
main = defaultMainWithHooks hooks
  where
    hooks = simpleUserHooks
      { preBuild  = \args flags -> do
          putStrLn "[Setup.hs] Mulai build..."
          preBuild simpleUserHooks args flags
      , postBuild = \args flags pkg lbi -> do
          postBuild simpleUserHooks args flags pkg lbi
          putStrLn "[Setup.hs] Build selesai."
      }
```
5. Cocok untuk alat otomasi atau pengujian yang sudah menyusun GenericPackageDescription sendiri:
```
import Distribution.PackageDescription (GenericPackageDescription)
import Distribution.Simple (defaultMainNoRead)

runFromDescription :: GenericPackageDescription -> IO ()
runFromDescription = defaultMainNoRead
```
---
### Documentation.Haddock (`haddock-api-2.33.1`)

API eksperimental dasar yang mengekspos komponen internal Haddock (alat pembuat dokumentasi pustaka Haskell); antarmuka ini tidak dijamin stabil antar-rilis.

__Antarmuka Modul & Pemrosesan__  
- **`Interface` & `InstalledInterface`**: menyimpan seluruh data dokumentasi satu modul (`ifaceMod`, `ifaceDoc`, `ifaceRnDoc`, `ifaceDocMap`, `ifaceArgMap`, `ifaceExportItems`, `ifaceExports`, `ifaceVisibleExports`, `ifaceInstances`, `ifaceOrphanInstances`, `ifaceHaddockCoverage`, `ifaceWarningMap`, `ifaceHieFile`), sedangkan `InstalledInterface` menyimpan subset serialisasi (`Binary`) ke berkas `.haddock` lewat `toInstalledIface`.
- **Pembuatan antarmuka**: `createInterfaces :: [Flag] -> [String] -> IO [Interface]` (dari *flag* CLI dan daftar berkas/modul), `processModules :: Verbosity -> [String] -> [Flag] -> [InterfaceFile] -> Ghc ([Interface], LinkEnv)` (memeriksa tipe via API GHC dan menyusun lingkungan tautan).

__Ekspor, Referensi Silang & Markup Komentar__  
- **Item ekspor**: `ExportItem` (`ExportDecl`, `ExportNoDecl`, `ExportGroup`, `ExportDoc`, `ExportModule`), `DocForDecl`, dan `FnArgsDoc` (indeks argumen mulai dari `0`).
- **Referensi silang**: `LinkEnv` (`Map Name Module`), `DocName` (`Documented Name Module` vs `Undocumented Name`), `DocInstance`, dan `InstHead`.
- **AST komentar & renderer**: `Doc` / `MDoc` / `DocH` (konstruktor seperti `DocEmpty`, `DocAppend`, `DocString`, `DocParagraph`, `DocIdentifier`, `DocModule`, `DocWarning`, `DocEmphasis`, `DocMonospaced`, `DocBold`, `DocUnorderedList`, `DocOrderedList`, `DocDefList`, `DocCodeBlock`, `DocHyperlink`, `DocPic`, `DocMathInline`, `DocMathDisplay`, `DocAName`, `DocProperty`, `DocExamples`, `DocHeader`, `DocTable`), `Example`, `Hyperlink`, `Documentation`, `HaddockModInfo`, dan `DocMarkupH` + `markup` untuk merender ke format target (HTML, Hoogle, LaTeX).

__Berkas Antarmuka, Opsi & Titik Masuk__  
- **Berkas `.haddock`**: `InterfaceFile` (`ifLinkEnv`, `ifPackageInfo`, `ifInstalledIfaces`), `readInterfaceFile :: NameCache -> FilePath -> Bool -> IO (Either String InterfaceFile)` (parameter `Bool` menonaktifkan cek versi—rawan *crash* jika tidak cocok), `freshNameCache`.
- **Opsi & CLI**: `Flag` (`Flag_Html`, `Flag_Hoogle`, `Flag_LaTeX`, `Flag_OutputDir`, `Flag_ReadInterface`, `Flag_DumpInterface`, `Flag_HyperlinkedSource`, `Flag_QuickJumpIndex`, dll.) dan `DocOption` per modul (`OptHide`, `OptPrune`, `OptIgnoreExports`, `OptNotHome`, `OptShowExtensions`, `OptPrintRuntimeRep`, `OptRedactTypeSyns`).
- **Exception & entry point**: `HaddockException` (`HaddockException String`, `WithContext [String] SomeException`), `haddock :: [String] -> IO ()`, `haddockWithGhc`, `getGhcDirs`, `withGhc :: [Flag] -> Ghc a -> IO a`.

*(Metadata lisensi/maintainer, `Sumber#`, instance boilerplate, serta artefak auto-translate seperti `Barang ekspor`, `Instance yatim piatu`, `denganGhc`, dan `Bendera` dibuang.)*

__5 contoh__  
1. Menyiapkan daftar opsi sebelum memanggil entry point Haddock:
```
import Documentation.Haddock (Flag(..))

defaultHtmlFlags :: FilePath -> [Flag]
defaultHtmlFlags outDir =
  [ Flag_Html
  , Flag_Hoogle
  , Flag_QuickJumpIndex
  , Flag_OutputDir outDir
  ]
```
2. Membaca metrik ifaceHaddockCoverage untuk menghitung persentase item yang sudah terdokumentasi:
```
import Documentation.Haddock (Interface(..))

coveragePercent :: Interface -> Double
coveragePercent iface =
  let (documented, total) = ifaceHaddockCoverage iface
  in if total == 0
       then 100.0
       else (fromIntegral documented / fromIntegral total) * 100.0
```
3. Memuat antarmuka paket eksternal sambil tetap mengaktifkan pengecekan versi (False pada argumen ke-3):
```
import Documentation.Haddock (InterfaceFile, freshNameCache, readInterfaceFile)

loadHaddockFile :: FilePath -> IO (Either String InterfaceFile)
loadHaddockFile path = do
  nc <- freshNameCache
  readInterfaceFile nc path False
```
4. Merakit struktur dokumen internal Haddock sebelum dilewatkan ke renderer DocMarkupH:
```
import Documentation.Haddock (DocH(..))

makeSummaryDoc :: String -> DocH mod id
makeSummaryDoc summary =
  DocAppend
    (DocParagraph (DocBold (DocString "Ringkasan")))
    (DocParagraph (DocString summary))
```
5. Memanggil entry point program dan menangkap exception spesifik Haddock:
```
import Control.Exception (catch)
import Documentation.Haddock (HaddockException(..), haddock)

runHaddockCli :: [String] -> IO ()
runHaddockCli args =
  haddock args `catch` \(ex :: HaddockException) ->
    putStrLn ("Haddock gagal: " ++ show ex)
```
---
### GHC.Base (`base-4.22.1.0`)

Modul internal GHC (tidak portabel, ekstensi GHC) yang memuat tipe, kelas, dan primitif dasar seperti `IO`, `Bool`, `Char`, `Ordering`, `Module`, `TyCon`, `SPEC`, serta `isTrue#`.

__Tipe & Primitif Inti__  
- **`IO a`**: komputasi ber-efek yang baru dijalankan saat terikat ke `Main.main`; `IO (State# RealWorld -> (# State# RealWorld, a #))`.
- **`Bool` & `Char`**: `Bool` (`False`, `True`, bit-field 1-bit) dan `Char` (`C# Char#`, titik kode Unicode dengan *escape* standar seperti `\NUL`, `\LF`, `\CR`, `\DEL`).
- **`Ordering`**: `LT`, `EQ`, `GT`.
- **Utilitas/primitif**: `isTrue# :: Int# -> Bool` (alias `tagToEnum#`, `1#` → `True`, `0#` → `False`), `Void#` (*deprecated*, alias `(# #)`), `TYPE`, `CONSTRAINT`.

__Metadata, Refleksi & Optimasi Compiler__  
- **Tipe & modul**: `Module` (paket + nama modul), `TyCon` (*fingerprint* 64-bit, modul, nama, *kind*), `TrName` (`TrNameS` / `TrNameD`), `KindBndr`, `KindRep`, `TypeLitSort`.
- **Keluarga tipe & *specialization***: `MultMul` (perkalian *multiplicity* `'One` dan `'Many`), `Any` (*placeholder* *kind* untuk *unsafe coercion* ber-representasi sama), `SPEC` / `SPEC2` (sinyal agresif untuk *pass* `SpecConstr` GHC).

*(Header lisensi/maintainer, `Sumber#`, `Sejak:`, daftar panjang instance boilerplate `Generic1`/`Eq1`/`Ord1`/`Show1`/`Rep1`, serta artefak auto-translate dibuang.)*

__5 contoh__  
1. Menghubungkan komputasi ber-efek yang baru tereksekusi saat terikat ke Main.main:
```
import GHC.Base (IO)

greetUser :: String -> IO ()
greetUser name = do
  putStrLn ("Halo, " ++ name)
  pure () >>= const (putStrLn "Selesai.")
```
2. Memetakan hasil perbandingan menjadi pesan status yang jelas:
```
import GHC.Base (Ordering(..))

compareScore :: Int -> Int -> String
compareScore a b = case compare a b of
  LT -> "Lebih rendah"
  EQ -> "Setara"
  GT -> "Lebih tinggi"
```
3. Mengubah hasil perbandingan unboxed menjadi nilai Bool standar:
```
{-# LANGUAGE MagicHash #-}
import GHC.Base (isTrue#, (==#))
import GHC.Exts (Int(I#))

isZeroUnboxed :: Int -> Bool
isZeroUnboxed (I# x) = isTrue# (x ==# 0#)
```
4. Memanfaatkan literal escape Char untuk menyaring karakter baris baru atau spasi kosong:
```
import GHC.Base (Bool(..), Char)

isLineBreak :: Char -> Bool
isLineBreak c = c == '\LF' || c == '\CR'
```
5. Menunjukkan pola datatype SPEC dari GHC.Base untuk memandu pass optimasi GHC:
```
import GHC.Base (SPEC(..))

sumStrictLoop :: SPEC -> Int -> Int -> Int
sumStrictLoop SPEC 0 acc = acc
sumStrictLoop SPEC n acc = sumStrictLoop SPEC (n - 1) (acc + n)
```
---
### GHCi.Debugger (`ghci-9.14.2`)

Antarmuka tingkat rendah RTS/GHCi untuk mengontrol *debugger* (*single-step*, *stop-after-return*, *exception flag*, dan *callback breakpoint*).

__Kontrol *Breakpoint* & Langkah__  
- **Langkah tunggal**: `rts_enableStopNextBreakpoint :: ThreadId# -> IO ()`, `rts_enableStopNextBreakpointAll :: IO ()`, `rts_disableStopNextBreakpoint :: ThreadId# -> IO ()`, `rts_disableStopNextBreakpointAll :: IO ()` (flag global mengesampingkan flag per-*thread*).
- **Keluar dari mode**: `rts_enableStopAfterReturn :: ThreadId# -> IO ()`, `rts_disableStopAfterReturn :: ThreadId# -> IO ()`.

__Pengecualian & *Callback*__  
- **Pengecualian**: `exceptionFlag :: Ptr CInt`.
- **Callback**: `type BreakpointCallback = Addr# -> Addr# -> Int# -> Bool -> HValue -> IO ()`, `breakPointIOAction :: Ptr (StablePtr BreakpointCallback)`.

*(Header navigasi Haddock, `Sumber#`, dan artefak auto-translate seperti `Alamat#` dibuang.)*

__5 contoh__  
1. Membungkus kontrol breakpoint lintas-thread saat sesi debugging dimulai dan selesai:
```
import GHCi.Debugger (rts_disableStopNextBreakpointAll, rts_enableStopNextBreakpointAll)

withGlobalStep :: IO a -> IO a
withGlobalStep action = do
  rts_enableStopNextBreakpointAll
  res <- action
  rts_disableStopNextBreakpointAll
  pure res
```
2. Menargetkan satu ThreadId# agar thread lain tidak ikut terjeda:
```
{-# LANGUAGE MagicHash #-}
import GHC.Exts (ThreadId#)
import GHCi.Debugger (rts_disableStopNextBreakpoint, rts_enableStopNextBreakpoint)

stepSingleThread :: ThreadId# -> IO () -> IO ()
stepSingleThread tid action = do
  rts_enableStopNextBreakpoint tid
  action
  rts_disableStopNextBreakpoint tid
```
3. Mengatur mode keluar dari frame saat menelusuri fungsi yang sedang dieksekusi:
```
{-# LANGUAGE MagicHash #-}
import GHC.Exts (ThreadId#)
import GHCi.Debugger (rts_disableStopAfterReturn, rts_enableStopAfterReturn)

traceUntilReturn :: ThreadId# -> IO ()
traceUntilReturn tid = do
  rts_enableStopAfterReturn tid
  -- jalankan langkah RTS di sini
  rts_disableStopAfterReturn tid
```
4. Mengakses pointer Ptr CInt yang menandai apakah debugger berhenti saat exception terjadi:
```
import Foreign.C.Types (CInt)
import Foreign.Storable (peek, poke)
import GHCi.Debugger (exceptionFlag)

setBreakOnException :: Bool -> IO ()
setBreakOnException enabled =
  poke exceptionFlag (if enabled then 1 else 0 :: CInt)

isBreakOnException :: IO Bool
isBreakOnException = do
  flag <- peek exceptionFlag
  pure (flag /= 0)
```
5. Contoh pengecekan pointer StablePtr BreakpointCallback sebelum mendaftarkan atau membersihkan handler di RTS:
```
import Foreign.Ptr (Ptr)
import Foreign.StablePtr (StablePtr)
import Foreign.Storable (peek)
import GHCi.Debugger (BreakpointCallback, breakPointIOAction)

readBreakpointSlot :: IO (StablePtr BreakpointCallback)
readBreakpointSlot = peek (breakPointIOAction :: Ptr (StablePtr BreakpointCallback))
```
---
### Graphics.Win32.Window (`Win32-2.14.2.2`)

Deklarasi FFI untuk registrasi kelas, pembuatan, siklus hidup, tata letak, dan *event loop* jendela Win32.

__Kelas & Pembuatan Jendela__  
- **Kelas**: `ClassName`, `mkClassName`, `ClassStyle` (`cS_VREDRAW`, `cS_HREDRAW`, `cS_OWNDC`, `cS_DBLCLKS`, `cS_GLOBALCLASS`, dll.), `WNDCLASS`, `withWNDCLASS`, `registerClass`, `unregisterClass`.
- **Pembuatan & penutupan**: `Pos`, `MbPos`, `maybePos`, `WindowStyle` (`wS_OVERLAPPEDWINDOW`, `wS_POPUP`, `wS_CHILD`, `wS_VISIBLE`, dll.), `WindowStyleEx` (`wS_EX_*`), `createWindow`, `createWindowEx`, `WindowClosure`, `mkWindowClosure`, `setWindowClosure`, `freeWindowProc`.
- **Prosedur default & memori**: `defWindowProc`, `defWindowProcSafe` (membebaskan *closure* saat `WM_NCDESTROY` agar tidak bocor memori).

__Geometri, Teks & *Painting*__  
- **Geometri & teks**: `getClientRect`, `getWindowRect`, `invalidateRect`, `screenToClient`, `clientToScreen`, `setWindowText`, `getWindowText`, `getWindowTextLength`, `adjustWindowRect`, `adjustWindowRectEx`.
- **Tampilan & *painting***: `ShowWindowControl` (`sW_HIDE`, `sW_SHOWNORMAL`, `sW_SHOWMAXIMIZED`, `sW_RESTORE`, dll.), `showWindow`, `isWindowVisible`, `PAINTSTRUCT`, `allocaPAINTSTRUCT`, `beginPaint`, `endPaint`, `updateWindow`.

__Tata Letak, DC, *Caret* & Pesan__  
- **Manajemen jendela**: `destroyWindow`, `closeWindow`, `moveWindow`, `bringWindowToTop`, `arrangeIconicWindows`, `beginDeferWindowPos`, `deferWindowPos`, `endDeferWindowPos`, `findWindow`, `findWindowEx`, `findWindowByName` (*deprecated*), `flashWindow`, `getDesktopWindow`, `getForegroundWindow`, `getParent`, `getTopWindow`, `childWindowFromPoint*`, `SetWindowPosFlags` (`sWP_*`).
- **DC & *caret***: `GetDCExFlags` (`dCX_*`), `getDC`, `getDCEx`, `getWindowDC`, `releaseDC`, `getDCOrgEx`, `createCaret`, `destroyCaret`, `showCaret`, `hideCaret`, `getCaretPos`, `setCaretPos`.
- **Loop pesan**: `LPMSG`, `allocaMessage`, `getMessage`, `peekMessage`, `translateMessage`, `dispatchMessage`, `sendMessage`.

*(Header lisensi/maintainer, `Sumber#`, `c_*` wrapper mentah, serta artefak auto-translate seperti `Gaya Jendela`, `buatJendela`, dan `ukuranSTRUK CAT` dibuang.)*

__5 contoh__  
1. Pola dasar inisialisasi jendela dengan gaya standar dan closure aman:
```
import Graphics.Win32.Window
  ( ClassName, createWindow, defWindowProcSafe, mkClassName
  , registerClass, sW_SHOWNORMAL, showWindow, wS_OVERLAPPEDWINDOW
  )
import System.Win32.Types (HWND, nullPtr)

createMainWindow :: String -> IO HWND
createMainWindow title = do
  let clsName :: ClassName
      clsName = mkClassName "RemedWindowClass"
  _ <- registerClass (0, nullPtr, Nothing, Nothing, Nothing, Nothing, clsName)
  hwnd <- createWindow
    clsName title wS_OVERLAPPEDWINDOW
    Nothing Nothing (Just 800) (Just 600)
    Nothing Nothing nullPtr defWindowProcSafe
  _ <- showWindow hwnd sW_SHOWNORMAL
  pure hwnd
```
2. Mengambil ukuran area klien dan menampilkan dimensinya di title bar:
```
import Graphics.Win32.Window (getClientRect, setWindowText)
import System.Win32.Types (HWND)

showClientSize :: HWND -> IO ()
showClientSize hwnd = do
  (left, top, right, bottom) <- getClientRect hwnd
  let w = right - left
      h = bottom - top
  setWindowText hwnd ("Ukuran klien: " ++ show w ++ "x" ++ show h)
```
3. Menandai wilayah jendela agar diproses ulang pada siklus painting berikutnya:
```
import Graphics.Win32.Window (allocaPAINTSTRUCT, beginPaint, endPaint, invalidateRect)
import System.Win32.Types (HWND)

redrawWindow :: HWND -> IO ()
redrawWindow hwnd = do
  invalidateRect (Just hwnd) Nothing True
  allocaPAINTSTRUCT $ \ps -> do
    _hdc <- beginPaint hwnd ps
    endPaint hwnd ps
```
4. Memompa antrean pesan jendela sampai loop dihentikan:
```
import Graphics.Win32.Window
  ( allocaMessage, dispatchMessage, getMessage, translateMessage
  )
import System.Win32.Types (HWND)

pumpMessages :: Maybe HWND -> IO ()
pumpMessages target = allocaMessage $ \msg ->
  let loop = do
        continue <- getMessage msg target
        if continue
          then do
            _ <- translateMessage msg
            _ <- dispatchMessage msg
            loop
          else pure ()
  in loop
```
5. Contoh utilitas manajemen jendela serta pembersihan saat menutup:
```
import Graphics.Win32.Window (destroyWindow, findWindow, moveWindow)

repositionOrClose :: String -> Bool -> IO ()
repositionOrClose title shouldClose = do
  mHwnd <- findWindow Nothing (Just title)
  case mHwnd of
    Nothing   -> pure ()
    Just hwnd
      | shouldClose -> destroyWindow hwnd
      | otherwise   -> moveWindow hwnd 100 100 640 480 True
```
---
### Bahasa.Haskell.Extension (`Cabal-syntax-3.16.1.0`)

Representasi dialek bahasa dan ekstensi `LANGUAGE` Haskell untuk berkas `.cabal` serta utilitas klasifikasi/daftar ekstensi GHC.

__Dialek Bahasa (`Language` / `Bahasa`)__  
- **Konstruktor**: `Haskell98`, `Haskell2010`, `GHC2021`, `GHC2024`, `UnknownLanguage String`.
- **Utilitas**: `knownLanguages :: [Language]`, `classifyLanguage :: String -> Language`.

__Ekstensi (`Extension` & `KnownExtension`)__  
- **Wrapper**: `EnableExtension KnownExtension`, `DisableExtension KnownExtension`, `UnknownExtension String`; utilitas `deprecatedExtensions :: [(Extension, Maybe Extension)]`, `classifyExtension :: String -> Extension`, `knownExtensions :: [KnownExtension]`.
- **Kelompok `KnownExtension` penting**:
  - **Tipe & *kind***: `RankNTypes`, `ScopedTypeVariables`, `TypeApplications`, `TypeAbstractions`, `TypeFamilies`, `TypeFamilyDependencies`, `GADTs`, `GADTSyntax`, `DataKinds`, `PolyKinds`, `TypeData`, `KindSignatures`, `StandaloneKindSignatures`, `ConstraintKinds`, `QuantifiedConstraints`, `RequiredTypeArguments`, `AllowAmbiguousTypes`, `LiberalTypeSynonyms`, `TypeOperators`, `CUSKs`, `StarIsType`.
  - **Kelas & *deriving***: `MultiParamTypeClasses`, `FunctionalDependencies`, `FlexibleContexts`, `FlexibleInstances`, `TypeSynonymInstances`, `UndecidableInstances`, `IncoherentInstances`, `OverlappingInstances`, `InstanceSigs`, `DefaultSignatures`, `DeriveFunctor`, `DeriveFoldable`, `DeriveTraversable`, `DeriveGeneric`, `DeriveAnyClass`, `DeriveLift`, `DerivingStrategies`, `DerivingVia`, `StandaloneDeriving`, `EmptyDataDeriving`, `NullaryTypeClasses`.
  - **Sintaks, *record* & *do***: `OverloadedStrings`, `OverloadedLists`, `OverloadedLabels`, `OverloadedRecordDot`, `OverloadedRecordUpdate`, `DuplicateRecordFields`, `NamedFieldPuns`, `RecordWildCards`, `DisambiguateRecordFields`, `FieldSelectors`, `LambdaCase`, `MultiWayIf`, `BlockArguments`, `TupleSections`, `ViewPatterns`, `PatternSynonyms`, `OrPatterns`, `ListTuplePuns`, `MultilineStrings`, `NumericUnderscores`, `BinaryLiterals`, `HexFloatLiterals`, `NegativeLiterals`, `ImportQualifiedPost`, `QualifiedDo`, `ApplicativeDo`, `RecursiveDo`, `ParallelListComp`, `TransformListComp`, `MonadComprehensions`, `UnicodeSyntax`, `ExplicitNamespaces`, `ExplicitForAll`, `LexicalNegation`.
  - **Evaluasi, *unboxed* & *linear***: `BangPatterns`, `StrictData`, `Strict`, `UnboxedTuples`, `UnboxedSums`, `MagicHash`, `UnliftedNewtypes`, `UnliftedDatatypes`, `ExtendedLiterals`, `LinearTypes`.
  - **Metaprogramming, FFI & *Safe Haskell***: `TemplateHaskell`, `TemplateHaskellQuotes`, `QuasiQuotes`, `CPP`, `ForeignFunctionInterface`, `CApiFFI`, `InterruptibleFFI`, `UnliftedFFITypes`, `JavaScriptFFI`, `PackageImports`, `StaticPointers`, `SafeImports`, `Safe`, `Trustworthy`, `Unsafe`.
  - **Usang / *deprecated***: `DoRec` (→ `RecursiveDo`), `Rank2Types` / `PolymorphicComponents` (→ `RankNTypes`), `PatternSignatures` (→ `ScopedTypeVariables`), `RecordPuns` (→ `NamedFieldPuns`), `Generics`, `MonoPatBinds`, `ImpredicativeTypes`, `NewQualifiedOperators`, `AutoDeriveTypeable` (→ `DeriveDataTypeable`), `TypeInType`.

*(Header lisensi/maintainer, `Sumber#`, instance boilerplate, URL proposal, serta artefak auto-translate seperti `data Bahasa`, `klasifikasi Bahasa`, `Ekstensi Cantik`, dan `Ekstensi yang diketahui` dibuang.)*

__5 contoh__  
1. Berguna untuk audit berkas .cabal lama sebelum migrasi ke GHC modern:
```
import Language.Haskell.Extension
  ( Extension(..), KnownExtension(..), deprecatedExtensions )

checkDeprecated :: Extension -> Maybe (Maybe Extension)
checkDeprecated ext = lookup ext deprecatedExtensions
```
2. Mengubah teks mentah (misalnya dari parser konfigurasi) menjadi tipe Extension / Language:
```
import Language.Haskell.Extension
  ( Extension(..), Language(..), classifyExtension, classifyLanguage )

parseDialectAndExt :: String -> String -> (Language, Extension)
parseDialectAndExt langRaw extRaw =
  (classifyLanguage langRaw, classifyExtension extRaw)
```
3. Memisahkan pragma typo atau ekstensi kustom dari daftar ekstensi standar:
```
import Language.Haskell.Extension (Extension(..))

unknownExts :: [Extension] -> [String]
unknownExts exts = [ name | UnknownExtension name <- exts ]
```
4. Mengecek apakah semua KnownExtension yang diminta memang dikenali oleh pustaka:
```
import Language.Haskell.Extension (KnownExtension(..), knownExtensions)

areKnownExtensions :: [KnownExtension] -> Bool
areKnownExtensions = all (`elem` knownExtensions)
```
5. Menyusun daftar perubahan flag untuk keperluan tooling atau generator proyek:
```
import Language.Haskell.Extension (Extension(..), KnownExtension(..))

modernGhcOverrides :: [Extension]
modernGhcOverrides =
  [ EnableExtension OverloadedStrings
  , EnableExtension LambdaCase
  , DisableExtension CPP
  ]
```
---
### Media.Win32 (`Win32-2.14.2.2`)

Binding *sementara* (tidak portabel, khusus Windows Win32 API) untuk antarmuka multimedia MCI (*Media Control Interface*).

__Tipe & Fungsi__  

- **Tipe**: `type MCIERROR = DWORD`.
- **Antarmuka Haskell**: `mciSendString :: String -> IO ()`, `mciGetErrorString :: MCIERROR -> IO ()`.
- **FFI mentah**: `c_mciSendString :: LPCTSTR -> LPTSTR -> UINT -> HANDLE -> IO MCIERROR`, `c_mciGetErrorString :: MCIERROR -> LPTSTR -> UINT -> IO BOOL`.

*(Header navigasi Haddock, lisensi/maintainer, `Sumber#`, dan catatan TODO dibuang.)*

__5 contoh__  
1. Mengirim perintah teks ke antarmuka multimedia Win32 untuk membuka dan memutar berkas:
```
import Media.Win32 (mciSendString)

playAudioFile :: FilePath -> IO ()
playAudioFile path = do
  mciSendString ("open \"" ++ path ++ "\" type mpegvideo alias bgm")
  mciSendString "play bgm"
```
2. Membersihkan sesi pemutaran setelah selesai digunakan:
```
import Media.Win32 (mciSendString)

stopAndCloseAudio :: IO ()
stopAndCloseAudio = do
  mciSendString "stop bgm"
  mciSendString "close bgm"
```
3. Menampilkan pesan kesalahan berdasarkan kode MCIERROR:
```
import Media.Win32 (MCIERROR, mciGetErrorString)

reportMciError :: MCIERROR -> IO ()
reportMciError code = mciGetErrorString code
```
4. Pola aman untuk skrip utilitas suara sederhana:
```
import Control.Exception (catch)
import Media.Win32 (MCIERROR, mciGetErrorString, mciSendString)

trySendMci :: String -> MCIERROR -> IO ()
trySendMci cmd fallbackCode =
  mciSendString cmd `catch` \(_ :: IOError) -> mciGetErrorString fallbackCode
```
5. Ilustrasi pemanggilan langsung ke fungsi C bila membutuhkan return buffer status MCI:
```
import Foreign.Marshal.Alloc (allocaBytes)
import Media.Win32 (c_mciGetErrorString, c_mciSendString)
import System.Win32.Types (nullHANDLE, nullPtr)

queryMciStatusRaw :: IO ()
queryMciStatusRaw =
  allocaBytes 256 $ \buf -> do
    errCode <- c_mciSendString nullPtr buf 256 nullHANDLE
    if errCode == 0
      then pure ()
      else do
        _ <- c_mciGetErrorString errCode buf 256
        pure ()
```
---
### Numeric.Natural (`base-4.22.1.0`)

Tipe bilangan cacah/asli presisi sembarang `Natural` (tersedia sejak `base-4.8.0.0`, *Safe Haskell*: Safe).

__Tipe & Operasi__  
- **`Natural`**: bilangan asli tak-bertanda; instance `Num` membentuk *semiring* (bukan *ring* karena tidak punya invers aditif selain `0`). Mendukung `Bits`, `Eq`, `Ord`, `Enum`, `Ix`, `Integral`, `Real`, `Show`, `Read`, `Lift`, serta `HasResolution (n :: Nat)`.
- **`minusNaturalMaybe :: Natural -> Natural -> Maybe Natural`**: pengurangan aman; mengembalikan `Nothing` jika hasilnya negatif/tidak valid sebagai `Natural`.

*(Header navigasi Haddock, lisensi/maintainer, `Sumber#`, `Sejak:`, instance boilerplate, serta artefak auto-translate seperti `Numerik.Alami`, `data Alami`, dan `tipe Bandingkan` dibuang.)*

__5 contoh__  
1. Menghindari underflow saat menghitung sisa stok atau saldo:
```
import Numeric.Natural (Natural, minusNaturalMaybe)

remainingStock :: Natural -> Natural -> Maybe Natural
remainingStock stock sold = minusNaturalMaybe stock sold
```
2. Menyaring input bilangan bulat agar hanya nilai non-negatif yang diterima:
``` 
import Numeric.Natural (Natural)

toNaturalSafe :: Integer -> Maybe Natural
toNaturalSafe n
  | n < 0     = Nothing
  | otherwise = Just (fromInteger n)
```
3. Memanfaatkan instansi Bits untuk flag izin atau bitfield:
```
import Data.Bits ((.|.), (.&.), shiftL)
import Numeric.Natural (Natural)

readFlag :: Natural -> Int -> Bool
readFlag mask bit = (mask .&. (1 `shiftL` bit)) /= 0

setFlag :: Natural -> Int -> Natural
setFlag mask bit = mask .|. (1 `shiftL` bit)
```
4. Menghitung total biaya tanpa perlu invers aditif:
```
import Numeric.Natural (Natural)

lineTotal :: Natural -> Natural -> Natural
lineTotal qty unitPrice = qty * unitPrice

cartTotal :: [Natural] -> Natural
cartTotal = sum
```
5. Membagi item ke dalam beberapa kelompok secara deterministik:
```
import Numeric.Natural (Natural)

packItems :: Natural -> Natural -> (Natural, Natural)
packItems _     0        = (0, 0)
packItems total boxSize  = total `divMod` boxSize
```
---
### Prelude.Experimental (`ghc-experimental-9.1402.0`)

Fitur eksperimental/tidak stabil dari pustaka standar & internal GHC (*Safe Haskell*: Trustworthy).

__Tipe List & Re-ekspor__  
- **`List a` / `[a]`**: *singly-linked list* bawaan (tidak cocok untuk akses acak `O(1)`; dibangun dengan `(:)` dan `[]`, dinormalisasi menjadi `[a]`). Mendukung `Functor`, `Applicative`, `Monad`, `Alternative`, `MonadPlus`, `Foldable`, `Traversable`, `Semigroup`, `Monoid`, `IsList`, `IsString` (untuk `Char`).
- **Submodul tuple & sum**: `Data.Tuple.Experimental` dan `Data.Sum.Experimental` (`Jumlah` pada terjemahan mentah).

*(Header navigasi Haddock, `Sumber#`, `Source#`, `Since:`/`Sejak:`, daftar panjang instance boilerplate, serta artefak auto-translate seperti `Pendahuluan.Eksperimental`, `Daftar data a`, dan `jenis Item` dibuang.)*

__5 contoh__  
1. Memanfaatkan konstruktor asosiatif kanan (:) tanpa bergantung pada fungsi reverse bawaan:
```
import Prelude.Experimental (List)

flipList :: List a -> List a
flipList = go []
  where
    go acc []       = acc
    go acc (x : xs) = go (x : acc) xs
```
2. Menggabungkan fmap dan >>= pada list untuk ekspansi dan pemetaan nilai:
```
import Prelude.Experimental (List)

expandScores :: List Int -> List String
expandScores scores = do
  s <- scores
  if s >= 75
    then ["LULUS: " ++ show s]
    else []
```
3. Menggabungkan beberapa sumber kandidat nilai menjadi satu daftar datar:
```
import Control.Applicative ((<|>))
import Prelude.Experimental (List)

mergeCandidates :: List a -> List a -> List a
mergeCandidates primary fallback = primary <> fallback <|> []
```
4. Menghitung total bobot secara malas (mendukung short-circuiting bila diperlukan):
```
import Prelude.Experimental (List)

totalWeight :: List Int -> Int
totalWeight = foldr (+) 0
```
5. Menjalankan validasi IO atau Maybe ke setiap elemen daftar sambil mempertahankan urutan:
```
import Prelude.Experimental (List)

validateAll :: (a -> Maybe b) -> List a -> Maybe (List b)
validateAll = traverse
```
---
### Text.Parsec (`parsec-3.1.18.0`)  

Kombinator *parser* monadik untuk *stream* karakter atau token kustom (re-ekspor `Text.Parsec.Char` di bagian penguraian karakter).

__Parser, Eksekusi & *State*__  
- **Tipe**: `ParsecT s u m a` (ketat pada *user state* `u`), `type Parsec s u = ParsecT s u Identity`, `Stream s m t` (`ByteString`, `Text`, `[tok]`).
- **Menjalankan**: `parse`, `parseTest`, `runParser`, `runParserT`, `runPT`, `runP`.
- **Posisi, input & *state***: `getPosition`, `setPosition`, `getInput`, `setInput`, `getState`, `putState` / `setState`, `modifyState` / `updateState`, `getParserState`, `setParserState`, `updateParserState`.
- **Token kustom**: `token`, `tokenPrim`, `tokenPrimSource`, `tokenPrimEx`.

__Kombinator & *Error Handling*__  
- **Pilihan & *backtracking***: `(<|>)` (prediktif / non-*backtracking*), `choice`, `try` (pura-pura belum mengonsumsi input saat gagal), `lookAhead`, `notFollowedBy`, `eof`, `anyToken`.
- **Label & *error***: `(<|>)` / `(<$>)` tidak menggantikan label; pakai `(<?>)` / `label`, `unexpected`, `ParseError`, `errorPos`.
- **Repetisi & pembatas**: `many`, `many1`, `skipMany`, `skipMany1`, `manyAccum`, `manyTill`, `count`, `between`, `option`, `optionMaybe`, `optional`.
- **Pemisah & rantai**: `sepBy`, `sepBy1`, `endBy`, `endBy1`, `sepEndBy`, `sepEndBy1`, `chainl`, `chainl1`, `chainr`, `chainr1`.

__*Debugging* & Operasi Rendah__ 
- **Pelacakan**: `parserTrace`, `parserTraced` (berbasis `Debug.Trace` untuk inspeksi *state* & *backtrack*).
- **Internal**: `runParsecT`, `mkPT`, `Consumed` (`Consumed`, `Empty`), `Reply` (`Ok`, `Error`), `State` (`stateInput`, `statePos`, `stateUser`), `unknownError`, `sysUnExpectError`, `mergeErrorReply`, `parsecMap`, `parserReturn`, `parserBind`, `parserFail`, `parserZero`, `parserPlus`.

*(Header lisensi/maintainer, `Sumber#`, `Source#`, `Sejak:`, contoh doktrin panjang, serta artefak auto-translate seperti `Teks.Parsec`, `Jumlah ParsecT`, `coba`, `banyak`, dan `Teks.Parsek.Karakter` dibuang.)*

__5 contoh__  
1. Menjalankan parser tanpa user state dan memberi label pesan kesalahan yang ramah:
```
import Text.Parsec (ParseError, char, digit, many1, parse, sepBy, spaces, (<?>))

numberListParser :: String -> Either ParseError [Int]
numberListParser = parse (item `sepBy` (char ',' >> spaces) <?> "daftar angka") ""
  where
    item = read <$> many1 digit
```
2. Mencegah konsumsi awalan "let" saat input sebenarnya adalah "letter":
```
import Text.Parsec (Parsec, alphaNum, letter, many1, notFollowedBy, string, try)

keywordLet :: Parsec String () String
keywordLet = try (string "let" <* notFollowedBy alphaNum)

identifier :: Parsec String () String
identifier = many1 (letter <|> alphaNum)
  where
    (<|>) = (Text.Parsec.<|>)
```
3. Menghilangkan rekursi kiri pada operator + dan -:
```
import Text.Parsec (Parsec, chainl1, char, digit, many1, spaces)

exprParser :: Parsec String () Int
exprParser = term `chainl1` addOp
  where
    term  = read <$> (spaces *> many1 digit <* spaces)
    addOp = (char '+' *> pure (+)) <|> (char '-' *> pure (-))
      where (<|>) = (Text.Parsec.<|>)
```
4. Menyimpan jumlah identifier yang berhasil diurai di dalam ParsecT:
```
import Text.Parsec (Parsec, letter, many1, modifyState, runParser)

countIdentifiers :: String -> Either String Int
countIdentifiers input =
  case runParser go 0 "" input of
    Left err      -> Left (show err)
    Right (_, n)  -> Right n
  where
    go = do
      _ <- many1 letter
      modifyState (+1)
      pure ()
```
5. Memformat lokasi kegagalan parsing secara ringkas:
```
import Text.Parsec (ParseError, errorPos, sourceColumn, sourceLine)

formatParseError :: ParseError -> String
formatParseError err =
  "Baris " ++ show (sourceLine pos) ++
  ", Kolom " ++ show (sourceColumn pos) ++
  ": " ++ show err
  where
    pos = errorPos err
```
---
### Trace.Hpc.Mix (`hpc-0.7.0.2`)

Tipe data dan rutinitas baca/tulis berkas indeks cakupan kode per-modul (`.mix`) untuk HPC.

__Struktur Data__  
- **`Mix`**: `Mix FilePath UTCTime Hash Int [MixEntry]` — metadata statis modul (lokasi berkas, *timestamp*, *hash*, ukuran *tab* `1` di GHC / `8` di `hpc-tracer`, serta daftar entri).
- **`MixEntry`**: `(HpcPos, BoxLabel)` — posisi kode dan label *box* cakupan.
- **`BoxLabel`**: `ExpBox Bool`, `TopLevelBox [String]`, `LocalBox [String]`, `BinBox CondBox Bool`.
- **`CondBox`**: `GuardBinBox`, `CondBinBox`, `QualBinBox`.
- **`MixEntryDom a`**: `Tree (HpcPos, a)` — representasi pohon dominasi entri `.mix`.

__Fungsi & I/O__  
- **`mixCreate`**: menulis struktur `Mix` ke `<dir>/<Module>.mix`.
- **`readMix`**: membaca berkas `.mix` berdasarkan daftar direktori dan `TixModule` menjadi `IO Mix`.
- **`createMixEntryDom`**: membangun `[MixEntryDom [a]]` dari daftar `(HpcPos, a)`.

*(Header navigasi Haddock, `Sumber#`, instance boilerplate, serta artefak auto-translate seperti `Campuran data`, `ketik`, `Campur`, dan `buatMixEntryDom` dibuang.)*

__5 contoh__  
1. Memuat indeks cakupan sebuah modul menggunakan nama modul (Left "Main"):
```
import Trace.Hpc.Mix (Mix(..), readMix)

loadMainMix :: [FilePath] -> IO Mix
loadMainMix searchDirs = readMix searchDirs (Left "Main")
```
2. Menyimpan hasil analisis cakupan statis ke berkas <dir>/Main.mix:
```
import Trace.Hpc.Mix (Mix, mixCreate)

saveMainMix :: FilePath -> Mix -> IO ()
saveMainMix outDir mixData = mixCreate outDir "Main" mixData
```
3. Memisahkan jumlah box ekspresi vs percabangan kondisional di dalam modul:
```
import Trace.Hpc.Mix (BoxLabel(..), Mix(..))

countBoxKinds :: Mix -> (Int, Int)
countBoxKinds (Mix _ _ _ _ entries) =
  let labels    = map snd entries
      exprCount = length [ () | ExpBox _   <- labels ]
      binCount  = length [ () | BinBox _ _ <- labels ]
  in (exprCount, binCount)
```
4. Membedakan apakah kondisi boolean berasal dari guard, if-then-else, atau list comprehension:
```
import Trace.Hpc.Mix (CondBox(..))

describeCondBox :: CondBox -> String
describeCondBox GuardBinBox = "Percabangan pada guard"
describeCondBox CondBinBox  = "Percabangan if-then-else"
describeCondBox QualBinBox  = "Qualifier pada list comprehension"
```
5. Mengubah daftar (HpcPos, BoxLabel) datar menjadi struktur pohon MixEntryDom:
```
import Trace.Hpc.Mix (Mix(..), MixEntryDom, createMixEntryDom)

buildCoverageTree :: Mix -> [MixEntryDom [String]]
buildCoverageTree (Mix _ _ _ _ entries) =
  createMixEntryDom [ (pos, show lbl) | (pos, lbl) <- entries ]
```
---
### Type.Reflection (`base-4.22.1.0`)

Representasi tipe terindeks (`TypeRep a`) dan kesetaraan proposisional yang aman untuk refleksi tipe di runtime (*Safe Haskell*: Safe).

__Kelas & Kesetaraan Proposisional__  
- **`Typeable (a :: k)`**: `typeRep`, `withTypeable`, serta *pattern synonym* `TypeRep`.
- **Kesetaraan homogen (`:~:`)**: `Refl :: a :~: a` (membawa bukti `a ~ b` saat dicocokkan).
- **Kesetaraan heterogen (`:~~:`)**: `HRefl :: a :~~: a` (membawa bukti `a ~~ b`).

__Representasi Tipe, *Kind*, Modul & Konstruktor__  
- **`TypeRep (a :: k)`**: `typeOf`, *pattern synonym* `App`, `Con`, `Con'`, `Fun`, `typeRepTyCon`, `typeRepKind`, `splitApps`, `eqTypeRep :: TypeRep a -> TypeRep b -> Maybe (a :~~: b)`, `decTypeRep`, `rnfTypeRep`.
- **`SomeTypeRep`**: `SomeTypeRep :: TypeRep a -> SomeTypeRep`, `someTypeRep`, `someTypeRepTyCon`, `rnfSomeTypeRep`.
- **`TyCon` & `Module`**: `tyConPackage`, `tyConModule`, `tyConName`, `rnfTyCon`, `moduleName`, `modulePackage`.

*(Header lisensi/maintainer, `Sumber#`, `Source#`, `Sejak:`, instance boilerplate, serta artefak auto-translate seperti `denganTypeable`, `pola TypeRep`, dan `Dapat diketik` dibuang.)*

__5 contoh__  
1. Membuktikan apakah dua nilai ber-tipe terindeks memiliki tipe yang sama sebelum melakukan cast:
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE TypeOperators #-}

import Type.Reflection (TypeRep, (:~~:)(HRefl), eqTypeRep)

castIfSame :: TypeRep a -> a -> TypeRep b -> Maybe b
castIfSame repA valA repB =
  case eqTypeRep repA repB of
    Just HRefl -> Just valA
    Nothing    -> Nothing
```
2. Berguna saat kamu perlu mengembalikan pesan error atau bukti ketidaksetaraan:
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE TypeOperators #-}

import Data.Void (Void)
import Type.Reflection (TypeRep, (:~~:)(HRefl), decTypeRep)

describeTypeMatch :: TypeRep a -> TypeRep b -> Either ((a :~~: b) -> Void) String
describeTypeMatch repA repB =
  case decTypeRep repA repB of
    Left refute -> Left refute
    Right HRefl -> Right "Tipe cocok secara heterogen"
```
3. Memeriksa asal tipe tanpa bergantung pada Show:
```
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE ScopedTypeVariables #-}
{-# LANGUAGE TypeApplications #-}

import Type.Reflection (TypeRep, tyConModule, tyConName, typeRep, typeRepTyCon)

describeRep :: forall a. TypeRep a -> (String, String)
describeRep rep =
  let tc = typeRepTyCon rep
  in (tyConModule tc, tyConName tc)

intOrigin :: (String, String)
intOrigin = describeRep (typeRep @Int)
```
4. Memisahkan konstruktor utama dari argumen tipenya (misalnya Maybe Int):
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE PolyKinds #-}

import Type.Reflection (SomeTypeRep, TyCon, TypeRep, pattern App, splitApps)

inspectTypeApp :: TypeRep a -> (TyCon, [SomeTypeRep])
inspectTypeApp rep = splitApps rep

isUnaryApp :: TypeRep a -> Bool
isUnaryApp (App _ _) = True
isUnaryApp _         = False
```
5. Mengubah SomeTypeRep kembali menjadi aksi yang membutuhkan Typeable a:
```
{-# LANGUAGE PolyKinds #-}
{-# LANGUAGE RankNTypes #-}
{-# LANGUAGE ScopedTypeVariables #-}

import Data.Proxy (Proxy(..))
import Type.Reflection (SomeTypeRep(..), Typeable, someTypeRep, typeOf, withTypeable)

showFromSomeRep :: (forall a. Typeable a => TypeRep a -> String) -> SomeTypeRep -> String
showFromSomeRep f (SomeTypeRep rep) = withTypeable rep (f rep)

exampleTag :: Show a => a -> SomeTypeRep
exampleTag x = someTypeRep (Proxy `asTypeOf` Proxy)
  where
    _ = typeOf x
```
---
### Unsafe.Coerce (`base-4.22.1.0`)

Melewati *type checker* GHC untuk memaksa tipe (*Safe Haskell*: None). Sangat rawan *undefined behavior* dan korupsi memori.

__Fungsi & Tipe__  
- **`unsafeCoerce :: a -> b`**: penggunaan terbatas yang relatif aman hanya untuk *round-trip* ke `Any`, bukti kesetaraan tipe yang memang identik (`Refl` / `HRefl`), atau *cast* antar ADT yang kompatibel. Untuk *newtype*/phantom gunakan `Data.Coerce.coerce`; untuk *dictionary* gunakan `GHC.Magic.Dict.withDict`.
- **`unsafeCoerceUnlifted`**: `forall (a :: UnliftedType) (b :: UnliftedType). a -> b`.
- **`unsafeCoerceAddr`**: `forall (a :: TYPE 'AddrRep) (b :: TYPE 'AddrRep). a -> b`.
- **`UnsafeEquality` & `UnsafeRefl`**: tipe ajaib GHC untuk bukti kesetaraan internal setelah *type-checking*.
- **`unsafeCoerce#`**: pemaksaan lintas `RuntimeRep` (`TYPE r1` ke `TYPE r2`); sangat berbahaya bagi *garbage collector*.

*(Header navigasi Haddock, `Sumber#`, catatan panjang, serta artefak auto-translate seperti `Tidak aman. Paksa` dan `tidak amanPaksa` dibuang.)*

---
## Attribute
- Mencakup Control.Applicative, Control.Monad, Control.Concurrent.STM, Data.Maybe, Data.List, Data.Map, Data.ByteString, Data.Text, System.Environment, Foreign.Ptr, Type.Reflection, Debug.Trace, Distribution.Simple, GHC.Base / GHC.IO

---
## Example  
1. Ilustrasi menyimpan nilai lifted ke wadah heterogen Any lalu mengembalikannya ke tipe asal:
```
import GHC.Types (Any)
import Unsafe.Coerce (unsafeCoerce)

toAny :: a -> Any
toAny = unsafeCoerce

fromAny :: Any -> a
fromAny = unsafeCoerce

roundTripInt :: Int -> Int
roundTripInt = fromAny . toAny
```
2. Contoh pola klasik (lebih aman jika memakai Type.Reflection.eqTypeRep daripada menulis cast manual):
```
{-# LANGUAGE GADTs #-}
{-# LANGUAGE TypeOperators #-}

import Data.Type.Equality ((:~:)(Refl))
import Unsafe.Coerce (unsafeCoerce)

unsafeProof :: a :~: b
unsafeProof = unsafeCoerce Refl
```
3. Bukan unsafeCoerce—ini pengganti yang aman secara tipe untuk membungkus/membuka newtype:
```
{-# LANGUAGE GeneralizedNewtypeDeriving #-}

import Data.Coerce (coerce)

newtype UserId = UserId Int deriving (Show)

unwrapUserId :: UserId -> Int
unwrapUserId = coerce
```
4. Contoh batas kind UnliftedType (membutuhkan ekstensi GHC yang sesuai dan hanya untuk representasi yang memang identik):
```
{-# LANGUAGE MagicHash #-}
{-# LANGUAGE UnliftedFFITypes #-}

import GHC.Exts (MutableByteArray#, RealWorld)
import Unsafe.Coerce (unsafeCoerceUnlifted)

castMutableArray :: MutableByteArray# RealWorld -> MutableByteArray# RealWorld
castMutableArray = unsafeCoerceUnlifted
```
5. Ilustrasi pemaksaan antar tipe ber-kind TYPE 'AddrRep tanpa mengubah pointer (sangat berisiko pada lifetime memori):
```
{-# LANGUAGE DataKinds #-}
{-# LANGUAGE MagicHash #-}
{-# LANGUAGE PolyKinds #-}

import GHC.Exts (Addr#)
import Unsafe.Coerce (unsafeCoerceAddr)

aliasAddr :: Addr# -> Addr#
aliasAddr = unsafeCoerceAddr
```

---
## Security and Privacy  

Tidak ada

---
## Technical Summary
- Konkurensi GHC: forkIO membuat green thread daemon; forkOS/afinitas CPU bergantung pada RTS -threaded dan +RTS -N.
- Struktur data: [a] untuk traversal sekuensial; ByteString (ketat, Word8, pinned) untuk I/O biner; Map k v ($O(\log n)$) untuk kamus terurut; Text untuk teks Unicode.

---
## Spesifications  
- Kompleksitas Data.Map: Operasi tunggal $O(\log n)$; operasi himpunan $O(m \log(n/m + 1))$ dengan $m$ kurang dari atau sama dengan $n$.
- Tipe Foreign.Ptr: Ptr a, FunPtr a, IntPtr, WordPtr.

---
## Compability   

| Alat / Komponen | Cocok? | Keterangan singkat |
| :--- | :--- | :--- |
| `Applicative` & `Monad` | Ya | `Monad` mensyaratkan `Applicative` dan selaras dengan hukum `pure`/`return`. |
| `Data.List` vs `Data.ByteString`/`Data.Text` | Bersyarat | Cocok sesuai beban data; `ByteString`/`Text` lebih efisien untuk I/O besar. |
| `Foreign.Ptr` + GHC `-threaded` | Bersyarat | Memerlukan kehati-hatian pada *bound thread* dan masa pakai pointer. |

---
## Reference  
- Haskell.org. (n.d.). Documentation. https://www.haskell.org/documentation/  


