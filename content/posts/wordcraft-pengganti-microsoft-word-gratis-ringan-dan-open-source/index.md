---
title: 'WordCraft: Pengganti Microsoft Word yang Gratis, Ringan, dan Open-Source'
date: 2026-12-28T23:20:00+07:00
draft: false
description: "Kenalan sama WordCraft, word processor gratis dan open-source buatan Rust yang bisa buka file Word, bikin daftar isi, sampai mail merge tanpa bayar lisensi."
summary: "WordCraft adalah word processor gratis dan open-source yang tampilannya mirip Word, bisa buka dan simpan file .docx, dan jalan di Windows, macOS, Linux, sampai browser."
tags: ["wordcraft", "pengolah-kata", "software-gratis", "open-source"]
categories: ["Produktivitas"]
author: "BantuDokumen"
ShowToc: true
tocOpen: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
canonicalURL: ""
cover:
  image: "cover.jpg"
  alt: "Tampilan WordCraft mode gelap dengan topbar dan dokumen laporan"
  caption: "WordCraft dalam mode gelap, dengan dokumen laporan terbuka"
  relative: true
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
cta:
  hide: false
  title: ""
  description: ""
  buttonText: ""
  url: "https://bantudokumen.com/?utm_source=bantudokumen-blog"
---

Buat lu yang sering bikin makalah, laporan, atau skripsi, pasti terbiasa sama Microsoft Word. Tapi lisensinya nggak murah, dan nggak semua orang bisa atau mau bayar. Sebagai pengguna Linux, lisensi bukan masalah bagi admin (karena bisa ngebajak wkwkwkwk), yang jadi masalah Microsoft Word tidak tersedia di Linux.

Ada sih alternatif kaya LibreOffice dan kawan-kawannya, tapi secara tampilan itu beda banget dibanding Word. Kabar baiknya, sekarang ada alternatif yang gratis, tampilannya familiar, dan kodenya terbuka: **WordCraft**.

WordCraft adalah word processor _open-source_ yang dikembangkan tim ArtCraft, ditulis penuh pakai bahasa Rust. Proyeknya clean-room, artinya dibangun dari spesifikasi publik tanpa nyolong kode Microsoft. Lisensinya MIT atau Apache-2.0, jadi bebas dipakai buat apa aja, termasuk pekerjaan.

## Tampilannya Mirip Word, Jadi Nggak Perlu Belajar Ulang

Hal pertama yang lu perhatiin pas buka WordCraft: _topbar_-nya. Ada tab File, Home, Insert, Draw, Design, Layout, References, Mailings, Review, dan seterusnya. Strukturnya sama seperti Word, jadi lu bisa adaptasi dengan mudah.

![Tampilan utama WordCraft dengan topbar dan dokumen laporan](tampilan-utama.webp "Topbar Home di WordCraft, mirip dengan yang ada di Word")

Shortcut-nya juga nggak berubah. Ctrl+B untuk bold, Enter nerusin list, Tab mundur level list, F4 ngulang aksi terakhir, F7 cek ejaan. Styles gallery-nya live preview, jadi lu bisa lihat hasil style sebelum klik.

## Fitur yang Udah Jalan

Buat aplikasi yang masih relatif muda, daftar fiturnya nggak main-main:

- **Penulisan**: smart quotes, AutoCorrect, autoformat list, find and replace dengan regex, undo/redo.
- **Format**: font, ukuran, highlight, subscript/superscript, Format Painter, spacing paragraf, tab dengan leader titik.
- **Styles dan theme**: style set bawaan, bikin atau ubah style sendiri, theme dokumen.
- **Tabel**: insert dari grid, merge/split cell, header row yang berulang antar halaman, sort, bahkan formula di dalam sel.
- **Halaman**: margin, kolom, section break, header/footer ganjil-genap, nomor halaman, watermark, drop caps, hyphenation otomatis.
- **Gambar dan shape**: resize, crop, hapus latar belakang, text wrapping.
- **Review**: track changes, comment di margin, spelling and grammar, word count, compare documents.
- **Mail merge dari CSV** lengkap dengan merge fields dan preview.

