# Motion Graphic by Aditpedia

Skill agent untuk mengubah satu topik menjadi file MP4 motion graphic portrait 9:16 yang siap diunggah ke Reels, TikTok, atau Shorts. Skill ini membimbing agent bekerja sebagai penulis naskah voiceover, desainer motion graphic, dan editor audio sekaligus — dari naskah, rencana adegan, render bertahap, sampai verifikasi file hasil.

## Fitur utama

- **Format video tetap portrait 9:16** — 1080×1920, tidak perlu menanyakan orientasi ke user (referensi landscape tetap dibuat portrait).
- **Durasi mengikuti voiceover, maksimal 60 detik** — durasi = suara + 1 detik pembuka + 1,5 detik penutup, dibulatkan ke atas ke detik penuh.
- **30 fps konstan** — jumlah frame = durasi × 30.
- **Output MP4 H.264 + AAC** — video H.264 (yuv420p), audio AAC 48 kHz, tanpa watermark kecuali diminta user.
- **Naskah voiceover otomatis** — hook di 3 detik pertama, 2–3 poin inti, penutup; bahasa lisan, patokan ±2,5 kata per detik, tanpa mengarang fakta. Naskah/voiceover milik user dipakai apa adanya.
- **Tanya aset sekali saja** — suara voiceover, gambar/logo/ikon, video referensi gaya, dan musik latar ditanyakan sekaligus. Tanpa aset, agent membuat grafis sendiri lewat kode.
- **Rencana adegan disetujui dulu** — agent mengukur durasi suara dan jeda antarkalimat, lalu menampilkan tabel rencana adegan. Render baru dimulai setelah user menyetujui.
- **Render bertahap yang bisa dilanjutkan** — frame disimpan ke disk sedikit demi sedikit, sehingga bila sesi terputus (misalnya kena limit) render dapat dilanjutkan dari frame terakhir.
- **Verifikasi hasil** — skrip `cek.sh` memeriksa durasi, jumlah frame, fps, codec, ukuran, frame hitam/beku, keheningan, dan level volume dari file MP4 hasil ekspor.
- **Musik latar sintetis opsional** — bila user tidak punya musik, tersedia `musik_latar.py` untuk membuat musik sederhana (suasana cerah, tenang, serius).
- **Revisi di chat yang sama** — hanya adegan yang berubah yang dirender ulang, lalu file lengkap diekspor dan dicek ulang.
- **Komunikasi dalam Bahasa Indonesia** — penjelasan santai dan jelas, dengan laporan jujur soal hasil.

## Cara pakai

### Instal sebagai skill agent

Salin folder skill ini ke direktori skills agent yang kamu pakai. Contoh untuk Gemini CLI / Antigravity:

```bash
mkdir -p ~/.gemini/skills
cp -r motion-graphic-by-aditpedia ~/.gemini/skills/
```

Struktur folder skill harus dipertahankan (`SKILL.md`, `references/`, `scripts/`). Setelah itu, minta agent membuat video motion graphic, misalnya:

```text
"Buatin video motion graphic tentang cara kerja fotosintesis."
```

Agent akan mengikuti alur di `SKILL.md` secara otomatis, termasuk menanyakan aset dan meminta persetujuan rencana adegan sebelum render.

### Prasyarat lingkungan

Saat render, lingkungan perlu mendukung gambar per frame dan encoding video:

- `ffmpeg` dan `ffprobe`
- Python 3 dengan `Pillow` + `numpy` (atau browser headless / Remotion / MoviePy sebagai alternatif — lihat `references/render.md`)
- Node.js (opsional, untuk opsi HTML/CSS/JS atau Remotion)

Skrip bantu di folder `scripts/` bisa disalin ke folder kerja:

```bash
cp -r scripts ./mg && chmod +x mg/*.sh
```

## Struktur folder repo

```text
motion-graphic-by-aditpedia/
├── README.md
├── SKILL.md
├── references/
│   ├── gaya-visual.md      # gaya bawaan, tipografi, animasi aset, transisi, sinkron suara, mixing
│   └── render.md           # cek lingkungan, pipeline, render bertahap, ekspor, verifikasi
└── scripts/
    ├── cek.sh              # verifikasi MP4: durasi, frame, fps, codec, ukuran, frame hitam/beku, audio
    ├── durasi.sh           # hitung durasi video, jumlah frame, dan titik fade musik dari file suara
    ├── ekspor.sh           # gabungkan frame PNG + suara + musik menjadi MP4 H.264 + AAC
    └── musik_latar.py      # buat musik latar sintetis sederhana (WAV 48 kHz)
```

## Alur kerja singkat

1. **Pahami bahan dari user** — topik saja, naskah jadi, atau naskah plus suara. Naskah/voiceover user dipakai apa adanya.
2. **Tulis naskah voiceover** — maksimal sekitar 140 kata, hook di 3 detik pertama, 2–3 poin inti, penutup yang membekas.
3. **Tanyakan aset sekali saja** — suara voiceover, gambar/logo/ikon, video referensi gaya, musik latar. Tersedia mode tanpa suara (draf bisu dengan timing dari jumlah kata).
4. **Susun rencana adegan dan minta persetujuan** — ukur durasi suara dan jeda antarkalimat, tampilkan tabel adegan (waktu, kalimat VO, teks layar, visual & gerak, transisi). Render menunggu balasan "oke".
5. **Hitung durasi** — `durasi.sh` menghitung durasi video dan jumlah frame. Jika lebih dari 60 detik, render tidak dijalankan dan user diminta memutuskan.
6. **Produksi dan render bertahap** — ikuti `references/gaya-visual.md` dan `references/render.md`, simpan frame ke disk per potongan agar bisa dilanjutkan.
7. **Cek hasil dan serahkan** — verifikasi MP4 dengan `cek.sh`, perbaiki masalah, lalu kirim file beserta laporan angka hasil cek.
8. **Revisi di chat yang sama** — ubah hanya yang diminta, render ulang adegan yang berubah, ekspor dan cek ulang file lengkap.

## Kredit

Dibuat oleh **Aditpedia** (serve-aditpedia). Alur dasarnya terinspirasi dari skill motion graphic karya Nalarka.
