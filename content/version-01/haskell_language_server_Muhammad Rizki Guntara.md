---
date: 2026-12-29 12:25:42 +0700
title: Haskell Language Server
group: Manuals & Tools
sorts: 7
terms: haskell
owner: Muhammad Rizki Guntara
description: Server berbasis Language Server Protocol (LSP) untuk menghadirkan fitur IDE modern seperti autocomplete, diagnostic error, dan hover tipe pada editor Haskell.
---

## General

*Haskell Language Server* (HLS) adalah implementasi resmi *Language Server Protocol* (LSP) untuk ekosistem Haskell. Tujuannya sederhana: membuat editor teks ringan seperti VS Code, Neovim, atau Emacs memiliki fitur setara IDE lengkap tanpa harus bergantung pada satu aplikasi editor tertentu.

Saat dibuka di dalam proyek Haskell, HLS otomatis membaca konfigurasi dari Cabal atau Stack (atau file `hie.yaml` jika strukturnya kustom), lalu menjalankan pemeriksaan tipe di latar belakang. Fitur yang langsung terasa manfaatnya meliputi informasi tipe saat kursor diarahkan ke suatu fungsi (*hover*), pelengkapan otomatis (*autocomplete*), garis bawah merah untuk pesan error dan peringatan secara *real-time*, *go to definition*, saran pemformatan kode (lewat Ormolu atau Fourmolu), hingga perbaikan cepat (*code actions*) dari HLint.

Hal terpenting yang perlu diperhatikan saat memakai HLS adalah kesesuaian versi antara HLS dan GHC yang aktif di proyekmu. Karena HLS berkomunikasi langsung dengan API internal GHC, setiap versi HLS hanya mendukung daftar versi GHC tertentu. Menggunakan GHCup adalah cara paling aman untuk memasang pasangan versi GHC dan HLS yang sudah dijamin cocok.

## Attribute

- **Pengelola**: Tim Haskell Language Server / Haskell Foundation
- **Jenis**: Alat pengembangan (*language server* berbasis LSP)
- **Level**: Semua level (sangat membantu pemula maupun pengembang berpengalaman)
- **Format**: Aplikasi biner dan dokumentasi online
- **Bahasa**: Inggris

## Example

Lima contoh konfigurasi dan cuplikan kode yang berkaitan dengan pemanfaatan HLS.

### code snippet 1: Memasang HLS melalui GHCup

Perintah terminal untuk memasang dan menyetel HLS versi rekomendasi.

```bash
ghcup install hls
ghcup set hls recommended
```

### code snippet 2: Mengecek dukungan versi HLS dari terminal

Menjalankan pemeriksaan konfigurasi proyek untuk memastikan HLS mengenali proyek.

```bash
haskell-language-server-wrapper --probe-tools
```

### code snippet 3: Contoh file hie.yaml untuk Cabal

Memberi petunjuk eksplisit kepada HLS agar memuat komponen proyek menggunakan Cabal.

```yaml
cradle:
  cabal:
    - path: "./app"
      component: "exe:aplikasi-pertama"
```

### code snippet 4: Memanfaatkan typed hole di editor

Menaruh tanda `_` pada kode supaya HLS menampilkan daftar saran ekspresi bertipe cocok.

```haskell
gandakan :: Int -> Int
gandakan x = x * _
```

### code snippet 5: Mengaktifkan peringatan HLint di kode

Contoh pola kode yang biasanya disarankan *code action* HLS agar lebih ringkas (`sum` alih-alih `foldr (+) 0`).

```haskell
jumlahRingkas :: [Int] -> Int
jumlahRingkas = sum
```

## Security and Privacy

HLS berjalan sepenuhnya secara lokal di komputermu dan tidak mengirim kode sumber ke server eksternal. Pastikan memasang biner HLS langsung dari GHCup atau rilis resmi repositori GitHub-nya.

## Technical Summary

- Menghadirkan fitur IDE (hover tipe, *autocomplete*, diagnostik error, *code actions*) ke berbagai editor berbasis LSP.
- Terintegrasi dengan Cabal, Stack, HLint, serta *formatter* seperti Ormolu/Fourmolu.
- Membutuhkan kesesuaian versi dengan GHC yang digunakan pada proyek.

## Specifications

- Protokol: Language Server Protocol (LSP)
- Konfigurasi opsional: `hie.yaml`

## Compatibility

| Aspek | Keterangan |
| --- | --- |
| Editor | VS Code, Neovim, Emacs, Helix, Sublime Text (dengan klien LSP) |
| Build tool | Cabal, Stack |
| Sistem operasi | Windows, macOS, Linux |

## Reference

- https://www.haskell.org/documentation/