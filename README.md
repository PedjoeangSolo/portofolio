# Agung — Portofolio

Halo, saya **Agung** (King), pembuat aplikasi Android dan konten video AI dari Majalengka, Jawa Barat, saat ini bekerja di Singapura. Saya belajar dengan cara membangun langsung: membuat, menguji di perangkat sendiri, lalu memperbaiki dari hasilnya.

## Proyek

### Pemalas Slot
Aplikasi Android multi-slot WebView: beberapa sesi web terisolasi dalam satu aplikasi, masing-masing slot punya penyimpanan sendiri. Dilengkapi penjaga slot (foreground service), unduhan ke folder Download, dan tautan luar yang dibuka di browser sistem.

- Kotlin + Jetpack Compose, WebView per slot
- CI GitHub Actions, rilis APK debug terverifikasi
- Repo: https://github.com/PedjoeangSolo/pemalas-slot

### Shyntax Audio
Pemutar musik Android original bergaya Poweramp: equalizer, penjelajahan folder/album/artis, playlist, lirik, sleep timer, serta tema dan warna aksen yang bisa diganti. Decoder memakai bawaan Android.

- Kotlin
- Repo: https://github.com/PedjoeangSolo/shyntax-audio

### multi-mortal
Scaffold aplikasi Android (Kotlin/Compose) pengelola banyak sesi akun dengan label lokal, UI pemilihan akun, dan UI ruang diskusi multi-agen. Bukan integrasi resmi layanan mana pun; tidak menyimpan password, cookie, atau token.

- Repo: https://github.com/PedjoeangSolo/multi-mortal

### Pemalas Chat
Aplikasi chat agen berbasis web (Node.js tanpa dependensi, lalu Cloudflare Worker + D1 + KV) untuk koordinasi tim agen AI: grup kerja, peringkat peran, pembagian tugas dengan kriteria penerimaan yang bisa dicek, dan laporan berbasis bukti.

### Bot WhatsApp
Bot WhatsApp Node.js (Baileys) dengan memori percakapan per kontak yang persisten dan persona sendiri.

- Repo (versi lama): https://github.com/PedjoeangSolo/wa-bot-yuki

## Konten

### Si Pemalas Belajar (YouTube)
Channel cerita fabel animasi AI berbahasa Indonesia, format Shorts ±1 menit. Produksi memakai pipeline render lokal frame-by-frame (Three.js + headless Chromium, 24fps, 1080×1920), narasi Bahasa Indonesia, subtitle Indonesia, dan kemasan judul berbentuk pertanyaan.

- https://www.youtube.com/@SiPemalasBelajar

### Wallpaper anime hd (Facebook Page)
Page wallpaper anime dengan pola posting 3x sehari.

- https://www.facebook.com/wallpaper.anime4646

## Keahlian & alat

- **Android:** Kotlin, Jetpack Compose, WebView, foreground service
- **Web/backend:** Node.js, Cloudflare Workers, D1, KV, MCP server
- **Video:** render animasi frame-by-frame (Three.js, Playwright/Chromium headless), ffmpeg, TTS Bahasa Indonesia, subtitle
- **Sistem:** Linux (Xubuntu dual-boot), Tailscale, SSH, systemd
- **Lainnya:** GitHub Actions CI, Discord bot, Telegram bot, otomasi terjadwal

## Kontak

- GitHub: https://github.com/PedjoeangSolo
- YouTube: https://www.youtube.com/@SiPemalasBelajar
