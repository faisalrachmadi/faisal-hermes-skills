---
name: ringkas-berita
description: "Ringkas/rangkum teks berita yang diberikan user. Trigger saat: user memberikan teks berita lalu minta ringkas/rangkum/intisari/poin penting/summarize/ringkasan/rangkuman/kesimpulan/inti berita. Juga trigger saat user menyebut 'minimal X kata', 'tanpa nama', 'tanpa kutipan', 'poin-poin', 'judul saja', atau 'detail' bersama teks berita. Bukan untuk mencari berita — user harus sudah memberikan teksnya."
metadata:
  version: 1.2.0
---

# Ringkas Berita

Ringkas teks berita yang diberikan user sesuai format yang diminta.
Target: 250 kata.

## Alur Kerja

1. Baca teks berita yang diberikan user
3. Proses ringkasan:
   - Identifikasi elemen penting: topik, lokasi, data/fakta, kronologi
   - Buang informasi tidak esensial
   - Parafrasa dengan bahasa sendiri
   - Sesuaikan panjang target kata
   - **Default: tanpa nama** — ganti semua nama orang dengan jabatan/posisi (kecuali user minta sebaliknya secara eksplisit)
   - Jika user minta "dengan nama": tampilkan nama orang
   - Jika "tanpa kutipan": hilangkan atau parafrasakan kalimat kutipan
4. Output langsung ke user — tanpa markup tambahan, tanpa preamble

## Aturan Penting

- Jangan menambahkan komentar di luar ringkasan (seperti "berikut ringkasannya", "Artikel ini merangkum" atau "semoga membantu")
- Jangan tanya konfirmasi — langsung proses
- Pastikan panjang sesuai target: hitung kata setelah selesai
- **Default: tanpa nama** — pastikan tidak ada nama orang di output (kecuali user minta "dengan nama")
- Jika user juga minta tanpa kutipan, pastikan NOL nama orang dan NOL kutipan langsung muncul di output

## format output
- judul
- sumber (link artikel)
- tanggal berita dibuat
- teks
