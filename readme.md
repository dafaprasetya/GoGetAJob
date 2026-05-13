# GoGetAJob

Capek scroll JobStreet dan Glints satu-satu? Biar bot yang kerja, kamu tinggal pilih.

GoGetAJob adalah aplikasi desktop Windows yang secara otomatis mencari lowongan kerja dari Jobstreet dan Glints, lalu membuatkan cover letter personal menggunakan AI — berdasarkan CV kamu dan deskripsi pekerjaan yang sesungguhnya.

---

## Fitur

- Scraping otomatis dari Jobstreet dan Glints secara headless (tanpa buka browser)
- Hasil ditampilkan dalam tabel — pilih mana yang menarik
- Generate cover letter otomatis via AI (Groq / OpenRouter)
- Baca CV dari file PDF yang kamu pilih sendiri
- Cover letter bisa dalam Bahasa Indonesia atau English
- Simpan cover letter ke file `.txt` dengan nama dan folder pilihan sendiri
- Antarmuka GUI yang bersih, tidak perlu coding sama sekali

---

## Download dan Instalasi

1. Download release terbaru di halaman [Releases](../../releases)
2. Extract file zip ke folder mana saja
3. Pastikan struktur folder seperti ini:

```
GoGetAJob/
├── GoGetAJob.exe
├── msedgedriver.exe      <- wajib, versi harus sesuai Edge kamu
└── uhuy.ico
```

`msedgedriver.exe` tidak disertakan dalam package. Download sesuai versi Microsoft Edge kamu di:
https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/

---

## Cara Pakai

### 1. Cek versi Microsoft Edge
Buka Edge, masuk ke `edge://settings/help`, catat versi yang tertera (contoh: `120.0.2210.91`).

### 2. Download msedgedriver yang sesuai
Download di https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/ — pilih versi yang cocok, taruh di folder yang sama dengan `GoGetAJob.exe`.

### 3. Jalankan GoGetAJob.exe

### 4. Setup AI di Settings
Klik tombol Settings di pojok kanan atas:
- Pilih provider: `groq` atau `openrouter`
- Masukkan API key dan model yang ingin digunakan

| Provider | Gratis | Link |
|---|---|---|
| Groq | Ya | https://console.groq.com |
| OpenRouter | Ya (model tertentu) | https://openrouter.ai |

### 5. Cari Lowongan
- Isi nama pekerjaan, lokasi, dan max job per platform
- Centang platform yang ingin di-scrape
- Klik Cari Pekerjaan

### 6. Generate Cover Letter
- Pilih salah satu job dari tabel hasil
- Pilih bahasa (Indonesia / English)
- Pilih file CV kamu (format PDF)
- Klik Generate Cover Letter
- Salin atau simpan hasilnya

---

## Requirements

- Windows 10/11
- Microsoft Edge (versi terbaru disarankan)
- msedgedriver.exe (sesuai versi Edge)
- Koneksi internet
- API key Groq atau OpenRouter (gratis)

---

## Cara Dapat API Key Gratis

**Groq (rekomendasi — cepat dan gratis):**
1. Daftar di https://console.groq.com
2. Masuk ke menu API Keys, klik Create API Key
3. Copy key dan paste di Settings aplikasi
4. Model rekomendasi: `llama-3.3-70b-versatile`

**OpenRouter:**
1. Daftar di https://openrouter.ai
2. Masuk ke Keys, klik Create Key
3. Pilih model gratis seperti `meta-llama/llama-3.1-8b-instruct:free`

---

## FAQ

**Muncul error "msedgedriver not found"**
Pastikan `msedgedriver.exe` ada di folder yang sama dengan `GoGetAJob.exe` dan versinya sesuai dengan Microsoft Edge yang terinstall.

**Hasil scraping kosong atau timeout**
Kemungkinan struktur halaman Jobstreet/Glints berubah, atau koneksi lambat. Coba lagi beberapa saat.

**Cover letter tidak relevan dengan CV saya**
Pastikan CV dalam format PDF yang bisa dibaca teks (bukan hasil scan gambar). PDF hasil scan tidak bisa dibaca oleh aplikasi ini.

**Apakah API key saya aman?**
API key disimpan hanya di memory selama aplikasi berjalan, tidak dikirim ke server manapun selain provider AI yang kamu pilih (Groq/OpenRouter).

---

## Disclaimer

Aplikasi ini dibuat untuk membantu proses pencarian kerja secara personal. Gunakan secara bijak dan sesuai dengan Terms of Service masing-masing platform (Jobstreet, Glints). Developer tidak bertanggung jawab atas penyalahgunaan aplikasi ini.

---

## Lisensi

MIT License

Copyright (c) 2025 dafaprasetya

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.