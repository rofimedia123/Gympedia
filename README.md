# Gympedia 💪

**Panduan gerakan gym untuk pemula — 80 gerakan, 10 grup otot, animasi stickman interaktif.**

Gympedia adalah situs web statis satu halaman yang membantu pemula mengenal gerakan gym dengan benar. Setiap gerakan dilengkapi animasi stickman yang bisa dijeda, langkah melakukan, tips form, dan otot target.

![Tampilan Gympedia](preview.jpg)

## Demo

- **Live:** [rofimedia123.github.io/Gympedia](https://rofimedia123.github.io/Gympedia/)
- **Lokal:** buka `index.html` langsung di browser, atau jalankan server statis (lihat [Menjalankan di lokal](#menjalankan-di-lokal)).

## Fitur

- **80 gerakan**, 8 gerakan untuk setiap dari 10 grup otot (bahu, punggung, dada, perut, kaki, bisep, trisep, bokong, lengan bawah, betis).
- **Animasi stickman SVG interaktif** untuk setiap gerakan, digambar langsung di browser:
  - 80 pola animasi berbeda (satu per gerakan), termasuk variasi dengan dumbbell, barbell, kabel, mesin, bench, pull-up bar, dan tali.
  - Gerakan mengalir: ritme repetisi dengan jeda singkat di ujung, follow-through antar sendi, serta napas dan ayunan halus agar tidak kaku.
  - Bisa **dijeda / diputar** kapan saja.
  - Tampilan depan dan samping, dengan sisi tubuh terjauh diredupkan untuk memberi kedalaman.
- **Panduan lengkap per gerakan:** level kesulitan, set, repetisi, deskripsi, 3 langkah melakukan, 2 tips form, dan daftar otot target.
- **Pencarian instan** untuk nama gerakan, grup otot, atau otot target.
- **Tombol "Acak Gerakan"** untuk memilih gerakan secara acak dari seluruh 80 gerakan.
- **Halaman per grup otot** dengan URL yang bisa dibagikan (deep link), misalnya `#/grup/bahu` atau `#/grup/betis`.
- **Modal detail** dengan navigasi ke gerakan sebelumnya/selanjutnya.
- **Responsif** untuk desktop, tablet, dan ponsel, termasuk menu navigasi mobile.
- **Aksesibilitas:** struktur heading yang benar, kontras warna terjaga, navigasi keyboard, dukungan `prefers-reduced-motion`, dan fokus yang jelas.
- **Tanpa dependensi berat:** tanpa framework, tanpa build step, tanpa database. Hanya Google Fonts (dengan fallback ke font sistem).

## Cara penggunaan

1. Klik kartu grup otot untuk melihat 8 gerakan di dalamnya.
2. Klik salah satu kartu gerakan untuk membuka modal detail dan animasi.
3. Gunakan tombol **Sebelumnya** / **Selanjutnya** di modal untuk berpindah gerakan.
4. Tekan **Jeda** untuk menghentikan animasi, lalu **Putar** untuk melanjutkannya.

### Pintasan keyboard

| Tombol | Fungsi |
| --- | --- |
| `/` | Fokus ke kolom pencarian (saat tidak sedang mengetik) |
| `Enter` / `Spasi` | Membuka kartu yang sedang difokus |
| `Esc` | Menutup modal atau hasil pencarian |

## Daftar gerakan

| # | Grup otot | Fokus utama | Gerakan |
| --- | --- | --- | --- |
| 1 | **Bahu** | Deltoid | Shoulder Press, Lateral Raise, Front Raise, Arnold Press, Upright Row, Rear Delt Fly, Barbell Overhead Press, Dumbbell Shrug |
| 2 | **Punggung** | Latissimus & Rhomboid | Pull-up, Lat Pulldown, Seated Row, Bent-over Row, Face Pull, Single-Arm Dumbbell Row, Straight-Arm Pulldown, Chest-Supported Row |
| 3 | **Dada** | Pectoralis Major | Push-up, Bench Press, Incline Press, Dumbbell Pullover, Chest Dip, Dumbbell Bench Press, Cable Crossover, Decline Push-up |
| 4 | **Perut** | Rectus Abdominis | Crunch, Plank, Leg Raise, Hollow Hold, Russian Twist, Cable Crunch, Hanging Knee Raise, Mountain Climber |
| 5 | **Kaki** | Quadriceps & Hamstring | Squat, Lunge, Leg Press, Romanian Deadlift, Leg Extension, Goblet Squat, Step-up, Lying Leg Curl |
| 6 | **Bisep** | Biceps Brachii | Dumbbell Curl, Hammer Curl, Preacher Curl, Concentration Curl, Cable Curl, Barbell Curl, Incline Curl, Chin-up |
| 7 | **Trisep** | Triceps Brachii | Triceps Pushdown, Overhead Extension, Skull Crusher, Bench Dip, Kickback, Triceps Dip, Diamond Push-up, Cable Overhead Extension |
| 8 | **Bokong** | Gluteus Maximus | Hip Thrust, Glute Bridge, Cable Kickback, Bulgarian Split Squat, Sumo Squat, Cable Pull-Through, Hip Abduction, Good Morning |
| 9 | **Lengan Bawah** | Forearm & Grip | Wrist Curl, Reverse Wrist Curl, Reverse Curl, Farmer Carry, Dead Hang, Behind-the-Back Wrist Curl, Cable Wrist Curl, Reverse Preacher Curl |
| 10 | **Betis** | Gastrocnemius & Soleus | Standing Calf Raise, Seated Calf Raise, Donkey Calf Raise, Jump Rope, Single-Leg Calf Raise, Leg Press Calf Raise, Dumbbell Calf Raise, Tibialis Raise |

## Menjalankan di lokal

Karena seluruh aplikasi ada dalam satu file HTML, cukup buka `index.html` di browser. Untuk hasil terbaik (dan agar font Google termuat), jalankan server statis sederhana:

```bash
# Python 3
python -m http.server 8080

# atau dengan Node.js
npx serve .
```

Lalu buka `http://localhost:8080`.

> Catatan: font dimuat dari Google Fonts. Tanpa koneksi internet, situs tetap berfungsi dengan font sistem.

## Teknologi

- **HTML5 + CSS3** — custom properties, grid, flexbox, `clamp()`, dan animasi CSS.
- **Vanilla JavaScript (ES2020)** — data gerakan, mesin animasi, renderer kartu, routing, pencarian, dan modal.
- **SVG + `requestAnimationFrame`** — satu loop animasi untuk semua rig stickman; pose dihitung dari sudut persendian, bukan gambar atau video.
- **Google Fonts** — Space Grotesk (judul) dan Inter (teks).
- **Tanpa** framework, bundler, package manager, atau backend.

## Struktur proyek

```text
gympedia/
├── index.html    # Seluruh aplikasi: HTML, CSS, data 80 gerakan, mesin animasi, dan logika UI
├── preview.jpg   # Tangkapan layar untuk README
└── README.md
```

Di dalam `index.html`, bagian-bagian utamanya:

| Bagian | Isi |
| --- | --- |
| `<style>` | Tema gelap neon-lime, layout responsif, komponen kartu, modal, dan animasi CSS |
| `GROUPS` / `E(...)` | Data 10 grup otot dan 80 gerakan (level, set, rep, langkah, tips, otot target) |
| `PATTERNS` / `P(...)` | 80 pola animasi; pose awal dan akhir diinterpolasi dengan kurva repetisi (`repEase`), atau memakai `fn` khusus untuk gerakan dinamis |
| `createRig` / `renderRig` | Membangun elemen SVG stickman, peralatan, dan scene, lalu menggambar pose tiap frame dengan follow-through sendi, napas, dan ayunan halus |
| `startLoop` | Satu loop `requestAnimationFrame` untuk semua animasi yang aktif |
| UI / routing | Pencarian, tombol acak, render kartu, modal detail, dan hash routing (`#/grup/{id}`) |

## Menambah atau mengubah gerakan

1. Tambahkan entri baru di `GROUPS` dengan helper `E(nama, pattern, level, set, rep, deskripsi, langkah, tips, otot)`.
2. Buat pola animasi dengan `P(id, view, poseA, poseB, opsi)`:
   - `view` `'front'` atau `'side'`.
   - `poseA` / `poseB` berisi `hipX`, `hipY`, `torso`, `armL`, `armR`, `legL`, `legR`, `footL`, `footR`, `wristL`, `wristR`, `shrug`.
   - `opsi` mendukung `equip` (`dumbbell`, `dumbbellOne`, `barbell`, `cable`, `barCable`, `ball`, `rope`, `hipBar`), `scene` (`floor`, `bench`, `incline`, `pullup`, `dip`, `benchDip`, `benchSeat`, `benchLow`, `legPress`, `legExt`, `preacher`, `decline`, `box`, dan lainnya), `cable`, `cable2`, `follow`, `ankleCable`, serta `duration`.
   - Untuk gerakan multi-fase, timpa `PATTERNS[id].fn = phase => pose(...)`.
3. Jika memakai peralatan atau scene baru, tambahkan gambarnya di `renderRig` atau `SCENES`.
4. Pastikan `pattern` pada data gerakan sama dengan `id` pola animasinya.

## Aksesibilitas & performa

- Semua kartu bisa diakses dengan keyboard (`Enter`/`Spasi`) dan memiliki label yang jelas.
- Modal detail memiliki `role="dialog"`, `aria-modal`, tombol tutup berlabel, serta navigasi yang dapat difokus.
- `prefers-reduced-motion` dihormati untuk animasi dekoratif.
- SVG dan animasi berjalan di satu loop terpusat; rig dihancurkan saat modal ditutup agar tidak menumpuk.
- Tidak ada permintaan jaringan selain font; seluruh data dan animasi tersedia offline setelah halaman dimuat.

## Kontribusi

Saran gerakan baru, perbaikan teknik, koreksi tips form, atau peningkatan aksesibilitas sangat diterima. Silakan buka *issue* atau kirim *pull request*.

## Disclaimer

Gympedia adalah panduan belajar umum, bukan pengganti instruktur berpengalaman atau nasihat medis profesional. Mulailah dengan beban ringan, utamakan teknik yang benar, dan hentikan latihan jika terasa nyeri.
