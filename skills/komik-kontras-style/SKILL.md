---
name: komik-kontras-style
description: >-
  Panduan format visual otentik bergaya Cozy Ink Sketch (sketsa pena tinta tangan
  minimalis + 1-2 warna aksen di atas kertas putih tulang yang lega) dengan
  Graphic Novel Narration Box yang nyaman dibaca, untuk Carousel Instagram 4:5
  maupun Video Komik Animasi 9:16 (Remotion). Wajib meminta foto tokoh karakter
  utama di awal untuk di-lock sebelum men-generate aset visual.
---

# Komik Kontras — Skill Format Style (Cozy Ink Sketch & Graphic Novel Box)

Gunakan skill ini setelah naskah siap untuk memproduksi ilustrasi komik editorial yang **otentik, personal, tidak terasa seperti gambar AI generik, dan sangat nyaman dibaca di layar HP**.

---

## Gerbang 1 (Character Lock — Default Ko Vince Sudah Tersedia)

- **Default Main Character (Vincent / Ko Vince) SUDAH DI-LOCK** di [assets/character/CHARACTER-LOCK.md](../../assets/character/CHARACTER-LOCK.md) bersama 2 foto studio resminya:
  - Depan: `assets/character/kovince-front.jpg` (`https://raw.githubusercontent.com/mrizki158/komik-kontras-kovince/main/assets/character/kovince-front.jpg`)
  - Multi-Angle (0° / 45° / 90°): `assets/character/kovince-multi-angle.jpg` (`https://raw.githubusercontent.com/mrizki158/komik-kontras-kovince/main/assets/character/kovince-multi-angle.jpg`)
- **AI tidak perlu meminta foto acuan ulang** selama tokoh utamanya adalah **Vincent / Ko Vince** — langsung injeksi blok `[CHARACTER LOCK]` dan gunakan kedua foto tersebut sebagai referensi visual.
- Hanya minta foto baru apabila user secara eksplisit ingin membuat konten untuk **karakter/tokoh lain** di luar Ko Vince.

---

## Spesifikasi Visual & Palet Warna

- **Rasio:** `4:5` (`1080×1350 px`) untuk Carousel IG; `9:16` (`1080×1920 px`) untuk Video Animasi Remotion.
- **Kanvas Kertas:** Putih tulang hangat (`#FAF7F0`) dengan margin luar lega (`48–56 px`) dan tekstur serat kertas tipis.
- **Goresan:** Pena tinta arang tua (`#23211E`), garis organik sedikit *imperfect* + arsiran tipis (*light cross-hatching*), banyak *whitespace*.
- **Kontras 1–2 Warna (*Watercolor Wash* Tipis):**
  - **Panel Atas (Masalah / Rutinitas):** Dominan monokrom + sapuan tipis *muted slate blue-grey* (`#94A3B8`).
  - **Panel Bawah (Solusi / Payoff):** Tinta hangat + sapuan *warm amber* (`#E9A84C`) + aksen kecil *sage green* (`#4D9A6A`) pada objek kunci.
- **Komposisi Panel:**
  - *Split-Screen Atas–Bawah:* Garis pinggir tinta tipis organik (`2–3 px #23211E`) + jarak kertas bersih (*gutter* `28–36 px`), **bukan blur**.
  - *Single Panel Lega (Pivot/Closing):* Potret bust di bagian bawah, ruang kosong lega di 45% atas.

---

## Tipografi & Graphic Novel Narration Box

- **Kotak Narasi:** Krem kertas (`#FDFBF5`), border tinta tipis (`2.5 px solid #23211E`), offset shadow kertas super halus, padding lega.
- **Posisi:** Pojok kiri-atas / kanan-bawah panel, tidak menutupi wajah.
- **Teks:** Warna tinta arang tua (`#23211E`), font humanist bersih (*Plus Jakarta Sans* / *Nunito*), *all-lowercase*, 3–8 kata per kotak, **tanpa stroke hitam tebal**.
