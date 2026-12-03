# 🎛️ ELKASARI DSP S3 — Digital Loudspeaker Management System (DLMS)

<p align="center">
  <b>Ubah ESP32-S3 menjadi DLMS 2-Input 4-Output (48 kHz / 24-Bit) dengan Kontrol Web Bluetooth PWA Offline langsung dari HP!</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MCU-ESP32--S3-00e5ff?style=for-the-badge&logo=espressif" alt="ESP32-S3">
  <img src="https://img.shields.io/badge/Audio-48kHz%20%2F%2024--Bit%20I2S-3ee89a?style=for-the-badge" alt="48kHz 24-Bit">
  <img src="https://img.shields.io/badge/Control-Web%20Bluetooth%20BLE-blue?style=for-the-badge&logo=bluetooth" alt="Web BLE">
  <img src="https://img.shields.io/badge/App-Offline%20PWA-ffc94a?style=for-the-badge" alt="Offline PWA">
</p>

---

🖥️ Dashboard Preview

Explore the ELKASARI DSP S3 interface and its main features.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="screenshot/peQ.jpg" width="100%" alt="Parametric EQ"><br>
      <b>Parametric EQ</b>
    </td>
    <td align="center" width="33%">
      <img src="screenshot/crossover.jpg" width="100%" alt="4-Channel Crossover"><br>
      <b>4-Channel Crossover</b>
    </td>
    <td align="center" width="33%">
      <img src="screenshot/mix.jpg" width="100%" alt="Audio Mixer"><br>
      <b>Audio Mixer</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="screenshot/rta.jpg" width="100%" alt="Real Time Analyzer"><br>
      <b>Real Time Analyzer</b>
    </td>
    <td align="center">
      <img src="screenshot/matrix.jpg" width="100%" alt="4-Channel Matrix"><br>
      <b>4-Channel Matrix</b>
    </td>
    <td align="center">
      <img src="screenshot/thema.jpg" width="100%" alt="Custom Themes"><br>
      <b>Custom Themes</b>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="screenshot/limiter.jpg" width="100%" alt="Limiter"><br>
      <b>Limiter</b>
    </td>
    <td align="center">
      <img src="screenshot/radio.jpg" width="100%" alt="Internet Radio"><br>
      <b>Internet Radio</b>
    </td>
    <td align="center">
      <i>More features coming soon</i>
    </td>
  </tr>
</table>

---

## ✨ Mengapa ELKASARI DSP S3?

Tidak perlu laptop berat atau kabel USB panjang untuk *tuning* suara di lapangan, dan tidak perlu install APK dari luar Play Store. Cukup nyalakan Bluetooth di HP Android/PC, buka dashboard web **ELKASARI DSP S3**, dan seluruh proses *tuning* DLMS berjalan **real-time** melalui **Web Bluetooth (BLE)**—bahkan saat di lokasi panggung tanpa sinyal internet sekalipun (mendukung **Offline PWA**).

* 🎯 **Cocok untuk:** Sound System Lapangan / Horeg, Miniatur Audio, Masjid/Aula, Cafe, hingga Perakit Audio DIY.
* 💡 **Bisa Dicoba Gratis 48 Jam:** Rakit hardware-nya, rasakan dulu kualitas suara dan kontrolnya selama **48 jam Trial** sebelum memutuskan aktivasi Full!

---

## 🚀 Fitur Unggulan Dashboard & DSP

### 1. 🔀 Matrix Routing & Fase Independen (2-In → 4-Out)
* Routing sumber sinyal bebas untuk tiap output (`OUT 1`–`OUT 4`): **IN A (Left)**, **IN B (Right)**, atau **MIX (L+R)**.
* Pembalik fasa (**0° Normal / 180° Invert**) per channel untuk kemudahan *phase alignment* antar box speaker.

### 2. ✂️ Precision Crossover (Grafik Kurva Real-Time)
* Pengaturan **HPF & LPF** terpisah untuk pasangan **OUT 1&2 (Main/Mid-High)** dan **OUT 3&4 (Subwoofer)**.
* Pilihan filter lengkap: **Linkwitz-Riley, Butterworth, Bessel, dan Bypass**.
* Pilihan kemiringan (*slope*) hingga **48 dB/oct** *(6, 12, 24, 48 dB/oct)*.
* Mendukung geser slider halus, tombol step presisi, maupun **ketik angka frekuensi langsung lewat keyboard**.

