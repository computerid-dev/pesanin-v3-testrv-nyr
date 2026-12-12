# PESANIN (single-file dari customer + PWA)

Dasar: html-customer.html. Perubahan: meta mobile, safe-area, manifest, service worker, ikon. Logika aplikasi tidak diubah.

- Pertama kali dibuka butuh internet (Tailwind, Leaflet, Lucide, font dari CDN); setelah itu tersimpan dan bisa offline.
- Data simulasi di localStorage. Tidak ada backend.
- Publish: upload folder ke Vercel / Netlify / Cloudflare Pages. APK: ZIP2APK (index.html di root).
