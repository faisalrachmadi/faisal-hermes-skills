# Faisal's Hermes Agent Skills

Koleksi custom skills untuk Hermes agent — automation workflow untuk konten, riset, dan operasional.

## 📚 Skills

### 1. **browser-act**
Browser automation untuk AI agents. Scraping, form submit, login, visual testing.

**Trigger:** Saat tugas memerlukan interaksi browser (scraping, navigasi, automation)

**Key tools:** Bash-based CLI, screenshot, text extraction

---

### 2. **ringkas-berita**
Ringkas/rangkum teks berita dengan format terstruktur.

**Format:** Judul + tanggal + teks SAJA (tanpa emoji, nama orang, preamble)

**Target length:** ~150-180 kata

**Trigger:** User minta ringkas/rangkum/kesimpulan

---

### 3. **social-content**
Membuat, schedule, optimasi konten sosial media (Instagram, Threads, TikTok, YouTube).

**Coverage:** Caption, hook, CTA, affiliate storytelling, humanizer pass

**Trigger:** User minta konten posting, Shopee affiliate, threads, IG

---

### 4. **materi-siaran**
Generate materi siaran 4 segmen dari konten kajian.

**Format:** Poin + pembahasan singkat per segmen

**Output:** Struktured untuk radio/podcast siaran

**Trigger:** User minta materi/bahan siaran dari file kajian

---

### 5. **ig-market-scrape**
Instagram scraping untuk riset konten lokal + audit kelayakan akun IG.

**Output:** Profile analysis, content themes, engagement patterns

**Trigger:** User minta riset pasar, analisis akun Instagram

---

### 6. **find-skills**
Discover & install agent skills saat Hermes butuh tool baru.

**Behavior:** Cari skill yang sesuai task, suggest install

**Trigger:** Saat user tanya hal yang belum ada toolnya

---

## 📂 Repository Structure

```
faisal-hermes-skills/
├── browser-act/
│   ├── SKILL.md
│   └── references/
├── ringkas-berita/
│   ├── SKILL.md
│   └── references/
├── social-content/
│   ├── SKILL.md
│   └── references/
├── materi-siaran/
│   ├── SKILL.md
│   └── references/
├── ig-market-scrape/
│   ├── SKILL.md
│   └── references/
├── find-skills/
│   ├── SKILL.md
│   └── references/
├── README.md (this file)
└── .gitignore
```

## 🚀 Quick Start

### Local Installation
```bash
git clone https://github.com/faisalrachmadi/faisal-hermes-skills.git
cd faisal-hermes-skills
```

### Integration with Hermes
Copy skill folders to Hermes skills directory:
```bash
cp -r browser-act ringkas-berita social-content materi-siaran ig-market-scrape find-skills ~/.hermes/skills/
```

Or link them:
```bash
ln -s $(pwd)/browser-act ~/.hermes/skills/
# ... repeat for each skill
```

## 📝 Usage Notes

**Skill Loading:** Muat skill SEBELUM proses konten — jangan diproses dulu baru ingat skill.

**Format Preference:** 
- Bullet-style output dengan spasi cukup
- Bold/normal bergantian untuk hierarki
- NO tabel (berantakan di mobile)
- Compact, tanpa preamble panjang

**Workflow Priority:**
1. Load skill yang match task
2. Follow skill-specific format/rules
3. Execute → verify output → report result

---

## 📄 License

Personal use. Modify as needed for Hermes automation.

---

**Last Updated:** Dec 20, 2026 | **Author:** Faisal Rachmadi
