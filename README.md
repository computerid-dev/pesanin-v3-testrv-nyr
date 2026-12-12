# PESANIN v8

- Katalog 55 produk unik, semuanya sudah berfoto (folder images/). Foto yang gagal dimuat otomatis kembali ke ilustrasi SVG.
- Menambah foto/produk: taruh file di images/, daftarkan di objek PRODUCT_PHOTOS (index.html, dekat renderFoodSvg). Produk baru juga perlu masuk CORE/lookup di getOutletMenu.
- SEO: title, meta description, og:title, og:description, og:image (+ twitter card) sudah ada di index.html.
- WAJIB setelah publish: ganti `https://GANTI-DOMAIN-KAMU/og-image.jpg` (2 tempat di <head> index.html) dengan alamat website kamu. og:image harus URL absolut.
- 404.html: halaman 404 khusus dengan tombol "Kembali ke Beranda" (href="/"). Otomatis dipakai Vercel, Netlify, Cloudflare Pages, GitHub Pages. Kalau situs ada di sub-folder, ubah href="/" sesuai folder.
- PWA: manifest, service worker, ikon. Pertama kali dibuka butuh internet (Tailwind, Leaflet, Lucide, font dari CDN).

Publish: upload isi folder ke Vercel/Netlify. APK: ZIP2APK (index.html di root).
