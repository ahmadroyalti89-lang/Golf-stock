# Pengurus Stok Baju Golf

Aplikasi mudah alih untuk merekod stok baju golf berdasarkan reka bentuk dan saiz. Sesuai digunakan pada iPhone melalui **Add to Home Screen**.

## Fungsi utama

- Rekod stok masuk dan stok keluar dalam satu borang.
- Pengiraan baki automatik bagi saiz S, M, L, XL, 2XL, 3XL dan 4XL.
- Rumusan setiap reka bentuk di halaman utama.
- Carian melalui senarai kod dan nama baju.
- Gambar daripada kamera atau galeri.
- Edit dan padam rekod terdahulu.
- Sejarah transaksi stok.
- Sokongan pemasangan sebagai aplikasi Home Screen iPhone.

## Teknologi

- React 19
- TypeScript
- Vinext / Vite
- Cloudflare Worker
- Cloudflare D1 untuk rekod stok
- Cloudflare R2 untuk gambar
- Tailwind CSS dan komponen Shadcn

## Menyimpan kod di GitHub

1. Cipta repository baharu di GitHub.
2. Ekstrak fail ZIP ini.
3. Buka Terminal dalam folder projek.
4. Jalankan arahan berikut:

```bash
git init
git add .
git commit -m "Aplikasi stok baju golf"
git branch -M main
git remote add origin https://github.com/NAMA-ANDA/NAMA-REPOSITORY.git
git push -u origin main
```

Gantikan `NAMA-ANDA` dan `NAMA-REPOSITORY` dengan maklumat GitHub sebenar.

## Menjalankan aplikasi pada komputer

Keperluan:

- Node.js 22.13 atau lebih baharu
- npm

```bash
npm ci
npm run dev
```

## Pangkalan data

Struktur pangkalan data berada di:

- `db/schema.ts`
- `drizzle/`

Selepas mengubah struktur pangkalan data, jana migration baharu:

```bash
npm run db:generate
```

Binding yang digunakan:

- `DB` — Cloudflare D1
- `BUCKET` — Cloudflare R2

## Semakan kod automatik

GitHub Actions akan menjalankan pemasangan dependencies dan production build setiap kali kod dihantar ke branch `main` atau pull request dibuat.

## Nota deployment

GitHub menyimpan dan mengurus versi kod. Aplikasi ini mempunyai pangkalan data dan storan gambar, jadi ia tidak boleh berfungsi sepenuhnya melalui GitHub Pages sahaja. Deployment perlu menggunakan persekitaran yang menyokong Cloudflare Worker, D1 dan R2 atau ChatGPT Sites.

Fail ini tidak mengandungi data stok sebenar, gambar pengguna, kata laluan atau identiti projek production asal.
