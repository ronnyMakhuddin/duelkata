# Duel Kata — English & Arabic Camp

Game duel kosakata dua pemain untuk kegiatan **English & Arabic Camp SMK Mambaul Ulum**. Dua pemain (atau dua kelompok) berdiri di depan satu layar. Masing-masing menjawab arti kata, dan setiap jawaban benar membuat karakternya menebas lawan.

## Cara main

- Pilih bahasa (English, Arabic, atau Campur), arah soal (Kata → Arti, Arti → Kata, atau Acak), topik, nama kelompok, darah, dan waktu.
- Jawaban benar menyerang lawan. **3 benar beruntun = Triple Burst** (kerusakan ×2,2, menembus tangkisan).
- Baru saja menjawab benar (0,8 detik terakhir) = **menangkis** serangan lawan (kerusakan −70%).
- Jawaban salah: combo hilang, panel terkunci sebentar, jawaban yang benar ditampilkan.
- Menang dengan K.O., atau darah terbanyak saat waktu habis. Layar hasil menampilkan akurasi, combo terbaik, dan kata yang perlu diulang.

Kontrol keyboard: Pemain 1 `Q W A S` (atau `1–4`), Pemain 2 `O P K L` (atau `7–0`). Paling enak di layar sentuh / TV interaktif dalam mode layar penuh.

## Bank kata

Bank kata bisa diubah langsung di halaman pengaturan, satu baris satu kata:

```
kata = arti | topik
```

Bank kata yang disimpan tersimpan di browser perangkat yang dipakai (localStorage). Contoh bawaan: 43 kosakata English dan 43 kosakata Arab berharakat.

## Menjalankan

Aplikasi ini satu file statis: buka `index.html` di browser, atau aktifkan GitHub Pages / deploy ke Vercel dari repo ini tanpa build.

## Kredit

- Efek animasi memakai inti [Sakuga VFX](https://github.com/finktheartist/sakuga-vfx) (lisensi MIT), disertakan di dalam `index.html` di antara penanda `// >>> sakuga core`.
- Font: Saira Condensed, Plus Jakarta Sans, Noto Naskh Arabic (Google Fonts).

© SMK Mambaul Ulum
