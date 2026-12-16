# Konsep Carousel Ko Vince

**Konsep:** Carousel komik tentang kebiasaan sehari-hari: situasinya mirip, reaksinya beda. Sifatnya sharing dan memberi pelajaran hidup, tidak menggurui, dan tidak hard selling.

---

## Panduan Utama

- **Inspirasi Format:** [https://www.instagram.com/ryanmtallulah/](https://www.instagram.com/ryanmtallulah/) *(hanya inspirasi struktur kontras — karakter, teks, dan gaya visual 100% original buatan sendiri)*
- **Persona:** Sharing, tidak menggurui
- **Audiens (asumsi):** 25–45 tahun, keluarga muda, pembeli dan penjual online
- **Pilar Konten:**
  - Tidur & rumah: **40%**
  - Jualan & bisnis: **40%**
  - Cerita owner: **20%**
- **Visual:** **Cozy Ink Sketch** (sketsa pena tinta tangan `#23211E` di atas kertas putih tulang `#FAF7F0` + 1–2 warna aksen watercolor tipis), `1080 × 1350 px` (4:5), dua panel atas-bawah dengan gutter kertas bersih, teks gelap di dalam **Graphic Novel Narration Box** krem (`#FDFBF5`) agar nyaman dibaca.
- **Pantangan:**
  - Jangan sindir fisik, agama, suku, atau kondisi ekonomi.
  - Jangan mengarang cerita pribadi Ko Vince atau klaim produk.

---

## Gaya Bahasa & Format Carousel (7 Slide)

- **Gaya:** Bahasa Indonesia santai, huruf kecil semua (*all-lowercase*), kalimat pendek (maksimal 6 kata per baris).
- **Pola:** `"istilah atau situasi"`, lalu reaksi.

### Struktur 7 Slide
- **Slide 1–3:** Perbandingan dua kasus atas-bawah.
- **Slide 4:** Ko Vince menyebut polanya (*Narrator Pivot*).
- **Slide 5:** Satu perbandingan lagi.
- **Slide 6:** Pesan atau *life lesson* dari Ko Vince.
- **Slide 7:** Satu pertanyaan untuk memancing komentar.

### Contoh Gaya
- `"sprei sobek dikit", masih dipakai.`
- `"tamu mau nginap", beli baru.`
- **Pola:** `orangnya sama, rumahnya sama, yang ditunggu beda.`

---

## Spesifikasi Visual (Cozy Ink Sketch)

Gaya **Cozy Ink Sketch** (otentik, personal, tidak terasa seperti AI generik) — `1080 × 1350 px` (4:5), sketsa pena tinta arang tua (`#23211E`) di atas kertas katun putih tulang (`#FAF7F0`) dengan margin lega dan detail keseharian Indonesia yang minimalis.

- **Character Lock (Sudah Tersedia — Tidak Perlu Minta Foto Lagi):** Foto acuan resmi **Vincent (Ko Vince)** sudah tersimpan di [assets/character/CHARACTER-LOCK.md](./assets/character/CHARACTER-LOCK.md) (`kovince-front.jpg` & `kovince-multi-angle.jpg` 0°/45°/90° — rambut pendek hitam rapi, kacamata tipis gelap, kaos Henley hitam 3 kancing, smartband hitam tipis di pergelangan tangan kanan).
- **Kontras 1–2 Warna Aksen (*Watercolor Wash* Tipis):**
  - **Panel Atas:** Dingin redup (*slate blue-grey* `#94A3B8`).
  - **Panel Bawah:** Hangat (*amber* `#E9A84C` + aksen kecil *sage green* `#4D9A6A` pada objek kunci).
- **Komposisi Panel:** Dua panel atas-bawah dipisah garis tinta tipis organik + jarak kertas bersih (*gutter*), bukan blur.
- **Tipografi & Graphic Novel Box:** Teks diletakkan di dalam kotak narasi krem (`#FDFBF5`) bergaris tinta tipis (`#23211E`) di pojok panel (tidak menutup wajah), teks warna arang tua (`#23211E`), font humanist bersih (*Plus Jakarta Sans* atau *Nunito*), huruf kecil semua, tanpa stroke hitam tebal agar adem dan nyaman dibaca di layar HP.

---

## Prompt Ideas (Claude / LLM)

```text
KONSEP
Komik tentang kebiasaan sehari-hari: orang dan situasinya mirip, reaksinya beda. Di akhir ada pelajaran hidup. Santai, tidak menggurui, tidak hard selling.

AUDIENS
[contoh: ibu dan bapak muda 25–45 tahun, pembeli dan penjual online]

TUGAS
Buat 10 ide carousel. Untuk tiap ide tulis:
1. Judul seri
2. Tiga perbandingan dengan pola:
   "situasi atau istilah", reaksi.
   "situasi atau istilah lain", reaksi berlawanan.
3. Pola yang diucapkan Ko Vince (1 kalimat)
4. Pesan penutup (maksimal 3 baris)
5. Satu pertanyaan untuk komentar

ATURAN
- Huruf kecil, bahasa sehari-hari Indonesia
- Tiap baris maksimal 6 kata
- Harus kejadian yang sering dialami orang, langsung paham dalam 3 detik
- Jangan menyindir fisik, agama, suku, atau kondisi ekonomi
- Jangan mengarang cerita pribadi Ko Vince atau klaim produk

CONTOH GAYA
"sprei sobek dikit", masih dipakai.
"tamu mau nginap", beli baru.
Pola: orangnya sama, rumahnya sama, yang ditunggu beda.
```

---

## Prompt Image (ChatGPT / Gemini / Nano Banana)

### 1. Prompt Character Lock (Upload bareng foto acuan Ko Vince)
```text
Transform the person in the attached reference photo into a hand-drawn cozy editorial ink sketch portrait on warm off-white cotton paper (#FAF7F0), vertical 4:5 aspect ratio. Expressive, slightly imperfect dark charcoal fineliner pen outlines (#23211E) with minimal light cross-hatching, authentic indie graphic novel illustration feel (NOT 3D, NOT glossy anime, NOT heavily colored digital comic). Bust portrait positioned in the lower half of the frame, calm warm smile, wearing a clean casual t-shirt or polo. Loosely brushed soft warm amber watercolor wash (#E9A84C) behind the shoulders fading into generous clean off-white empty paper in the upper 45%. NO TEXT, NO BOXES, NO WATERMARKS.
```

### 2. Prompt Split-Screen (Slide 1–3 & 5, sertakan Master Avatar Ko Vince sebagai referensi)
```text
Hand-drawn cozy editorial ink sketch comic page on warm off-white cotton paper (#FAF7F0) with generous clean outer margins, vertical 4:5 aspect ratio. Two stacked horizontal comic panels separated by a clean off-white paper gutter and thin organic hand-drawn dark charcoal ink borders (#23211E). Minimalist authentic Indonesian everyday home or business details, airy whitespace, NOT 3D, NOT glossy digital art. Keep the exact same character design of Ko Vince from the reference image.
- TOP PANEL (muted cool slate blue-grey watercolor wash #94A3B8): [isi adegan situasi 1].
- BOTTOM PANEL (soft warm golden-amber watercolor wash #E9A84C with one tiny soft sage-green accent #4D9A6A): [isi adegan situasi 2 yang kontras].
- GRAPHIC NOVEL BOXES: Place a neat cream paper narration box (#FDFBF5) with thin dark ink border (#23211E) in the top-left of TOP PANEL and bottom-right of BOTTOM PANEL (never covering faces), clean dark charcoal lowercase humanist sans-serif text (atau tulis NO TEXT, NO BOXES jika teks dipasang terpisah di Canva).
```

### 3. Prompt Narrator Pivot & Closing (Slide 4, 6, 7)
```text
Hand-drawn cozy editorial ink sketch illustration on warm off-white cotton paper (#FAF7F0) with clean outer margins and a single thin organic dark ink frame (#23211E), vertical 4:5 aspect ratio. Keep the exact same character design of Ko Vince from the reference image, chest-up portrait in the lower half looking warmly toward the reader, soft warm amber watercolor wash (#E9A84C) fading into generous empty off-white paper in the upper 45% for a neat cream Graphic Novel narration box (#FDFBF5) with thin dark ink border and dark charcoal lowercase text.
```

---

## Persona Pribadi Pak Vince & Referensi Personal Branding

- **Sample personal branding smart:** `ms_rach`
- **Referensi bacaan:** [https://kol.id/blog/10-influencer-personal-branding-paling-populer-di-indonesia](https://kol.id/blog/10-influencer-personal-branding-paling-populer-di-indonesia)
- **Karakter Pak Vince:**
  - Energi dan kesibukannya padat
  - Pintar & Quick
  - Easygoing & mudah sosialisasi dan kenal orang baru
  - Tinggi sisi empati / humanity
  - Senang sharing pengalaman, pengetahuan, dan insight
  - Big Thinker
  - Rendah hati, tidak suka dengan konten flexing atau pamer
  - Entrepreneur
