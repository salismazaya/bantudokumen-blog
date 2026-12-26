---
title: 'Cara Bikin Daftar Isi Otomatis di Word'
date: 2026-12-26T14:59:51+07:00
draft: false
description: "Langkah praktis bikin daftar isi otomatis di Word pakai style Heading, atur level dan titik-titik, update halaman, sampai ekspor jadi PDF rapi."
summary: "Capek ngetik titik-titik daftar isi manual terus nomor halamannya geser lagi? Ini cara bikin daftar isi otomatis di Word dari Heading sampai ekspor PDF."
tags: ["word", "daftar-isi", "docx", "panduan", "bantudokumen"]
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
  alt: "Ilustrasi daftar isi otomatis Word dengan garis titik-titik dan nomor halaman"
  caption: "Daftar isi otomatis diambil langsung dari style Heading di naskah."
  relative: true
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
cta:
  hide: false
  title: "Naskah Panjang, Format Masih Berantakan?"
  description: "Unggah pedoman kampus dan file Word kamu, biar BantuDokumen yang beresin margin, font, spasi, dan penomorannya."
  buttonText: "Buka BantuDokumen.com"
  url: "https://bantudokumen.com/"
---

Siapa yang masih suka bikin daftar isi pakai cara manual, ketik judul bab lalu tahan tombol titik sampai mentok kanan? Awalnya memang kelihatan gampang, sampai tiba-tiba kamu revisi bab dua, nambah dua paragraf, terus nomor halaman di belakangnya geser semua. Mau nggak mau harus dicek ulang satu per satu.

Padahal di Microsoft Word sudah ada fitur daftar isi otomatis yang jauh lebih praktis. Begitu struktur heading di naskahmu rapi, daftar isinya tinggal dibuat sekali, lalu diperbarui kapan pun ada revisi.

## Kenapa Mending Pakai Daftar Isi Otomatis

Daftar isi otomatis di Word menarik datanya langsung dari style Heading (`Heading 1`, `Heading 2`, dan seterusnya) yang kamu pasang di naskah. Jadi kalau ada judul subbab yang diganti atau halaman yang bergeser setelah revisi, kamu tinggal klik tombol update dan seluruh angkanya ikut menyesuaikan.

