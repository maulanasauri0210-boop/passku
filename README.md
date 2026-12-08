# PassKu — Catatan Login

Aplikasi web mobile untuk menyimpan username, email & password supaya tidak lupa.

## Cara pakai

1. Buka aplikasi, buat **Master Password** (satu-satunya kunci brankas).
2. Tap **+** untuk tambah login: nama situs/aplikasi, username/email, password, catatan.
3. Tap satu login untuk melihat detail — tombol **Salin** untuk copy username / password.
4. Cari lewat kolom pencarian di atas.

## Keamanan (penting)

- **Semua data dienkripsi di browser/HP kamu** sebelum disimpan — memakai PBKDF2 (100.000 iterasi) + AES-GCM 256 via Web Crypto API.
- Data hanya tersimpan di `localStorage` HP/browser kamu. **Tidak ada server, tidak ada yang dikirim ke mana pun.**
- **Master password tidak bisa dipulihkan.** Kalau lupa, semua data ikut hilang (by design — tidak ada yang bisa membobolnya).
- Repo ini **hanya berisi kode aplikasi**, tidak berisi data login siapa pun.
- Backup (menu ⚙️ → Backup) mengunduh file JSON yang **tetap terenkripsi** — hanya bisa dibuka dengan master password kamu.

## Fitur

- 🔐 Kunci master password + kunci otomatis setelah 5 menit tab disembunyikan
- 🔍 Cari login
- 📋 Salin username / password sekali tap
- 👁️ Lihat / sembunyikan password
- 🎲 Generator password acak
- ✏️ Edit & hapus login
- ⬇️⬆️ Backup & pulihkan (file terenkripsi)
- 🔑 Ganti master password
- 📱 Mobile-first, bisa di-add ke home screen

## Deploy

- Static site (satu file `index.html`). Deploy ke Vercel / Netlify / GitHub Pages apa adanya.
- Tidak butuh build step, tidak butuh backend.

## Teknologi

HTML + CSS + JavaScript murni, Web Crypto API. Tanpa framework, tanpa dependensi.
