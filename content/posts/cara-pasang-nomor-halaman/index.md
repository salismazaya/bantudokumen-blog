---
title: 'Cara Pasang Nomor Halaman di Word dari Halaman Tertentu sampai Ekspor PDF'
date: 2026-12-28T04:50:00+07:00
draft: false
description: "Cara pasang nomor halaman di Word: pisah section break, atur angka romawi dan arab, sembunyikan nomor di judul, lalu ekspor jadi PDF."
summary: "Nomor halaman di Word berantakan karena semua masih satu section? Ini cara pisah section, atur angka romawi dan arab, sampai ekspor PDF rapi."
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
  alt: "Ilustrasi halaman Word dengan nomor halaman romawi i dan angka 1 di bagian bawah"
  caption: "Halaman pembuka pakai angka romawi, mulai BAB I kembali ke angka 1."
  relative: true
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
cta:
  hide: false
  title: "Penomoran Dokumen Masih Acak?"
  description: "Unggah pedoman kampus dan file Word kamu, biar BantuDokumen yang beresin margin, spasi, sampai nomor halamannya."
  buttonText: "Buka BantuDokumen.com"
  url: "https://bantudokumen.com/"
---

Nomor halaman itu kelihatan sepele, tapi sering jadi sumber drama waktu naskah mau dikumpulin. Halaman judul ikut keduluan angka 1, kata pengantar pakai angka arab padahal pedoman minta romawi, terus BAB I malah mulai dari angka 4 karena ikut hitungan halaman depan. Akhirnya kamu bolak-balik ngedit footer dan tetap aja ada yang meleset.

Masalahnya bukan di fitur Word, tapi karena seluruh naskah masih dianggap satu section yang sama. Begitu kamu pisah bagian-bagiannya pakai section break, nomor halaman bisa diatur sendiri-sendiri dan mulai ulang dari angka yang kamu mau.

## Kenapa Nomor Halaman di Word Sering Berantakan

Saat kamu baru klik **Insert** > **Page Number**, Word cuma menaruh nomor di footer dan menghitung halaman dari halaman pertama. Kalau nggak ada pengaturan lain, halaman judul ikut dapat angka 1, halaman berikutnya 2, dan seterusnya sampai habis. Hasilnya kira-kira seperti ini:

![Halaman judul makalah yang ikut kena nomor halaman 1 di bagian bawah](nomor-sebelum.webp "Halaman judul ikut ke-nomor karena semua masih satu section")

Biar penomoran bisa diatur per bagian, naskahmu perlu dipecah. Ada tiga bagian yang biasanya dipisah: halaman judul (tanpa nomor), halaman pembuka seperti kata pengantar dan daftar isi (romawi), lalu isi mulai BAB I (angka arab mulai 1).

Kalau naskahmu juga punya daftar isi otomatis, struktur heading yang rapi bakal ikut kebantu. Alurnya pernah kami bahas di artikel [Cara Bikin Daftar Isi Otomatis di Word](/posts/cara-bikin-daftar-isi-otomatis-word/). Tapi fokus kita sekarang di nomor halamannya dulu.

## 1. Pisahkan Bagian dengan Section Break

Langkah pertama, letakkan kursor di ujung halaman terakhir sebelum bagian baru. Misalnya di akhir halaman judul kalau mau mulai bagian kata pengantar.

1. Buka tab **Layout**.
2. Klik **Breaks**.
3. Pilih **Next Page**.

Word bakal menyisipkan section break dan memindahkan isi ke halaman baru. Ulangi langkah yang sama di akhir halaman pembuka, tepat sebelum BAB I. Setelah ini naskahmu punya tiga section terpisah: cover, halaman pembuka, dan isi.

### Kenapa Harus Section Break, Bukan Enter Biasa

Kalau kamu cuma menekan **Enter** sampai halaman baru, Word tetap menganggapnya satu section. Akibatnya nomor tetap nyambung dan format halaman nggak bisa dibedakan. Section break memberi Word izin untuk mereset penomoran dan memakai format huruf yang berbeda di tiap bagian.

## 2. Pasang Nomor dengan Angka Romawi di Halaman Pembuka

Sekarang masuk ke bagian kata pengantar atau daftar isi. Klik dua kali di area footer halaman itu supaya kursor masuk ke footer.

