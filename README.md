# 🐻 Outrun the Bear!

**Game Endless Runner Kuis Matematika dengan Weighted Scoring dan Analisis Moving Average**

Game edukasi 3D bergaya *Subway Surfers* bertema hutan. Pemain berlari di 3 lajur sambil dikejar beruang, menghindari rintangan, mengumpulkan koin bintang, dan menjawab **5 soal Matematika SMA** di Gerbang Pos Kuis. Hasil tiap permainan disimpan ke database, dihitung **Weighted Score**-nya, lalu dianalisis dengan **Simple Moving Average (SMA)**.

- **Jenjang:** SMA
- **Materi:** Matematika SMA (20 soal di bank soal, 5 diambil acak per permainan)

---

## 🚀 Cara Menjalankan

Syarat: **Node.js 18 atau lebih baru** (cek dengan `node -v`).

```bash
cd outrun-the-bear
npm install
npm start
```

Buka **http://localhost:3000** di browser.

- Database SQLite (`database/outrun_the_bear.sqlite`) dibuat otomatis saat server pertama kali jalan, dan 20 soal langsung dimasukkan.
- `npm run dev`: jalan dengan auto-restart saat file diubah (Node 18.11+).
- `npm run seed`: mengisi ulang bank soal dari `src/data/quizData.js` (riwayat jawaban kuis ikut dihapus).
- Ganti port: `PORT=4000 npm start` (Windows PowerShell: `$env:PORT=4000; npm start`).

> Three.js disajikan dari `node_modules`, jadi game 3D tetap jalan tanpa internet. Tailwind (tampilan halaman situs), Chart.js (grafik analisis), dan Google Fonts memakai CDN. Kalau offline, halaman tetap berfungsi tetapi tampilannya lebih polos.

---

## 🎮 Cara Bermain

| Aksi | Keyboard | Layar sentuh / IFP |
|---|---|---|
| Pindah lajur | ← → atau A / D | Geser kiri/kanan, tombol ◀ ▶ |
| Lompat (batu, ular, landak) | ↑, W, Spasi | Geser ke atas, tombol ▲ |
| Merunduk (dahan pohon) | ↓, S | Geser ke bawah, tombol ▼ |
| Pause | P / Esc | Tombol ⏸ kuning |
| Pilih jawaban kuis | 1–4, Enter untuk lanjut | Klik/ketuk |

- 🐢 **Kura-kura raksasa** tidak bisa dilompati, jadi wajib pindah lajur.
- ⭐ Setiap ±13 detik muncul **Gerbang Pos Kuis**. Jawaban benar memberi **+50 koin, +200 skor, Hoverboard 5 detik** (kebal rintangan) dan mendorong beruang kembali ke jarak aman. Jawaban salah membuat beruang mendekat.
- ❤️ Menabrak rintangan mengurangi 1 nyawa dan membuat beruang maju. 3 kali tabrakan berarti tertangkap (**Game Over**).
- 🏁 Setelah soal ke-5, rintangan berhenti dan Garis Finish muncul. Lewati finish, pagar menutup, dan kamu **lolos dari beruang!**

---

## 📁 Struktur Folder

```
outrun-the-bear/
├── server.js                  # Entry point (async start)
├── package.json
├── database/                  # File SQLite (dibuat otomatis)
├── src/
│   ├── App.js                 # Class App: Express + middleware + routes + error handler
│   ├── config/
│   │   ├── config.js          # Bobot skor, window SMA, info jenjang/materi
│   │   └── Database.js        # Class Database (Singleton Sequelize)
│   ├── models/                # Model Sequelize (class extends Model)
│   │   ├── Player.js
│   │   ├── Question.js
│   │   ├── GameSession.js
│   │   ├── QuizAttempt.js
│   │   └── index.js           # Inisialisasi model + relasi
│   ├── services/              # Logika bisnis (OOP)
│   │   ├── ScoringService.js  # Weighted Scoring
│   │   ├── MovingAverage.js   # Simple Moving Average + analisis tren
│   │   ├── QuizService.js     # Bank soal, seeder, soal acak (Fisher–Yates)
│   │   ├── SessionService.js  # Validasi & simpan hasil (transaksi)
│   │   └── AnalyticsService.js# Leaderboard, statistik, kesulitan soal
│   ├── controllers/
│   │   ├── PageController.js  # Render halaman EJS
│   │   └── ApiController.js   # Endpoint JSON
│   ├── routes/
│   │   ├── WebRoutes.js
│   │   └── ApiRoutes.js
│   ├── data/quizData.js       # QUIZ_DATA: 20 soal + pembahasan
│   └── utils/seed.js          # npm run seed
├── views/                     # Template EJS
│   ├── partials/header.ejs, footer.ejs
│   ├── index.ejs              # Beranda
│   ├── game.ejs               # Game 3D (HUD, modal kuis, layar akhir)
│   ├── leaderboard.ejs
│   ├── analytics.ejs          # Grafik Weighted Score + SMA (Chart.js)
│   ├── questions.ejs          # Bank soal
│   └── error.ejs
└── public/
    ├── css/style.css, game.css
    └── js/game.js             # Three.js + Web Audio API (semua aset prosedural)
```

