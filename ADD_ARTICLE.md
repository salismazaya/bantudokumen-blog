# Panduan Penambahan Artikel (`ADD_ARTICLE.md`)

Dokumen ini adalah instruksi standar dan referensi teknis bagi **AI Agent** maupun kontributor manusia ketika membuat artikel baru di **BantuDokumen Blog**.

---

## 1. Konteks Singkat Proyek

| Properti | Nilai |
| --- | --- |
| Framework | **Go Hugo** (`>= v0.146.0`, proyek ini selaras dengan `v0.173.1`) |
| Tema | **PaperMod** via Hugo Modules (`github.com/adityatelange/hugo-PaperMod`) |
| Bahasa | Bahasa Indonesia (`locale = 'id-ID'`, `defaultContentLanguage = 'id'`) |
| Base URL (Dev) | `http://localhost:1313/` (`config/development/hugo.toml`) |
| Base URL (Prod) | `https://blog.bantudokumen.com/` (`config/production/hugo.toml`) |
| Domain Utama (Target Backlink) | `https://bantudokumen.com/` |
| Konfigurasi Utama | `config/_default/hugo.toml` (tidak ada `hugo.toml` di root) |
| Template Artikel | `archetypes/posts.md` |
| Lokasi Artikel | `content/posts/` |
| Output Pencarian | `public/index.json` (Fuse.js client-side search) |
| Rentang Heading ToC | `H2` sampai `H3` (`startLevel = 2`, `endLevel = 3`) |
| Raw HTML Markdown | **Nonaktif** (`markup.goldmark.renderer.unsafe = false`) |

---

## 2. Alur Kerja Standar AI Agent

Ikuti 5 langkah berikut secara berurutan setiap kali diminta membuat artikel baru.

### Langkah 1 — Tentukan Slug & Bentuk File

- **Aturan slug**:
  - Gunakan format `kebab-case`, huruf kecil ASCII (`a-z`, `0-9`, `-`).
  - Tanpa spasi, huruf kapital, garis bawah (`_`), atau simbol khusus.
  - Ringkas, jelas, dan deskriptif untuk SEO (contoh: `cara-menggabungkan-file-pdf`).
- **Pilih bentuk file**:
  - **File tunggal** (`content/posts/<slug>.md`) — gunakan untuk artikel teks tanpa gambar lokal khusus.
  - **Page Bundle** (`content/posts/<slug>/index.md` + file gambar di folder yang sama) — direkomendasikan bila artikel memiliki gambar cover atau ilustrasi lokal.

### Langkah 2 — Buat File dari Archetype

Jalankan dari root repositori:

```bash
# Opsi A: Artikel file tunggal
hugo new content posts/<slug>.md

# Opsi B: Artikel Page Bundle (untuk artikel dengan gambar lokal)
hugo new content posts/<slug>/index.md
```

Jika menggunakan **Page Bundle** dan perintah di atas tidak tersedia atau perlu membuat folder manual, buat direktori `content/posts/<slug>/` lalu salin struktur front matter dari `archetypes/posts.md` ke `content/posts/<slug>/index.md`.

### Langkah 3 — Isi Front Matter Sesuai Skema

Berikut adalah seluruh field dari `archetypes/posts.md` beserta aturan pengisiannya:

