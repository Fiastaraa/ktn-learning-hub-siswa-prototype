# KTN Learning Hub — Prototipe Siswa v2

Prototipe desain (bukan aplikasi produksi) untuk pengalaman **Siswa** di KTN Learning Hub: onboarding AIMS.ID, pilih paket, **pembayaran oleh wali**, tes penempatan mapel mayor, beranda tugas harian, dan peta jenjang.

**Semua data di halaman ini adalah contoh** (nama, harga, nomor VA, jadwal, ID rapat Zoom, dsb.). Bukan data siswa, wali, atau rekening sungguhan.

## Cara melihat

Buka [index.html](./index.html) di browser, atau setelah GitHub Pages aktif:

https://fiastaraa.github.io/ktn-learning-hub-siswa-prototype/

- Switcher di atas: **Langkah 1 · Onboarding & Pembayaran** (12 layar) dan **Langkah 2 · Tes Penempatan & Beranda** (7 layar).
- Toggle **Web / Mobile** untuk pratinjau 390×844.
- Deep link per layar, misalnya `#tes-intro`, `#beranda`, `#peta`.
- File ini **self-contained**: tanpa request jaringan (CSS, font, dan Alpine sudah di-inline).

## Cara update deploy

Di mesin pengembang (setelah mengubah desain):

```bash
cd /workspace/ktn-lms-02/siswa-v2
python3 gen_site.py
# lalu di repo GitHub Pages (branch main, root = file ini):
# git add index.html .nojekyll README.md
# git commit -m "Update prototipe Siswa v2"
# git push
```

Sumber generator: `gen.py` + `gen2.py` + `gen_site.py` + `build_lib.py` di folder `siswa-v2/`.

## Deploy GitHub Pages

Workflow [`.github/workflows/pages.yml`](./.github/workflows/pages.yml) men-deploy isi root repositori ke GitHub Pages.

- Pemicu: push ke `main`, dan **Run workflow** (`workflow_dispatch`).
- Izin token: `contents: read`, `pages: write`, `id-token: write`.
- Antrian: grup `pages`, satu deployment berjalan; run yang sedang jalan tidak dibatalkan.
- Langkah: `actions/checkout` → `actions/configure-pages` → `actions/upload-pages-artifact` (path `.`, seluruh root) → `actions/deploy-pages`.
- `.nojekyll` kosong ada di root supaya Pages menyajikan `index.html` langsung.
- Sekali, di pengaturan repositori: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

Situs: https://fiastaraa.github.io/ktn-learning-hub-siswa-prototype/
