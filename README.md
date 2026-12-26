# Readyjp77 Web

Website statis berbahasa Indonesia dengan HTML, CSS, dan JavaScript biasa.

## Menjalankan secara lokal

Jalankan server statis dari folder repository:

```bash
python3 -m http.server 8000
```

Buka `http://localhost:8000` di browser. Untuk melihat halaman tanpa server, buka
`index.html` langsung.

## File utama

- `index.html` — struktur halaman
- `styles.css` — tampilan responsif
- `script.js` — interaksi menu, dialog, kategori, dan game
- `wrangler.jsonc` — konfigurasi aset statis Cloudflare Workers

## Integrasi backend

Halaman ini masih berupa frontend. Login dan pendaftaran mengirim permintaan ke
`POST /api/auth/login` dan `POST /api/auth/register`; promosi membaca
`GET /api/promotions`. Endpoint tersebut belum tersedia di repository ini,
sehingga autentikasi dan data server belum berfungsi sampai backend/API
diimplementasikan.

## Deploy ke Cloudflare Workers

Dengan Wrangler terpasang dan sudah terautentikasi, jalankan:

```bash
wrangler deploy
```