| Field | Tipe | Wajib | Default / Aturan Pengisian |
| --- | --- | :---: | --- |
| `title` | string | Ya | Judul artikel dalam Bahasa Indonesia yang jelas dan menarik (tanpa `#` di depan). |
| `date` | datetime (RFC3339) | Ya | Waktu pembuatan/publikasi dengan zona WIB `+07:00`, contoh: `2026-12-25T17:10:00+07:00`. |
| `draft` | boolean | Ya | Default `true`. **Ubah ke `false` hanya jika pengguna meminta artikel langsung diterbitkan.** |
| `description` | string | Ya | Deskripsi meta SEO & OpenGraph sepanjang **120–160 karakter**. |
| `summary` | string | Ya | Ringkasan singkat 1–2 kalimat yang tampil pada kartu daftar artikel dan indeks pencarian. |
| `tags` | array of string | Ya | 2–5 tag relevan yang konsisten (lihat bagian [Konvensi Taksonomi](#4-konvensi-taksonomi-categories--tags)). |
| `categories` | array of string | Ya | 1–2 kategori utama yang konsisten. |
| `author` | string | Ya | Default `"BantuDokumen"`. Ubah hanya jika pengguna menyebut penulis lain. |
| `ShowToc` | boolean | Opsional | Default `true` (menampilkan **Daftar isi** otomatis). |
| `tocOpen` | boolean | Opsional | Default `false` (Daftar isi tertutup secara bawaan; ubah `true` bila artikel panjang dan ingin langsung terbuka). |
| `ShowReadingTime` | boolean | Opsional | Default `true` (estimasi waktu baca berbahasa Indonesia). |
| `ShowBreadCrumbs` | boolean | Opsional | Default `true`. |
| `ShowPostNavLinks` | boolean | Opsional | Default `true` (tautan artikel Sebelumnya / Selanjutnya). |
| `canonicalURL` | string | Opsional | Kosongkan (`""`) untuk artikel asli. Isi hanya jika artikel adalah republish dari URL lain. |
| `cover.image` | string | Opsional | Nama file (untuk Page Bundle, mis. `"cover.webp"`) atau path relatif dari `static/` (mis. `"/images/posts/<slug>/cover.webp"`). Kosongkan (`""`) jika tidak ada gambar cover. |
| `cover.alt` | string | Jika ada cover | Teks alternatif deskriptif untuk aksesibilitas dan SEO. |
| `cover.caption` | string | Opsional | Keterangan singkat di bawah gambar cover. |
| `cover.relative` | boolean | Opsional | Set **`true`** jika gambar berada di folder Page Bundle yang sama (`content/posts/<slug>/cover.jpg`). Set **`false`** jika gambar berada di `static/images/...` atau berupa URL eksternal. |
| `cover.hidden` | boolean | Opsional | Default `true` di archetype agar slot kosong tidak tampil. **Ubah ke `false`** jika `cover.image` diisi agar cover tampil di artikel dan daftar home. |
| `cover.hiddenInList` | boolean | Opsional | Set **`false`** agar gambar cover muncul di daftar artikel beranda (home) dan arsip/taksonomi. |
| `cover.hiddenInSingle` | boolean | Opsional | Set **`false`** agar gambar cover muncul di halaman detail artikel. |
| `cta.hide` | boolean | Opsional | Default `false`. Ubah ke `true` hanya jika ingin menyembunyikan kotak CTA menuju `bantudokumen.com` pada artikel tertentu. |
| `cta.title` | string | Opsional | Judul khusus kotak CTA di bawah artikel. Jika dikosongkan (`""`), memakai default dari `config/_default/hugo.toml` (`params.cta.title`). |
| `cta.description` | string | Opsional | Deskripsi singkat kotak CTA. Kosongkan (`""`) untuk memakai default global. |
| `cta.buttonText` | string | Opsional | Label tombol CTA. Kosongkan (`""`) untuk memakai default global. |
| `cta.url` | string | Opsional | URL tujuan CTA (default `"https://bantudokumen.com/"`). Boleh di-override ke halaman spesifik di `bantudokumen.com` bila URL tersebut benar-benar ada/diberikan pengguna. |

> **Catatan**: PaperMod memakai `cover.hidden = true` sebagai nilai aman saat `cover.image` kosong. Saat menambahkan gambar cover nyata, pastikan `cover.image`, `cover.alt`, `cover.relative`, dan `cover.hidden: false` diatur dengan benar.

### Strategi Backlink & SEO ke Domain Utama (`https://bantudokumen.com/`)

Blog ini berfungsi sebagai pendukung *content marketing*, otoritas topik, dan sumber backlink alami ke domain utama **`https://bantudokumen.com/`**. Saat menulis artikel, patuhi aturan *white-hat SEO* berikut:

1. **Jumlah & Penempatan Wajar**: Sisipkan **1–3 tautan kontekstual alami** di dalam isi artikel (mis. 1 tautan di awal/tengah yang relevan dengan konteks masalah pembaca). Di bawah setiap artikel juga otomatis muncul kotak CTA dofollow ke `bantudokumen.com` melalui `layouts/_partials/extend_post_content.html`. Hindari menumpuk tautan berlebihan dalam satu paragraf.
2. **Variasi Anchor Text**: Campurkan anchor text secara natural dan tidak kaku:
   - *Branded*: `BantuDokumen`, `BantuDokumen.com`
   - *Partial-match / deskriptif*: `layanan pengelolaan dokumen di BantuDokumen`, `platform BantuDokumen untuk merapikan arsip`
   - Hindari mengulang *exact-match keyword* yang sama di setiap tautan atau setiap artikel.
3. **Deep Linking Tanpa Mengarang URL**: Jika pengguna memberikan URL halaman layanan/fitur spesifik di `https://bantudokumen.com/...`, arahkan tautan kontekstual dan `cta.url` ke halaman tersebut. **DILARANG mengarang atau menebak path URL** di `bantudokumen.com` yang belum dipastikan ada — gunakan `https://bantudokumen.com/` sebagai fallback aman.
4. **Atribut Link (Dofollow)**: Gunakan sintaks Markdown standar `[anchor text](https://bantudokumen.com/...)` agar menghasilkan tautan *dofollow* bersih tanpa `rel="nofollow"` atau `rel="sponsored"`.
5. **Parameter UTM**: Seluruh tautan klik menuju `https://bantudokumen.com/` menggunakan `?utm_source=bantudokumen-blog`. Template `layouts/_markup/render-link.html` dan `layouts/_partials/extend_post_content.html` juga otomatis menyisipkan `utm_source=bantudokumen-blog` (melalui `layouts/_partials/with-utm.html`) apabila tautan belum memilikinya.
6. **Internal Linking**: Jika sudah ada artikel relevan lain di `content/posts/`, tambahkan **1–2 tautan internal** ke `/posts/<slug>/` untuk memperkuat *topical authority* blog.

### Langkah 4 — Aturan Penulisan Konten Markdown

1. **Struktur Heading (Wajib)**
   - **DILARANG menggunakan `# H1`** di dalam body artikel karena PaperMod otomatis merender `title` sebagai `<h1>`.
   - Mulai sub-bagian utama dari `## H2`, dan sub-sub-bagian dari `### H3`.
   - Hanya `H2` dan `H3` yang otomatis masuk ke **Daftar isi (ToC)** sesuai konfigurasi `[markup.tableOfContents]`.
2. **Tanpa Raw HTML**
   - `markup.goldmark.renderer.unsafe = false` aktif di konfigurasi proyek. Tag HTML mentah (seperti `<div>`, `<br>`, `<iframe>`, `<script>`) akan diabaikan atau dihapus saat build.
   - Gunakan sintaks Markdown murni atau shortcode bawaan Hugo.
3. **Blok Kode**
   - Selalu cantumkan identifier bahasa (mis. ```` ```bash ````, ```` ```json ````, ```` ```toml ````, ```` ```text ````) agar syntax highlighting dan tombol `salin` bawaan PaperMod bekerja optimal.
4. **Gambar & Aset (Wajib Olah Cover dengan Vision)**
   - **Gambar pertama wajib menjadi cover artikel** agar otomatis tampil pada **link preview (`og:image`, `twitter:image` `summary_large_image`, Schema.org)**, **daftar artikel beranda (home)**, dan **halaman artikel**.
   - Untuk **Page Bundle** (direkomendasikan): simpan cover di `content/posts/<slug>/cover.jpg` (atau `.webp`), set `cover.image: "cover.jpg"`, `cover.relative: true`, `cover.hidden: false`, `cover.hiddenInList: false`, dan `cover.hiddenInSingle: false`. Jangan hanya menyimpan cover di `assets/images/` tanpa menyalin/mengolahnya ke Page Bundle atau `static/`.
   - **Langkah olah cover dengan vision**: koreksi orientasi EXIF (`ImageOps.exif_transpose`), inspeksi foto dengan *vision* (`read_file`, boleh memakai grid koordinat sementara di scratch), crop ke **`1200×630` (1.91:1)** dengan *angle*/komposisi terbaik (*headroom* alami, *rule of thirds*, tanpa potongan canggung atau tepi latar mengganggu), simpan sebagai **Baseline JPEG (`progressive=False`, < 300 KB)** agar kompatibel dengan preview WhatsApp, lalu verifikasi ulang hasil crop dengan *vision*.
   - Untuk gambar tambahan di dalam isi artikel: simpan di folder Page Bundle yang sama dan rujuk dengan `![Deskripsi gambar](nama-gambar.webp)`.
   - Selalu isi teks `alt` yang bermakna dan utamakan format ringan (`.webp` atau `.jpg` terkompresi).
5. **Gaya Penulisan & Struktur Artikel**
   - Gunakan Bahasa Indonesia yang jelas, ringkas, dan praktis.
   - **Gaya bahasa santai (agak gaul)**: sapa pembaca dengan "kamu", pakai kata sehari-hari (mis. "bikin", "nggak", "udah", "biar", "ribet"), dan hindari diksi kaku ala korporat atau template AI (mis. "simak panduan berikut", "praktis, efisien, dan profesional"). Tetap akurat dan jangan memaksakan slang pada istilah teknis atau nama tombol UI.
   - **Dilarang memakai em dash (`—`)** dan hindari pola bahasa AI yang berlebihan.
   - Struktur yang disarankan:
     - **Pendahuluan singkat** (1–2 paragraf menjelaskan masalah dan apa yang akan didapat pembaca).
     - **Isi utama** dengan `## H2` dan `### H3`, langkah bernomor, bullet point, atau tabel bila memperjelas.
     - **Penutup / Ringkasan** singkat di bagian akhir.

### Langkah 5 — Sinkronisasi `static/llms.txt` & Verifikasi Wajib

1. **Perbarui `static/llms.txt`** (wajib jika artikel berstatus `draft: false`):
   - Setiap kali menambah artikel baru yang terbit, mengedit judul/slug/ringkasan/isi utama artikel terbit, mengubah `draft: true` → `draft: false`, atau menghapus/mengembalikan artikel ke `draft: true`, perbarui bagian `## Artikel` di `static/llms.txt`:
     ```markdown
     - [Judul Artikel](https://blog.bantudokumen.com/posts/<slug>/): Ringkasan 1 kalimat yang akurat dan informatif.
     ```
   - **Jangan** mencantumkan artikel yang masih `draft: true` di `static/llms.txt`.

2. **Jalankan verifikasi build** sesuai status `draft` artikel:

- Jika artikel masih **`draft: true`**:
  ```bash
  rm -rf public && hugo --buildDrafts --gc --minify
  ```
- Jika artikel **`draft: false`** (siap terbit):
  ```bash
  rm -rf public && hugo --gc --minify
  ```

Pastikan seluruh pemeriksaan berikut lulus:

1. Build selesai dengan **exit code `0`**, **0 error**, dan **0 warning *deprecation***.
2. File `public/posts/<slug>/index.html` terbentuk.
3. Artikel terindeks di `public/index.json` (untuk fitur pencarian Fuse.js).
4. Halaman taksonomi terkait (`public/categories/.../index.html` dan `public/tags/.../index.html`) terbentuk.
5. Jalankan `git status` dan pastikan hanya file artikel (serta gambar miliknya, bila ada) yang ditambahkan/diubah — tidak ada file sementara atau artefak build (`public/`, `resources/_gen/`, `.hugo_build.lock`).

> Jika Anda baru saja menjalankan `hugo --buildDrafts` untuk menguji artikel `draft: true`, jangan biarkan artefak draft di `public/` mengganggu — meski `public/` diabaikan oleh Git, Anda dapat menjalankan kembali `hugo --gc --minify` agar `public/` mencerminkan kondisi produksi sebenarnya.

---

## 3. Contoh Lengkap Artikel Siap Pakai

### Contoh 1 — File Tunggal (`content/posts/cara-menata-arsip-digital.md`)

````markdown
---
title: 'Cara Menata Arsip Digital agar Mudah Dicari'
date: 2026-12-25T17:10:00+07:00
draft: true
description: "Panduan praktis menata folder, penamaan file, dan cadangan arsip digital supaya dokumen penting selalu cepat ditemukan."
summary: "Langkah sederhana menyusun struktur folder dan aturan penamaan file untuk arsip digital yang rapi."
tags: ["arsip-digital", "manajemen-dokumen", "produktivitas"]
categories: ["Panduan"]
author: "BantuDokumen"
ShowToc: true
tocOpen: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
canonicalURL: ""
cover:
  image: ""
  alt: ""
  caption: ""
  relative: false
  hidden: true
cta:
  hide: false
  title: ""
  description: ""
  buttonText: ""
  url: "https://bantudokumen.com/?utm_source=bantudokumen-blog"
---

Menemukan dokumen penting di tengah ratusan file sering memakan waktu jika tidak memiliki sistem pengarsipan yang konsisten. Berikut langkah praktis dari [BantuDokumen](https://bantudokumen.com/?utm_source=bantudokumen-blog) untuk merapikan arsip digital Anda.

## Susun Struktur Folder Utama

Batasi kedalaman folder maksimal 3–4 tingkat agar navigasi tetap cepat.

### Contoh Hierarki Folder

```text
Dokumen/
├── 01-Keuangan/
├── 02-Legal/
├── 03-Pekerjaan/
└── 99-Arsip/
```

## Terapkan Aturan Penamaan File

Gunakan pola yang seragam agar file otomatis terurut secara kronologis:

```text
YYYY-MM-DD_kategori_deskripsi-singkat.pdf
```

Contoh penerapan:

- `2026-12-25_invoice_langganan-hosting.pdf`
- `2026-12-20_kontrak_kerja-sama-klien.pdf`

## Jadwalkan Pencadangan Berkala

Simpan minimal satu salinan cadangan di penyimpanan awan tepercaya atau media eksternal terenkripsi.

## Penutup

Dengan struktur folder sederhana dan pola penamaan yang konsisten, dokumen penting dapat ditemukan dalam hitungan detik saat dibutuhkan.
````

### Contoh 2 — Page Bundle dengan Gambar Cover (`content/posts/panduan-kompres-pdf/index.md`)

Struktur folder:

```text
content/posts/panduan-kompres-pdf/
├── index.md
└── cover.webp
```

Bagian front matter `index.md`:

```markdown
---
title: 'Panduan Kompres File PDF Tanpa Mengorbankan Keterbacaan'
date: 2026-12-25T17:15:00+07:00
draft: true
description: "Cara mengecilkan ukuran file PDF agar mudah dikirim lewat email sambil menjaga teks dan gambar tetap tajam."
summary: "Tips praktis memperkecil ukuran PDF tanpa membuat teks buram atau sulit dibaca."
tags: ["pdf", "kompresi", "dokumen"]
categories: ["Tips & Trik"]
author: "BantuDokumen"
ShowToc: true
tocOpen: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
canonicalURL: ""
cover:
  image: "cover.webp"
  alt: "Ilustrasi kompresi ukuran dokumen PDF"
  caption: "Ilustrasi: optimasi ukuran file PDF"
  relative: true
  hidden: false
cta:
  hide: false
  title: "Butuh Pengelolaan Dokumen Lebih Cepat?"
  description: "Pelajari bagaimana BantuDokumen membantu merapikan alur kerja dokumen Anda."
  buttonText: "Buka BantuDokumen.com"
  url: "https://bantudokumen.com/?utm_source=bantudokumen-blog"
---

File PDF berukuran besar sering gagal diunggah ke formulir online atau melebihi batas lampiran email. Anda juga dapat memanfaatkan solusi dari [BantuDokumen.com](https://bantudokumen.com/?utm_source=bantudokumen-blog) untuk membantu alur kerja dokumen sehari-hari.

## Pilih Tingkat Kompresi yang Sesuai

Sesuaikan resolusi gambar dengan kebutuhan dokumen: teks saja, presentasi, atau arsip cetak.

### Rekomendasi Resolusi

- **Email / Web**: 72–150 DPI
- **Cetak standar**: 300 DPI

## Penutup

Selalu periksa ulang hasil kompresi sebelum mengirim dokumen resmi agar setiap halaman tetap terbaca jelas.
```

---

## 4. Konvensi Taksonomi (`categories` & `tags`)

Jaga konsistensi taksonomi di seluruh blog agar halaman `/categories/` dan `/tags/` tetap rapi:

- **Kategori (`categories`)** — gunakan 1–2 kategori utama dengan Title Case:
  - `Panduan` — tutorial langkah demi langkah.
  - `Tips & Trik` — saran cepat dan optimasi alur kerja.
  - `Produktivitas` — kebiasaan, manajemen waktu, dan sistem kerja.
  - `Pembaruan` — pengumuman fitur atau catatan rilis BantuDokumen.
  *(Periksa artikel yang sudah ada di `content/posts/` terlebih dahulu sebelum membuat kategori baru.)*
- **Tag (`tags`)** — gunakan 2–5 tag spesifik dalam huruf kecil `kebab-case`:
  - Baik: `["pdf", "arsip-digital", "manajemen-dokumen"]`.
  - Hindari duplikat variasi penulisan seperti `"PDF"` vs `"pdf"`, atau `"Dokumen Digital"` vs `"dokumen-digital"`.

---

## 5. Batasan & Larangan (Guardrails untuk AI Agent)

Saat tugas hanya menambahkan atau menyunting artikel:

- **JANGAN** mengubah file di `config/`, `archetypes/`, `layouts/_partials/extend_post_content.html`, `layouts/_partials/extend_head.html`, `layouts/robots.txt`, `assets/css/extended/cta.css`, `content/archives.md`, `content/search.md`, atau `.github/workflows/hugo.yaml`.
- **JANGAN** membuat file `hugo.toml` di root repositori (Hugo akan mengabaikan folder `config/`).
- **JANGAN** mengubah `draft: true` menjadi `draft: false` kecuali pengguna secara eksplisit meminta artikel langsung diterbitkan.
- **JANGAN** memasukkan raw HTML ke dalam body Markdown (`unsafe = false`).
- **JANGAN** meninggalkan file uji sementara (seperti `_test.md`) di dalam `content/posts/`.
- **JANGAN** meng-commit folder `public/`, `resources/_gen/`, atau file `.hugo_build.lock`.

---

## 6. Checklist Akhir AI Agent

Sebelum melapor ke pengguna, pastikan semua poin berikut sudah terpenuhi:

- [ ] Slug file memakai `kebab-case` huruf kecil tanpa spasi/simbol.
- [ ] Front matter lengkap sesuai `archetypes/posts.md` (`title`, `date` `+07:00`, `draft`, `description` 120–160 karakter, `summary`, `tags`, `categories`, `author`).
- [ ] Jika menggunakan gambar: gambar pertama sudah diolah menjadi cover **`1200×630`** (koreksi EXIF + cari *angle* terbaik & verifikasi ulang via *vision*), disimpan dalam **Page Bundle**, dengan `cover.alt` terisi, `cover.relative: true`, `cover.hidden: false`, `cover.hiddenInList: false`, dan `cover.hiddenInSingle: false`.
- [ ] Tidak ada `# H1` di body; sub-bagian memakai `## H2` dan `### H3`.
- [ ] Gaya bahasa santai akrab ("kamu", kata sehari-hari), bukan bahasa kaku/template AI; istilah teknis dan nama tombol UI tetap ditulis apa adanya.
- [ ] Tidak ada raw HTML; semua blok kode memiliki identifier bahasa.
- [ ] Terdapat 1–3 tautan kontekstual *dofollow* alami menuju `https://bantudokumen.com/` (tanpa mengarang path URL dan tanpa `rel="nofollow"`), serta `cta.*` sudah sesuai.
- [ ] Jika artikel berstatus `draft: false` (atau mengedit/menghapus artikel terbit), `static/llms.txt` sudah diperbarui agar selalu sinkron (tanpa mencantumkan artikel `draft: true`).
- [ ] Build Hugo (`--buildDrafts` untuk draft atau tanpa flag untuk published) selesai dengan exit code `0`, 0 error, dan 0 warning *deprecation*.
- [ ] `public/posts/<slug>/index.html`, entri di `public/index.json`, serta halaman kategori/tag terkait terbentuk.
- [ ] `git status` bersih dari file sementara dan artefak build.
