# Kala — Web App / PWA

Versi **Progressive Web App (PWA)** siap pakai dan siap deploy dari **Kala** (aplikasi daftar tugas elegan dengan sistem prioritas, 4 mode tema, 3 mode tampilan, dan timer Pomodoro).

## Isi Paket
- `index.html` — Aplikasi web lengkap (tanpa CDN eksternal, super cepat).
- `manifest.webmanifest` — Metadata instalasi PWA untuk Android, iOS, & desktop.
- `sw.js` — Service Worker *offline-first* agar tetap bisa dipakai tanpa koneksi internet.
- `icons/` — Ikon PNG & SVG (`192px`, `512px`, *maskable*, *apple-touch-icon*, *favicon*).
- `.nojekyll` — Memastikan GitHub Pages menyajikan semua file apa adanya.

## Cara Deploy Menjadi Link Publik Gratis

### Opsi 1: GitHub Pages (otomatis & gratis)
1. Buat repositori publik baru di GitHub (misalnya `kala-pwa`).
2. Upload seluruh isi folder ini ke branch `main`.
3. Buka **Settings → Pages → Build and deployment**.
4. Pilih **Source: Deploy from a branch**, branch `main`, folder `/ (root)`, lalu klik **Save**.
5. Dalam ±1 menit, aplikasi aktif di `https://<username>.github.io/<nama-repo>/`.

### Opsi 2: Netlify Drop (paling cepat, tanpa akun GitHub)
1. Buka `https://app.netlify.com/drop`.
2. Tarik dan lepaskan (*drag & drop*) file `kala-pwa.zip` atau folder `kala-pwa/`.
3. Anda langsung mendapatkan link publik HTTPS yang bisa dibagikan ke siapa saja.

### Opsi 3: Vercel
1. Jalankan `npx vercel` di dalam folder `kala-pwa/` atau hubungkan repositori GitHub ke Vercel.

## Cara Memasang di HP
- **Android (Chrome):** Buka link publik → ketuk tombol **Pasang Aplikasi** di bagian bawah halaman (atau menu `⋮` → **Install app** / **Add to Home screen**).
- **iPhone / iPad (Safari):** Buka link publik → ketuk ikon **Bagikan (Share)** → pilih **Add to Home Screen**.
