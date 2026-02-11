# 📚 Panduan Instalasi Lengkap - Gold Tracker PRO

## 🖥️ Requirements (Spesifikasi Minimal)

- **OS:** Windows 7+, Linux, atau Mac
- **Python:** 3.8 atau lebih baru
- **RAM:** 2 GB minimum (4 GB recommended)
- **Internet:** Stabil untuk fetch data & web server

---

## 📥 INSTALASI STEP BY STEP

### STEP 1: Install Python (Jika Belum)

1. Buka https://www.python.org/downloads/
2. Download **Python 3.11 atau 3.12** (versi terbaru)
3. Jalankan installer
4. ⚠️ **PENTING:** Centang ☑️ "Add Python to PATH"
5. Klik "Install Now"
6. Tunggu hingga selesai

**Verifikasi:**
```bash
python --version
```
Jika output seperti `Python 3.11.x`, success ✅

---

### STEP 2: Download/Clone Project

**Option A: Download ZIP (Mudah)**
1. Download project ini
2. Extract ke folder: `C:\Users\[Nama]\Documents\Gold-Tracker`

**Option B: Git Clone (Lebih Rapi)**
```bash
git clone [url-repo] Gold-Tracker
cd Gold-Tracker
```

---

### STEP 3: Install Dependencies

**Windows:**
```bash
setup.bat
```

**Linux/Mac:**
```bash
chmod +x setup.sh
./setup.sh
```

**Manual (Semua OS):**
```bash
pip install -r requirements.txt
```

Status ✅ jika muncul "Successfully installed..."

---

### STEP 4: Verifikasi Setup

Jalankan test import:
```bash
python -c "import streamlit; import sqlite3; print('OK')"
```

Expected output: `OK`

---

## 🚀 MENJALANKAN APLIKASI

### Method 1: Menggunakan Start Script (Recommended)

**Windows:**
1. Double-click file `start_all.bat`
2. Tunggu 5 detik
3. Website otomatis buka di browser

**Linux/Mac:**
Buat file `start_all.sh`:
```bash
#!/bin/bash
python3 emas.py &
sleep 3
streamlit run app_emas.py
```

Jalankan:
```bash
chmod +x start_all.sh
./start_all.sh
```

---

### Method 2: Manual (Dua Terminal)

**Terminal 1 - Jalankan Backend (Update Harga):**
```bash
python emas.py
```

Output yang diharapkan:
```
🤖 Menghubungi Server...
✅ Data Baru Disimpan
```

**Terminal 2 - Jalankan Frontend (Website):**
```bash
streamlit run app_emas.py
```

Output yang diharapkan:
```
You can now view your Streamlit app in your browser.

Local URL: http://localhost:8501
```

---

### Method 3: Development Mode

Jika ingin auto-reload saat edit file:
```bash
streamlit run app_emas.py --logger.level=debug
```

---

## 🌐 Akses Website

### Dari PC Lokal
- Buka: **http://localhost:8501**
- atau: **http://127.0.0.1:8501**

### Dari HP/Tablet (WiFi Sama)

1. **Cari IP Komputer Anda:**

   **Windows:**
   ```bash
   ipconfig
   ```
   Cari "IPv4 Address" (biasanya 192.168.x.x)

   **Linux/Mac:**
   ```bash
   ifconfig
   ```
   Cari "inet" (biasanya 192.168.x.x)

2. **Di HP, Buka Browser:**
   - Ketik: `http://192.168.1.100:8501` (ganti 100 dengan IP Anda)

3. **Jika Tidak Terhubung:**
   - Pastikan PC dan HP di WiFi yang sama
   - Disable firewall sementara
   - Atau jalankan: `streamlit run app_emas.py --server.address 0.0.0.0`

---

## ⚠️ Troubleshooting

### Error: "command not found: python"
**Solusi:**
- Restart terminal/cmd
- Cek instalasi Python: `python --version`
- Gunakan `python3` jika di Linux/Mac

### Error: "No module named 'streamlit'"
**Solusi:**
```bash
pip install streamlit
```

### Database Kosong / Error koneksi
**Solusi:**
1. Pastikan internet terhubung
2. Jalankan `emas.py` dulu
3. Tunggu 10-20 detik
4. Refresh browser (F5)

### "Address already in use" error
**Solusi:**
```bash
streamlit run app_emas.py --server.port 8502
```
Buka: `http://localhost:8502`

### Website tidak accessible dari HP
**Solusi:**
1. Pastikan WiFi WiFi yang sama
2. Test ping ke PC dari HP
3. Jalankan: `streamlit run app_emas.py --server.address 0.0.0.0`
4. Cek firewall Windows

---

## 📊 First Run Checklist

Setelah instalasi, pastikan:

- [ ] ✅ Python terinstall dengan benar
- [ ] ✅ Semua dependencies installed (`pip list`)
- [ ] ✅ File `emas.py` dan `app_emas.py` ada
- [ ] ✅ `emas.py` berjalan tanpa error
- [ ] ✅ Website buka di browser
- [ ] ✅ Harga emas ditampilkan
- [ ] ✅ Dapat membuat Price Alert
- [ ] ✅ Dapat menambah Berita
- [ ] ✅ Chart tampil dengan baik

---

## 🎯 Demo Data

Jika ingin coba tanpa jalankan `emas.py`, implit database demo:

1. Download `riwayat_emas_demo.db`
2. Copy ke folder project sebagai `riwayat_emas.db`
3. Jalankan `streamlit run app_emas.py`

---

## 🔧 Konfigurasi Advanced

### Ubah Port Website
Edit file `app_emas.py` atau jalankan dengan:
```bash
streamlit run app_emas.py --server.port [PORT]
```

### Ubah Interval Update Harga
Edit `emas.py`:
```python
UPDATE_INTERVAL = 60  # detik
```

### Ubah Schedule Libur
Edit `operasi_schedule.py`:
```python
self.hari_tutup = [5, 6]  # Ubah hari libur di sini
```

---

## 📝 Logging & Monitoring

Lihat logs aplikasi:
```bash
tail -f gold_tracker.log
```

Enable verbose logging:
Edit `config.py`:
```python
LOG_LEVEL = "DEBUG"
```

---

## 🆘 Support & Help

Jika ada error:

1. **Cek error message** - bacakan dengan teliti
2. **Cek internet** - ping google.com
3. **Restart aplikasi** - close semua terminal & mulai lagi
4. **Clear cache** - hapus folder `__pycache__`
5. **Fresh install** - uninstall & install ulang

---

## ✅ Installation Selesai!

Setelah setup berhasil, aplikasi siap digunakan:

- 📊 **Dashboard** → Monitor harga real-time
- 📰 **Berita** → Analisis market news
- 🔔 **Alert** → Notifikasi harga target
- 📥 **Download** → Export data
- ⚙️ **Settings** → Konfigurasi

**Happy Trading! 💰📈**

---

*Last Updated: 2026-02-08*
*For latest updates, check README.md*