![Tab References di WordCraft dengan tabel daftar isi dan sitasi](tab-review.webp "Tab Review: track changes, comments, compare, sampai protect dokumen")

## Daftar Isi dan Sitasi Otomatis

Buat lu yang lagi ngerjain skripsi, ini bagian paling menarik. Di tab **References** ada tombol **Table of Contents** yang bikin daftar isi otomatis dari heading dokumen lu, lengkap dengan titik-titik penghubung dan nomor halaman yang ke-update sendiri.

![Daftar isi otomatis terbentuk di WordCraft](insert-daftar-isi.webp "Daftar isi otomatis dari heading BAB dan sub-bab, lengkap dengan nomor halaman")

Ada juga footnote, endnote, sitasi dengan format **APA, MLA, Chicago, dan IEEE**, bibliography, caption, cross-reference, sampai index. Persis alur kerja naskah akademik di Word.

## Track Changes Buat Revisi Bareng

Naskah skripsi biasanya lewat banyak tangan: lu, dosen pembimbing, kadang teman. Fitur **Track Changes** di WordCraft merekam setiap perubahan dengan warna berbeda, jadi kelihatan jelas siapa nambah apa. Tinggal Accept atau Reject per perubahan, atau sekaligus.

![Track Changes merekam revisi dengan warna berbeda](track-changes.webp "Kalimat revisi direkam Track Changes dan tampil dengan warna berbeda")

## Mail Merge Tanpa Ribet

Tab **Mailings** bawa fitur mail merge dari file CSV. Cocok buat bikin surat undangan, sertifikat, atau label dalam jumlah banyak: sambungin data penerima, sisipin merge fields, preview, dan selesai.

![Tab Mailings dengan fitur Start Mail Merge](tab-mailings.webp "Fitur mail merge di tab Mailings, mulai dari Start Mail Merge sampai Finish and Merge")

## Bisa Buka dan Simpan File Word

Ini poin pentingnya: WordCraft membaca dan menulis file `.docx`, jadi dokumen Word lu nggak perlu dikonversi. Beda sama LibreOffice yang format file-nya `.odt` meskipun `.docx` juga bisa jalan sih tapi hasil _render_-nya agak beda sama di Word.

Tab **Design** bawa theme dan style set, jadi lu bisa ubah tampilan seluruh dokumen dalam sekali klik. Ada juga watermark, page color, dan page borders.

![Tab Design dengan theme dan style set](tab-design.webp "Tab Design: theme, style set, watermark, page color, dan page borders")

## Ringan dan Bisa Dipakai di Banyak Perangkat

WordCraft ditulis pure Rust tanpa Electron, jadi nggak memakan ratusan MB RAM kayak kebanyakan aplikasi berbasis web. Layout paragrafnya di-cache, dokumen 188 halaman bisa di-layout ulang sekitar 1 milidetik pas lu ngetik.

### Native di Linux

Di desktop, WordCraft tersedia native untuk Windows, macOS, Linux, dan FreeBSD. Di Linux, ini bukan sekadar aplikasi yang dibungkus Electron. lu bisa memilih AppImage, Flatpak, paket `.deb` atau `.rpm`, serta tarball, dengan build untuk arsitektur yang tersedia.

### Jalan lewat Browser

WordCraft juga menyediakan build web berbasis WebAssembly. Versi ini bisa di-host sendiri dan dijalankan lewat browser tanpa install aplikasi desktop. Dokumen tetap lu kelola sendiri, bukan otomatis disimpan ke cloud seperti layanan pengolah kata berbasis akun.

### WordCraft dan Asisten AI di BantuDokumen

