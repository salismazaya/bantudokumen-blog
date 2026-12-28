---
title: 'Cara Bikin Halaman Landscape di Word buat Tabel Lebar'
date: 2026-12-28T08:55:00+07:00
draft: false
description: "Tabel lebar kepotong di halaman portrait? Pisahkan halaman tabel pakai section break, atur landscape cuma di bagian itu, jaga nomor halaman, lalu ekspor PDF."
summary: "Halaman landscape di Word bukan setelan satu dokumen. Pakai section break biar cuma halaman tabel yang miring, penomoran tetap nyambung sampai PDF."
tags: ["word", "landscape", "docx", "panduan", "bantudokumen"]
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
  alt: "Ilustrasi halaman landscape Word dengan tabel lebar dan halaman portrait setelahnya"
  caption: "Hanya halaman tabel yang miring, halaman lain tetap portrait dan nomornya nyambung."
  relative: true
  hidden: false
  hiddenInList: false
  hiddenInSingle: false
cta:
  hide: false
  title: "Pedoman Kampus Minta Lampiran Landscape?"
  description: "Unggah pedoman dan naskah Word kamu, lalu minta BantuDokumen mengurus orientasi halaman, margin, dan penomorannya sampai jadi PDF."
  buttonText: "Buka BantuDokumen.com"
  url: "https://bantudokumen.com/?utm_source=bantudokumen-blog"
---

Tabelnya udah rapi, kolomnya lengkap, eh pas dicetak kolom paling kanan malah kepotong karena halaman nggak muat. Solusi cepatnya tentu putar halaman jadi landscape, tapi kalau asal klik Orientation di Word, semua halaman ikut miring. Cover jadi miring, bab pembuka juga miring.

Biar cuma halaman tabel yang landscape dan halaman lainnya tetap portrait, kamu perlu misahin naskah pakai section break dulu. Di artikel ini alurnya lengkap: dari bikin section break, ngatur orientasi cuma di halaman tabel, balik lagi ke portrait, ngecek nomor halaman, sampai ekspor jadi PDF.

## Kenapa Cuma Halaman Tabel yang Miring

Word menyimpan ukuran kertas dan orientasi di level section, bukan di level halaman. Kalau semua naskah masih ada di satu section, perintah **Layout** > **Orientation** > **Landscape** cuma punya dua pilihan: seluruh dokumen ikut berubah, atau nggak ada yang berubah sama sekali. Karena itu, batas antara halaman portrait dan landscape harus dibikin eksplisit pakai section break.

Begitu tiap bagian punya section sendiri, orientasi, margin, dan footer bisa diatur per bagian. Struktur yang dipakai di contoh ini seperti ini:

```text
Section 1 (portrait)  : cover + BAB I
Section 2 (landscape) : tabel lebar
Section 3 (portrait)  : BAB IV penutup
```

### Lihat Dulu Masalahnya

Kira-kira seperti ini yang kejadian kalau tabel tujuh kolom dipaksa muat di halaman portrait. Teks masih kebaca sampai kolom Pretest, habis itu kolom Posttest dan Keterangan hilang di balik tepi halaman:

![Tabel tujuh kolom di halaman portrait, kolom Posttest dan Keterangan terpotong di tepi kanan](sebelum-tabel-kepotong.webp)

## 1. Taruh Section Break Sebelum Tabel

Langkah pertama adalah memberi batas di halaman sebelum tabel mulai.

1. Klik di akhir paragraf terakhir sebelum tabel. Kalau posisi kursor masih di baris kosong bekas pencetan Enter berulang, pindahkan ke ujung teks yang beneran.
2. Buka tab **Layout**, lalu klik **Breaks** di grup Page Setup.
3. Pilih **Next Page**.

Word akan bikin halaman baru untuk tabelnya dan menyisipkan section break di batas itu. Biar kelihatan di mana batasnya, aktifkan tombol **¶** (Show/Hide) di tab **Home**. Nanti muncul tulisan *Section Break (Next Page)* di antara dua halaman.

Jangan pakai **Ctrl+Enter** atau **Insert** > **Page Break** buat ini. Page break cuma mindahin halaman, section-nya tetap satu. Kalau nanti kamu klik Landscape, seluruh dokumen bakal ikut miring.

## 2. Ubah Bagian Tabel Jadi Landscape

Section sudah siap, sekarang giliran orientasinya.

1. Klik di dalam halaman yang berisi tabel, tepat setelah section break tadi.
2. Buka **Layout** > **Orientation** > **Landscape**.
3. Kalau muncul jendela **Page Setup** dan ada pilihan **Apply to**, pilih **This section**, bukan **Whole document**, lalu klik **OK**.
4. Cek marginnya. Halaman yang sudah diputar sering ninggalin margin kiri-kanan 3 cm yang bikin area tabel jadi sempit. Buka **Layout** > **Margins** > **Custom Margins**, set kiri-kanan 2,5 cm dan atas-bawah 2 cm, pilih **Apply to: This section**, lalu **OK**.
5. Rapikan tabelnya: klik tabel, buka tab **Layout** di kelompok Table Tools, pilih **AutoFit** > **AutoFit Window** kalau mau kolom menyesuaikan lebar halaman. Biar judul kolom kebawa kalau tabelnya kepanjangan ke halaman berikutnya, blok baris pertama lalu klik **Repeat Header Rows**.

