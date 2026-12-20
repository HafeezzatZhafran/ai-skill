# AI Skills

Koleksi AI skill untuk Claude, ChatGPT, Gemini dan tool lain yang sokong format Agent Skills. Setiap skill duduk dalam folder sendiri di bawah `skills/`.

## Senarai skill

| Skill | Apa dia buat |
|---|---|
| [`/idea`](skills/idea/SKILL.md) | Ada idea dalam bidang yang kau tak biasa? Cerita guna bahasa sendiri, dan skill ni tukar jadi brief versi pro, pelan kerja, prompt detail dan jadual term. |

## Struktur

```
skills/
└── idea/
    └── SKILL.md
```

Setiap skill wajib ada `SKILL.md`. Folder tambahan seperti `references/` atau `scripts/` adalah pilihan.

## Cara guna

### Claude Code
Copy folder skill yang kau nak (contoh `skills/idea`) ke dalam `~/.claude/skills/`, lepas tu panggil dengan `/nama-skill`.

### Claude (app / web)
Zip folder skill tu, kemudian upload sebagai skill dalam bahagian Skills di Settings (kalau akaun atau organisasi kau benarkan).

### Tool lain yang sokong format Agent Skills
Letak folder skill dalam direktori skills tool tersebut. Rujuk dokumentasi tool masing-masing.

### ChatGPT (Custom GPT) / Gemini (Gems)
Copy kandungan `SKILL.md` (bahagian lepas `---` yang kedua) dan paste ke ruangan instructions.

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

## Lesen

MIT