Cara ini kerasa banget manfaatnya waktu naskah masih sering bolak-balik revisi dosen. Kamu bisa fokus beresin isi tulisan dulu tanpa takut daftar isi jadi kacau. Kalau file Word yang kamu pegang sekarang formatnya sudah telanjur acak-acakan, rapikan dulu style heading dan marginnya. Kamu bisa pakai fitur [Perbaiki Dokumen](https://bantudokumen.com/) di BantuDokumen, atau baca alurnya di artikel [Cara Memperbaiki DOCX yang Berantakan](/posts/cara-memperbaiki-docx-berantakan/).

## 1. Rapikan Heading Dulu

Sebelum buka menu References, pastikan semua judul bab dan subbab sudah memakai style Heading. Kalau cuma ditebalkan manual pakai **Bold** dan dibesarkan ukuran hurufnya, Word nggak akan menganggap teks itu sebagai judul bab.

Biasanya pembagiannya begini:

- **Heading 1** untuk judul bab, misalnya "BAB I PENDAHULUAN".
- **Heading 2** untuk subbab, misalnya "1.1 Latar Belakang".
- **Heading 3** untuk anak subbab, kalau di pedoman kampusmu memang dipakai.

Caranya gampang: blok judulnya, lalu pilih style yang sesuai di bagian **Styles** pada tab **Home**.

Di bawah ini contoh halaman BAB I yang judul bab dan subbabnya sudah memakai **Heading 1** dan **Heading 2**. Sekilas tampilannya sama saja seperti teks biasa yang di-bold, tapi karena pakai style Heading, nanti Word bisa menariknya otomatis ke daftar isi.

![Halaman BAB I dengan judul bab dan subbab yang sudah pakai style Heading 1 dan Heading 2 dan nomor halaman 1](contoh-heading-bab.webp)

### Ubah Font Heading Sekaligus Biar Sesuai Pedoman

Style bawaan Word biasanya berwarna biru dan pakai font Calibri atau Aptos. Kalau pedoman kampus minta Times New Roman 12 pt, huruf kapital, dan bold, jangan ubah manual di tiap bab. Klik kanan **Heading 1** di galeri Styles, pilih **Modify**, lalu atur font, ukuran, warna, dan spasinya dari sana. Sekali disimpan, semua judul bab yang memakai Heading 1 bakal ikut berubah barengan.

Tips kecil: kalau nanti ada bab yang ternyata nggak ikut muncul di daftar isi, coba klik judulnya lalu cek di tab Home. Kasus yang paling sering terjadi, judul itu masih pakai style **Normal** yang cuma di-bold manual.

## 2. Sisipkan Daftar Isi

Kalau heading sudah beres semua, pindahkan kursor ke halaman kosong tempat daftar isi akan ditaruh. Biasanya posisinya setelah kata pengantar atau lembar pengesahan.

1. Buka tab **References**.
2. Klik **Table of Contents**.
3. Pilih salah satu template **Automatic Table**.

Word akan langsung membuat kotak daftar isi lengkap dengan judul bab, subbab, garis titik-titik, dan nomor halamannya, kurang lebih seperti tampilan berikut:

![Contoh daftar isi otomatis di Word dengan garis titik-titik dan nomor halaman](contoh-daftar-isi-otomatis.webp)

### Ganti Tulisan "Contents" Jadi "DAFTAR ISI"

Template bawaan Word memakai judul "Contents" di bagian atasnya. Kamu tinggal klik teksnya lalu ganti jadi "DAFTAR ISI" sesuai format kampus. Yang penting, jangan sampai menghapus kotak daftar isinya, karena di dalam kotak itu ada field otomatis yang dipakai Word untuk memperbarui halaman. Kalau terhapus, mau nggak mau harus bikin ulang dari awal.

Kadang judul "DAFTAR ISI" malah ikut nongol sebagai salah satu baris di dalam daftar isi itu sendiri. Penyebabnya sederhana: teks judulnya ikut kena style Heading 1. Ubah saja style teks "DAFTAR ISI" ke **TOC Heading** atau **Normal** supaya nggak ikut masuk daftar.

## 3. Atur Level Heading dan Garis Titik-Titik

Secara bawaan, Word menampilkan sampai tiga level heading di daftar isi. Kalau kampusmu cuma butuh dua level (bab dan subbab saja), atau bentuk garisnya mau diganti, masuk ke **References** > **Table of Contents** > **Custom Table of Contents**.

Di jendela pengaturan itu, beberapa opsi yang paling sering dipakai:

- **Show levels**: isi `2` kalau cuma mau menampilkan bab dan subbab, atau `3` kalau anak subbab juga perlu masuk.
- **Tab leader**: pilih garis titik-titik (dots) atau garis putus-putus sesuai aturan kampus.
- **Show page numbers**: pastikan tetap tercentang supaya nomor halamannya tampil.
- **Formats**: pilih **From template** kalau kamu mau pakai tampilan style TOC yang sudah kamu sesuaikan sendiri.

Setelah klik **OK**, Word bakal menanyakan apakah daftar isi yang lama mau diganti. Klik **Yes**.

## 4. Jangan Lupa Update Setiap Habis Revisi

Ini yang sering banget kelupaan pas lagi buru-buru mau cetak atau kumpulin tugas. Begitu kamu nambah paragraf, mindahin gambar, atau hapus satu subbab, nomor halaman di daftar isi nggak otomatis bergeser saat itu juga. Kamu perlu me-refresh tabelnya dulu.

Caranya:

- Klik kotak daftar isi, lalu tekan **Update Table** di pojok kiri atas kotak.
- Pilih **Update page numbers only** kalau perubahanmu cuma bikin nomor halaman bergeser.
- Pilih **Update entire table** kalau ada judul bab atau subbab yang baru ditambah, dihapus, atau diganti kata-katanya.

Kalau mau lebih cepat, klik di dalam area daftar isi lalu tekan tombol **F9** di keyboard.

Satu kebiasaan yang sebaiknya dihindari: jangan pernah mengedit nomor halaman di daftar isi dengan cara diketik manual. Kelihatannya memang cepat, tapi begitu nanti tabelnya di-update lagi, angka ketikan manualmu bakal langsung ketimpa. Kalau ada nomor halaman yang meleset, benerin sumbernya di naskah atau di pengaturan section halaman.

## 5. Ekspor Jadi PDF dari Word

Kalau daftar isi sudah rapi dan semua nomor halamannya cocok, sebaiknya langsung ekspor ke PDF sebelum dikirim ke dosen atau dibawa ke tempat fotokopi. Soalnya file `.docx` sering berubah margin atau geser halaman waktu dibuka di versi Word yang berbeda.

1. Buka **File** > **Save As** (bisa juga lewat **File** > **Export** > **Create PDF/XPS**).
2. Pada bagian **Save as type**, pilih **PDF (*.pdf)**.
3. Klik tombol **Options**, lalu centang **Create bookmarks using: Headings** supaya bab dan subbab ikut jadi panel bookmark di PDF. Kalau rencananya mau dicetak, pilih juga **Best for printing**.
4. Klik **Publish** atau **Save**.
5. Buka hasil PDF-nya dan cek sebentar: pastikan nomor halaman di daftar isi sama persis dengan halamannya, lalu coba klik salah satu entri untuk memastikan link-nya loncat ke bab yang benar.

Buat kamu yang pakai LibreOffice Writer, menunya ada di **File** > **Export As** > **Export as PDF**. Di tab General, centang **Export bookmarks** biar struktur heading ikut kebawa.

Setelah diekspor ke PDF, tampilannya tetap terjaga dan nomor halamannya ikut rapi seperti contoh ini:

![Contoh halaman PDF hasil ekspor dengan nomor halaman 2 dan heading yang rapi](contoh-hasil-pdf.webp)

## 6. Masalah yang Sering Kejadian di Word

### Judul Bab Nggak Muncul di Daftar Isi

Biasanya teks judulnya belum benar-benar pakai style Heading. Klik teks tersebut, cek galeri Styles di tab Home, lalu ubah ke **Heading 1** atau **Heading 2**. Setelah itu lakukan **Update entire table**.

### Halaman Awal Ikut Pakai Angka 1, Bukan Romawi

Penyebabnya, seluruh dokumen masih berada dalam satu section yang sama, jadi format penomorannya nyambung semua dari halaman pertama. Supaya halaman judul, kata pengantar, dan daftar isi bisa memakai angka romawi (i, ii, iii) sementara BAB I mulai dari angka 1, kamu harus memisahkannya pakai section break. Buka **Layout** > **Breaks** > **Next Page** di akhir bagian pembuka, lalu atur format nomor masing-masing lewat **Page Number** > **Format Page Numbers**.

### Daftar Tabel atau Gambar Nggak Bisa Dibuat Otomatis

Sama seperti daftar isi yang butuh Heading, daftar tabel dan daftar gambar butuh **Caption** di setiap objeknya. Blok tabel atau gambarnya, buka tab **References** > **Insert Caption**, lalu tulis keterangan yang sesuai. Kalau semuanya sudah punya caption, baru kamu bisa bikin daftarnya otomatis lewat **Insert Table of Figures** dan pilih label yang cocok, misalnya **Table** atau **Gambar**.

Kira-kira seperti ini contoh tabel yang sudah dipasangi caption di bawahnya. Teks caption inilah yang nanti dibaca Word untuk menyusun daftar tabel:

![Contoh tabel dengan caption Tabel 2.1 di bawahnya](contoh-caption-tabel.webp)

## Kalau Naskahnya Panjang dan Pedomannya Ribet

Ngatur heading, margin, spasi, sampai section penomoran satu per satu di Word memang bisa dilakukan sendiri, tapi kalau naskahnya sudah puluhan halaman dan pedoman kampusnya ketat, kerjanya lumayan menyita waktu. Di kondisi seperti itu, [BantuDokumen](https://bantudokumen.com/) bisa bantu menyusun layout `.docx` mengikuti file pedoman kampus yang kamu unggah, mulai dari margin, font, spasi, sampai penomoran halaman. Alur lengkapnya pernah kami bahas juga di artikel [Cara Buat Makalah dengan Cepat](/posts/cara-buat-makalah-dengan-cepat/).

Kalau mau langsung coba dari awal sampai jadi PDF, langkahnya seperti ini.

### 1. Masuk dan Buat Dokumen Baru

Buka [bantudokumen.com](https://bantudokumen.com/), lalu klik tombol **Masuk** di pojok kanan atas. Di halaman login tersedia tab **Masuk** dan **Buat akun** kalau kamu baru pertama kali pakai:

![Halaman masuk BantuDokumen dengan tab Masuk dan Buat akun](halaman-masuk-bantudokumen.webp)

Setelah masuk ke dashboard, klik **Dokumen baru** di kanan atas, lalu isi datanya:

1. Masukkan **Judul dokumen**, misalnya "Makalah Pengaruh Media Sosial".
2. Pada pilihan **Anda ingin membuat apa?**, pilih **Makalah**. Kalau naskah Word kamu sudah jadi dan tinggal dirapikan, ada juga pilihan **Perbaiki Dokumen**, selain **Skripsi**, **Jurnal**, dan **Lainnya**.
3. Klik **Lanjut**.

Di tahap berikutnya, kalau kamu punya buku pedoman penulisan dari kampus, pilih **Ya** lalu unggah file PDF atau DOCX-nya di kolom **Unggah pedoman PDF atau DOCX**, kemudian klik **Lanjut**:

![Unggah pedoman kampus versi PDF di BantuDokumen](upload-pedoman-kampus.webp)

Terakhir, pilih **Sudah** kalau naskah `.docx` kamu sudah siap (atau **Belum** kalau mau mulai dari halaman kosong), unggah filenya, lalu klik **Buat dan buka dokumen**:

![Unggah naskah DOCX di dialog Dokumen baru BantuDokumen](upload-dokumen-workspace.webp)

### 2. Minta Asisten Merapikan dan Menyiapkan PDF

Kamu bakal langsung masuk ke ruang kerja dengan **Asisten naskah** di sisi kiri dan **Pratinjau dokumen** di sisi kanan. Ketik saja permintaanmu di kolom **Pesan untuk asisten**, misalnya: "rapikan tata letak makalah ini biar sesuai pedoman kampus yang sudah saya unggah. Font, margin, spasi, dan penomoran tolong diseragamkan, lalu siapkan PDF-nya."

Asisten akan mengerjakan tata letaknya, termasuk daftar isi otomatis dan penomoran halaman, lalu hasilnya langsung muncul di pratinjau PDF sebelah kanan. Jadi kamu bisa cek halaman demi halaman dulu sebelum diunduh:

![Workspace BantuDokumen: Asisten naskah di kiri dan pratinjau PDF hasil yang sudah rapi di kanan](workspace-hasil-rapi.webp)

### 3. Unduh Hasil PDF

Kalau tampilannya sudah pas, klik **Unduh PDF** di kanan atas. Setelah muncul notifikasi **Dokumen PDF berhasil diekspor.**, file PDF sudah tersimpan dan siap dikumpulkan atau dicetak. Kalau suatu saat masih mau diedit lagi di Word, kamu juga bisa ambil versi Word-nya lewat tombol **Unduh DOCX**:

![Notifikasi Dokumen PDF berhasil diekspor di workspace BantuDokumen](unduh-pdf-bantudokumen.webp)

Catatan kecil sebelum mengunggah: pastikan judul bab dan subbab di file Word kamu memang sudah memakai style Heading. Daftar isi otomatis di BantuDokumen tetap membaca struktur heading yang sama seperti di Word.

## Catatan Etika dan Batasan

BantuDokumen hanya membantu merapikan tata letak `.docx` supaya mengikuti pedoman, seperti margin, font, spasi, dan penomoran halaman, sehingga file tetap rapi walau dibuka di komputer lain atau dicetak di printer berbeda. Untuk isi tulisan dan pemilihan kata, semuanya tetap kamu siapkan dan tulis sendiri sesuai etika akademik. Alat ini dipakai untuk mengurus format, bukan menggantikan proses menulis naskah.

## Penutup

Memang butuh sedikit usaha di awal untuk membiasakan diri pakai style Heading saat mulai mengetik. Tapi begitu terbiasa, urusan daftar isi nggak bakal bikin pusing lagi tiap kali ada revisi dari dosen. Tinggal pasang dari menu References, update tabel setiap habis mengubah isi, lalu ekspor ke PDF dan cek ulang sekilas sebelum dikumpulkan.
