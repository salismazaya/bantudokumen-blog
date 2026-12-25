# BantuDokumen Blog

Blog statis **BantuDokumen** yang dibangun menggunakan [Go Hugo](https://gohugo.io/) dan tema [PaperMod](https://github.com/adityatelange/hugo-PaperMod) melalui Hugo Modules. Blog ini juga dirancang sebagai pendukung *content marketing*, SEO, dan backlink *dofollow* alami menuju domain utama [`https://bantudokumen.com/`](https://bantudokumen.com/) melalui tautan sitewide (header, homepage, `rel="me"` social icon, footer, dan Schema.org `Organization.sameAs`) serta kotak CTA di akhir setiap artikel (`layouts/_partials/extend_post_content.html` & `assets/css/extended/cta.css`).

## Prasyarat

- **Hugo** `>= v0.146.0` (saat ini selaras dengan `v0.173.1`)
- **Go** (digunakan oleh Hugo Modules untuk mengelola tema PaperMod)

## Struktur Konfigurasi Multi-Environment

Konfigurasi dipisah di dalam direktori `config/` tanpa file `hugo.toml` di root proyek:

- `config/_default/hugo.toml` — konfigurasi utama bersama (judul, Bahasa Indonesia, modul PaperMod, menu, taksonomi, pencarian, ToC, Reading Time, dan SEO).
- `config/development/hugo.toml` — otomatis digunakan saat `hugo server` (`baseURL = 'http://localhost:1313/'`).
- `config/production/hugo.toml` — otomatis digunakan saat build produksi `hugo` (`baseURL = 'https://blog.bantudokumen.com/'`).

## Perintah Sehari-hari

### 1. Pengembangan Lokal

Menjalankan server lokal termasuk artikel berstatus `draft: true`:

```bash
hugo server -D
```

Buka `http://localhost:1313/` di browser.

### 2. Membuat Artikel Baru

Membuat file artikel baru menggunakan template `archetypes/posts.md`:

```bash
hugo new content posts/judul-artikel.md
```

Ubah `draft: true` menjadi `draft: false` saat artikel siap diterbitkan.

Untuk panduan lengkap penulisan artikel, skema front matter, aturan Markdown/gambar, serta instruksi khusus bagi AI Agent, lihat [ADD_ARTICLE.md](./ADD_ARTICLE.md).

### 3. Build Produksi

Membangun situs statis ke direktori `public/` menggunakan `baseURL` produksi (`https://blog.bantudokumen.com/`):

```bash
hugo --gc --minify
```

### 4. Memperbarui Tema PaperMod

```bash
hugo mod get -u && hugo mod tidy
```

## Deploy ke GitHub Pages & Custom Domain

Repositori ini sudah dilengkapi workflow GitHub Actions di `.github/workflows/hugo.yaml` yang berjalan otomatis setiap kali ada `push` ke branch `main`.

Langkah aktivasi di GitHub & DNS:

1. Di repositori GitHub, buka **Settings → Pages → Build and deployment → Source**, lalu pilih **GitHub Actions**.
2. Pada bagian **Custom domain**, masukkan `blog.bantudokumen.com`, simpan, lalu aktifkan **Enforce HTTPS**.
3. Di penyedia DNS domain `bantudokumen.com`, tambahkan record `CNAME`:
   - **Type**: `CNAME`
   - **Name / Host**: `blog`
   - **Target / Value**: `<username>.github.io`
