---
date: 2026-12-28T09:00:00+07:00
title: haskel-the-crfat-of-functional-programming.md
group: 3D
sorts: 60
terms: "programing"
owner: Ni Wayan Nayaka Sanjiwani
description: Description of the Haskell programming language, Haskell Hierarchical Libraries
---
# Haskell: The Craft of Functional Programming (Edisi Keempat, 2026)

Penjelasan ulang prakata buku karya **Simon Thompson**.

## Apa yang istimewa dari edisi ini?

Edisi keempat memperbarui edisi ketiga (2011) sesuai perkembangan Haskell dan ekosistemnya.

- Buku kini **gratis dibaca daring** dengan lisensi Creative Commons (CC BY-NC-SA 4.0), juga tersedia sebagai PDF dan EPUB.
- Ada bagian baru tentang **pembuktian program dengan bantuan mesin** menggunakan Lean.
- Umpan balik untuk jawaban latihan diberikan oleh layanan berbasis LLM.
- Proses revisinya dibantu Claude Code (Claude Sonnet 5) dari Anthropic.

Buku ini sebelumnya diterbitkan oleh Pearson Education, dan didukung kuliah video di YouTube.

## Mengapa belajar pemrograman fungsional?

Teknologi komputer berubah sangat cepat, tetapi dasar-dasarnya relatif tetap. Menurut penulis, mempelajari Haskell bermanfaat karena:

1. **Dipakai di dunia nyata.** Contohnya window manager Xmonad, bahasa Cryptol, divisi perdagangan bank Standard Chartered, backend perusahaan fintech Mercury, serta blockchain Cardano.
2. **Cocok untuk membuat DSL** (*Domain Specific Language*), yaitu bahasa khusus untuk bidang tertentu seperti desain perangkat keras atau pemodelan keuangan.
3. **Memperjelas konsep pemrograman modern.** Generics di Java, misalnya, meniru polimorfisme Haskell.
4. **Mengubah cara berpikir**, sehingga Anda menjadi programmer Java, C#, atau C++ yang lebih baik.
5. **Berguna untuk karier**, karena ada bahasa fungsional lain seperti F#, Erlang, dan Elixir.

## Apa itu pemrograman fungsional?

Inti pemrograman fungsional adalah **fungsi**: hasilnya bergantung pada nilai masukannya. Contoh:

```haskell
addDouble x y = 2*(x+y)
```

Fungsi ini menjumlahkan dua bilangan lalu menggandakannya. Cara menghitungnya seperti aljabar biasa:

```
3 + addDouble 4 5
~> 3 + 2*(4+5)
~> 3 + 2*9
~> 3 + 18
~> 21
```

Sifat program juga bisa diperiksa. Karena `x+y` sama dengan `y+x`, maka `addDouble x y` sama dengan `addDouble y x`. Sifat seperti ini bisa **diuji dengan data acak** atau **dibuktikan secara formal**.

Contoh lain adalah fungsi `map`, yang mengubah setiap elemen dalam sebuah daftar, misalnya menggandakan semua angka.

## Haskell dan GHCi

- Haskell lahir pada akhir 1980-an sebagai standar bahasa fungsional yang *lazy* (menghitung hanya saat diperlukan).
- Buku ini memakai standar **Haskell 2010** dan interpreter **GHCi**.
- **Haskell Foundation** (berdiri 2020) kini mendukung banyak infrastruktur ekosistemnya.

## Untuk siapa buku ini?

- Mahasiswa, baik pemula maupun yang baru pertama kali belajar pemrograman fungsional.
- Programmer atau *software engineer* yang belajar mandiri.

Anda cukup memahami dasar penggunaan perintah dan file.

## Ciri khas buku

- Memakai fungsi pustaka bawaan sebelum membahas cara membuatnya.
- Memperkenalkan **QuickCheck** (pengujian berbasis sifat) sejak awal.
- Membahas pembuktian program secara mendalam.
- Menekankan **tipe** sebagai dokumentasi terpenting.
- Memperkenalkan modul dan notasi `do` untuk I/O sejak dini.
- Memakai studi kasus bertahap.

## Garis besar isi

| Topik | Isi utama |
|---|---|
| Dasar | Fungsi, tipe, evaluasi, GHCi, GHCup |
| Menulis program | Tipe dasar, rekursi, definisi lokal, enumerasi |
| Data dan list | Tuple, list, tipe aljabar, polimorfisme |
| I/O dan pembuktian | Notasi `do`, penalaran induktif |
| Fungsi tingkat tinggi | Fungsi sebagai argumen, lambda, aplikasi parsial |
| Sistem tipe | *Type class*, *overloading*, pemeriksaan tipe |
| Struktur lanjutan | Tipe aljabar, tipe data abstrak |
| Topik lanjutan | *Lazy evaluation*, monad, DSL, kinerja waktu dan memori |
| Penutup | Lampiran dan pembuktian dengan Lean |

## Studi kasus

- **Pictures:** pemodelan gambar dengan list dan contoh DSL.
- **Rock-Paper-Scissors:** enumerasi, strategi sebagai fungsi, dan I/O.
- **Kalkulator:** parsing ekspresi dan program interaktif.
- **Basis data perpustakaan** dan **tagihan supermarket:** pengolahan list.
- **Pengolahan teks:** rekursi pada list.
- **Ekspresi reguler:** fungsi sebagai data dan DSL.
- **Kode Huffman:** program multi-modul untuk pengodean data.
- **Lainnya:** simulasi, relasi, dan graf.

## Perubahan antar edisi

### Edisi ke-3 ke ke-4

Inti materi dan studi kasus pada dasarnya sama. Perubahannya:

- **GHCup** menjadi installer yang direkomendasikan, dengan VS Code dan Haskell Language Server sebagai editor.
- Kode bisa dicoba tanpa instalasi lewat GitHub Codespaces atau Gitpod.
- Kode disesuaikan dengan GHC terbaru.
- Panduan mencari pustaka dan bantuan diperbarui.
- Tautan mati dihapus, serta beberapa program dan gambar diperbarui.
- Ditambahkan pendamping pembuktian dalam Lean.

### Edisi ke-2 ke ke-3

- QuickCheck dipakai di seluruh buku.
- Contoh baru ditambahkan dan urutan materi diubah.
- Ada bab khusus DSL.
- Beralih dari Hugs ke GHCi.

### Edisi ke-1 ke ke-2

- *List comprehension* dan fungsi pustaka diajarkan sebelum rekursi.
- Studi kasus Pictures diperkenalkan.
- Notasi `do` digunakan untuk I/O.
- Penjelasan tipe diperdalam.

## Cara membaca

Buku dirancang untuk dibaca **berurutan dari awal sampai akhir**. Untuk kursus yang lebih singkat, topik **pembuktian program** dan **kinerja program** dapat dilewati.

## Ucapan terima kasih

Penulis berterima kasih kepada rekan, mahasiswa (termasuk di Universitas Eötvös Loránd, Budapest), komunitas Haskell, dan keluarganya, yang kepada merekalah buku ini dipersembahkan.

- reference: https://simonjohnthompson.github.io/haskellcraft/
