---
name: ig-market-scrape
description: >
  Instagram scraping untuk riset konten lokal. Trigger saat user minta:
  scrape/cari/analisis Instagram (lokasi, profil, hashtag, reel, transcript).
  Bisa untuk riset tren lokal, kompetitor, konten edukasi, atau topik spesifik
  seperti kesehatan/diabetes di area tertentu.
metadata:
  version: 1.0.0
  obsidian_vault: "/home/faisal/obsidian-vault/obsidian-git/"
  base_folder: "scrape-balikpapan/"
---

# Instagram Market Scrape

Skill untuk melakukan scraping Instagram berdasarkan workflow yang sudah teruji.
Fokus: riset konten lokal, analisis kompetitor, dan pengambilan transkrip edukasi.

## Actor Reference (Sudah Dipakai)

| Actor | Kegunaan | Harga | Parameter |
|-------|----------|-------|-----------|
| `data-slayer/instagram-location-posts` | Postingan di suatu lokasi | $0.0025/result + $0.002 start | `locationQuery`, `maxPages` |
| `coderx/instagram-profile-scraper-bio-posts` | Profil + 12 post terbaru | $0.0011/akun | `usernames` |
| `apify/instagram-post-scraper` | Post dari profil (bisa exclude pinned) | $0.0017/post | `username`, `resultsLimit`, `skipPinnedPosts` |
| `apify/instagram-reel-scraper` | Reel + transcript speech-to-text | $0.0026/reel + $0.048/menit transcript | `username` (isi URL reel), `includeTranscript` |

## Struktur Folder Obsidian

```
scrape-balikpapan/
├── scrape-balikpapan.md              ← index utama (update setiap kali)
├── raw-data.json                     ← data mentah (jika location scrape)
├── {username}/
│   ├── {YYYY-MM-DD}-profil/          ← profil + 12 post (coderx)
│   │   ├── profil.md
│   │   ├── posts.md
│   │   └── raw.json
│   ├── {YYYY-MM-DD}-posts/           ← post dari akun (dengan limit, no pin)
│   │   ├── posts.md
│   │   └── raw.json
│   └── {YYYY-MM-DD}-transkrip/       ← transcript reel
│       ├── transkrip.md
│       └── raw.json
│   └── ...                           ← (folder lain sesuai kebutuhan)
```

## Workflow Lengkap

### A. Location Scrape — Cari Tren di Suatu Daerah
1. Pilih actor `data-slayer/instagram-location-posts`
2. Parameter: `locationQuery: "Nama Kota"`, `maxPages: 1` (~20-40 post)
3. Hasil: caption, like_count, comment_count, code, thumbnail, lokasi (lat/lng)
4. Analisis: hitung engagement_score = like_count + (comment_count × 2), urutkan descending
5. Simpan: `scrape-balikpapan/{YYYY-MM-DD}-lokasi/`
6. Format file markdown: tabel peringkat + detail per post

### B. Profile Scrape — Riset Akun Spesifik
1. Pilih actor `coderx/instagram-profile-scraper-bio-posts`
2. Parameter: `usernames: ["username"]`
3. Hasil: fullName, username, biography, followersCount, followsCount, postsCount, verified, businessCategoryName, external_url + 12 latestPosts
4. Simpan: `scrape-balikpapan/{username}/{YYYY-MM-DD}-profil/`
   - `profil.md`: data profil dalam tabel
   - `posts.md`: tabel + detail 12 postingan

### C. Post Scrape by Limit — Ambil Banyak Post dari Akun
1. Pilih actor `apify/instagram-post-scraper`
2. Parameter: `username: ["username"]`, `resultsLimit: N`, `skipPinnedPosts: true/false`, `dataDetailLevel: "basicData"`
3. Hasil: caption, likesCount, commentsCount, hashtags, productType, timestamp, shortCode, url, videoUrl
4. Simpan: `scrape-balikpapan/{username}/{YYYY-MM-DD}-posts/`
   - `posts.md`: tabel sorted by likes desc + detail per post
   - `raw.json`

### D. Reel Transcript — Ambil Skrip Video
1. Pilih actor `apify/instagram-reel-scraper`
2. Parameter: `username: ["https://www.instagram.com/reel/{shortCode}/"]`, `includeTranscript: true`
3. Hasil: caption, transcript, videoDuration, likesCount, commentsCount, videoViewCount, latestComments
4. Simpan: `scrape-balikpapan/{username}/{YYYY-MM-DD}-transkrip/`
   - `transkrip.md`: ringkasan tabel + transcript lengkap per reel
   - `raw.json`

## Aturan Output File Markdown

### Index (`scrape-balikpapan.md`)
Tabel dengan kolom: Akun, Nama, Kategori, Followers, Post Discrape, Tanggal, Link
Update setiap kali ada data baru.

### File Postingan
- Tabel peringkat (sort by likes/engagement desc)
- Detail per post: caption, likes, comments, hashtag, type, tanggal, link IG
- `raw.json` selalu disertakan

### File Transkrip
- Tabel ringkasan per reel
- Per reel: caption, transcript (format paragraf, bukan JSON), metadata, top 3 komentar

## Analisis Standar
- Engagement score: `like_count + (comment_count × 2)`
- Topik dominan: dari frekuensi kata kunci di caption/hashtag
- Rata-rata likes/comments per post
- Engagement rate: `(avg_likes + avg_comments) / followers × 100`
- Anomali: post caption pendek tapi engagement tinggi, atau sebaliknya
- Pola: tipe konten (Reels vs foto vs carousel), waktu posting

## Biaya (FREE Tier)
- Location: ~$0.11 untuk 43 post
- Profil + 12 post: ~$0.001/akun
- 20-30 post no pin: ~$0.03-0.05
- Reel transcript: ~$0.08/reel (termasuk transcript ~1-2 menit)
