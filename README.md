# Aditya Gunawan — Personal Portfolio

Website portofolio pribadi milik **Aditya Gunawan** (Tech Enthusiast & Content Creator), dibangun sebagai satu halaman HTML statis yang cepat, ringan, dan mudah di-deploy.

## Fitur

- Hero dan perkenalan singkat
- Daftar proyek dengan tautan demo
- Skills dan tools
- Section about-me
- Kontak dan tautan sosial
- Tema gelap dengan aksen ungu, animasi ringan, dan responsif di mobile
- Siap deploy ke Vercel (konfigurasi cache ada di `vercel.json`)

## Tech Stack

- HTML5
- CSS3 (custom properties, flexbox, grid)
- Vanilla JavaScript
- Font Awesome + Google Fonts (Fira Code)

## Menjalankan Lokal

Cukup buka `index.html` di browser, atau jalankan server statis:

```bash
python -m http.server 8080
# buka http://localhost:8080
```

## Deploy

Repo ini sudah menyertakan `vercel.json`, jadi bisa langsung di-deploy ke Vercel:

```bash
vercel --prod
```

## Struktur

```
index.html      # seluruh halaman (HTML + CSS + JS)
profile.jpg     # foto profil
vercel.json     # konfigurasi cache & header untuk Vercel
```

## Lisensi

[MIT](LICENSE)
