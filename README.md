# /idea

**Ada idea, tapi tak tahu term dia? Cerita je. AI susun jadi bahasa pro.**

`/idea` ialah AI skill untuk orang yang ada idea dalam bidang yang dia tak biasa, contohnya animasi 3D, game, app, filem, muzik atau apa-apa pun, tapi tak tahu macam mana nak sampaikan kepada AI.

Kau cerita guna bahasa sendiri. Skill ni akan:

1. **Cerminkan balik** apa yang kau nak sebenarnya
2. **Tanya maksimum 3 soalan**, siap dengan pilihan jawapan yang senang difahami
3. **Hasilkan pakej**:
   - **Brief versi pro**: idea kau dalam term bidang tu
   - **Pelan kerja**: peringkat yang orang pro ikut, dan peringkat mana AI boleh bantu
   - **Prompt detail**: siap untuk copy paste
   - **Jadual term**: "Kau cakap" → "Term pro" → "Maksud"
   - **Langkah seterusnya**

Lepas guna beberapa kali, kau sendiri akan mula faham dan guna term tu.

## Contoh

**Input:**
> aku nak buat video animasi 3D pasal kucing oren yang jadi hero selamatkan kampung, tapi aku tak reti apa pun pasal 3D

**Skill tanya:**
> 1. Gaya? (comel macam filem Pixar / realistik macam CGI wayang / low-poly ringkas)
> 2. Panjang? (bawah 1 minit / 3-5 minit)
> 3. Buat sendiri guna software, atau guna AI video generator?

**Lepas tu keluar:** brief, pelan kerja 6 peringkat, prompt shot list, dan term macam *stylized*, *storyboard*, *shot*, *character consistency*.

Contoh penuh ada dalam [`idea/SKILL.md`](idea/SKILL.md).

## Cara guna

### Claude Code
Copy folder `idea` ke dalam `~/.claude/skills/`, lepas tu taip `/idea` dalam Claude Code.

### Claude (app / web)
Zip folder `idea`, kemudian upload sebagai skill dalam bahagian Skills di Settings (kalau akaun atau organisasi kau benarkan).

### Tool lain yang sokong format Agent Skills
Letak folder `idea` dalam direktori skills tool tersebut. Rujuk dokumentasi tool masing-masing.

### ChatGPT (Custom GPT) / Gemini (Gems)
Copy kandungan `idea/SKILL.md`, bermula dari `# Idea` ke bawah, dan paste ke ruangan instructions.

## Bahasa

Skill ni balas dalam bahasa yang user guna. Untuk Bahasa Melayu, dia guna BM Malaysia santai, dengan term teknikal kekal dalam English. Perkataan Indonesia dielakkan.

## Lesen

MIT
