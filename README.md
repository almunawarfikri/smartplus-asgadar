# SmartPlus - Auto Isi ASGDAR Lengkap & Poli Umum

Userscript Tampermonkey (obfuscated) untuk otomatisasi pengisian ASGDAR IGD, Form Draf e-IGD, Poli Umum, CPPT, Formulir Transfer Pasien (RM.19), dan Konsul DPJP pada SmartPlus.

- **Versi terbaru:** `v3.20.51`
- **Proteksi akses:** Memerlukan **OTP 6 digit dari Admin** per sesi (masa aktif **8 jam** per login, terikat Device ID).

## Instalasi 1-Klik (Tampermonkey)

1. Pastikan ekstensi **Tampermonkey** sudah terpasang di browser.
2. Buka tautan berikut untuk memasang / memperbarui otomatis:
   [auto_isi_asgadar.obfuscated.user.js](https://raw.githubusercontent.com/almunawarfikri/smartplus-asgadar/main/auto_isi_asgadar.obfuscated.user.js)
3. Klik **Install** / **Update**.

## Auto-Update

Script ini dilengkapi header `@updateURL` dan `@downloadURL` yang mengarah ke branch `main` repositori ini sehingga Tampermonkey akan otomatis memeriksa pembaruan versi terbaru.
