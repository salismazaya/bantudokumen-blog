---
title: 'Cara Bikin Nomor Halaman di Word Mulai dari Halaman Kedua'
date: 2026-12-25T22:30:00+07:00
draft: true
description: "Nomor halaman di Word sering ikut kena cover atau loncat dari romawi ke arab. Ini cara atur section break manual dan jalur cepat lewat BantuDokumen."
summary: "Cover ikut bernomor 1 dan halaman romawi campur angka arab? Ini cara misahin section di Word biar nomor halaman mulai dari halaman kedua, plus jalur cepat di BantuDokumen."
tags: ["word", "nomor-halaman", "docx", "panduan", "bantudokumen"]
categories: ["Panduan"]
author: "BantuDokumen"
ShowToc: true
tocOpen: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
canonicalURL: ""
cover:
  image: "cover.jpg"
  alt: "Ilustrasi halaman dokumen dengan nomor halaman romawi dan angka arab di Microsoft Word"
  caption: "Nomor halaman bisa dipisah per bagian: cover tanpa nomor, pengantar pakai romawi, isi pakai angka arab."
  relative: true
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
cta:
  hide: false
  title: "Nomor Halaman Berantakan? Rapikan di BantuDokumen"
  description: "Unggah file Word, minta asisten merapikan halaman pembuka dan penomoran, lalu unduh PDF atau DOCX."
  buttonText: "Buka BantuDokumen.com"
  url: "https://bantudokumen.com/"
---

Buka file Word, halaman judul ikut kena angka 1, halaman pengantar malah lanjut 2 dan 3, padahal seharusnya pakai i dan ii. Atau lebih parah, kamu hapus satu nomor, eh semua halaman lain nomornya ikut hilang. Kalau sudah begitu, ngeditnya jadi maju-mundur terus.