Hasilnya semua tujuh kolom masuk utuh, plus masih ada sisa ruang di kanan-kiri:

![Halaman landscape dengan tabel tujuh kolom utuh dan nomor halaman 3 di bagian bawah](sesudah-halaman-landscape.webp)

## 3. Balik Lagi ke Portrait Buat Bab Berikutnya

Bagian setelah tabel juga harus dikunci supaya orientasinya balik normal. Caranya sama, tinggal diulang di ujung tabel.

1. Klik di akhir tabel, misalnya di paragraf keterangan *Sumber: Data primer, 2026* di bawahnya.
2. Klik **Layout** > **Breaks** > **Next Page**.
3. Di halaman baru itu, klik **Layout** > **Orientation** > **Portrait**.
4. Kalau muncul pilihan **Apply to**, pilih **This section**. Set margin kiri 4 cm atau 3 cm sesuai pedoman kampus, tetap pakai **This section**.

Di contoh ini, setelah halaman landscape, naskah balik ke halaman portrait dengan judul bab dan teks biasa:

![Halaman portrait BAB IV PENUTUP setelah halaman landscape, nomor halaman 4 di footer](sesudah-kembali-portrait.webp)

## 4. Jaga Nomor Halaman dan Footer Tetap Nyambung

Bagian ini yang paling sering bikin panik. Habis nambah section, tiba-tiba nomor halaman di halaman landscape hilang atau lompat angka. Penyebabnya hampir selalu footer tiap section yang belum nyambung.

- Section baru biasanya otomatis mewarisi footer section sebelumnya. Di tab **Header & Footer**, tombol **Link to Previous** yang nyala artinya footer-nya ikut halaman sebelumnya, jadi nomornya lanjut tanpa perlu diapa-apain.
- Kalau nomor di halaman landscape hilang, klik dua kali area footer halaman tersebut, lalu nyalakan **Link to Previous**. Kalau kamu memang mau footer yang beda, matikan tombol itu lalu pasang ulang nomor lewat **Insert** > **Page Number** > **Bottom of Page**.
- Jangan centang **Different First Page** di section landscape. Halaman pertama section itu adalah halaman tabel itu sendiri, jadi kalau opsi ini nyala, nomor halaman tabelnya malah nggak muncul.
- Kalau pedoman kampus minta halaman awal pakai romawi (i, ii, iii) dan BAB I mulai dari 1, atur lewat **Insert** > **Page Number** > **Format Page Numbers**. Pilih format angka atau romawi, lalu isi **Start at**. Langkah detailnya ada di artikel [Cara Bikin Daftar Isi Otomatis di Word](/posts/cara-bikin-daftar-isi-otomatis-word/).
- Setelah semua section beres, jangan lupa update daftar isi: klik kotaknya, klik **Update Table**, pilih **Update page numbers only** kalau cuma nomor yang bergeser.

Di contoh ini halaman BAB I tetap dapat nomor 2 walaupun setelahnya ada halaman landscape:

![Halaman BAB I portrait dengan nomor halaman 2 di footer](sesudah-isi-portrait.webp)

## 5. Ekspor Jadi PDF dari Word

Kalau orientasi dan nomor halaman sudah pas, langsung ekspor ke PDF biar tampilannya nggak berubah waktu dikumpulkan atau dicetak.

1. Buka **File** > **Save As**, bisa juga lewat **File** > **Export** > **Create PDF/XPS**.
2. Di bagian **Save as type**, pilih **PDF (*.pdf)**.
3. Klik **Options**, centang **Best for printing**, lalu centang **Create bookmarks using: Headings**. Klik **OK**.
4. Klik **Publish** atau **Save**.
5. Buka file PDF-nya dan cek: halaman tabel harus miring penuh, halaman sesudahnya balik portrait, nomor halaman urut dari 1 sampai akhir, dan panel bookmark menampilkan judul bab.

Kalau kamu pakai LibreOffice Writer, menunya di **File** > **Export As** > **Export as PDF**. Di tab **General**, centang **Export bookmarks** biar struktur heading ikut kebawa, lalu klik **Export**.

Halaman landscape di PDF final kelihatan seperti ini, tabel utuh dan nomor halaman 3 tetap di tempatnya:

![Halaman landscape di file PDF final dengan tabel utuh dan nomor halaman 3](hasil-pdf-akhir.webp)

## Kalau Pedoman Kampus Minta Lampiran Landscape