### 3. 🎚️ 9-Band Parametric EQ + Subharmonic Synth ("Glerr")
* **9-Band PEQ** per channel lengkap dengan grafik interaktif (*drag* titik EQ langsung dengan jari di layar!).
* Dilengkapi **6 Template EQ Siap Pakai** (*Flat, Sub Bass Horeg/Glerr, Vocal Clarity, Anti-Feedback Live Notch, Club/DJ V-Shape, Outdoor Long Throw*), serta fitur **Copy / Paste**, **Bypass**, dan **Flat**.
* **Subharmonic Synthesizer (*Glerr*):** Menghasilkan efek sub-bass rendah yang empuk dan bertenaga khusus pada output Subwoofer (**OUT 3&4**) dengan pengaturan intensitas dan frekuensi deteksi (`60 Hz / 80 Hz / 100 Hz`).

### 4. ⏱️ Time Alignment Delay (0.0 – 100.0 ms)
* Pengaturan delay **independen di 4 channel** hingga **100.0 ms** (resolusi `0.1 ms`).
* Konversi otomatis ke **jarak akustik (meter & feet)** lengkap dengan **koreksi suhu udara lapangan** (`15°C – 45°C`).

### 5. 🛡️ Dynamic Limiter / Compressor + Live GR Meter
* Melindungi *voice coil* speaker & tweeter dari *clip* amplifier dengan pengaturan **Threshold, Ratio (hingga Brickwall `∞:1`), Attack, dan Release**.
* Dilengkapi grafik kurva transfer serta **Live Gain Reduction (GR) Meter** langsung dari board DSP.

### 6. 🎛️ Master Mixer, Pengaman Fader & 8 Bank Preset
* **Master Input Gain** (`-60` s/d `+12 dB`) + **4-Channel Output Mixer** dengan tombol **LINK 1&2** dan **LINK 3&4**.
* **Global Slider Lock** (ikon gembok) untuk mengunci seluruh penggeser agar tidak tersentuh tidak sengaja saat acara berlangsung.
* **Panic Mute** satu sentuhan di header untuk membisukan seluruh input & output secara instan.
* **8 Slot Memory Preset** tersimpan permanen di memori internal ESP32-S3 (NVS) + **Export / Import Backup (`.json`)**.

### 7. 📊 RTA Spektrum, Waterfall, Player & Global Radio Terintegrasi
* **RTA 33-Band ISO + Waterfall Spektrogram** menggunakan Web Audio API (sumber bisa dari **Pemutar Lagu/Radio** atau **Mikrofon HP** yang terisolasi anti-feedback), serta layar **OLED 32-band RTA** lokal pada perangkat keras.
* **Internal DSP Signal Generator:** *Pink Noise, Sine Wave (20 Hz – 20 kHz), Log Sweep,* dan *Warble Tone* untuk kalibrasi sistem audio.
* **Mini Player Audio Lokal** (putar folder MP3/WAV/FLAC/AAC/OGG langsung dari HP) & **Global Internet Radio** bawaan dengan *tuner* FM interaktif.

### 8. 🎨 Personalisasi Penuh (Cocok untuk Brand / Perakit Audio)
* Pilihan mode **Dark Studio**, **Pure White**, atau **Ikuti Sistem**, lengkap dengan **pemilih warna aksen bebas**.
* **Custom Nama Logo Aurora:** Ubah nama logo di header dashboard menjadi nama *sound system* atau usaha rakitan Anda sendiri melalui menu `TOOLS → SETUP & LISENSI`.
* Navigasi geser kiri/kanan antar-tab bergaya tirai halus (aman dari bentrok sentuhan fader/slider) + mode hemat baterai otomatis.

---

## 🛠️ Spesifikasi & Pinout Hardware (ESP32-S3)

Project ini menggunakan board **ESP32-S3** dengan arsitektur *Shared I2S Clock* (48.000 Hz, 24-bit audio):

| Fungsi | Komponen | Pin GPIO ESP32-S3 |
| :--- | :--- | :--- |
| **I2S Shared Clock** | BCK / WS / MCLK | `BCK = GPIO 46` \| `WS = GPIO 9` \| `MCLK = GPIO 18` |
| **Audio Input (ADC)** | PCM1808 | `DIN = GPIO 14` |
| **Audio Output 1&2 (Main)** | PCM5102A (DAC 1) | `DOUT = GPIO 17` |
| **Audio Output 3&4 (Sub)** | PCM5102A (DAC 2) | `LOW_DOUT = GPIO 15` |
| **Layar OLED (I2C 0x3C)** | SSD1306 (400 kHz) | `SDA = GPIO 8` \| `SCL = GPIO 4` |
| **Rotary Encoder** | Kontrol Lokal | `CLK = GPIO 5` \| `DT = GPIO 6` \| `SW = GPIO 7` |
| **Tombol Fisik** | Back & Mute | `BACK = GPIO 1` \| `MUTE = GPIO 2` |

