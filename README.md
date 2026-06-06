# 🏋️‍♂️ Fitness Workout App (Flutter UI)

Aplikasi mobile berbasis Flutter yang dirancang untuk membantu pelacakan kebugaran (fitness tracker), perencanaan menu makanan (meal planner), serta pemantauan waktu tidur (sleep tracker) dengan desain antarmuka (UI) yang modern, bersih, dan interaktif.

---

## 🌟 Fitur Utama

Aplikasi ini mencakup berbagai modul UI menarik yang siap digunakan:

1. **⚡ Onboarding & Welcome Screen**
   - Halaman perkenalan interaktif bagi pengguna baru untuk memahami fungsi aplikasi.
2. **🔒 Otentikasi & Profiling**
   - Halaman Login & Registrasi.
   - Setup profil kustom (berat badan, tinggi badan, target kebugaran).
3. **📊 Dashboard Utama (Home View)**
   - Ringkasan aktivitas harian, kalori, air minum, dan grafik perkembangan.
   - Notifikasi aktivitas terbaru.
4. **💪 Workout Tracker**
   - Daftar latihan fisik dengan kategori tingkat kesulitan.
   - Detail langkah latihan fisik beserta animasi/panduan.
   - Jadwal latihan harian/mingguan.
5. **🥗 Meal Planner**
   - Rekomendasi resep makanan sehat berdasarkan kebutuhan kalori.
   - Detail nutrisi (karbohidrat, protein, lemak).
   - Penjadwalan menu makanan.
6. **😴 Sleep Tracker**
   - Grafik kualitas tidur harian.
   - Pengaturan alarm tidur.
7. **📸 Photo Progress**
   - Dokumentasi foto perkembangan fisik (sebelum & sesudah).
   - Fitur komparasi visual.
8. **👤 User Profile**
   - Halaman manajemen profil dan pengaturan aplikasi.

---

## 🛠️ Teknologi & Library yang Digunakan

Aplikasi ini dibangun menggunakan framework **Flutter** dengan library pendukung berikut:

* **[fl_chart](https://pub.dev/packages/fl_chart)** - Menampilkan grafik perkembangan latihan & tidur secara dinamis.
* **[carousel_slider](https://pub.dev/packages/carousel_slider)** - Slider visual yang halus untuk onboarding.
* **[simple_circular_progress_bar](https://pub.dev/packages/simple_circular_progress_bar)** & **[simple_animation_progress_bar](https://pub.dev/packages/simple_animation_progress_bar)** - Indikator progres yang atraktif.
* **[animated_toggle_switch](https://pub.dev/packages/animated_toggle_switch)** - Tombol toggle interaktif yang responsif.
* **[readmore](https://pub.dev/packages/readmore)** - Pemotongan deskripsi panjang yang bisa diperluas.
* **[intl](https://pub.dev/packages/intl)** - Format tanggal & waktu lokal.
* **Google Fonts (Poppins)** - Tipografi modern dan premium.

---

## 🚀 Cara Menjalankan Project

Ikuti langkah-langkah berikut untuk menjalankan aplikasi di lingkungan lokal Anda:

### Prasyarat
* Pastikan Anda sudah menginstal [Flutter SDK](https://docs.flutter.dev/get-started/install) terbaru di perangkat Anda.
* Gunakan IDE favorit Anda seperti VS Code atau Android Studio.

### Langkah Instalasi

1. Clone repositori ini ke komputer lokal Anda:
   ```bash
   git clone https://github.com/Fachrilfr/fitness_workout_app.git
   ```
2. Masuk ke direktori project:
   ```bash
   cd fitness_workout_app
   ```
3. Unduh semua dependensi pub yang digunakan:
   ```bash
   flutter pub get
   ```
4. Jalankan aplikasi di Emulator atau perangkat fisik Anda:
   ```bash
   flutter run
   ```

---

## 📂 Struktur Folder Proyek

```text
lib/
├── common/             # Konstanta, ekstensi warna, dan helper bersama
├── common_widget/      # Widget kustom yang reusable (button, textfield, cell, row)
├── view/               # Tampilan layar/Screen per modul
│   ├── home/           # Dashboard & tracker aktivitas
│   ├── login/          # Proses login, registrasi, & isi profil
│   ├── main_tab/       # Tab bar navigasi utama
│   ├── meal_planner/   # Menu makanan & resep sehat
│   ├── on_boarding/    # Halaman intro pertama
│   ├── photo_progress/ # Progress foto tubuh
│   ├── profile/        # Pengaturan akun
│   ├── sleep_tracker/  # Tracker waktu tidur & alarm
│   └── workout_tracker/# Panduan olahraga & detail latihan
└── main.dart           # Titik awal jalannya aplikasi
```

---

## 📝 Lisensi
Proyek ini dibuat untuk tujuan pembelajaran dan pengembangan antarmuka pengguna (UI). Anda bebas menggunakan atau memodifikasinya untuk kebutuhan portofolio Anda.
