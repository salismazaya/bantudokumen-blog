---
title: 'Cara Bikin Nomor Halaman di Word: Cover Tanpa Nomor, Romawi, lalu Arab'
date: 2027-01-01T15:05:00+07:00
draft: false
description: "Cara memisahkan nomor halaman Word jadi tiga bagian: cover polos, bagian awal romawi, dan BAB I mulai dari angka 1, sampai ekspor PDF."
summary: "Nomor halaman Word campur aduk antara cover, kata pengantar, dan BAB I? Ini cara pakai section break biar tiap bagian punya aturan nomornya sendiri, sampai jadi PDF."
tags: ["word", "nomor-halaman", "docx", "section-break", "panduan"]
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
  alt: "Ilustrasi panduan nomor halaman Word untuk cover tanpa nomor, romawi, lalu angka arab"
  caption: "Tiga section di Word, satu laporan rapi sampai PDF."
  relative: true
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
cta:
  hide: false
  title: "Urus Nomor Halaman Nggak Usah Manual"
  description: "Unggah pedoman kampus dan naskah Word kamu ke BantuDokumen, biar margin, font, dan penomorannya dirapikan sampai siap cetak."
  buttonText: "Buka BantuDokumen.com"
  url: "https://bantudokumen.com/"
---

Naskah laporan biasanya punya tiga aturan nomor halaman sekaligus. Cover nggak boleh ada nomornya, bagian kata pengantar dan daftar isi pakai angka romawi (i, ii, iii), terus BAB I mulai lagi dari angka 1. Masalahnya, kalau semua halaman masih dalam satu section, Word cuma boleh punya satu aturan nomor. Jadi waktu kamu hapus nomor di cover, nomornya ikut hilang di semua halaman. Atau pas kamu set romawi, BAB I ikut jadi romawi.

