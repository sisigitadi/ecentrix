# Intelix / eCentrix - Dummy Website (Static)

Static landing page untuk kebutuhan demo awal.

## Jalankan lokal

- Cara paling mudah: buka `index.html`.
- Atau pakai server:

```bash
python -m http.server 5173
```

Lalu buka `http://localhost:5173`.

## Deploy ke GitHub Pages (tanpa build)

1. Buat repo (mis. `ecentrix-dummy-site`).
2. Upload seluruh folder ini.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **GitHub Actions**.
5. Workflow `.github/workflows/pages.yml` akan otomatis publish.

Setelah selesai, URL biasanya:
`https://<username>.github.io/<repo>/`

> Catatan: ganti `https://example.com/` di `index.html` dan `sitemap.xml` dengan domain akhir.