---

📚 ELKASARI DSP S3

Documentation & Downloads

Akses dokumentasi, firmware, dan alat instalasi ELKASARI DSP S3 melalui tautan berikut.

📖 1. Panduan & Skema Wiring

Dokumentasi hardware, konfigurasi pin GPIO, dan panduan instalasi.

👉 "Buka Panduan Lengkap" (https://erul46.github.io/EDSP32S3/readme_elkasari_dsp.html)

💾 2. Firmware & Source Code

Repository firmware ELKASARI DSP S3.

👉 "Download Firmware" (https://github.com/erul46/Elkasari-DSP-DLMS/tree/main)

⚡ 3. Web Flasher

Instalasi dan flashing firmware langsung melalui browser tanpa aplikasi tambahan.

👉 "Buka Web Flasher" (https://erul46.github.io/EDSP32S3/flasher.html)

---

<p align="center">
  <b>ELKASARI DSP S3</b><br>
  Digital Loudspeaker Management System<br>
  <sub>2 INPUT · 4 OUTPUT</sub>
</p>

## 📱 Cara Menggunakan Web Dashboard

1. Pastikan perangkat keras **ESP32-S3** sudah ter-flash firmware **ELKASARI DSP S3** dan dalam keadaan menyala.
2. Buka halaman Web Dashboard menggunakan browser **Google Chrome** / **Edge** (Android atau Desktop yang mendukung Web Bluetooth):
   * Buka **[Dashboard ELKASARI DSP S3](https://erul46.github.io/EDSP32S3/)** *(atau URL GitHub Pages Anda)*.
3. *(Opsional)* Pilih **"Add to Home Screen / Install App"** di menu browser agar dashboard terpasang sebagai **Aplikasi Offline (PWA)**.
4. Ketuk ikon **Bluetooth** di pojok kanan atas, lalu pilih perangkat **`EDSP AXXX 2.4`**.
5. Masukkan PIN keamanan jika diminta, dan Anda siap melakukan *tuning* DLMS secara nirkabel!

---

## 🔑 Lisensi & Aktivasi (Trial 48 Jam → Full Permanen)

Setiap board **ESP32-S3** langsung mendapatkan **Mode Trial 48 Jam** saat pertama kali dinyalakan agar Anda bisa merakit dan menguji kualitas suaranya terlebih dahulu. Setelah aktivasi **FULL**, seluruh fitur terbuka **permanen secara offline** tanpa membutuhkan koneksi internet.

| Fitur | Mode Trial (48 Jam) | Mode Full (Permanen) |
| :--- | :---: | :---: |
| **Routing, Fase & Mixer** | ✅ Aktif | ✅ Aktif |
| **Parametric EQ** | ⚠️ 5 Band (1–5) | ✅ Penuh 9 Band (1–9) |
| **Crossover Slope** | ⚠️ Maks. 24 dB/oct | ✅ Penuh hingga 48 dB/oct |
| **Time Alignment Delay** | ⚠️ Maks. 5.0 ms | ✅ Penuh hingga 100.0 ms |
| **Dynamic Limiter & GR Meter** | 🔒 Terkunci | ✅ Aktif + Live GR |
| **Subharmonic Synth (*Glerr*)** | 🔒 Terkunci | ✅ Aktif (OUT 3&4) |
| **Preset Memory** | ⚠️ Load Slot 1–2 saja | ✅ Load & Save Penuh (8 Bank) |

> *Catatan: 1 kode aktivasi berlaku untuk 1 unit perangkat ESP32-S3. Jika masa Trial habis sebelum aktivasi, unit masuk ke mode aman terbatas sampai kode aktivasi dimasukkan melalui menu `TOOLS → SETUP & LISENSI`.*

---

## 📞 Dukungan, Pembelian Lisensi & Konsultasi

Ingin mendapatkan kode aktivasi **FULL**, paket *reseller*/perakit, atau bertanya seputar perakitan hardware?

* 💬 **WhatsApp / Developer (ELKASARI AUDIO):** **`0813-1857-4216`**
* 🌐 **Dokumentasi Wiring:** [readme_elkasari_dsp.html](https://erul46.github.io/EDSP32S3/readme_elkasari_dsp.html)
* Download 👉 **[Firmware ELKASARI DSP S3](https://github.com/erul46/Elkasari-DSP-DLMS/tree/main)**

---

<p align="center">
  <i>Dibuat dengan dedikasi untuk komunitas Audio &amp; Sound System Indonesia.</i>
</p>
