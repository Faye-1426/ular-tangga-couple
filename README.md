# Ular Tangga Rindu

Truth or Dare berbentuk ular tangga untuk pasangan LDR, dengan tiga tipe permainan: Sweet, Spicy (18+), dan Extreme (18+).

## Cara main
- **Buat room**: host mengisi nama dan memilih tipe permainan, lalu mengirim kode room ke pasangannya.
- **Gabung room**: pasangan membuka link yang sama dan memasukkan kode tersebut.
- **Satu HP**: main di satu perangkat, atau satu orang share screen saat video call.

Mode online memakai [PeerJS](https://peerjs.com), jadi kedua HP terhubung langsung tanpa server sendiri.

## Deploy
Setiap push ke branch `main` otomatis di-deploy ke GitHub Pages lewat `.github/workflows/deploy.yml`.
Satu kali saja, buka **Settings → Pages** di repo, lalu pilih **Source: GitHub Actions**.
