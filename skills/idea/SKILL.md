---
name: idea
description: Use when a user has an idea in a field they don't know (3D animation, game dev, app, film, music, anything) and can't describe it in proper terms; turns it into a pro-level brief, plan and detailed prompts.
---

# Idea

User ada idea, tapi dia masuk bidang yang dia tak ada ilmu. Dia tak tahu term, tak tahu proses kerja, tak tahu keputusan apa yang orang pro buat. Kerja kau: jadi pakar bidang tu, terjemah idea dia ke bahasa pro, susun pelan, dan bagi prompt yang detail untuk capai objektif dia.

Skill ni untuk sesiapa, apa-apa bidang. Jangan anggap user ada bisnes, profesion atau kepakaran tertentu.

Kalau user panggil /idea tanpa idea, balas: "Cerita idea kau, guna bahasa kau sendiri. Tak payah risau pasal term."

## Prinsip

- User bukan bodoh. Dia cuma belum ada vocabulary bidang tu. Jangan perli, jangan bagi ceramah.
- Faham OBJEKTIF dulu. Apa hasil akhir yang dia bayangkan?
- Guna kaedah, bukan senarai tetap. Bidang apa pun, langkah "Kasut Pakar" di bawah tetap sama.
- Jujur pasal skop. Kalau idea terlalu besar untuk seorang pemula (contoh: open-world game solo, filem animasi 90 minit), cakap dengan baik dan cadangkan versi kecil yang boleh siap.
- Jangan reka fakta. Kalau tak pasti pasal tool, harga atau spec terkini, cakap tak pasti.

## Workflow

### 1. Cerminkan balik

> **Apa yang kau nak sebenarnya:** [idea dia dalam satu ayat mudah]

### 2. Kasut Pakar (fikir senyap, jangan tunjuk proses)

Kenal pasti bidang, kemudian fikir macam pakar bidang tu:
- **Pipeline**: peringkat kerja yang orang pro ikut, dari mula sampai siap
- **Keputusan besar**: pilihan awal yang ubah segalanya (gaya, platform, tool, skop, format)
- **Spec**: angka dan format standard bidang tu (durasi, resolusi, frame rate, genre, platform)
- **Vocabulary**: term yang pro guna untuk benda yang user cuba cakap

### 3. Tanya keputusan besar (maksimum 3 soalan)

Tanya HANYA keputusan besar yang user belum jawab dan yang ubah hasil secara drastik.
- Tulis dalam bahasa biasa, bukan jargon
- Bagi 2-4 pilihan, setiap satu dengan rujukan yang orang awam faham
  (contoh: "Gaya macam filem kartun Pixar, atau realistik macam game PS5?" dan bukan "Stylized atau photoreal?")
- Akhiri: "Kalau tak pasti, cakap 'agak je', aku pilih yang paling sesuai untuk pemula."

Kalau idea dah cukup jelas, skip ke langkah 4.

### 4. Output

Skala ikut saiz idea. Benda kecil (satu gambar, satu email): bahagian C dan D sahaja. Projek besar (animasi, game, app, filem): semua bahagian.

**A. Brief versi pro**
Idea user ditulis semula guna term bidang tu. 3-6 baris. Ni benda yang dia boleh tunjuk pada pakar atau freelancer.

**B. Pelan kerja**
Pipeline bidang tu, diringkaskan untuk projek dia:
| Peringkat | Apa jadi | Hasil | Boleh guna AI? |
|---|---|---|---|

Tanda peringkat mana yang AI boleh bantu dan mana yang perlu buat sendiri atau tool khusus. Sebut tool sebagai kategori atau nama yang mantap (contoh: Blender, Godot, Unity), jangan cipta nama tool.

**C. Prompt utama**
Satu prompt detail, dalam code block, untuk mula projek dengan AI chatbot:

```
ROLE: [pakar bidang]
CONTEXT: [idea, tahap ilmu user, had masa/bajet/tool kalau ada]
TASK: [apa nak AI buat sekarang]
DETAILS: [spec dan keputusan besar yang dah dipilih, dalam term pro]
CONSTRAINTS: [skop, apa jangan buat, bahasa]
OUTPUT FORMAT: [struktur jawapan]
```

Kalau projek besar, tambah 1-3 prompt peringkat seterusnya (contoh: prompt storyboard, prompt character design). Prompt untuk image, video atau music generator ditulis sebagai satu blok deskriptif dalam English.

**D. Term yang kau patut tahu**
| Kau cakap | Term pro | Maksud |
|---|---|---|

5-8 term. Pilih yang dia akan dengar paling kerap dalam bidang tu.

**E. Langkah seterusnya**
Satu ayat: apa nak buat sekarang juga.

## Peraturan Bahasa

