# AI Skills

Koleksi AI skill untuk Claude, ChatGPT, Gemini dan tool lain yang sokong format Agent Skills. Setiap skill duduk dalam folder sendiri di bawah `skills/`.

## Senarai skill

| Skill | Apa dia buat |
|---|---|
| [`/idea`](skills/idea/SKILL.md) | Ada idea dalam bidang yang kau tak biasa? Cerita guna bahasa sendiri, dan skill ni tukar jadi brief versi pro, pelan kerja, prompt detail dan jadual term. |

## Install cepat (copy paste je)

Copy ayat bawah, paste dalam AI yang kau guna. AI akan install skill tu untuk kau, atau tunjuk langkah paling mudah kalau dia tak boleh install sendiri.

**/idea**

```
Tolong install skill AI dari link ni:
https://raw.githubusercontent.com/HafeezzatZhafran/ai-skill/main/skills/idea/SKILL.md

1. Kalau kau boleh akses fail atau terminal (contoh Claude Code, Codex, Gemini CLI), download fail tu dan simpan dalam folder skills kau sebagai idea/SKILL.md. Untuk Claude Code, lokasinya ~/.claude/skills/idea/SKILL.md. Lepas tu sahkan aku boleh panggil skill tu dengan /idea.
2. Kalau kau tak boleh install sendiri, baca fail tu dan terangkan langkah paling mudah untuk aku pasang dia dalam app yang aku guna sekarang.

Jangan ubah isi fail tu.
```

## Struktur

```
skills/
└── idea/
    └── SKILL.md
```

Setiap skill wajib ada `SKILL.md`. Folder tambahan seperti `references/` atau `scripts/` adalah pilihan.

## Cara guna

Skill dalam repo ni guna format **SKILL.md** (standard Agent Skills). Format yang sama boleh dipakai dalam chat biasa dan dalam tool coding. Yang berbeza cuma cara install.

> Cara paling mudah: guna ayat dalam **Install cepat** di atas.

### Chat biasa

**Claude (app / web / desktop)**
Download folder skill (contoh `skills/idea`), zip folder tu, kemudian upload dalam bahagian skills app Claude. Bergantung pada plan dan tetapan organisasi kau.

**ChatGPT**
Sidebar > **Plugins** > tab **Skills** > **Add** > **Upload from your computer**, kemudian pilih fail skill tu.
Nota: setakat ni Personal Skills tersedia untuk plan Business, Enterprise, Healthcare dan Edu. Kalau tak nampak menu ni, plan kau mungkin belum ada fungsi Skills.

**Gemini**
Gems dah digantikan dengan **Skills** dalam Gemini app. Buka gemini.google.com (atau app Gemini untuk Mac), pergi ke bahagian Skills, dan cipta skill baru guna fail `SKILL.md` tu. Upload fail belum boleh buat dari app phone.

### Tool coding / agent

Letak folder skill dalam folder skills tool kau, kemudian panggil dengan `/nama-skill` (atau cara panggil tool tu).

| Tool | Lokasi (global) |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| Gemini CLI | `~/.gemini/skills/` |
| Antigravity | `~/.gemini/antigravity/skills/` |
| Cursor | `~/.cursor/skills/` |

Lokasi ni boleh berubah ikut versi tool. Kalau skill tak muncul, semak dokumentasi rasmi tool tu.

---

## /idea

**Ada idea, tapi tak tahu term dia? Cerita je. AI susun jadi bahasa pro.**

Kau cerita guna bahasa sendiri. Skill ni akan:

1. **Cerminkan balik** apa yang kau nak sebenarnya
2. **Tanya maksimum 3 soalan**, siap dengan pilihan jawapan yang senang difahami
3. **Hasilkan pakej**: brief versi pro, pelan kerja, prompt detail, jadual term ("Kau cakap" → "Term pro" → "Maksud"), dan langkah seterusnya

**Contoh input:**
> aku nak buat video animasi 3D pasal kucing oren yang jadi hero selamatkan kampung, tapi aku tak reti apa pun pasal 3D

**Skill tanya:**
> 1. Gaya? (comel macam filem Pixar / realistik macam CGI wayang / low-poly ringkas)
> 2. Panjang? (bawah 1 minit / 3-5 minit)
> 3. Buat sendiri guna software, atau guna AI video generator?

**Lepas tu keluar:** brief, pelan kerja 6 peringkat, prompt shot list, dan term macam *stylized*, *storyboard*, *shot*, *character consistency*.

Skill ni balas dalam bahasa yang user guna. Untuk Bahasa Melayu, dia guna BM Malaysia santai, dengan term teknikal kekal dalam English.

---

## Tambah skill baru

1. Buat folder baru: `skills/nama-skill/`
2. Letak `SKILL.md` dalam folder tu
3. Tambah satu baris dalam jadual **Senarai skill** di atas
4. Tambah blok install dalam **Install cepat**: copy blok `/idea`, kemudian tukar `idea` kepada nama skill baru (dalam link, nama folder dan nama command)

## Lesen

MIT
