# PROJECT-SO-ANDRI5.4

#### Langkah 1: Informasi Sistem
Jalankan `systeminfo` untuk mendapatkan spesifikasi komputer (OS, RAM, CPU, dll.).
- Buka CMD sebagai Administrator.
- Jalankan: `systeminfo > system_health_report.txt`
- Catat: Ini akan menyimpan output ke file `system_health_report.txt`. Contoh output normal: Windows version, total RAM (mis. 8GB), CPU model, uptime, dll. Jika RAM rendah atau uptime lama tanpa restart, itu bisa indikasi masalah.

#### Langkah 2: Cek Disk
Gunakan `chkdsk` untuk scan error disk pada drive C:.
- Jalankan: `chkdsk C: /f /r >> system_health_report.txt`
  - `/f`: Perbaiki error.
  - `/r`: Scan sektor buruk.
- Catat: Ini mungkin memerlukan restart jika `/f` digunakan. Output normal: "No errors found" atau perbaikan minor. Jika banyak error, disk mungkin bermasalah – backup data penting.

#### Langkah 3: Monitor Proses
Lihat proses aktif dengan `tasklist`.
- Jalankan: `tasklist >> system_health_report.txt`
- Catat: Daftar proses dengan PID, nama, dan penggunaan memori. Output normal: Proses sistem seperti svchost.exe, explorer.exe, dll.

#### Langkah 4: Analisis
Identifikasi proses yang menggunakan resource berlebihan.
- Dari output `tasklist`, cari proses dengan memori tinggi (mis. >500MB). Contoh:
  - Jika Chrome.exe menggunakan >1GB, itu normal untuk browser dengan banyak tab.
  - Jika proses tidak dikenal (mis. malware), gunakan Task Manager (Ctrl+Shift+Esc) untuk end task.
- Tambahkan analisis manual ke laporan: "Proses X menggunakan Y% CPU – periksa jika abnormal."

#### Langkah 5: Buat Laporan
Gabungkan semua hasil ke dalam dokumen (mis. Word atau teks).
- Buka `system_health_report.txt` dan salin ke dokumen baru.
- Tambahkan bagian analisis: Ringkas apakah sistem sehat (mis. "Sistem stabil, disk bersih, proses normal").
- Simpan sebagai `System_Health_Report_[Tanggal].docx`.

#### Tugas Tambahan: Jalankan Health Check Mingguan
Untuk monitoring rutin:
1. **Buat Script Batch**: Simpan kode berikut sebagai `weekly_health_check.bat`:
   ```
   @echo off
   echo Weekly System Health Check - %date% > weekly_health_%date:~-10,4%-%date:~-5,2%-%date:~-2,2%.txt
   systeminfo >> weekly_health_%date:~-10,4%-%date:~-5,2%-%date:~-2,2%.txt
   echo. >> weekly_health_%date:~-10,4%-%date:~-5,2%-%date:~-2,2%.txt
   tasklist >> weekly_health_%date:~-10,4%-%date:~-5,2%-%date:~-5,2%-%date:~-2,2%.txt
   echo Health check complete. Check weekly_health_[date].txt
   ```
   - Jalankan mingguan: Klik dua kali file atau jadwalkan via Task Scheduler (cari di Start, buat task mingguan).
2. **Bandingkan Hasil**: Setelah beberapa minggu, bandingkan file:
   - Uptime: Jika meningkat drastis, sistem jarang restart.
   - Memori/Proses: Jika proses baru muncul atau memori naik, periksa update/software baru.
   - Disk: Jika error bertambah, ganti disk.
   - Simpan laporan di folder khusus, mis. `D:\HealthReports`.

#### Tips Tambahan
- **Waktu Pengerjaan**: Sekitar 10-15 menit per check (termasuk analisis).
- **Alternatif Tools**: Untuk detail lebih, gunakan Resource Monitor (resmon) atau third-party seperti HWMonitor.
- **Pencegahan**: Jalankan disk cleanup (`cleanmgr`) dan defrag (`defrag C:`) secara berkala.
- Jika sistem lambat, restart atau update driver.