1. Matikan tombol **Link to Previous** di bagian **Header & Footer** (biasanya di tab **Header & Footer** saat footer aktif). Tujuannya biar footer bagian ini nggak ikut-ikutan footer cover.
2. Buka **Insert** > **Page Number** > **Bottom of Page**, lalu pilih posisi tengah (Plain Number 2).
3. Klik **Page Number** lagi, pilih **Format Page Numbers**.
4. Pada **Number format**, pilih **i, ii, iii**.
5. Pada **Start at**, isi **1**, lalu klik **OK**.

Sekarang halaman pembuka bakal memakai angka romawi kecil mulai dari i, seperti halaman berikut:

![Halaman Kata Pengantar dengan nomor halaman romawi kecil i di bagian bawah](nomor-kata-pengantar-romawi.webp "Kata Pengantar memakai angka romawi mulai dari i")

### Kalau Footer Pengaturanmu Belum Muncul

Pastikan kamu klik dua kali tepat di area bawah halaman sampai muncul tab konteks **Header & Footer**. Kalau tombol **Link to Previous** masih menyala, footer bagian ini sengaja masih nyambung ke section sebelahnya, jadi format yang kamu atur bisa kebawa ke bagian lain.

## 3. Bikin Halaman Judul Bersih Tanpa Nomor

Halaman judul sebaiknya nggak ada nomornya sama sekali. Karena cover sudah dipisah jadi section sendiri di langkah 1, kamu tinggal mengosongkan footernya.

1. Klik dua kali di footer halaman judul.
2. Kalau ada nomor halaman berteks, hapus saja.
3. Pastikan **Link to Previous** sudah dimatikan kalau cover berada setelah section lain.

Hasilnya halaman judul tampil bersih, tanpa angka di bawah, seperti contoh ini:

![Halaman judul makalah yang bersih tanpa nomor halaman](nomor-cover-tanpa-angka.webp "Halaman judul sudah nggak kena nomor setelah footernya dikosongkan")

## 4. Mulai BAB I dari Angka 1 Lagi

Bagian isi, misalnya BAB I Pendahuluan, kita atur ulang biar mulai dari angka 1.

1. Klik dua kali di footer halaman BAB I.
2. Matikan **Link to Previous** lagi, supaya bagian ini punya footer sendiri.
3. Buka **Insert** > **Page Number** > **Bottom of Page** > posisi tengah.
4. Masuk ke **Page Number** > **Format Page Numbers**.
5. Pilih **Number format** **1, 2, 3**.
6. Isi **Start at** dengan **1**, lalu klik **OK**.

Sekarang halaman BAB I mulai dari angka 1 walau halaman sebelumnya sudah memakai romawi:

![Halaman BAB I PENDAHULUAN dengan nomor halaman angka 1 di bagian bawah](nomor-bab-angka.webp "Sesudah section break, BAB I mulai dari angka 1")

### Kalau Nomor BAB I Masih Lanjut dari Halaman Sebelumnya

Biasanya ini karena **Start at** belum diisi, atau **Link to Previous** belum dimatikan sehingga format lama masih menempel. Cek lagi footer bagian isi, matikan link-nya, lalu atur ulang format dan start at.

## 5. Sesuaikan Posisi dan Format Nomor dengan Pedoman

Tiap kampus punya aturan sendiri. Beberapa meminta nomor di kanan atas, sebagian di tengah bawah, ada juga yang minta tulisan "Halaman" sebelum angkanya. Semua itu bisa diatur lewat footer.

- **Ganti posisi**: pilih **Insert** > **Page Number** lalu pilih posisi atas atau bawah, rata kiri, tengah, atau kanan.
- **Tambah teks di depan nomor**: ketik dulu misalnya `Halaman ` di footer sebelum field nomor, lalu taruh nomornya setelah teks itu.
- **Beda kiri dan kanan**: aktifkan **Different Odd & Even Pages** di tab **Header & Footer** kalau pedoman minta nomor kanan di halaman ganjil dan kiri di halaman genap.

