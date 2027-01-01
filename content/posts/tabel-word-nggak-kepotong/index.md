---
title: 'Cara Bikin Tabel di Word Nggak Kepotong Sampai Jadi PDF'
date: 2026-12-28T05:20:00+07:00
draft: false
description: "Tabel di Word kepotong ke halaman berikutnya dan baris judulnya hilang? Ini cara bikin header berulang, baris nggak pecah, lalu ekspor PDF rapi."
summary: "Tabel panjang di Word suka kepotong tanpa baris judul di halaman berikutnya. Ini langkah benerinnya, dari Table Properties sampai ekspor PDF dan cek hasilnya."
tags: ["word", "tabel", "docx", "pdf", "panduan"]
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
  alt: "Halaman tabel Word dengan baris judul No, Kelas, Jumlah responden, Waktu pengisian yang berulang di halaman berikutnya"
  caption: "Baris judul tabel ikut terbawa ke halaman dua setelah pengaturannya diubah."
  relative: true
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
cta:
  hide: false
  title: "Mau Tabel dan Naskahnya Rapi Tanpa Ngedit Satu-Satu?"
  description: "Unggah DOCX dan pedoman kampus lu, minta asisten AI BantuDokumen merapikan tata letaknya, lalu unduh PDF."
  buttonText: "Buka BantuDokumen.com"
  url: "https://bantudokumen.com/?utm_source=bantudokumen-blog"
---

Tabel daftar responden panjang, tiba-tiba narik ke halaman berikutnya tanpa baris judul. Pembaca harus balik satu halaman cuma buat tahu kolom ketiga isinya apa. Kalo barisnya juga kebelah di batas halaman, dokumennya kelihatan seperti hasil tempelan.

Di artikel ini lu bakal lihat cara benerin tabel panjang di Word biar baris judulnya ikut ke tiap halaman, barisnya nggak pecah, dan PDF-nya tetap rapi waktu dibuka di komputer lain. Semua langkahnya saya demo pakai file DOCX asli yang dikonversi ke PDF, jadi bedanya sebelum dan sesudah bisa lu lihat langsung.

![Logo BantuDokumen](logo-bantudokumen.png "Logo BantuDokumen")

## Kenapa Tabel Bisa Kepotong di Word

Penyebabnya biasanya cuma beberapa hal ini:

- Baris diizinkan pecah di batas halaman. Word secara bawaan membolehkan satu baris dibagi dua, jadi baris tinggi (selnya dua baris teks) bisa nyangkut separuh di halaman lama.
- Baris judul cuma ada di halaman pertama. Word nggak ngulang header sendiri, harus disuruh.
- Tabel lebih lebar dari area teks. Tabel hasil copas dari Excel sering bawa lebar sendiri, kolom terakhir jadi nongol di luar margin dan kepotong pas dicetak.
- Ada gambar atau objek mengambang di sekitar tabel. Paragraf melompat, tabel ikut tergeser.
- Judul sub-bab ketinggalan di bawah halaman, sementara tabelnya mulai di halaman baru. Pembaca lihat tabel tanpa tahu itu tabel apa.

## Contoh Dokumen yang Dipakai di Artikel Ini

Biar nggak cuma teori, saya bikin satu file DOCX berisi BAB III Metode Penelitian: ukuran A4, margin atas dan bawah 2,5 cm, kiri 3 cm, kanan 2,5 cm, isi Georgia 12 pt, spasi 1,5. Di dalamnya ada satu tabel 49 baris, empat kolom, mulai dari baris judul sampai daftar 48 kelas.

![Halaman pertama dokumen contoh dengan tabel responden mulai di bagian tengah](tabel-sebelum-halaman-1.webp "Tabel mulai di tengah halaman dan berlanjut ke halaman dua")

Tabelnya mulai di tengah halaman dan makan sampai halaman dua. Bagian halaman satu masih rapi, masalahnya baru kelihatan di halaman berikutnya.

## Sebelum Diubah: Halaman Kedua Tanpa Baris Judul

![Halaman dua tabel tanpa baris judul di bagian atas](tabel-sebelum-halaman-2.webp "Halaman kedua: baris judul hilang dan ada baris kosong sisa baris yang terpotong")

Coba lihat bagian atas halaman. Nggak ada tulisan No, Kelas, Jumlah responden, Waktu pengisian. Yang ada malah satu baris kosong di paling atas, itu sisa baris nomor 29 yang udah kebaca di halaman satu. Baris berikutnya langsung nomor 30, jadi pembaca harus nebak sendiri kolom itu apa.

