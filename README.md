# NGULIK AI — Website Pelatihan AI & Agentic AI (Sidoarjo)

Website statis (HTML + CSS + JS inline, tanpa build step) untuk pelatihan **AI & Agentic AI** NGULIK AI.

- Domain: https://ngulikai.web.id
- WhatsApp: +62 896-7471-5141
- Lokasi offline: Sidoarjo, Jawa Timur

## Struktur

```
index.html      # Halaman utama
silabus.html    # Silabus 7 halaman A4 (siap cetak / Simpan PDF)
404.html        # Halaman tidak ditemukan
assets/         # Foto (hero, kelas online, kelas Sidoarjo, tim bisnis)
CNAME           # Custom domain (GitHub Pages)
robots.txt, sitemap.xml, .nojekyll
```

## Menjalankan lokal

Buka `index.html` langsung di browser, atau jalankan server sederhana:

```bash
python -m http.server 8080
```

## Deploy

**GitHub Pages:** Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
Custom domain `ngulikai.web.id` sudah ada di file `CNAME`.

**Cloudflare Pages:** hubungkan repo ini, Framework preset: *None*, Build command: *(kosong)*, Output directory: `/`.

## Mengubah nomor WhatsApp

Ubah atribut `data-wa` pada tag `<body>` di `index.html` (format `628…`, tanpa `+`),
lalu ganti juga link `https://wa.me/…` yang tertulis statis.
