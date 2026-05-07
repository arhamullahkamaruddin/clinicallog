# Clinical Log - Hugo Version

Project ini merupakan hasil konversi dari HTML/CSS/Bootstrap statis ke struktur Hugo.

## Cara menjalankan

```bash
hugo server
```

Lalu buka alamat yang ditampilkan oleh Hugo, biasanya `http://localhost:1313/`.

## Build production

```bash
hugo --minify
```

Output akan dibuat di folder `public/`.

## Struktur penting

- `content/` berisi halaman Hugo.
- `layouts/` berisi template dasar dan partial.
- `static/assets/` berisi CSS, JS, gambar, font, dan file asset bawaan dari project lama.
- `hugo.toml` berisi konfigurasi Hugo.

## Mapping halaman

- `daftar.html` -> `/daftar/`
- `detail-panduan.html` -> `/detail-panduan/`
- `fitur.html` -> `/fitur/`
- `index.html` -> `/`
- `kebijakan-privasi.html` -> `/kebijakan-privasi/`
- `kontak-kami.html` -> `/kontak-kami/`
- `login.html` -> `/login/`
- `panduan.html` -> `/panduan/`
- `syarat-ketentuan.html` -> `/syarat-ketentuan/`

## Catatan

- Tampilan asli dipertahankan semirip mungkin.
- Path asset diubah dari `assets/...` menjadi `/assets/...`.
- Link antar halaman `.html` diubah menjadi URL Hugo seperti `/fitur/`, `/panduan/`, dan seterusnya.