## Langkah 1: Larang Baris Kebelah Dua Halaman

Mulai dari pengaturan baris, karena ini yang bikin baris kosong di atas.

Di Word: klik di dalam tabel, masuk ke tab **Layout** (di bawah Table Tools), klik **Properties**. Di dialog yang muncul pilih tab **Row**, lalu hapus centang **Allow row to break across pages**. Kalo mau semua baris kena, blok dulu seluruh baris (atau klik ikon tabel di pojok kiri atas) sebelum buka Properties, lalu pensil centangnya sekali jalan.

Di LibreOffice Writer: klik di dalam tabel, buka **Table Properties** (Alt+Enter), pilih tab **Text Flow**, di bagian Breaking across pages hapus centang **Allow row to break across pages**.

Setelah ini, baris yang nggak cukup di sisa halaman bakal pindah utuh ke halaman berikutnya, bukan kebelah.

## Langkah 2: Ulang Baris Judul di Setiap Halaman

Word: blok baris pertama tabel, masuk tab **Layout**, klik tombol **Repeat Header Rows**. Kalo tombolnya nggak kelihatan, klik kanan di baris judul, pilih **Table Properties**, tab **Row**, centang **Repeat as header row at top of each page**.

Di LibreOffice: **Table Properties**, tab **Text Flow**, centang **Repeat heading**, lalu isi **The first** dengan `1` baris. Kalo baris judulnya dua, ganti angka itu jadi 2.

Kadang centangannya udah aktif tapi header tetap nggak muncul di halaman berikutnya. Yang saya cek biasanya:

1. Baris judul harus benar-benar baris pertama tabel, bukan baris yang kebetulan ditulis di tengah.
2. Tabelnya nggak dibungkus tabel lain, dan nggak berada di dalam text box atau frame.
3. Di Word, Repeat Header Rows bakal abu-abu kalo barisnya belum diblok. Klik dulu di baris judul, blok penuh satu baris, baru klik.
4. Ada section break tepat setelah tabel dalam mode kolom berbeda, ini sering bikin header nggak ikut.

![Halaman satu setelah pengaturan diubah, tabel tetap rapi](tabel-sesudah-halaman-1.webp "Halaman satu setelah pengaturan diperbaiki")

![Baris judul tabel berulang di bagian atas halaman dua](tabel-sesudah-header-berulang.webp "Baris judul berulang di halaman dua, baris nomor 29 pindah utuh")

Nah, bedanya kelihatan di gambar kedua. Baris judul ikut turun, baris nomor 29 yang tadinya kepotong sekarang utuh di halaman dua.

## Langkah 3: Rapikan Lebar Kolom Biar Nggak Keluar Margin

Tabel yang lebar biasanya masalah lama, ketahuan setelah dicetak atau diekspor.

- **AutoFit ke lebar jendela**: tab **Layout** > **AutoFit** > **AutoFit Window**. Semua kolom dipaksa muat di area teks.
- **Hitung area teks dulu**: kertas A4 itu 21 cm. Kalo margin kiri 3 cm dan kanan 2,5 cm, sisa buat teks cuma 15,5 cm. Total lebar empat kolom plus garis tabel harus di bawah angka itu. Contoh di dokumen ini: 1,2 + 4,8 + 4,2 + 4,8 = 15 cm.
- **Indentasi tabel nol**: **Table Properties** > tab **Table** > **Indent from left** isi `0 cm`. Tabel yang kena indent ikut ngeser ke kanan dan kolom terakhir nyampe margin.
- **Margin sel**: **Table Options** > **Default cell margins** biasanya 0,19 cm kiri dan kanan. Bisa dikecil ke 0,1 cm kalo kolomnya sempit-sempit.
- **Isi sel kepanjangan**: daripada kolomnya dilebarkan, pendekkan isinya. Label "Jumlah responden" bisa jadi "Responden (orang)" di header, sedangkan penjelasannya masuk caption.

## Langkah 4: Heading dan Caption Jangan Jomplang

Judul tabel biasanya diketik di paragraf tepat sebelum tabel, dan judul sub-bab di atasnya lagi. Dua-duanya rawan ketinggalan.

Blok paragraf judul sub-bab, buka **Paragraph** > tab **Line and Page Breaks**, centang **Keep with next** dan **Keep lines together**. Lakukan hal yang sama untuk caption tabel. Cara paling rapi: simpan pengaturan itu di style (misal style Heading 2 atau style Caption), lalu klik kanan style-nya > **Modify** > **Format** > **Paragraph**.