Masalahnya bukan di nomor itu sendiri, tapi di pengaturan section. Di artikel ini kamu bakal lihat tiga pola penomoran yang paling sering dipakai di makalah dan skripsi, cara ngaturnya manual di Word, lalu jalur cepat pakai asisten AI di [BantuDokumen](https://bantudokumen.com/) kalau kamu males utak-atik menu satu per satu.

## Tiga Pola Penomoran yang Paling Sering Dipakai

Sebelum mulai klik-klik, tentuin dulu pola yang diminta pedoman kampus. Umumnya cuma beda di bagian mana yang dihitung.

- Halaman judul, lembar pengesahan, dan kata pengantar: tanpa nomor halaman, atau nomor romawi kecil (i, ii, iii).
- Daftar isi, daftar tabel, daftar gambar: lanjut nomor romawi kecil.
- Bab isi mulai BAB I PENDAHULUAN: nomor angka arab (1, 2, 3) dan dihitung mulai dari 1 lagi.

Kalau kampus kamu mintanya halaman judul tetap dihitung tapi nomornya nggak ditampilkan, itu juga bisa. Kuncinya tetap sama: tiap kelompok halaman dipisah jadi section sendiri.

## Kenapa Nomor Halaman di Word Bisa Kacau

Beberapa kebiasaan ini yang biasanya bikin nomor halaman jadi aneh:

- Nambah halaman baru pakai enter berkali-kali, bukan page break. Halaman jadi tetap satu section, jadi semua nomor nyambung.
- Copy-paste isi makalah dari file teman. Section break dan pengaturan footer-nya ikut kebawa tanpa kelihatan.
- Ngetik nomor halaman manual di bawah teks, bukan pakai Insert Page Number. Begitu isi nambah satu halaman, nomornya berantakan semua.
- Header atau footer masih tersambung ke section sebelumnya karena Link to Previous belum dimatikan.

## Cara Manual: Pisahkan Tiap Bagian dengan Section Break

Cara ini nggak instan, tapi kamu jadi paham kenapa nomornya berubah. Simpan salinan file dulu sebelum mulai.

### 1. Bikin Section Baru di Awal Bab

Taruh kursor di awal halaman yang mau jadi pembatas, misalnya awal halaman kata pengantar atau awal BAB I. Lalu buka tab **Layout**, klik **Breaks**, pilih **Next Page**. Halaman itu sekarang pindah ke section baru, dan kamu bisa atur footer-nya sendiri.

Biar kebayang hasilnya, ini contoh file makalah yang sama sekali belum dipisah section-nya: font-nya campur aduk, warna teks nggak konsisten, dan nomor halaman nggak ngerti mulainya dari mana.

![Contoh DOCX makalah yang berantakan: font dan warna teks campur, layout belum sesuai pedoman](contoh-docx-berantakan.webp)

Setelah section-nya dipisah dan footer-nya diatur per bagian, hasilnya bisa kayak gini. Halaman judul bersih tanpa nomor:

![Halaman judul makalah tanpa nomor halaman setelah section dipisah](docx-halaman-judul-tanpa-nomor.webp)

Halaman kata pengantar pakai nomor romawi kecil yang mulai dari i:

![Halaman kata pengantar dengan nomor halaman romawi i di bagian bawah](docx-pengantar-romawi.webp)

Terus halaman BAB I mulai dihitung ulang pakai angka arab dari 1:

![Halaman BAB I dengan nomor halaman angka arab 1 di bagian bawah](docx-bab-satu-angka-arab.webp)

### 2. Matikan Hubungan Footer dengan Section Sebelumnya

Klik dua kali area footer di section baru. Di tab **Header & Footer**, matikan tombol **Link to Previous** biar perubahan nomor di sini nggak nurun ke section lain. Setiap section diatur sendiri-sendiri.

### 3. Pilih Format Nomor dan Angka Mulainya

Masih di area footer, buka **Insert**, pilih **Page Number**, lalu **Format Page Numbers**. Di situ ada dua pilihan penting:

```text
Number format   : 1, 2, 3   atau  i, ii, iii
Start at        : 1
```

Buat bagian pengantar, pilih format romawi kecil dan Start at i. Buat section BAB I, ganti formatnya ke angka arab dengan Start at 1. Jangan lupa ulangi langkah 2 di section yang baru.

### 4. Sembunyikan Nomor di Halaman Judul

Kalau cuma halaman pertama yang mau bersih, kamu nggak perlu bikin section tambahan. Di tab **Header & Footer**, centang **Different First Page** pada section pertama. Nomor halaman jadi nggak muncul di halaman judul, sementara halaman setelahnya tetap dapat nomor.

### 5. Cek Ukuran dan Posisi Nomor

Pedoman kampus biasanya ngatur nomor halaman ada di kanan atas, kanan bawah, atau tengah bawah, dengan jarak tertentu dari tepi kertas. Atur lewat **Page Number**, pilih posisi yang diminta, lalu sesuaikan jarak footer di **Layout**, **Margins**, **Custom Margins**. Jangan lupa cek halaman terakhir, nomornya harus muncul juga.

## Jalur Cepat Pakai BantuDokumen

Kalau cuma butuh hasil rapi tanpa mau ngurus section break satu per satu, kamu bisa minta asisten di BantuDokumen yang beresin. Alurnya singkat:

1. Masuk ke [BantuDokumen.com](https://bantudokumen.com/), lalu buka **Dokumen Saya** dan klik **Dokumen baru**.
2. Pilih **Perbaiki Dokumen**, unggah file `.docx` yang mau dirapikan.
3. Kalau punya pedoman kampus, unggah juga lewat ikon klip kertas di kolom pesan.
4. Tulis instruksi, misalnya "rapikan halaman pembuka dan penomoran, cover tanpa nomor, pengantar pakai romawi, bab isi pakai angka arab mulai 1".
5. Tunggu prosesnya selesai, cek pratinjau PDF-nya, lalu unduh PDF atau DOCX.

Biar nggak bingung nyari tombolnya, ini tampilan awal BantuDokumen. Buka [bantudokumen.com](https://bantudokumen.com/), lalu masuk ke akunmu lewat tombol **Masuk** di kanan atas.

![Halaman utama BantuDokumen dengan tombol Masuk di kanan atas](website-bantudokumen.webp)

Halaman masuknya punya tab **Masuk** dan **Buat akun**. Kalau belum punya akun, pilih **Buat akun** dulu; kalau sudah, tinggal isi Nama Pengguna dan Kata Sandi.

![Halaman masuk BantuDokumen dengan tab Masuk dan Buat akun](halaman-masuk-bantudokumen.webp)

Di workspace ada juga contoh instruksi **Rapikan halaman pembuka & penomoran** yang langsung ngurus pemisahan cover, halaman romawi, dan angka arab. Buat yang belum pernah pakai fitur ini, langkah lengkapnya ada di artikel [Cara Memperbaiki DOCX yang Berantakan](/posts/cara-memperbaiki-docx-berantakan/). Kalau kamu mulai dari file kosong dan mau alur dari awal, baca [Cara Buat Makalah dengan Cepat](/posts/cara-buat-makalah-dengan-cepat/).

## Catatan Etika dan Batasan

BantuDokumen cuma bantu nyusun layout `.docx` biar sesuai pedoman: margin, font, spasi, dan nomor halaman. Cocok buat kamu yang pengin naskahnya portabel, tampilannya nggak berubah walau dibuka di komputer lain atau dicetak di printer berbeda. Soal kata-kata, isi, dan sitasi, tetap kamu yang harus siapkan dan ketik sendiri sesuai etika akademik. Ini alat perapih tampilan, bukan pengganti yang nulis makalah.

## Cek Sebelum Dikumpulkan

Sebelum kirim ke dosen atau upload ke portal kampus, cek cepat beberapa hal ini:

- Halaman judul benar-benar tanpa nomor.
- Nomor romawi dan angka arab nggak nyampur di satu bagian.
- BAB I mulai dari angka 1, bukan lanjutan dari daftar isi.
- Daftar isi ikut berubah setelah nomor halaman dibenerin. Kalau daftar isinya masih manual, update dulu.
- Nomor nggak dobel, misalnya ada nomor dari footer lama dan nomor baru sekaligus.

## Penutup

Nomor halaman yang berantakan biasanya cuma soal section yang belum dipisah. Kalau mau ngatur sendiri, pakai section break dan Link to Previous. Kalau mau lebih cepat, unggah file Word-nya ke [BantuDokumen](https://bantudokumen.com/), minta asisten merapikan halaman pembuka dan penomoran, lalu cek hasilnya di pratinjau sebelum diunduh.
