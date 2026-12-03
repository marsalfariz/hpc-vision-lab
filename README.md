# HPC Vision Lab

Aplikasi desktop Windows untuk deteksi objek real-time dengan YOLO11n. Jalankan model pada CPU atau GPU NVIDIA, amati hasil deteksi dan performa, lalu ekspor pengukuran ke CSV. Video diproses secara lokal menggunakan PyTorch, OpenCV, dan PySide6.

## Mulai di Windows

**Persyaratan.** Windows 64-bit, [Python 3.12 64-bit](https://www.python.org/downloads/windows/), dan internet saat instalasi awal. Siapkan beberapa GB ruang kosong untuk dependensi. VS Code opsional.

1. Buka PowerShell di folder proyek dan jalankan setup.

   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\setup.ps1
   ```

2. Setelah setup selesai, klik ganda [Jalankan HPC Vision Lab.bat](<Jalankan HPC Vision Lab.bat>) di File Explorer.

[setup.ps1](setup.ps1) menyiapkan lingkungan Python, memasang paket, memverifikasi bobot resmi YOLO11n, dan menguji CUDA. Jika Python berada di lokasi khusus, tambahkan `-PythonExe "C:\lokasi\python.exe"` ke perintah setup. Skrip juga mendukung `uv` jika sudah tersedia dengan Python 3.12.

Mode CUDA memakai PyTorch 2.9.1 dan torchvision 0.24.1 dengan runtime CUDA 12.6. Konfigurasi ini telah diuji dengan driver NVIDIA 566.24. Mode CPU tersedia saat CUDA tidak terdeteksi. [Paket PyTorch](https://pytorch.org/get-started/previous-versions/) · [Catatan CUDA 12.6](https://docs.nvidia.com/cuda/archive/12.6.0/cuda-toolkit-release-notes/index.html)

### Jalankan dari PowerShell atau VS Code

```powershell
.\.venv\Scripts\python.exe -m hpc_vision
```

Di VS Code, buka folder proyek, pasang ekstensi **Python** dan **Python Debugger** dari Microsoft, lalu pilih konfigurasi **HPC Vision Lab** dan tekan **F5**. [Panduan debugger VS Code](https://code.visualstudio.com/docs/python/debugging)

## Deteksi langsung

1. Pilih **Webcam** atau **File video**. Untuk webcam, coba indeks `0` terlebih dahulu. Jika kamera virtual muncul lebih dulu, pilih indeks kamera lain. Ukuran frame aktual tampil di bawah video.
2. Pilih mode komputasi dan **Resolusi model** (320, 480, atau 640 piksel), lalu klik **Mulai**. Resolusi model menentukan ukuran input YOLO. Untuk webcam, **Resolusi kamera** mengatur ukuran frame yang diminta ke driver.
3. Selama sesi berlangsung, ubah mode, jumlah thread CPU, atau resolusi model dari antarmuka. Klik **Berhenti** untuk mengganti sumber atau menutup kamera.

| Mode | Cara komputasi |
| --- | --- |
| CPU · Satu thread | Inferensi dengan satu thread intra-op PyTorch. |
| CPU · Banyak thread | Inferensi dengan jumlah thread yang dipilih, hingga 20 prosesor logis pada i7-13700H. |
| CUDA · FP32 | Inferensi GPU menggunakan FP32 dengan TF32 dinonaktifkan. |
| CUDA · FP16 | Inferensi GPU menggunakan FP16 jika pemeriksaan perangkat berhasil. |

Aplikasi menampilkan kotak, kelas objek COCO, dan skor deteksi. Untuk melihat selisih throughput pada file video, aktifkan **Proses file secepat mungkin** sebelum menekan **Mulai**, lalu amati **FPS proses** dan **Inferensi**. Pemutaran biasa mengikuti laju sumber jika metadata FPS tersedia. Webcam bergantung pada laju frame yang dikirim kamera.

## Benchmark video

1. Hentikan sesi, pilih satu **File video**, lalu tentukan resolusi model dan jumlah thread CPU.
2. Klik **Benchmark video**. Aplikasi menguji mode yang tersedia secara berurutan, dengan tiga putaran pemanasan per mode dan hingga 120 frame awal yang sama.
3. Baca **FPS pipeline**, **Inferensi**, dan **Speedup** di tabel hasil. Gunakan **Ekspor benchmark CSV** untuk menyimpan perbandingan.

FPS pipeline mengukur baca/dekode, deteksi, dan anotasi. Benchmark berjalan tanpa jeda pemutaran dan penggambaran pratinjau. Speedup adalah FPS pipeline suatu mode dibagi FPS CPU satu thread pada run yang sama, jika baseline valid dan jumlah frame serta resolusi model cocok. Untuk mengulang pengujian, gunakan file, resolusi model, jumlah thread, dan kondisi daya yang sama.

## Metrik dashboard

| Metrik | Yang diukur |
| --- | --- |
| **FPS proses** | Frame yang selesai dideteksi, dianotasi, dan disiapkan untuk Qt. |
| **FPS tampilan** | Frame unik yang digambar Qt. Saat hasil masuk lebih cepat, pratinjau mengambil frame terbaru. |
| **Inferensi** | Durasi *forward pass* YOLO pada frame terakhir. Pengukuran GPU menunggu pekerjaan CUDA selesai. |
| **End-to-end** | Waktu dari awal pembacaan frame hingga selesai digambar Qt. Antrean internal kamera sebelum pembacaan dan pemindaian layar berada di luar pengukuran. |
| **CPU, RAM, GPU, VRAM** | Penggunaan perangkat secara keseluruhan. GPU dan VRAM dibaca lewat NVIDIA NVML. Jika sensor tidak bisa dibaca, antarmuka menampilkan **Tidak tersedia**. |

FPS memakai jendela sekitar 1,5 detik dan mulai tampil setelah setengah detik pengamatan. Grafik menampilkan 30 detik terakhir untuk konfigurasi aktif. **Ekspor sesi CSV** mencatat semua segmen sejak aplikasi dibuka, umumnya setiap 0,5 detik serta sekali saat sesi selesai. Kolom `video_pacing` berisi `source` atau `maximum` untuk file video. Sel kosong menunjukkan nilai yang belum terukur atau tidak berlaku.

## Pemecahan masalah

| Gejala | Langkah pemeriksaan |
| --- | --- |
| Webcam gagal dibuka | Periksa izin kamera, tutup aplikasi lain yang memakai kamera, atau coba indeks dan resolusi lain. |
| Video gagal dibaca | Coba MP4 H.264. Detail kesalahan muncul di status aplikasi dan di terminal. |
| CUDA tidak muncul | Jalankan pemeriksaan setup di bawah dan pastikan VS Code memakai interpreter `.venv\Scripts\python.exe`. |
| Bobot model gagal diverifikasi | Hapus `models\yolo11n.pt`, lalu jalankan ulang `setup.ps1` untuk mengunduh ulang bobot. |

```powershell
.\.venv\Scripts\python.exe -m hpc_vision --setup-check
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

[Dokumentasi YOLO11](https://docs.ultralytics.com/models/yolo11/) · [Bobot resmi YOLO11n](https://github.com/ultralytics/assets/releases/tag/v8.3.0) · [Lisensi Ultralytics](https://www.ultralytics.com/license)