## Langkah 5: Ekspor ke PDF di Word

Setelah tabelnya aman, baru ekspor. Urutannya gini:

1. **File** > **Save As**, pilih folder, isi nama file.
2. Di **Save as type**, pilih **PDF (*.pdf)**.
3. Klik **Options** di sebelah kanan bawah, nanti muncul jendela pengaturan.
4. Di **Page range** pilih **All**, di **Publish what** pilih **Document**.
5. Di bagian **Text and images** pilih **Standard (publishing online and printing)**. Di Word versi lama pilihannya bertuliskan **Best for printing** dan **Minimum size**. Pilih Best for printing kalo naskahnya nanti dicetak, karena gambar dan garis tabel nggak dikompres berlebihan.
6. Di bagian **Include**, centang **Create bookmarks using** lalu pilih **Headings**. Kalo nggak, PDF-nya nggak punya outline dan dosen harus scroll manual.
7. Centang **ISO 19005-1 compliant (PDF/A)** hanya kalo pedoman kampus minta arsip jangka panjang. Ukuran file jadi lebih besar dan pengaturan tertentu dikunci.
8. Klik **OK**, lalu **Save**.

Jalur **File** > **Export** > **Create PDF/XPS Document** dialognya sama persis, jadi pilih yang mana aja hasilnya identik.

Satu hal yang sering ketuker: **Microsoft Print to PDF** di dialog Print. Itu nyetak, bukan konversi. Hasilnya ikut setelan printer terakhir, jadi pembagian halaman dan margin bisa beda dari yang lu lihat di layar. Untuk kirim naskah ke dosen, pakai Save As.

Kalo dokumen lu masih ada Track Changes dan komentar, matikan dulu di tab **Review** dan pilih **Accept** > **Accept All Changes**. Kalo ekspor dalam kondisi masih ada markup, pastikan **Publish what** bukan **Document showing markup**.

## Langkah 6: Ekspor dari LibreOffice Kalo Nggak Punya Word

LibreOffice Writer punya dialog sendiri yang lebih detail:

1. **File** > **Export As**, pilih tipe **PDF**.
2. Di dialog **Export as PDF**, tab **General**, centang **Export bookmarks** dan **Tagged PDF**.
3. Tab **Image**: centang **Reduce image resolution** lalu isi 300 DPI. Jangan pakai 96 DPI kalo naskahnya mau dicetak.
4. Tab **Fonts**: pilih **Embed fonts in the document**. Di situ kelihatan daftar font yang bakal ikut dibawa.
5. Klik **Export**.

Buat kerjaan berulang, versi command line-nya lebih cepat:

```bash
soffice --headless --convert-to pdf --outdir hasil tabel.docx
```

Kalo mau yakin font-nya benar-benar ikut, cek pakai `pdffonts`:

```bash
pdffonts hasil/tabel.pdf
```

```text
name                     type       encoding   emb sub uni object ID
-----------------------  ---------  ---------  --- --- --- ---------
BAAAAA+Calibri-Bold      TrueType   WinAnsi    yes yes yes    461  0
CAAAAA+Georgia           TrueType   WinAnsi    yes yes yes    466  0
DAAAAA+Georgia-Bold      TrueType   WinAnsi    yes yes yes    471  0
```

Kolom `emb` isinya `yes` semua, artinya font diselipkan ke dalam PDF. Kalo ada tulisan `no`, berarti PDF cuma nitip nama font dan komputer pembaca yang urus penggantinya, di situlah layout mulai geser.

## Langkah 7: Cek PDF Sebelum Dikumpulkan

Preview di Word belum tentu sama dengan hasil akhir, jadi buka file PDF-nya di penampil lain (Chrome atau Edge punya viewer PDF sendiri):

- Lompat ke halaman dua, pastikan baris judul ikut.
- Tekan Ctrl+F, cari kata terakhir yang lu tulis. Kalo ketemu, berarti halamannya nggak terpotong.
- Cek panel outline atau bookmark. BAB III harusnya muncul kalo tadi lu centang Create bookmarks using Headings.
- Buka sekilas di HP. Layar HP lebih sempit, kolom yang mepet jadi ketahuan.

![Halaman dua file PDF hasil ekspor dengan baris judul lengkap](pdf-hasil-akhir.webp "Hasil akhir: halaman dua PDF, baris judul ikut dan nggak ada sel kosong")

