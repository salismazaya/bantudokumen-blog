# AGENTS.md — Instruksi AI Agent untuk BantuDokumen Blog

Repositori ini adalah **BantuDokumen Blog** (`https://blog.bantudokumen.com/`), dibangun menggunakan **Go Hugo (`v0.173.1`)** dan tema **PaperMod** via Hugo Modules.

## Konteks Proyek

- **Konfigurasi multi-environment**: `config/_default/hugo.toml`, `config/development/hugo.toml` (`http://localhost:1313/`), dan `config/production/hugo.toml` (`https://blog.bantudokumen.com/`).
- **Bahasa**: Bahasa Indonesia (`locale = 'id-ID'`, `defaultContentLanguage = 'id'`).
- **Tujuan SEO & Backlink**: Mendukung *content marketing* dan backlink *dofollow* alami menuju domain utama **`https://bantudokumen.com/`**.
- **Kebijakan Search & AI**: Produksi mengizinkan pengindeksan mesin pencari (`search=yes`), pengambilan/grounding AI (`ai-input=yes`), dan pelatihan model AI (`ai-train=yes`) melalui `layouts/robots.txt`, serta menyediakan indeks terkurasi di `static/llms.txt`.

## Aturan Wajib Artikel (`content/posts/`)

1. Ikuti panduan lengkap di [ADD_ARTICLE.md](./ADD_ARTICLE.md) (penamaan slug `kebab-case`, skema front matter sesuai `archetypes/posts.md`, Markdown murni tanpa `# H1` dan tanpa raw HTML, 1–3 backlink *dofollow* alami ke `https://bantudokumen.com/?utm_source=bantudokumen-blog`, serta blok `cta`). Seluruh tautan klik menuju `https://bantudokumen.com/` menggunakan `?utm_source=bantudokumen-blog` (otomatis disisipkan oleh `layouts/_markup/render-link.html` dan `layouts/_partials/extend_post_content.html` melalui `layouts/_partials/with-utm.html`), sementara Schema.org `sameAs` dan `static/llms.txt` tetap memakai URL bersih tanpa UTM.
2. **WAJIB Sinkronisasi `static/llms.txt` Setiap Mengelola Artikel**:
   Setiap kali AI Agent:
   - menambah artikel baru yang diterbitkan (`draft: false`),
   - **mengedit** artikel yang sudah terbit (judul, slug, ringkasan, atau isi utama),
   - mengubah status `draft: true` menjadi `draft: false`, atau
   - menghapus / mengembalikan artikel terbit menjadi `draft: true`,

   **wajib** ikut memperbarui bagian `## Artikel` di `static/llms.txt` dalam perubahan yang sama:
   - Format entri:
     ```markdown
     - [Judul Artikel](https://blog.bantudokumen.com/posts/<slug>/): Ringkasan 1 kalimat yang akurat dan informatif.
     ```
   - **Jangan** mencantumkan artikel yang masih berstatus `draft: true` ke dalam `static/llms.txt`.
   - Jika artikel dihapus atau diubah kembali menjadi `draft: true`, hapus entrinya dari `static/llms.txt`.
3. **WAJIB Mengolah Gambar Pertama Menjadi Cover Artikel (dengan Vision)**:
   - Setiap artikel yang menyertakan foto/gambar wajib menjadikan gambar pertama sebagai **cover artikel** yang tampil di **link preview (`og:image`, `twitter:image`, Schema.org)**, **daftar artikel di beranda (home)**, dan **halaman artikel**.
   - Gunakan struktur **Page Bundle** (`content/posts/<slug>/index.md` + `cover.jpg` / `cover.webp`) dengan konfigurasi front matter:
     ```yaml
     cover:
       image: "cover.jpg"
       alt: "Deskripsi singkat subjek gambar"
       caption: "Keterangan gambar (opsional)"
       relative: true
       hidden: false
       hiddenInList: false
       hiddenInSingle: false
     ```
     *(Jangan menaruh cover hanya di `assets/images/` tanpa Page Bundle/`static/` karena `og:image` PaperMod membutuhkan path publik yang valid.)*
   - **Prosedur Olah Cover & Pencarian Angle Terbaik dengan Vision**:
     1. Koreksi orientasi EXIF terlebih dahulu (`ImageOps.exif_transpose`) agar foto kamera tidak miring/terbalik.
     2. Inspeksi foto secara visual menggunakan **vision** (`read_file` pada gambar, bila perlu dengan bantuan grid koordinat sementara di scratch) untuk mengidentifikasi subjek utama (wajah, mata, arah pandangan, atau objek fokus) dan elemen latar yang mengganggu.
     3. Crop ke rasio standar cover & link preview **`1200×630` (1.91:1)** dengan *angle* dan komposisi terbaik: jaga *headroom* alami, letakkan mata/subjek di dekat garis *rule of thirds*, hindari memotong wajah/tangan secara canggung, dan bersihkan tepi latar yang mengganggu.
     4. Simpan sebagai **Baseline JPEG (`progressive=False`, ukuran < 300 KB)** agar kompatibel dengan crawler preview WhatsApp dan Meta (hindari *progressive JPEG*).
     5. **Verifikasi ulang hasil crop secara visual dengan vision** (`read_file` pada `cover.jpg`) sebelum menyelesaikan tugas; perbaiki crop jika sudut atau proporsinya belum optimal.
     6. Pastikan build produksi menampilkan `<figure class="entry-cover">` di halaman beranda (`public/index.html`), halaman artikel, serta `og:image`, `og:image:secure_url`, `og:image:type`, `og:image:width`, `og:image:height`, `og:image:alt`, & `twitter:image` (`summary_large_image`) mengarah ke file cover yang benar-benar ada di `public/`.

## Verifikasi Wajib

Sebelum melaporkan tugas selesai:

1. Jalankan build produksi bersih:
   ```bash
   rm -rf public && hugo --gc --minify
   ```
   *(Gunakan `hugo --buildDrafts --gc --minify` hanya saat menguji artikel `draft: true`, lalu jalankan ulang build produksi tanpa `--buildDrafts`.)*
2. Pastikan build selesai dengan exit code `0`, 0 error, dan 0 warning *deprecation*.
3. Pastikan `public/robots.txt`, `public/llms.txt`, `public/sitemap.xml`, `public/index.json`, dan halaman artikel terkait terbentuk serta sesuai perubahan.
4. Periksa `git status` agar tidak ada file sementara yang tertinggal.

## Batasan & Guardrails

- **JANGAN** membuat file `hugo.toml` di root repositori (Hugo akan mengabaikan folder `config/`).
- **JANGAN** mengubah `layouts/robots.txt` menjadi memblokir mesin pencari atau AI training (`search=yes, ai-input=yes, ai-train=yes` harus tetap aktif di lingkungan produksi).
- **JANGAN** meng-commit folder `public/`, `resources/_gen/`, atau file `.hugo_build.lock`.
- **JANGAN** mengubah `config/`, `archetypes/`, `layouts/`, `assets/`, atau `.github/workflows/hugo.yaml` saat tugas hanya menambahkan atau menyunting artikel (kecuali diminta eksplisit oleh pengguna).
- **JANGAN** mengubah `draft: true` menjadi `draft: false` tanpa permintaan eksplisit dari pengguna.
