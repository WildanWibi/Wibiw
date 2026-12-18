<p align="center">
  <img src="assets/wibiw-hero.svg" alt="Wibiw v1.2.0 — Dynamic Island untuk Windows dengan ilustrasi pemutar musik" width="100%">
</p>

<p align="center">
  <strong><a href="https://github.com/WildanWibi/Wibiw/releases/download/v1.2.0/Wibiw-v1.2.0-win64.zip">Unduh v1.2.0 untuk Windows 64-bit</a></strong> ·
  <a href="https://github.com/WildanWibi/Wibiw/releases/latest/download/Wibiw.exe">EXE terbaru</a> ·
  <a href="CHANGELOG.md">Riwayat versi</a>
</p>

# Wibiw

Wibiw menghadirkan Dynamic Island di desktop Windows 10 dan 11. Kontrol musik, baca lirik, dan lihat notifikasi dari satu notch di tepi atas layar.

## Yang baru di v1.2.0

- **Dashboard** menampilkan durasi sejak Windows menyala dan waktu aktif hari ini dalam satu kartu. Pilih **Apps** untuk melihat rincian per aplikasi.
- **Quick Answer** mendukung Vision dan OCR, pilihan Window atau Screen, mode Fast atau Careful, serta shortcut yang bisa diubah.
- **Settings** dilengkapi pencarian, pratinjau, dan opsi reset yang tetap menyimpan API key.

## Cara menjalankan

1. Unduh ZIP di atas dan ekstrak ke folder pilihanmu.
2. Jalankan **Wibiw.exe**. Tidak perlu installer.
3. Buka **Settings** dari ikon Wibiw di system tray untuk mengatur **Start with Windows**.

Sudah memakai Wibiw? Buka **Settings → Updates → Check now** atau lihat [rilis terbaru](https://github.com/WildanWibi/Wibiw/releases/latest).

## Fitur Utama

- **Dynamic Island & Media Player**: Kontrol musik, live album art glow, synced lyrics, volume inline, dan mode strip tipis saat membuka aplikasi lain.
- **Discord Call HUD**: Deteksi panggilan Discord aktif lengkap dengan timer, indikator mute/deafen beranimasi, dan kontrol cepat.
- **Ask Wibiw (`Ctrl + Alt + Space`)**: Asisten AI multi-turn dengan dukungan OpenAI, Gemini, dan Claude, kalkulator offline, serta konversi mata uang otomatis.
- **Translate & Swipe (`Tab` di Ask)**: Terjemahan dua kolom dengan pergantian bahasa lewat scroll/swipe dan tombol tukar cepat `⇄`.
- **Smart OCR Offline (`Ctrl + Alt + T`)**: Tangkap teks dari layar secara lokal memakai `Windows.Media.Ocr` tanpa mengirim gambar ke server.
- **Quick Answer** — Tekan `Ctrl + Alt + Q` untuk memindai jendela atau layar. Tekan lagi setelah jawaban muncul untuk memindai ulang.
- **Review Teks Pilihan (`Ctrl + Alt + S`)**: Tinjau teks yang dipilih sebelum dikirim ke Ask.
- **To-Do, Kalender, Notifikasi & Status Pills**: Pengingat harian, status baterai/Bluetooth/DND/Wi-Fi, dan indikator kamera/mikrofon.

## Privasi

- API key hanya disimpan lokal di **Windows Credential Manager** milik akun Windows kamu.
- **Smart OCR** membaca teks secara lokal. Quick Answer dalam mode **OCR** mengirim teks hasil ekstraksi ke penyedia AI. Mode **Vision** mengirim gambar area jendela atau seluruh monitor aktif. Informasi pribadi yang terlihat bisa ikut terkirim.
- Di **Settings → Ask**, biarkan **Always Enable Quick Answer** tanpa centang untuk meninjau hasil sebelum mengirim. Jika dicentang, setiap pemindaian yang kamu picu dapat langsung mengirim data ke penyedia yang dipilih.
- Auto-update hanya mengecek rilis terbaru dari `https://github.com/WildanWibi/Wibiw/releases/latest`.

## Persyaratan

- Windows 10 (64-bit) atau Windows 11 (64-bit).
- Paket bahasa Windows OCR aktif di Windows Settings (untuk Smart OCR dan mode OCR di Quick Answer).

---

*Repositori ini hanya menyimpan halaman rilis dan unduhan publik Wibiw. Source code dikelola secara terpisah di repositori privat.*
