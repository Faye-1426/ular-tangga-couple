# Ular Tangga Rindu

Truth or Dare berbentuk ular tangga untuk pasangan LDR, dengan tiga tipe permainan: Sweet, Spicy (18+), dan Extreme (18+).

## Cara main
- **Buat room**: host mengisi nama dan memilih tipe permainan, lalu mengirim kode room ke pasangannya.
- **Gabung room**: pasangan membuka link yang sama dan memasukkan kode tersebut.
- **Satu HP**: main di satu perangkat, atau satu orang share screen saat video call.

Mode online mengirim pesan lewat server MQTT publik gratis (HiveMQ dan EMQX) melalui WebSocket aman, jadi tidak perlu server sendiri dan tetap jalan di data seluler. Kedua server dipakai sekaligus supaya tetap tersambung walau salah satunya sedang gangguan.

Catatan privasi: server publik ini bisa dibaca siapa saja yang tahu kode room, jadi isi yang lewat di sana (nama pemain dan teks kartu) jangan dianggap rahasia.

## Deploy
Setiap push ke branch `main` otomatis di-deploy ke GitHub Pages lewat `.github/workflows/deploy.yml`.
Satu kali saja, buka **Settings → Pages** di repo, lalu pilih **Source: GitHub Actions**.