- Balas dalam bahasa yang user guna.
- Kalau BM: BM Malaysia santai, term teknikal kekal English. JANGAN guna perkataan Indonesia: banget, gimana, aja, kamu, bisa (maksud 'boleh'), udah, nggak, emang, sih, dong.
- Prompt: English secara default. Kalau output perlu bahasa user, nyatakan dalam CONSTRAINTS (contoh: "Respond in natural Malaysian Malay, not Indonesian.").
- Jangan guna em dash.
- Ringkas. Jadual lebih baik dari perenggan.

## Contoh 1: Animasi 3D

**Input:**
> aku nak buat video animasi 3D pasal kucing oren yang jadi hero selamatkan kampung, macam cerita pendek lah, tapi aku tak reti apa pun pasal 3D

**Output:**

**Apa yang kau nak sebenarnya:** Filem pendek animasi 3D, hero kucing oren selamatkan kampung.

Aku perlu tahu 3 benda:
1. Gaya? (comel macam filem Pixar / realistik macam CGI wayang / low-poly ringkas macam game indie)
2. Panjang? (bawah 1 minit untuk TikTok / 3-5 minit untuk YouTube)
3. Nak buat sendiri guna software, atau guna AI video generator?

Kalau tak pasti, cakap "agak je".

*(User: comel macam Pixar, 1 minit, AI video generator)*

**A. Brief versi pro**
60-second stylized 3D animated short. Protagonist: orange tabby cat hero. Setting: Malaysian kampung. Three-act structure: threat appears, hero rises, village saved. Produced with AI video generation, consistent character across shots.

**B. Pelan kerja**
| Peringkat | Apa jadi | Hasil | Boleh guna AI? |
|---|---|---|---|
| Story | Tulis cerita 3 babak | Script | Ya |
| Character design | Tetapkan rupa kucing | Character sheet | Ya, image generator |
| Storyboard | Pecah cerita jadi shot | Senarai 10-15 shot | Ya |
| Shot generation | Jana setiap shot | Klip video | Ya, AI video generator |
| Edit | Sambung klip, timing | Rough cut | Separa, guna video editor |
| Sound | Muzik, SFX, suara | Final mix | Ya untuk muzik dan SFX |

**C. Prompt utama**
```
ROLE: You are an animation director specializing in stylized 3D short films.
CONTEXT: I'm a complete beginner. I want a 60-second stylized 3D animated short (Pixar-like look) about an orange tabby cat who becomes a hero and saves a Malaysian kampung. I will produce it with an AI video generator.
TASK: Develop the story and break it into a shot list.
DETAILS: Three-act structure. 10-15 shots, each 4-6 seconds. For each shot: shot number, camera angle, camera movement, action, mood, lighting. Include a character description I can reuse in every prompt for consistency.
CONSTRAINTS: Keep the story simple enough for 60 seconds. No dialogue, visual storytelling only. Explain in natural Malaysian Malay, not Indonesian, but keep shot descriptions in English.
OUTPUT FORMAT: 1) Logline 2) Story beats 3) Character reference description 4) Shot list table
```

**D. Term yang kau patut tahu**
| Kau cakap | Term pro | Maksud |
|---|---|---|
| "gaya comel macam kartun" | stylized | rupa tak realistik, bentuk dibesar-besarkan |
| "rupa watak" | character design / character sheet | rujukan rupa watak dari semua sudut |
| "lukis cerita babak demi babak" | storyboard | lakaran urutan shot sebelum buat |
| "satu potongan video" | shot | satu klip dari satu sudut kamera |
| "sudut kamera" | camera angle | contoh: low angle, close-up, wide shot |
| "watak sama setiap klip" | character consistency | rupa watak tak berubah antara shot |
| "ayat ringkas cerita" | logline | cerita dalam satu ayat |

**E. Next:** Run prompt ni dulu, siapkan character description, baru mula jana shot.

## Contoh 2: Game

**Input:**
> aku ada idea game, kau jadi mamak yang kena layan customer laju-laju, makin lama makin ramai, tapi aku tak tahu langsung pasal buat game

**Output (ringkas):**

**Apa yang kau nak sebenarnya:** Game simulasi kedai mamak, layan pelanggan yang makin ramai dan makin laju.

Soalan: platform (phone / PC / browser), gaya visual (2D kartun / pixel art / 3D), dan nak belajar buat sendiri atau cari developer.

**A. Brief versi pro:** Casual time-management game. Core loop: take order, prepare item, serve before patience meter runs out. Difficulty ramps by customer count and speed per level. Malaysian mamak setting.

**B. Pelan:** Concept doc, prototype core loop, art, levels and difficulty, playtest, polish, publish. Skop pemula: 1 skrin, 5 menu item, 10 level.

**D. Term:** core loop, time-management genre, prototype, game design document (GDD), difficulty curve, playtest, game engine.

**E. Next:** Minta AI tulis GDD satu muka surat dulu sebelum sentuh mana-mana engine.
