# Build LineageOS 20 untuk Realme C2 (RMX1941) via GitHub Actions

Repo ini dipakai untuk membangun ROM LineageOS 20 (Android 13) untuk Realme C2
menggunakan GitHub Actions **gratis** (repo publik = menit build tak terbatas).

## Isi

- `.github/workflows/build.yml` - workflow build (dijalankan manual).
- `local_manifest.xml` - device tree, vendor, IMS, kernel, dan sepolicy MediaTek.

## Cara pakai

1. Buat repo **publik** di GitHub (misal `rmx1941-build`).
2. Upload isi folder ini ke repo:
   ```
   git init
   git add .
   git commit -m "RMX1941 LineageOS 20 build"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/rmx1941-build.git
   git push -u origin main
   ```
3. Buka tab **Actions** di GitHub → pilih workflow **Build LineageOS 20 for Realme C2 (RMX1941)** → **Run workflow**.
4. Setelah selesai (~5-6 jam), unduh artifact `lineage-20-RMX1941` berisi ZIP ROM dan image.

## Catatan

- Repo publik: menit build gratis tak terbatas.
- Disk runner standar terbatas (~80 GB setelah dibersihkan). Jika gagal karena
  kehabisan disk, perlu larger runner (berbayar) atau self-hosted runner.
- Tanpa secrets: ROM ditandatangani dengan testkeys LineageOS.
