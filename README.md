<p align="center">
  <img src="assets/social.png" alt="Wibiw - Dynamic Island untuk Windows" width="720">
</p>

# Wibiw

Native Dynamic Island untuk Windows 10 & Windows 11 — ringan (~38 MB RAM), animasi spring halus mengikuti refresh rate monitor, dan dibuat dengan Rust tanpa WebView/Electron.

## Download

Unduh rilis terbaru di halaman **[Releases](https://github.com/WildanWibi/Wibiw/releases/latest)**:

- **`Wibiw-v1.0.0-win64.zip`** — paket lengkap (berisi `Wibiw.exe`, folder `sounds/`, dan panduan) untuk instalasi pertama.
- **`Wibiw.exe`** — executable mandiri (juga dipakai otomatis oleh fitur auto-update di dalam Wibiw).

### Cara Menjalankan
1. Ekstrak `Wibiw-v1.0.0-win64.zip` ke folder pilihan kamu.
2. Jalankan `Wibiw.exe` (tidak perlu installer).
3. Jika Windows SmartScreen muncul karena aplikasi belum memiliki sertifikat berbayar, klik **More info** → **Run anyway**.
4. Klik ikon gear di dock bawah notch (atau klik kanan ikon tray) untuk membuka **Settings** dan mengaktifkan **Start with Windows**.

## Fitur Utama

- **Dynamic Island & Media Player**: Kontrol musik, live album art glow, synced lyrics, volume inline, dan mode strip tipis saat membuka aplikasi lain.
- **Discord Call HUD**: Deteksi panggilan Discord aktif lengkap dengan timer, indikator mute/deafen beranimasi, dan kontrol cepat.
- **Ask Wibiw (`Ctrl + Alt + Space`)**: Asisten AI multi-turn dengan dukungan OpenAI, Gemini, dan Claude, kalkulator offline, serta konversi mata uang otomatis.
- **Translate & Swipe (`Tab` di Ask)**: Terjemahan dua kolom dengan pergantian bahasa lewat scroll/swipe dan tombol tukar cepat `⇄`.
- **Smart OCR Offline (`Ctrl + Alt + T`)**: Tangkap teks dari layar secara lokal memakai `Windows.Media.Ocr` tanpa mengirim gambar ke server.
- **Quick Answer (`Ctrl + Alt + Q`)**: Scan instan jendela aktif untuk membaca soal latihan secara lokal dan menampilkan jawaban beserta alasan singkat langsung di notch.
- **Review Teks Pilihan (`Ctrl + Alt + S`)**: Tinjau teks yang dipilih sebelum dikirim ke Ask.
- **To-Do, Kalender, Notifikasi & Status Pills**: Pengingat harian, status baterai/Bluetooth/DND/Wi-Fi, dan indikator kamera/mikrofon.

## Privasi

- API key hanya disimpan lokal di **Windows Credential Manager** milik akun Windows kamu.
- OCR berjalan 100% offline di perangkat menggunakan `Windows.Media.Ocr`; gambar tangkapan layar tidak pernah dikirim ke internet.
- Auto-update hanya mengecek rilis terbaru dari `https://github.com/WildanWibi/Wibiw/releases/latest`.

## Persyaratan

- Windows 10 (64-bit) atau Windows 11 (64-bit).
- Paket bahasa Windows OCR aktif di Windows Settings (untuk fitur Smart OCR & Quick Answer).

---

*Repositori ini hanya menyimpan halaman rilis dan unduhan publik Wibiw. Source code dikelola secara terpisah di repositori privat.*
