# AI Oral Cancer Detection

Aplikasi web untuk skrining awal kanker mulut dari foto: pengguna mengunggah gambar, model CNN mengklasifikasikannya (**Cancer** / **Non-Cancer**), dan aplikasi menampilkan peta panas **Grad-CAM** yang menunjukkan area gambar yang paling memengaruhi keputusan model, lalu membuat laporan PDF.

> **Disclaimer medis:** sistem ini hanya untuk tujuan penelitian dan pembelajaran. Hasilnya bukan diagnosis dan tidak menggantikan pemeriksaan tenaga medis.

## Fitur

- Klasifikasi dua kelas (Cancer / Non-Cancer) dengan **MobileNetV2** (transfer learning), input 224 x 224 piksel
- Visualisasi **Grad-CAM**: heatmap dan overlay pada gambar asli
- Laporan **PDF** hasil analisis (ReportLab)
- Aplikasi web **Flask** dengan antarmuka responsif dan service worker (PWA)
- Batas unggahan 16 MB; format PNG, JPG, JPEG, GIF

## Struktur proyek

```
app.py                  # Aplikasi Flask (rute, prediksi, Grad-CAM, PDF)
config.py               # Konfigurasi aplikasi
api/index.py            # Entry point untuk Vercel
models/                 # Bobot model MobileNetV2 (.pth)
utils/                  # gradcam.py, model_loader.py, image_processor.py, pdf_generator.py
templates/, static/     # Antarmuka web
enhanced-heatmap.py     # Implementasi Grad-CAM alternatif (belum dipakai app.py; butuh scipy)
```

Rute utama: `/` (beranda), `/predict` (POST, unggah gambar), `/download_pdf/<file>`, `/health`, `/test`.

## Cara menjalankan (lokal)

Disarankan memakai Python 3.10 atau 3.11, sesuai versi library yang dipatok di `requirements.txt`.

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Buka `http://127.0.0.1:5000`. Aplikasi memakai GPU jika CUDA tersedia, selain itu CPU.

Variabel lingkungan opsional:

| Variabel | Fungsi | Default |
|---|---|---|
| `SECRET_KEY` | Kunci sesi Flask | kunci pengembangan (ganti untuk penggunaan nyata) |
| `FLASK_DEBUG` | `1` untuk mode debug dan auto-reload | `0` |
| `HOST` | Alamat server; `0.0.0.0` agar bisa diakses dari jaringan (jangan dengan debug aktif) | `127.0.0.1` |

## Catatan penting

- **Angka performa di antarmuka belum didukung berkas evaluasi.** Teks "98.5% accuracy" dan "15,000+ training samples" tampil di antarmuka (`templates/index.html`, `templates/components/modals.html`) dan di `app.py`, tetapi repositori ini tidak memuat kode pelatihan, dataset, atau hasil evaluasi pada data uji. Sebelum dipresentasikan, dokumentasikan sumber angka itu (dataset, pembagian data, metrik pada data uji) atau sesuaikan teksnya.
- Hanya satu model (MobileNetV2) yang disertakan di repositori ini. Perbandingan dengan arsitektur lain (VGG16, ResNet50, DenseNet121) belum termasuk.
- Gambar unggahan dan PDF hasil analisis disimpan di `static/uploads/`. Folder ini di-ignore oleh git agar data yang diunggah tidak ikut ter-commit. Jangan mengunggah foto pasien nyata tanpa persetujuan.
- File `vercel.json` tersedia, tetapi deployment ke Vercel belum diverifikasi. PyTorch umumnya melebihi batas ukuran fungsi serverless Vercel, jadi disarankan menjalankan secara lokal atau memakai layanan hosting yang mendukung ukuran dependensi besar.

## Teknologi

Python, Flask, PyTorch, torchvision, OpenCV, Pillow, Matplotlib, ReportLab.