Ngerjain section break satu per satu di Word sebenarnya bisa kok. Tapi kalau naskahnya udah puluhan halaman, pedomannya minta lampiran landscape, penomoran romawi di awal, dan kamu lagi kejar deadline, ngatur sendiri bisa makan waktu. Di kondisi seperti itu, [BantuDokumen](https://bantudokumen.com/) bisa bantu nyusun layout `.docx` sesuai file pedoman kampus yang kamu unggah, termasuk orientasi halaman, margin, dan penomorannya. Naskah berantakan yang belum pernah dirapikan juga bisa masuk lewat alur [Cara Memperbaiki DOCX yang Berantakan](/posts/cara-memperbaiki-docx-berantakan/).

Alurnya singkat saja.

### 1. Masuk dan Buat Dokumen Baru

Buka [bantudokumen.com](https://bantudokumen.com/), lalu klik tombol **Masuk** di kanan atas. Beranda situsnya kelihatan seperti ini:

![Beranda BantuDokumen dengan ajakan mencoba sekarang dan ringkasan format naskah](beranda-bantudokumen.webp)

Di halaman masuk ada tab **Masuk** dan **Buat akun** kalau kamu belum punya akun:

![Halaman masuk BantuDokumen dengan tab Masuk dan Buat akun](halaman-masuk-bantudokumen.webp)

Setelah masuk, klik **Dokumen baru**, isi judul makalahnya, lalu pilih jenis dokumen yang sesuai. Kalau naskah Word-nya sudah jadi dan tinggal dirapikan, pilih **Perbaiki Dokumen**. Di tahap berikutnya pilih **Ya** untuk mengunggah pedoman kampus, lalu upload file PDF atau DOCX-nya:

![Dialog Dokumen baru BantuDokumen dengan unggahan pedoman kampus](unggah-pedoman-kampus.webp)

Terakhir unggah naskah `.docx` kamu dan klik **Buat dan buka dokumen**.

### 2. Minta Asisten Merapikan Orientasi Halaman

Di ruang kerja, ketik permintaanmu di kolom **Pesan untuk asisten**, misalnya: "rapikan tata letak makalah ini sesuai pedoman yang sudah saya unggah. Halaman tabel di BAB III tolong jadikan landscape, halaman lain tetap portrait, dan nomor halamannya jangan putus. Siapkan PDF-nya."

Asisten akan mengerjakan layout-nya, masukin section dan orientasi yang sesuai, lalu hasilnya muncul di panel **Pratinjau dokumen** sebelah kanan:

![Workspace BantuDokumen dengan Asisten naskah dan pratinjau PDF di kanan](workspace-hasil-rapi.webp)

### 3. Unduh PDF

Kalau pratinjaunya sudah pas, klik **Unduh PDF** di kanan atas. Setelah notifikasi **Dokumen PDF berhasil diekspor.** muncul, file PDF-nya siap dikumpulkan atau dicetak. Kalau masih mau diedit manual di Word, tombol **Unduh DOCX** juga tersedia:

![Notifikasi Dokumen PDF berhasil diekspor di workspace BantuDokumen](unduh-pdf-bantudokumen.webp)

## Masalah yang Sering Kejadian

### Semua Halaman Ikut Jadi Landscape

Berarti waktu klik **Orientation**, yang dipilih **Whole document**, atau seluruh naskah masih satu section. Undo dulu, lalu ulangi dengan section break di depan tabel seperti langkah pertama. Kalau terlanjur semua miring, klik halaman yang seharusnya portrait, pilih **Orientation** > **Portrait**, dan pastikan ada section break di batasnya.

### Halaman Landscape Muncul Dua Halaman atau Ada Halaman Kosong

Biasanya ada section break dobel, atau baris kosong bekas Enter yang nyangkut setelah section break. Aktifkan **¶** di tab **Home**, cari tulisan *Section Break (Next Page)* yang dobel, lalu hapus salah satunya.

### Nomor Halaman Hilang di Halaman Landscape

Cek footer halaman itu: kemungkinan **Link to Previous** mati, atau **Different First Page** nyala di section tersebut. Nyalakan atau matikan sesuai kebutuhan, lalu pastikan field nomor halaman masih ada di footer.

### Tabel Masih Kepotong Walau Sudah Landscape

Kolomnya mungkin masih pakai lebar tetap yang kebablasan. Klik tabel, pilih **AutoFit** > **AutoFit Window**, lalu turunkan ukuran font tabel jadi 10 pt atau 9 pt biar lega. Spasi di dalam sel juga bisa diatur 1 baris supaya barisnya nggak tinggi-tinggi.

## Catatan Etika dan Batasan

BantuDokumen hanya membantu menyusun layout `.docx` biar sesuai pedoman: ukuran kertas, orientasi, margin, font, spasi, dan penomoran halaman. Cocok buat kamu yang pengin naskahnya portabel, jadi tampilannya nggak berubah waktu dibuka di komputer lain atau dicetak di printer berbeda. Untuk isi dan pilihan kata, semuanya tetap kamu siapkan dan ketik sendiri sesuai etika akademik. Alat ini ngurus format, bukan nulis naskah.

## Penutup

Kuncinya cuma satu: orientasi halaman di Word itu urusan section, bukan urusan satu halaman. Begitu batas halaman tabel dikasih section break, kamu bebas muter halaman tabel ke landscape, balik lagi ke portrait buat bab sesudahnya, dan nomor halaman tetap jalan asal footer-nya nyambung. Terakhir, ekspor ke PDF dan cek ulang halaman tabelnya sebelum dikumpulkan.
