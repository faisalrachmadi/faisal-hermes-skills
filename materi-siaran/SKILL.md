---
name: materi-siaran
description: Generate materi siaran 4 segmen dari konten kajian dengan format poin + pembahasan singkat yang bisa dikembangkan penyiar.
---

# Materi Siaran 4 Segmen

## Trigger

Gunakan skill ini SETIAP KALI user minta:
- "buatin materi siaran" atau "bagi jadi segmen"
- "materi per segmen" dari file kajian
- "tolong pecah jadi X segmen"
- format naskah/poin untuk siaran/broadcast
- "materi segmen 1/2/3/4" atau "lanjut segmen berikutnya"
- **dikasih link YouTube kajian** (ekstrak otomatis pakai Apify)

JANGAN gunakan untuk: merangkum berita (pakai `ringkas-berita`), konten sosial media (pakai `social-content`).

## Cara Kerja

### 0. Jika sumbernya link YouTube

Jika user memberi URL YouTube kajian (bukan file):
- Gunakan Apify MCP Actor `starvibe/youtube-video-transcript`
- Input: `youtube_url` = link video, `include_transcript_text` = true
- Ambil hasil transcript beserta metadata: `title`, `channel_name`, `transcript_text`
- Gunakan `transcript_text` sebagai sumber konten untuk diproses ke segmen

### 1. Baca file atau hasil ekstrak

Baca file kajian ATAU hasil transcript YouTube yang sudah diekstrak. Ekstrak: tema utama, dalil-dalil, analogi, kisah, dan pesan kunci.

### 2. Tanya jumlah segmen

Tanya user mau berapa segmen. Default: **4 segmen**.

### 3. Buat Latar Belakang

Buat bagian latar belakang yang mencakup:
- **Tema** siaran
- **Narasumber** asli (nama, latar belakang singkat)
- **Kenapa tema ini penting** — konteks, urgensi, relevansi
- **Tujuan siaran** — 3-4 poin bullet
- **Alur segmen** — daftar judul tiap segmen

### 4. Bagi materi ke dalam segmen

Pembagian logis berdasarkan alur naratif:

| Segmen | Fungsi |
|--------|--------|
| 1 | Pembukaan, analogi, pintu masuk masalah |
| 2 | Dalil/dasar hukum, inti bahasan |
| 3 | Aplikasi, realita, tantangan modern |
| 4 | Kisah teladan, solusi, penutup menghentak |

### 5. Format setiap segmen

Setiap segmen ditulis dengan format **poin + pembahasan singkat**:

```
## SEGMEN {N}: {JUDUL}

### Poin {X}: {Judul Poin}

**Gambaran:** 1-2 kalimat gambaran inti.

**Pembahasan:** 3-7 kalimat eksplorasi — bisa dongeng, analogi, dalil, renungan. Bahasa naratif, seperti orang ngomong. AKTIF, bukan definisi kaku.

(Jumlah poin per segmen: 3-5 poin)
```

### 6. Setiap segmen WAJIB punya:

- **Poin-poin** (3-5 poin) — masing-masing dengan Gambaran + Pembahasan
- **Pesan penutup segmen** — hook ke segmen berikutnya atau kesimpulan mini
- Cukup panjang untuk dikembangkan penyiar (target 500-1500 kata per segmen tergantung permintaan user)

### 7. Style penulisan

- Bahasa Indonesia sehari-hari, kayak ngomong, bukan artikel formal
- Analogi dan gambaran konkret (dompet bolong, pasak, air bocor, dll)
- Dalil disebutkan tapi tidak perlu panjang — cukup intinya
- Gaya seperti siaran radio/podcast: hangat, dekat, mengalir
- Setiap poin bisa berdiri sendiri — penyiar bisa eksplor sendiri
- Gunakan tanda baca dan spasi yang memudahkan pembacaan

### 8. Saat user minta lanjut segmen

Jika user sudah punya segmen sebelumnya dan minta lanjut:
- Cek dulu isi segmen sebelumnya di file yang sudah disimpan
- Pastikan alur nyambung
- Buat segmen berikutnya dengan format yang sama

### 9. Output

Tanya user: simpan ke file atau tampilkan langsung.
- Jika simpan file: tanya nama file, default `segmen {n}.md` di folder yang sama dengan file sumber.
- Jika tampilkan langsung: output di chat dengan format lengkap.
Simpan hanya setelah user setuju dengan isinya.