Ini halaman dua file PDF yang tadi diekspor. Baris judulnya ada, baris nomor 29 pindah utuh, dan baris terakhir nggak nyangkut di batas halaman.

## Kalo Mau Lebih Cepat Lewat BantuDokumen

Ngedit satu-satu di Word nggak masalah kalo dokumennya cuma satu dan tabelnya sedikit. Kalo tabelnya ada belasan dan tiap tabel lebarnya beda-beda, waktunya habis di situ. Buat kasus begini saya biasanya pakai [BantuDokumen](https://bantudokumen.com/?utm_source=bantudokumen-blog): file DOCX diunggah, pedoman kampus ikut diunggah, lalu minta asistennya merapikan.

1. Buka halaman login di BantuDokumen, lalu masuk. Belum punya akun, pilih tab **Buat akun**. Langkah daftarnya ada di artikel [Cara Buat Makalah dengan Cepat](/posts/cara-buat-makalah-dengan-cepat/).
2. Di halaman **Dokumen Saya**, klik **Dokumen baru**. Isi judul, pilih jenis dokumen, unggah DOCX lu, dan unggah pedoman kampus dalam bentuk PDF.
3. Di workspace, tulis perintah spesifik ke **Asisten naskah**, misalnya: "Rapikan tabel di BAB III, baris judul diulang tiap halaman, lebar kolom disesuaikan area teks."
4. Klik **Perbarui PDF** untuk lihat hasilnya di panel **Pratinjau dokumen**.
5. Kalo masih ada sel tabel yang mau diubah manual, klik **Buka WordCraft**. Dokumennya kebuka di editor online, lalu lu bisa langsung mengetik, ganti isi sel, atau atur lebar kolom sendiri.
6. Kalo udah pas, klik **Unduh PDF**.

![Halaman login BantuDokumen](login-bantudokumen.webp "Halaman login BantuDokumen")

![Perintah tabel dikirim ke asisten naskah dan pratinjau PDF tampil di panel kanan](workspace-bantudokumen.webp "Workspace dengan Asisten naskah dan pratinjau dokumen")

![Tabel di BAB III terbuka di editor online WordCraft untuk diedit manual](wordcraft-edit-tabel.webp "Tabel dibuka di WordCraft, siap diedit manual sebelum diunduh")

![Tombol Unduh PDF di bagian kanan atas workspace](unduh-pdf-bantudokumen.webp "Setelah asisten selesai, muncul notifikasi dokumen PDF berhasil diekspor")

Sebutkan bagian yang mau diubah, jangan cuma "rapikan tabel". Asisten nggak akan nebak tabel mana yang lu maksud kalo nama BAB atau isi kolomnya nggak disebut.

Kalo DOCX lu memang kacau dari font dan margin, langkah rapinya sudah dibahas di artikel [Cara Memperbaiki DOCX yang Berantakan](/posts/cara-memperbaiki-docx-berantakan/). Untuk urusan daftar isi yang ikut berubah setelah tabel baru masuk, ada di [Cara Bikin Daftar Isi Otomatis di Word](/posts/cara-bikin-daftar-isi-otomatis-word/).

## Catatan Etika dan Batasan

BantuDokumen cuma bantu nyusun layout `.docx` biar sesuai pedoman: margin, font, spasi, lebar tabel, dan nomor halaman. Cocok buat lu yang ingin naskah lu portabel, jadi tampilannya nggak berubah walau dibuka di laptop lain atau dicetak di printer beda. Soal isi, angka, dan sumber rujukannya tetap lu yang siapkan dan ketik sendiri sesuai etika akademik. Ini alat bantu tampilan, bukan pengganti penulis naskahnya.

## Ringkasan

Tabel kepotong itu urusan dua pengaturan, bukan bakat Word. Matikan **Allow row to break across pages** biar barisnya utuh, lalu nyalakan **Repeat Header Rows** biar judul kolomnya ikut ke halaman berikutnya. Setelah itu rapikan lebar kolom sampai masuk area teks, baru ekspor lewat **File** > **Save As** > **PDF** dengan pilihan **Standard** dan **Create bookmarks using Headings**. Terakhir, buka PDF-nya di penampil lain dan lihat halaman dua sekali lagi. Kalo tabelnya banyak dan berulang, [BantuDokumen](https://bantudokumen.com/?utm_source=bantudokumen-blog) jadi jalan yang lebih cepat.
