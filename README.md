# Shapii — Ekosistem Niaga & Jasa Digital

Aplikasi web **Progressive Web App (PWA)** untuk perdagangan produk UMKM dan layanan jasa lokal, dibangun dengan arsitektur ringan berbasis **HTML, CSS, JavaScript**, serta **Google Sheets** dan **Google Apps Script** sebagai backend.

## Fitur Utama
* **Katalog & Sorotan UMKM:** Pencarian produk barang dan layanan jasa, filter kategori, video sorotan, serta status buka/tutup toko beserta jam operasional.
* **Autentikasi & Profil Pengguna:** Alur Sign In / Sign Up, pengelolaan profil dan alamat pengiriman, serta pesan bantuan ke admin.
* **Keranjang, Ongkir GPS & Pembayaran:** Perhitungan ongkos kirim berdasarkan koordinat GPS toko dan pembeli, dukungan metode pembayaran **QRIS / Transfer Bank** dan **COD**, serta pelacakan status pesanan (`Dikemas` → `Diklaim` → `Diambil` → `Dikirim` → `Selesai`).
* **Panel Kurir & Merchant:** Manajemen etalase/produk penjual serta alur klaim dan pembaruan status pengiriman kurir berbasis sandi.
* **Dukungan PWA:** Dilengkapi `manifest.json` dan `logo.png` agar dapat dipasang di layar utama perangkat seluler.

## Struktur Proyek
* `index.html` — Antarmuka utama aplikasi, logika klien, keranjang, checkout GPS, dan tampilan tab.
* `Code.gs` — Skrip Google Apps Script untuk mengelola tab database (`Users`, `Products`, `Orders`, `Kurir`, `Messages`, `Settings`).
* `manifest.json` & `logo.png` — Konfigurasi PWA dan identitas visual aplikasi.
* `package.json` & `vercel.json` — Konfigurasi build dan deployment ke Vercel.

## Deployment & Konfigurasi
1. Hubungkan `Code.gs` ke Google Spreadsheet database dan deploy sebagai **Web App**.
2. Atur *Environment Variable* `BACKEND_API_URL` pada layanan hosting (seperti Vercel) sesuai skrip build di `package.json`.
3. Push perubahan ke GitHub untuk memicu build otomatis.