Kuncinya ada di **Section Break**. Setiap section boleh punya aturan nomor halaman sendiri. Di artikel ini kita bikin naskah contoh dengan struktur lengkap, dari cover sampai ekspor PDF. Kalau naskahmu sudah panjang dan penomorannya kacau, [BantuDokumen](https://bantudokumen.com/) juga bisa dipakai buat merapikan tata letaknya.

## 1. Aktifkan Tampilan Paragraph Marks

Sebelum mulai, aktifkan dulu tanda paragraf biar section break kelihatan. Di tab **Home**, klik ikon **¶** (Show/Hide). Di Word juga bisa lewat **File** > **Options** > **Display**, lalu centang **Show all formatting marks**.

Tanpa tanda ini, section break itu nyaris nggak kelihatan: cuma garis tipis di dokumen. Sering banget orang menghapusnya nggak sengaja lalu penomoran langsung berubah semua.

## 2. Pahami Dua Jenis Break

Di tab **Layout** > **Breaks**, ada dua jenis yang sering bikin bingung:

- **Page Break** (Ctrl + Enter): cuma pindah ke halaman baru. Aturan nomor halaman tetap ikut section sebelumnya.
- **Section Break - Next Page**: pindah halaman baru dan sekaligus membuka section baru. Baru di sini kamu bebas ganti aturan nomor.

Jadi kalau tujuannya cuma pindah halaman, pakai Page Break. Kalau mau ganti gaya nomor halaman, wajib pakai Section Break.

## 3. Buat Section untuk Setiap Bagian

Susun naskahmu jadi tiga bagian, lalu sisipkan Section Break di batasnya:

1. Tulis dulu halaman cover sampai selesai.
2. Letakkan kursor di akhir halaman cover.
3. Buka tab **Layout** > **Breaks** > pilih **Next Page** di grup **Section Breaks**.
4. Lanjut tulis kata pengantar dan daftar isi di halaman-halaman berikutnya.
5. Di akhir daftar isi, sisipkan lagi **Layout** > **Breaks** > **Next Page**.
6. Lanjut tulis BAB I dan seterusnya.

Sekarang dokumenmu punya tiga section: cover, bagian awal, dan isi utama. Di akhir halaman cover dan akhir daftar isi bakal terlihat tanda **Section Break (Next Page)** kalau ¶ tadi aktif.

## 4. Cabut Link to Previous

Ini langkah yang paling sering dilewatin. Footer dan header setiap section secara bawaan masih terhubung ke section sebelumnya (**Link to Previous** aktif). Selama masih terhubung, nggak peduli kamu mengatur nomornya di section mana, semuanya ikut berubah barengan.

Cara memutusnya:

1. Klik dua kali area footer di halaman pertama bagian awal (kata pengantar).
2. Di ribbon **Header & Footer**, tombol **Link to Previous** akan terlihat menyala (terpilih).
3. Klik **Link to Previous** sampai mati.
4. Ulangi yang sama di footer halaman BAB I.

Sekarang tiga sectionmu sudah berdiri sendiri. Footer cover boleh kosong, bagian awal boleh romawi, dan BAB I boleh mulai dari angka 1.

## 5. Atur Format Nomor Tiap Section

Sekarang bagian ngaturnya. Word punya satu tempat khusus untuk semua urusan ini: **Insert** > **Page Number** > **Format Page Numbers**.

### Section Cover

1. Klik dua kali footer di halaman cover.
2. Kalau masih ada nomor atau teks, hapus saja. Footer di section ini dibiarkan kosong.

Hasilnya halaman cover tetap bersih tanpa nomor:

![Halaman cover laporan tanpa nomor halaman di bagian bawah](cover-tanpa-nomor.webp)

### Section Bagian Awal (Romawi)

1. Klik dua kali footer di halaman kata pengantar.
2. Buka **Insert** > **Page Number** > **Format Page Numbers**.
3. Di **Number format**, pilih `i, ii, iii, ...`.
4. Di **Page numbering**, pilih **Start at** dan isi `1`.
5. Klik **OK**.
6. Masih di footer itu, **Insert** > **Page Number** > **Bottom of Page**, pilih posisi tengah (Plain Number 2).

Hasilnya kata pengantar bernomor i. Kalau daftar isinya lebih dari satu halaman, lanjutannya otomatis ii, iii, dan seterusnya:

![Halaman kata pengantar dan daftar isi dengan nomor romawi i di bagian bawah](bagian-awal-romawi.webp)

### Section Isi Utama (Arab)

1. Klik dua kali footer di halaman BAB I.
2. Buka **Insert** > **Page Number** > **Format Page Numbers**.
3. Di **Number format**, pilih `1, 2, 3, ...`.
4. Di **Page numbering**, pilih **Start at** dan isi `1`.
5. Klik **OK**, lalu pastikan footer BAB I memakai **Page Number** > **Bottom of Page** juga.

Hasilnya BAB I kembali mulai dari angka 1, seolah naskahnya baru dimulai:

![Halaman BAB I PENDAHULUAN dengan nomor halaman arab 1 di bagian bawah](bab-i-arab.webp)

## 6. Kalau Nomornya Nggak Mau Berubah

Beberapa penyebab yang paling sering ditemui:

- **Link to Previous masih aktif.** Cek lagi footer di halaman pertama tiap section, tombolnya harus sudah mati.
- **Break yang dipakai Page Break, bukan Section Break.** Ganti dengan **Layout** > **Breaks** > **Next Page**.
- **Start at belum diset.** Tanpa **Start at: 1**, BAB I akan lanjut dari nomor terakhir bagian awal, misalnya langsung nomor 3.
- **Nomor dihapus manual.** Menghapus angka di footer cuma mengosongkan satu section, bukan mengatur formatnya. Selalu atur lewat **Format Page Numbers**.

## 7. Ekspor ke PDF

Setelah penomorannya beres, ekspor ke PDF supaya tampilannya nggak berubah waktu dibuka di komputer lain atau dicetak. Kamu juga bisa lewat fitur PDF di [BantuDokumen](https://bantudokumen.com/), tapi kalau mau langsung dari Word:

1. Buka **File** > **Export** > **Create PDF/XPS** (atau **File** > **Save As**, pilih **PDF** di **Save as type**).
2. Klik **Options**.
3. Centang **Create bookmarks using: Headings** supaya judul bab jadi bookmark di PDF.
4. Pilih **Best for printing** kalau naskahnya bakal dicetak, lalu klik **OK**.
5. Klik **Publish** dan tunggu prosesnya selesai.

Di LibreOffice Writer, menunya di **File** > **Export As** > **Export as PDF**. Centang **Export bookmarks** di tab **General**.

Hasil akhirnya satu file PDF utuh: cover polos, bagian awal romawi, dan BAB I mulai dari angka 1, semuanya tetap terjaga:

![Halaman BAB I dalam PDF hasil ekspor, nomor halaman 1 tetap di bagian bawah](hasil-pdf-akhir.webp)

Cek sebentar sebelum dikumpulkan: buka halaman cover (harus kosong), halaman kata pengantar (harus i), dan BAB I (harus 1). Kalau daftar isimu pakai field otomatis, nomor halamannya akan mengikuti format section masing-masing.

## 8. Lebih Praktis Lewat BantuDokumen

Kalau naskahmu sudah panjang dan pedoman kampus minta aturan tambahan (margin, font, spasi, penomoran bab), mengatur section satu per satu makan waktu. Di [BantuDokumen](https://bantudokumen.com/), naskah `.docx` bisa diunggah lalu dirapikan mengikuti pedoman yang kamu lampirkan.

### 1. Masuk atau Daftar Akun

Buka [bantudokumen.com](https://bantudokumen.com/), lalu klik **Masuk** di kanan atas. Halaman depannya menjelaskan alur utamanya: unggah pedoman atau naskah Word, aturan format dibaca dari dokumen itu, hasilnya PDF siap cetak:

![Halaman depan BantuDokumen dengan judul Fokus isi dokumen, kami yang rapikan](beranda-bantudokumen.webp)

Halaman masuknya punya dua tab, **Masuk** dan **Buat akun**:

![Halaman masuk BantuDokumen dengan kolom nama pengguna, kata sandi, dan reCAPTCHA](halaman-masuk-bantudokumen.webp)

### 2. Buat Dokumen dan Unggah Naskah

Di dashboard, klik **Dokumen baru**, isi judul naskah, lalu unggah pedoman kampus kalau ada. Setelah itu unggah naskah `.docx`-mu. Di ruang kerja ada kolom **Pesan untuk asisten**. Tulis permintaan yang spesifik, misalnya: "Rapikan tata letak naskah ini sesuai pedoman. Cover tanpa nomor halaman, bagian awal pakai romawi mulai dari i, BAB I mulai dari angka 1, lalu siapkan PDF-nya."

### 3. Cek Pratinjau dan Unduh PDF

Hasilnya muncul di panel **Pratinjau dokumen** di sisi kanan, halaman demi halaman bisa kamu cek sebelum mengunduh. Kalau sudah pas, klik **Unduh PDF** di kanan atas. Versi Word-nya juga bisa diambil lewat **Unduh DOCX** kalau masih mau diedit lagi.

Alur unggah sampai unduh PDF ini pernah dibahas lebih detail di artikel [Cara Bikin Daftar Isi Otomatis di Word](/posts/cara-bikin-daftar-isi-otomatis-word/).

## Catatan Etika dan Batasan

BantuDokumen cuma membantu pembentukan tata letak dan layout file `.docx` supaya naskahnya rapi dan portabel waktu dibuka di komputer lain atau dicetak. Isi tulisan tetap kamu siapkan dan ketik sendiri sesuai etika akademik. Alat ini dipakai buat urusan format, bukan buat mengganti proses menulis laporanmu.

## Penutup

Nomor halaman campur aduk itu bukan salah Word, tapi tanda dokumennya belum dipisah section. Begitu cover, bagian awal, dan isi utama punya section masing-masing, **Link to Previous** dimatikan, dan **Format Page Numbers** diset per section, sisanya jalan sendiri. Terakhir ekspor ke PDF dan cek tiga halamannya: cover, kata pengantar, dan BAB I.

Kalau dokumen Word-mu strukturnya sudah berantakan dan bingung harus mulai dari mana, artikel [Cara Memperbaiki DOCX yang Berantakan](/posts/cara-memperbaiki-docx-berantakan/) membahas alurnya dari unggah file sampai unduh PDF.
