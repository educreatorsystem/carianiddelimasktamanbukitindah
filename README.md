# PWA Sistem Carian ID DELIMa — SK Taman Bukit Indah

Pakej ini boleh terus dimuat naik ke GitHub Pages dan dipasang sebagai Progressive Web App (PWA) pada Android serta iPhone/iPad.

## Maklumat sistem

- **Sekolah:** SEKOLAH KEBANGSAAN TAMAN BUKIT INDAH
- **URL CSV:** `https://docs.google.com/spreadsheets/d/e/2PACX-1vSVbxV2-v8dkEDIRbaTn0xcgb3YpRM1-2uKMUxtOIvrlSQS6mOJtjJPTSHyQI11wZWTFzzf_57W5iWn/pub?gid=824754415&single=true&output=csv`
- **Logo aplikasi:** logo SK Taman Bukit Indah daripada gambar yang diberikan.


## Struktur Google Sheet yang disokong

Versi ini menerima struktur minimum berikut:

`Emel | Nama | Tahun/Tingkatan | Kelas`

Kolum `NO KP MURID` dan `PASSWORD` adalah **pilihan**. Jika kedua-dua kolum ini tiada, sistem tetap memuatkan murid dan hanya memaparkan ID Emel DELIMa tanpa bahagian pengesahan kata laluan.

## Fail

- `index.html` — sistem utama yang telah ditambah sokongan PWA.
- `manifest.webmanifest` — identiti, warna, ikon dan mod standalone aplikasi.
- `service-worker.js` — pemasangan, cache app-shell dan sokongan offline asas.
- `offline.html` — paparan apabila tiada rangkaian.
- `assets/logo-sekolah.png` — logo sekolah pada header.
- `assets/icons/` — ikon Android, maskable icon dan Apple Touch Icon.
- `.nojekyll` — penerbitan statik GitHub Pages.

## Deploy ke GitHub Pages

1. Ekstrak ZIP.
2. Muat naik **semua fail dan folder** ke root repository GitHub.
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**.
5. Pilih branch `main` dan `/ (root)`, kemudian **Save**.
6. Selepas GitHub Pages aktif, buka URL laman menggunakan HTTPS.

## Pasang pada Android

- Buka URL GitHub Pages dalam Chrome/Edge.
- Tekan butang **Pasang** dalam sistem atau menu pelayar → **Install app / Add to Home screen**.

## Pasang pada iPhone/iPad

- Buka URL GitHub Pages menggunakan Safari.
- Tekan **Share / Kongsi** → **Add to Home Screen / Tambah ke Skrin Utama** → **Add / Tambah**.

## Keselamatan data

Service worker sengaja **tidak cache Google Sheets/CSV murid**. Carian ID DELIMa masih memerlukan internet dan data sensitif tidak disimpan sebagai data offline oleh PWA.

## Kemas kini PWA

Jika anda menukar fail sistem selepas deploy, naikkan versi `CACHE_VERSION` dalam `service-worker.js` (contoh `delima-sktbi-v1.0.2`) supaya versi baharu dipasang lebih cepat.