### Database (Sequelize + SQLite)

```
players (1) ──< game_sessions (1) ──< quiz_attempts >── (1) questions
```

| Tabel | Isi |
|---|---|
| `players` | nama pemain (unik) |
| `questions` | soal, opsi A–D, kunci, pembahasan, topik |
| `game_sessions` | skor lari, koin, jarak, nyawa, kuis benar, Weighted Score, grade, hasil (win/lose) |
| `quiz_attempts` | jawaban per soal per sesi, dipakai untuk analisis tingkat kesulitan soal |

---

## ⚖️ Weighted Scoring

Setiap komponen dinormalisasi ke skala 0–100, lalu dikalikan bobotnya (`src/services/ScoringService.js`):

```
Weighted Score = 0.40×Kuis + 0.25×Jarak + 0.20×Koin + 0.10×Nyawa + 0.05×Finish
```

| Komponen | Bobot | Normalisasi |
|---|---|---|
| Akurasi kuis | 40% | benar ÷ 5 × 100 |
| Jarak tempuh | 25% | min(jarak ÷ 1500 m, 1) × 100 |
| Koin | 20% | min(koin ÷ 500, 1) × 100 |
| Sisa nyawa | 10% | nyawa ÷ 3 × 100 |
| Lolos finish | 5% | 100 jika menang, 0 jika kalah |

Grade: **A** ≥ 85 · **B** ≥ 70 · **C** ≥ 55 · **D** ≥ 40 · **E** < 40. Bobot bisa diubah di `src/config/config.js`. Totalnya harus 1.00; kalau tidak, ScoringService akan melempar error.

Contoh: kuis 4/5 (80), jarak 1350 m (90), koin 320 (64), nyawa 2 (66,67), menang (100):
`0.4×80 + 0.25×90 + 0.2×64 + 0.1×66.67 + 0.05×100 = 78.97` → **Grade B**

## 📈 Analisis Moving Average

`src/services/MovingAverage.js` menghitung **Simple Moving Average**:

```
SMAₜ = (xₜ + xₜ₋₁ + … + xₜ₋ₙ₊₁) ÷ n
```

- **Per pemain:** n = 3 (3 permainan terakhir), ditampilkan di layar akhir game dan halaman Analisis.
- **Global:** n = 5 untuk tren seluruh permainan.
- **Tren:** SMA terakhir dibandingkan dengan SMA sebelumnya. Selisih > 1 berarti **Naik**, < −1 berarti **Turun**, selain itu **Stabil**.

---

## 🔌 REST API

| Method | Endpoint | Keterangan |
|---|---|---|
| GET | `/api/questions?n=5` | Soal acak |
| POST | `/api/sessions` | Simpan hasil permainan, balas Weighted Score, grade, peringkat, SMA, tren |
| GET | `/api/leaderboard?limit=10` | Skor tertinggi |
| GET | `/api/analytics` | Ringkasan, tren global, statistik pemain |
| GET | `/api/players/:name/history` | Riwayat skor + SMA satu pemain |

Contoh body `POST /api/sessions`:

```json
{
  "playerName": "Khandra", "result": "win", "rawScore": 1800, "coins": 320,
  "distance": 1350, "livesLeft": 2, "quizCorrect": 4, "quizTotal": 5, "durationSec": 90,
  "attempts": [{ "questionId": 1, "chosen": "B", "isCorrect": true }]
}
```

---

## 🧱 Konsep yang Dipakai

- **OOP:** semua lapisan berbentuk class (`App`, `Database`, model, service, controller, route). Contohnya **enkapsulasi** (`static #instance` privat di `Database`), **pewarisan** (`class Player extends Model`), pola **Singleton**, dan **dependency injection** (service dikirim ke controller lewat constructor). Di sisi game ada class `SoundFX`.
- **Asynchronous:** `async/await` untuk koneksi DB, query, transaksi, `Promise.all` untuk query paralel, dan `fetch()` dari browser untuk mengirim skor.
- **EJS:** template halaman, partial header/footer, data server (`QUIZ_DATA`) disisipkan ke game.
- **Sequelize:** model, validasi, relasi `hasMany/belongsTo`, transaksi, agregasi `COUNT/SUM ... GROUP BY`.
- **Algoritma:** Fisher–Yates shuffle (soal & opsi acak), spawning rintangan yang selalu menyisakan ≥ 1 lajur aman, deteksi tabrakan per lajur, normalisasi + pembobotan, SMA dengan running sum.

## 🎨 Aset

Semua grafis 3D (karakter, beruang, pohon, rintangan, koin, gerbang) dibuat prosedural dari geometri Three.js, dan semua suara (dengusan beruang, koin, whoosh, chime, buzzer, fanfare) disintesis dengan Web Audio API. Tidak ada file gambar atau audio eksternal.