Kalau file Word yang kamu pegang telanjur berantakan dan formatnya susah ditebak, bisa dirapikan dulu lewat fitur [Perbaiki Dokumen](https://bantudokumen.com/) di BantuDokumen, atau ikuti langkahnya di artikel [Cara Memperbaiki DOCX yang Berantakan](/posts/cara-memperbaiki-docx-berantakan/).

## 6. Ekspor ke PDF Biar Nomor Nggak Geser

Setelah penomoran rapi, langsung ekspor ke PDF. Soalnya `.docx` kadang berubah dikit kalau dibuka di Word versi lain atau beda komputer, dan itu bisa merusak posisi nomor.

1. Buka **File** > **Save As** (bisa juga lewat **File** > **Export** > **Create PDF/XPS**).
2. Pada **Save as type**, pilih **PDF (*.pdf)**.
3. Klik **Options**, centang **Create bookmarks using: Headings** kalau mau daftar bab jadi panel bookmark di PDF.
4. Kalau mau dicetak, pilih **Best for printing**.
5. Klik **Publish** atau **Save**.

Buat pengguna LibreOffice Writer, menunya di **File** > **Export As** > **Export as PDF**. Di tab **General**, centang **Export bookmarks** biar struktur heading ikut kebawa.

Buka hasil PDF-nya sebentar dan cek: halaman judul harus bersih, kata pengantar pakai romawi, dan BAB I mulai dari angka 1 persis seperti di naskah.

## Kalau Naskahnya Panjang dan Pedoman Kampus Ribet

Mengatur section, footer, dan format nomor satu per satu lewat Word memang bisa, tapi bisa makan waktu kalau halaman sudah puluhan dan pedomannya ketat. Di kondisi seperti itu, [BantuDokumen](https://bantudokumen.com/) bisa bantu nyusun layout `.docx` mengikuti pedoman kampus yang kamu unggah, termasuk penomoran halamannya.

Alurnya cukup singkat:

### 1. Buka BantuDokumen dan Masuk

Buka [bantudokumen.com](https://bantudokumen.com/), lalu klik **Masuk** di pojok kanan atas. Di halaman ini ada tab **Masuk** dan **Buat akun** kalau kamu belum punya akun:

![Halaman utama BantuDokumen dengan tombol Masuk di pojok kanan atas](landing-bantudokumen.webp "Landing page BantuDokumen")

![Halaman masuk BantuDokumen dengan tab Masuk dan Buat akun](login-bantudokumen.webp "Form masuk BantuDokumen")

### 2. Buat Dokumen dan Unggah Pedoman

Setelah masuk ke dashboard, klik **Dokumen baru**, pilih jenis dokumen misalnya **Makalah**, lalu unggah file pedoman kampus kalau ada di langkah berikutnya. Jangan lupa unggah naskah `.docx` yang mau dirapikan.

### 3. Minta Asisten Merapikan Penomoran

Kamu bakal masuk ke ruang kerja dengan **Asisten naskah** di kiri dan **Pratinjau dokumen** di kanan. Ketik permintaan di kolom pesan, misalnya:

> Rapikan penomoran halaman sesuai pedoman kampus yang saya unggah. Halaman judul tanpa nomor, halaman pembuka pakai romawi, dan BAB I mulai dari angka 1.

Asisten akan mengerjakan tata letaknya, lalu hasilnya muncul di pratinjau PDF di panel kanan:

![Workspace BantuDokumen dengan Asisten naskah di kiri dan pratinjau PDF di kanan](workspace-bantudokumen.webp "Workspace BantuDokumen sebelum unduh hasil")

### 4. Unduh Hasil PDF

Kalau tampilannya sudah pas, klik **Unduh PDF** di kanan atas. Setelah muncul notifikasi **Dokumen PDF berhasil diekspor.**, file PDF siap dikumpulkan atau dicetak. Kalau masih mau diedit lagi di Word, kamu bisa ambil versi `.docx` lewat tombol **Unduh DOCX**:

![Notifikasi Dokumen PDF berhasil diekspor di workspace BantuDokumen](unduh-pdf-bantudokumen.webp "Konfirmasi unduh PDF dari BantuDokumen")

## Catatan Etika dan Batasan

BantuDokumen cuma membantu membentuk tata letak `.docx` supaya sesuai pedoman, seperti margin, font, spasi, dan penomoran halaman. Cocok buat naskah yang mau kamu bawa portabel, jadi tampilannya nggak berubah walau dibuka di komputer lain atau dicetak pakai printer berbeda. Soal kata-kata dan isi tulisan, tetap kamu yang siapkan dan ketik sendiri sesuai etika akademik. Alat ini buat merapikan format, bukan pengganti proses menulis naskah.

## Penutup

Inti dari penomoran halaman yang rapi ada di section break. Begitu bagian cover, halaman pembuka, dan isi dipisah, nomor bisa diatur sendiri-sendiri: cover tanpa nomor, kata pengantar pakai romawi, dan BAB I mulai dari angka 1. Setelah itu tinggal ekspor ke PDF dan cek ulang sekilas sebelum dikumpulin.
