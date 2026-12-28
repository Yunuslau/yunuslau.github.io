# Catatan Project — Portfolio yunuslau.github.io

> Catatan kerja utama portfolio. Setiap sesi baru: baca file ini dulu, lalu perbarui bagian **Log** dan **Backlog** setelah selesai.
> File ini diawali `_` sehingga **tidak ikut tampil** di situs (GitHub Pages/Jekyll mengabaikan file berawalan garis bawah).

## Ringkasan
- **Situs:** https://yunuslau.github.io — portfolio sekaligus kartu nama digital (QR, Simpan Kontak/vCard, WhatsApp).
- **Bahasa:** Inggris (bawaan) & Indonesia. Link versi Indonesia: `https://yunuslau.github.io/?lang=id`.
- **Tema:** terang saja (mode gelap sengaja dihapus, PR #26).
- **Font:** Bricolage Grotesque (judul) + Schibsted Grotesk (teks), disimpan di `fonts/`.
- **Warna aksen:** biru `#1D4ED8` (token `--accent`).

## Struktur & tempat mengedit
| Yang diubah | Lokasi di `index.html` |
|---|---|
| Teks tampilan (menu, judul, paragraf, tombol) | `const UI = {` → `en:` dan `id:` — **ubah keduanya** |
| Data proyek versi Inggris (nama, link demo, tag, screenshot) | `const P = [` |
| Teks proyek versi Indonesia | `const P_ID = {` |
| Proyek unggulan & isi diagram ekosistem | `const FEATURED` dan `const ECO` |
| Ukuran gambar pop-up (wajib untuk gambar baru) | `const SHOT_SIZE = {` |
| Grup skill | `class="skill-groups"` + kunci `sk.*` / `skill.*` di `UI` |
| Email / WhatsApp | cari `mailto:` dan `wa.me` |
| Data tombol Simpan Kontak | file `yunus-lau.vcf` |

Aturan edit aman: jangan hapus tanda kutip `'`, koma, atau kurung; tulis `’` (kutip miring) untuk kata seperti *I’m*; pakai `&amp;` untuk `&` di kamus `UI`; setiap `<div ...>` harus punya pasangan `</div>`.

## Isi halaman
1. **Hero** — judul "I build web apps and AI assistants that just work.", tombol View my work & Save contact, **kartu chat Wilma** (percakapan asli) di bawah tombol, foto + keterangan *Vibe Coder & AI Builder · Jakarta, Indonesia*.
2. **Statistik** — 8 demo live · 5 aplikasi AI/asisten/bot · **12+ tahun di IT** (tech support sejak 2001, deployment & QA sejak 2018 — sesuai resume).
3. **Selected work** — 3 proyek unggulan (Wilma, XAUUSD Bot, Owl) → diagram "How it fits together" (Diary/CaKep/To-Do → Firestore → Owl/Hermes/Wilma; XAUUSD → Connect Market) → "More websites and apps".
4. **About** — cerita dari IT support ke membangun produk; grup skill (diurutkan abjad otomatis per bahasa, judul grup biru, chip abu-abu): AI tools · Automate · Build · Platforms · Quality & Support.
5. **Kontak** — email, WhatsApp, kartu QR + Save contact.

## Daftar proyek & screenshot
| Proyek | Tampil di | Gambar pop-up |
|---|---|---|
| Wilma AI Assistant | Unggulan + diagram | 4 (chat EN, chat ID, Wilma Control ×2) |
| XAUUSD Telegram Bot | Unggulan + diagram | 3 |
| Owl AI Assistant (n8n) | Unggulan + diagram | 5 |
| Hermes Agent | Diagram | 3 |
| Connect Market | Diagram | 3 (akun demo `trader.prospera`) |
| Diary · To-Do · CaKep | Diagram | 3 masing-masing (login → dalam app → aksi) |
| Tokomotif E-Commerce | More websites & apps | 1 (halaman berita) |
| Prospera Group (usaha sendiri) | More websites & apps | 1 |
| Secure Vault | More websites & apps | 2 (data contoh) |
| Loundri | More websites & apps | 3 (Beranda → Pakaian & Berat → Checkout) |
| Recording Transcription & Summary | More websites & apps | 3 (dirender dari kode asli, rekaman & ringkasan contoh) |

**Kebijakan screenshot:** tidak boleh ada data pribadi. Nama, saldo, tugas, catatan, email diganti data contoh (huruf profil jadi "D"), status bar & address bar dipotong, dan keterangan gambar diberi tanda *(sample data / data contoh)*.

## Keputusan pemilik
- Label **"Vibe Coder & AI Builder"** dipertahankan.
- Status "Open to new projects" **dihapus**.
- Statistik pengalaman pakai **12+** (bukan 14+).
- **Tanpa mode gelap.**
- Tombol GitHub dihapus dari kontak dan vCard.
- WhatsApp sebagai tombol utama di kontak: **ditunda**.
- Prospera = **usaha sendiri**, bukan "Client work".

## Kualitas (Impeccable)
- Skill **Impeccable** terpasang di `.claude/skills/impeccable` (tanpa hook otomatis).
- Audit teknis: 14/20 → 19/20 → **20/20**.
- Critique UX: 20/28 → 23/32 (heuristik berbeda; tanpa H7 setara 20/28). Laporan di `.impeccable/` (tidak di-commit).

## Backlog / catatan terbuka
- [ ] **Loundri**: proyek Supabase gratis bisa **dijeda otomatis** bila tidak dipakai (batas 2 proyek aktif). Saat dijeda, daftar/masuk gagal dengan pesan "Tidak ada koneksi ke server". Solusi permanen: migrasi ke **Firebase** (sudah dianalisis, belum dikerjakan).
- [ ] **Loundri**: Asisten AI masih "Belum dikonfigurasi" (isi `GEMINI_API_KEY` di Vercel).
- [ ] Tokomotif & Prospera baru 1 gambar — bisa ditambah dari halaman publik.
- [ ] Secure Vault baru 2 gambar.
- [ ] Opsional: WhatsApp jadi tombol utama di kontak; menu aktif saat scroll; QR disembunyikan di HP.

## Log
- **19 Nov – 8 Des 2026** — PR #1–#31: screenshot asli semua proyek, preview link & favicon, vCard + QR, pilihan bahasa EN/ID, kompres WebP, copy hero & About, audit & critique Impeccable (aksesibilitas, font baru, token warna, header HP, kunci fokus pop-up), proyek unggulan + diagram ekosistem, tombol WhatsApp per proyek, URL per proyek, screenshot dalam aplikasi dengan data contoh, proyek baru Wilma & Recording Transcription, grup skill baru.
- **8 Des 2026** — PR #31 (merged): skill dirombak ke Contoh C (satu baris per grup, chip abu-abu tanpa garis, judul grup biru, urut abjad per bahasa) + file catatan ini dibuat.

- **12 Des 2026** — Halaman coaching **TRANSFORM** ditambahkan di `/transform/` (https://yunuslau.github.io/transform/): filosofi, 6 fondasi (alur bernomor), core belief, mantra; switch EN | ID; selalu tema terang. Teks di `const T = {` (`en:` & `id:`).
- **28 Des 2026** — Halaman undangan `/aurelie17/` ditambahkan (halaman mandiri, `noindex`, tidak ditautkan dari portfolio). Boleh dihapus setelah 8 Jan 2027.

## Status terakhir (8 Des 2026)
- Semua PR sudah di-merge; situs live sesuai `main`. Tidak ada pekerjaan setengah jalan.
- Pekerjaan **dihentikan sementara** atas permintaan pemilik. Lanjut berikutnya: pilih salah satu item Backlog di atas.
