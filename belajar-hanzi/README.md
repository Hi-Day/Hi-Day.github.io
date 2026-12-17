# Belajar Hanzi

Web statis untuk belajar 1.710 karakter HSK 1–5 (HSK 2.0) dalam bahasa Indonesia.
Mode: Belajar (animasi urutan goresan), Kartu hafalan, Menulis, Kuis, Cocokkan, Kilat 60 detik, dan Daftar.

Tidak perlu build dan tidak ada dependensi: semua file cukup disajikan apa adanya.

## Isi folder

| File | Isi |
|---|---|
| `index.html` | Seluruh tampilan dan logika aplikasi |
| `vocab.json` | Daftar karakter: hanzi, level, pinyin, arti, contoh kata |
| `strokes-1.json` … `strokes-5.json` | Data goresan per level (dimuat saat level dibuka) |
| `hanzi-writer.min.js` | Pustaka Hanzi Writer 3.7.2 untuk animasi dan latihan menulis |
| `licenses/` | Lisensi pustaka dan data goresan |

## Menjalankan di komputer

File JSON dimuat dengan `fetch`, jadi buka lewat server lokal, bukan dengan klik ganda `index.html`:

```bash
python3 -m http.server 8000
# lalu buka http://localhost:8000
```

## Publikasi ke Vercel lewat GitHub

1. Buat repository baru di GitHub, lalu unggah semua isi folder ini ke root repository:
   ```bash
   git init
   git add .
   git commit -m "Belajar Hanzi"
   git branch -M main
   git remote add origin https://github.com/NAMA-ANDA/belajar-hanzi.git
   git push -u origin main
   ```
2. Di vercel.com, pilih **Add New → Project**, lalu impor repository tersebut.
3. Pada **Framework Preset** pilih **Other**. Kosongkan Build Command dan Output Directory.
4. Klik **Deploy**. Setiap `git push` berikutnya akan memperbarui situs secara otomatis.

## Catatan

- Kemajuan belajar disimpan di `localStorage` peramban pengguna, tidak di server.
- Tombol Dengar memakai suara Mandarin bawaan perangkat (Web Speech API). Jika perangkat tidak punya suara Mandarin, tombol tidak berbunyi.
- Arti dan contoh kata diterjemahkan dengan bantuan AI dan mungkin masih ada yang kurang tepat; ubah langsung di `vocab.json` bila perlu.

## Sumber dan lisensi

- Daftar kosakata HSK 2.0: [complete-hsk-vocabulary](https://github.com/drkameleon/complete-hsk-vocabulary) (MIT) dan CC-CEDICT (CC BY-SA 4.0) sebagai acuan pinyin dan arti.
- Data goresan: [Make Me a Hanzi](https://github.com/skishore/makemeahanzi) melalui paket `hanzi-writer-data`, di bawah Arphic Public License (lihat `licenses/ARPHICPL.txt`).
- [Hanzi Writer](https://github.com/chanind/hanzi-writer) oleh David Chanin, lisensi MIT (lihat `licenses/hanzi-writer-LICENSE.txt`).