[BantuDokumen](https://bantudokumen.com/?utm_source=bantudokumen-blog) memakai WordCraft sebagai editor online. Jadi, lu bisa minta asisten AI bantu merapikan tata letak dokumen, misalnya menyesuaikan margin, font, dan spasi dengan pedoman kampus.

![Tombol Buka WordCraft di workspace BantuDokumen, di samping panel asisten naskah dan pratinjau dokumen](buka-wordcraft.webp "Buka WordCraft dari workspace BantuDokumen")

Setelah AI selesai, klik **Buka WordCraft** di workspace buat memeriksa dan mengedit dokumen secara manual lewat browser. Mau memperbaiki kalimat atau menyempurnakan bagian yang masih kurang? Lu bisa langsung mengerjakannya sendiri. AI bantu urusan tata letak, sementara isi dan keputusan akhir tetap di tangan lu. Cek lagi hasilnya sebelum diunduh atau dikumpulkan.

### Android Masih Eksperimental

Android belum tercantum sebagai platform rilis resmi di situs ArtCraft. Ada [pull request untuk Android app shell](https://github.com/storytold/wordcraft/pull/4135) yang saat artikel ini ditulis masih terbuka, serta port komunitas di repository terpisah, [wordcraft-android](https://github.com/bearcraft-studios/wordcraft-android), yang memakai UI Kotlin di atas engine Rust. Jadi, Android sebaiknya dianggap sebagai proyek eksperimen, bukan aplikasi produksi yang sudah dijamin stabil.

![Menu File WordCraft dengan template dan dokumen terbaru](menu-file.webp "Menu File: dokumen baru dari template, dokumen terbaru, sampai Export")

Oh iya, ada dark mode juga buat yang suka ngerjain tugas malem-malem.

## Pengalaman Saya Memakai WordCraft di Linux

Saya pakai WordCraft sebagai alternatif Microsoft Word di Linux. Microsoft Word tidak tersedia sebagai aplikasi native untuk Linux, dan aplikasi pengolah kata lain yang saya coba punya menu serta shortcut yang kurang familiar.

Di WordCraft, topbar, tab, dan shortcut-nya terasa dekat dengan workflow Word, jadi saya bisa langsung membuka file `.docx` dan melanjutkan dokumen tanpa banyak penyesuaian.

## Gratis dan Privat

Semua fitur, termasuk spelling dan grammar check, jalan offline. Dokumen lu nggak dikirim ke mana-mana. Nggak ada langganan, nggak ada akun, nggak ada iklan.

## Cara Download dan Install

Semua installer ada di halaman [releases GitHub WordCraft](https://github.com/storytold/wordcraft/releases/latest):

- **Windows**: file `.msi` (installer) atau zip portable, tersedia untuk x64, arm64, dan x86 32-bit.
- **macOS**: file `.dmg` yang sudah signed dan notarized, ada versi Apple Silicon, Intel, dan universal.
- **Linux**: paling lengkap, ada AppImage, Flatpak, `.deb` (Debian/Ubuntu), `.rpm` (Fedora/openSUSE), tarball, dan paket AUR untuk Arch Linux (`wordcraft-bin`).
- **Browser**: versi WebAssembly bisa dipakai langsung tanpa install apa-apa.

Kalo mau build dari source, clone repo-nya dan jalankan `cargo run --release -p wordcraft`.

## Kapan WordCraft Cocok Buat lu?

WordCraft pas buat lu yang mau ngolah dokumen tanpa biaya lisensi, nggak mau bergantung koneksi internet, dan senang software open-source. Untuk dokumen akademik standar (makalah, laporan, skripsi dengan heading, daftar isi, sitasi), fiturnya udah cukup.

Tetap ada catatan: aplikasi ini masih berkembang, jadi ada saja fitur Word yang belum 100% setara.

Dan kalo lu butuh bantuan merapikan format naskah sesuai pedoman kampus, mulai dari margin, font, spasi, sampai penomoran halaman, lu juga bisa coba [BantuDokumen](https://bantudokumen.com/?utm_source=bantudokumen-blog). Kombinasi keduanya oke: WordCraft buat nulis dan ngedit, BantuDokumen buat memastikan formatnya sesuai standar kampus sebelum dicetak.

## Penutup

WordCraft membuktikan kalau pengganti Word yang gratis dan open-source itu bisa terasa familiar dan cepat. Nggak perlu migrasi paksa, cukup install, buka file `.docx` lu, dan lanjut kerja. Buat mahasiswa dan siapa pun yang sering main dokumen, ini layak banget dicoba.
