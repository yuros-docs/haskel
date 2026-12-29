---
date: 2026-12-26T22:20:00+07:00
title: "Write Yourself a Scheme in 48 Hours"
group: "Tutorial"
sorts: 3
terms: "haskell"
owner: Egiandra Putra Setiawan
description: "Learn Haskell by building your own Scheme interpreter."
---

## General

Write Yourself a Scheme in 48 Hours adalah tutorial berbasis proyek yang awalnya ditulis oleh Jonathan Tang lalu diimpor ke Wikibooks dan berstatus *featured book*. Alih-alih mengajar dengan gaya buku referensi yang berurutan per fitur bahasa, materi ini mengajak pembaca langsung membangun interpreter untuk bahasa Scheme dari nol. Di halaman utamanya ada catatan bahwa buku ini berjalan dengan tempo sangat cepat (*very brisk pace*), sehingga sesekali bisa terasa membingungkan. Karena alasan itu, materi ini lebih pas untuk pembaca yang sudah kenal dasar Haskell, sementara Haskell Wikibook disarankan sebagai bacaan pendamping yang lebih santai.

Daftar babnya mengikuti tahap pembuatan interpreter secara runtut. Bagian awal mencakup *Overview*, *First Steps: Compiling and running*, *Parsing*, *Evaluation, Part 1*, *Error Checking and Exceptions*, dan *Evaluation, Part 2*. Setelah bagian inti tersebut selesai, pembaca melanjutkan ke *Building a REPL: Basic I/O*, *Adding Variables and Assignment: Mutable State in Haskell*, *Defining Scheme Functions: Closures and Environments*, *Creating IO Primitives: File I/O*, serta *Towards a Standard Library: Fold and Unfold*. Di akhir buku tersedia *Conclusion & Further Resources* dan *Answers to Exercises*.

Ada tiga konsep penting yang langsung dipraktikkan sepanjang proyek. Pertama, *parsing*, yaitu membaca masukan teks Scheme lalu mengubahnya menjadi struktur data Haskell agar bisa diproses lebih lanjut (di proyek ini dibantu paket Parsec). Kedua, *evaluasi serta penanganan error*, yang menghitung ekspresi hasil *parsing* sekaligus mengelola kesalahan secara terkontrol supaya program tidak langsung berhenti ketika input salah. Ketiga, *mutable state*, *closures*, dan *environments*, yang dipakai untuk menyimpan variabel, mendukung perubahan nilai di dalam interpreter, serta menjalankan fungsi Scheme dengan ruang lingkup datanya sendiri.

Untuk mempelajarinya, pembaca sebaiknya mengikuti babnya secara berurutan sambil benar-benar mengompilasi dan mencoba kode di perangkat sendiri. Paket `parsec` perlu disiapkan lebih dulu agar bagian *parsing* bisa berjalan, dan bagian REPL memudahkan pengujian perintah Scheme secara interaktif. Latihan di tiap bagian bisa dicocokkan dengan bab *Answers to Exercises* di akhir buku. Jika ada konsep Haskell yang terasa melompat terlalu cepat, buka saja Haskell Wikibook sebagai referensi tambahan seperti yang disarankan di halaman depannya.

## Attribute

- **Penulis awal**: Jonathan Tang
- **Jenis**: Tutorial berbasis proyek
- **Level**: Pemula menuju menengah (alur materinya cepat)
- **Format**: Online (Wikibooks), tersedia versi PDF
- **Bahasa**: Inggris
- **Lisensi**: CC BY-SA 4.0 (di halaman Wikibooks)
- **Pustaka tambahan**: Parsec (untuk parsing)

## Example

Lima contoh kode Haskell yang sesuai dengan proyek interpreter di tutorial ini.

### code snipet 1: Parsing dengan Parsec

Membuat parser sederhana untuk mengenali satu karakter simbol.

```haskell
import Text.ParserCombinators.Parsec

symbol :: Parser Char
symbol = oneOf "!#$%&|*+-/:<=>?@^_~"

readExpr :: String -> String
readExpr input = case parse symbol "lisp" input of
  Left err -> "Tidak cocok: " ++ show err
  Right _  -> "Cocok!"

main :: IO ()
main = putStrLn (readExpr "$")   -- Cocok!
```

### code snipet 2: Tipe data nilai Lisp

Mewakili beberapa jenis nilai Scheme dalam satu tipe data.

```haskell
data LispVal
  = Atom String
  | Number Integer
  | String String
  | Bool Bool
  deriving Show

main :: IO ()
main = do
  print (Number 42)
  print (Atom "tambah")
```

### code snipet 3: Evaluator ekspresi

Menghitung hasil pohon ekspresi secara rekursif.

```haskell
data Expr = Num Integer | Add Expr Expr | Mul Expr Expr

eval :: Expr -> Integer
eval (Num n)   = n
eval (Add a b) = eval a + eval b
eval (Mul a b) = eval a * eval b

main :: IO ()
main = print (eval (Add (Num 2) (Mul (Num 3) (Num 4))))   -- 14
```

### code snipet 4: Penanganan error dengan Either

Mengembalikan pesan error dengan `Either`, jadi program tidak langsung crash.

```haskell
bagi :: Integer -> Integer -> Either String Integer
bagi _ 0 = Left "Pembagi tidak boleh nol"
bagi a b = Right (a `div` b)

main :: IO ()
main = do
  print (bagi 10 2)   -- Right 5
  print (bagi 1 0)    -- Left "Pembagi tidak boleh nol"
```

### code snipet 5: Argumen baris perintah

Membaca jumlah argumen yang diberikan saat program dijalankan.

```haskell
import System.Environment (getArgs)

main :: IO ()
main = do
  args <- getArgs
  putStrLn ("Jumlah argumen: " ++ show (length args))
```

## Security and Privacy

Kalau membuat interpreter yang menerima input kode dari luar, jangan langsung percaya pada masukannya. Tangani error parsing dengan `Either`, hindari eksekusi teks mentah sembarangan, dan batasi akses ke file maupun jaringan.

## Technical Summary

- Alurnya mencakup parsing, evaluasi, error handling, REPL, variabel dan state, closure, I/O file, sampai fold dan unfold.
- Mengenalkan monad lewat kasus langsung (parser dan penanganan error).
- Target akhirnya berupa interpreter Scheme sederhana yang bisa dicoba sendiri.

## Spesifications
- Kompiler: GHC
- Pustaka: parsec (pasang lewat Cabal atau Stack)

## Compability

| Aspek | Keterangan |
| --- | --- |
| GHC | 9.x atau lebih baru |
| Sistem operasi | Windows, macOS, Linux |
| Cara pasang | GHCup (menyediakan GHC, Cabal, Stack) |
| Parsec | Dipasang lewat Cabal/Stack atau mengikuti paket yang tersedia bersama GHC |

## Reference

Daftar referensi memakai gaya sitasi APA.

- Tang, J. (n.d.). *Write yourself a Scheme in 48 hours*. Wikibooks. https://en.wikibooks.org/wiki/Write_Yourself_a_Scheme_in_48_Hours

