# Kamera Smart Heater (Web Bluetooth & Face Detection)

Antarmuka kamera berbasis web (GitHub Pages) untuk proyek **Smart Water Heater** (Arduino Uno + ESP32). Website ini mendeteksi keberadaan dan jarak wajah pengguna secara otomatis menggunakan kamera browser, lalu mengirimkan data jarak tersebut ke **HEATER-ESP32** melalui **Web Bluetooth API**.

## Fitur Utama
- **Deteksi Wajah Real-time:** Menghitung perkiraan jarak wajah pengguna dalam satuan meter menggunakan MediaPipe Face Detection.
- **Koneksi Web Bluetooth (BLE):** Mengirimkan data jarak langsung ke ESP32 (`HEATER-ESP32`) untuk mengaktifkan Mode 3 (Smart).
- **Status Otomatis:** Mengirim nilai `-1` jika tidak ada wajah terdeteksi, dan mengirim angka jarak (meter) jika wajah terdeteksi.

## Cara Penggunaan
1. Aktifkan **Mode 3 · Smart (kamera)** pada dashboard kontrol alat (`http://192.168.4.1`).
2. Pastikan HP terhubung ke internet, serta aktifkan **Bluetooth** dan **Lokasi (GPS)**.
3. Buka halaman ini melalui **Google Chrome (Android)** dan izinkan akses kamera.
4. Klik tombol **Hubungkan ke HEATER-ESP32** lalu pilih perangkat `HEATER-ESP32`.
