# 🚗 SmartPark AI - Automatic Gate System (Face, NIK, Plat & RFID Card)

Sistem palang parkir otomatis berbasis AI yang mengintegrasikan verifikasi **Wajah (Face Recognition)**, **NIK (Nomor Induk Kependudukan)**, **Nomor Plat Kendaraan**, dan **Kartu RFID / Tap Card**.

Dibuat khusus untuk **Tugas Eskul Coding** dengan standar antarmuka modern (Cyberpunk Dark Mode, Glassmorphism, Dual Gate Mode, Live Webcam Scanning, dan Animasi Palang Parkir 3D).

---

## 🚀 Fitur Utama
1. **Live AI Scanner Gate Terminal**:
   - WebCam Scanner terintegrasi dengan overlay HUD target real-time.
   - Dual Mode Switcher: **MASUK (IN)** & **KELUAR (OUT)**.
   - Simulator Tempel Kartu RFID (bisa via klik chip / input manual / tekan tombol `[T]`).
2. **Animasi Palang Parkir (Barrier Arm Visualizer)**:
   - Palang naik/turun otomatis dengan durasi timer.
   - Indikator lampu status (Merah: Locked, Hijau: Access Granted).
   - Efek Suara (Web Audio Synthesizer) saat palang terbuka atau ditolak.
3. **Form Registrasi Member Baru**:
   - Pendaftaran NIK, Nama Lengkap, Nomor Plat, UID Kartu RFID, dan Foto Acuan Wajah (bisa ambil langsung dari WebCam atau Upload).
   - Auto Generator UID Kartu dan Sampel AI Avatar.
4. **Data Sampel Instan (Inject Sample Data)**:
   - Cukup 1-klik untuk memasukkan 3 member dummy beserta foto dan plat nomor acuan untuk langsung dites.
5. **Database & Export Log**:
   - Perekaman riwayat masuk/keluar lengkap dengan timestamp, foto scan, NIK, plat nomor, dan status palang.
   - Fitur Filter pencarian member & Export Log ke file CSV.

---

## ⚡ Cara Deploy ke Vercel (100% Ready)

Proyek ini menggunakan **Pure Client-Side Web Architecture** (`HTML5`, `Vanilla CSS`, `JS`, `IndexedDB/LocalStorage`), sehingga **SANGAT SIAP (100% READY)** untuk dideploy langsung ke **Vercel** tanpa butuh konfigurasi server!

### Opsi A: Via Vercel Web Dashboard (Paling Mudah)
1. Push / Upload repository folder `projek 3` ini ke akun **GitHub** kamu.
2. Buka [Vercel Dashboard](https://vercel.com/dashboard) dan klik **"Add New..."** $\rightarrow$ **"Project"**.
3. Pilih repository GitHub proyek ini.
4. Klik **Deploy**! (Vercel akan otomatis mengenali berkas `index.html` & `vercel.json`).

### Opsi B: Via Vercel CLI (Terminal)
Jalankan perintah ini di folder proyek:
```bash
npx vercel
```
Ikuti petunjuk di layar, dan link proyek web kamu akan langsung aktif secara publik dalam hitungan detik!

---

## 💻 Cara Menjalankan Secara Lokal

Cukup buka berkas `index.html` langsung di browser kesayangan kamu (Chrome, Edge, Firefox), atau gunakan Live Server:
```bash
npx serve .
```

---

## 🏆 Kebutuhan Eskul Coding
* **Frontend Design**: Modern HSL Palette, Cyberpunk Theme, Glassmorphism, CSS 3D Barrier Animation.
* **Storage Engine**: Zero-Setup LocalStorage & IndexedDB (data tersimpan aman walau halaman direfresh).
* **Audio FX**: Web Audio Synthesizer API (tanpa perlu file audio external).
