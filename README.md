# Second Brain Template

Template vault Obsidian pakai metode PARA (Projects, Areas, Resources,
Archive), plus folder inbox dan daily note. Isinya contoh/dummy, tinggal
diganti sama catatan kamu sendiri.

Alasan di balik struktur ini (kenapa PARA, ritme mingguan, dan automation
opsional lewat cron) dibahas lebih lengkap di PDF "Second Brain: Struktur
dan Automation" oleh @dinadhandayani.

## Struktur

```
0-inbox/        → Belum disortir, proses tiap minggu
1-projects/     → Kerjaan dengan target selesai
2-areas/        → Domain yang jalan terus, gak ada tanggal selesai
3-resources/    → Referensi buat dipakai ulang
4-archive/      → Udah gak aktif, disimpen bukan dihapus
templates/      → Template catatan
attachments/    → Gambar dan file pendukung
```

Tiap folder proyek/area/resource udah diisi satu contoh dummy, biar keliatan
polanya, bukan folder kosong yang bikin bingung mulai dari mana.

## Setup

1. Clone atau download repo ini
2. Buka foldernya di Obsidian (`Open folder as vault`)
3. Set `Home.md` sebagai start page (`Settings → Editor → Default location for new notes`
   gak ngaruh ke ini, start page diatur lewat command `Set as home` di file Home.md)
4. Install plugin yang dibutuhin:
   - Buka `Settings → Community plugins`, matiin Restricted Mode kalau masih nyala
   - `Browse`, search dan install: **Calendar**, **Dataview**, dan **Git** (opsional, buat auto-sync)
   - Enable ketiganya

Tanpa plugin Dataview, bagian "Recent Notes" di `Home.md` bakal keliatan text
query mentah, bukan tabel. Itu bukan bug, plugin-nya emang belum aktif kalau
belum diinstall manual.

## Cara Pakai

- Catatan baru: `Ctrl/Cmd + N`
- Quick switch antar catatan: `Ctrl/Cmd + O`
- Link antar catatan: `[[nama catatan]]`
- Proses `0-inbox/` tiap minggu, pindahin ke folder PARA yang sesuai
- Cek `Home.md` buat overview, jangan browsing folder manual

## Frontmatter

Tiap catatan harian pakai format yang sama, biar bisa di-query Dataview:

```yaml
---
date: YYYY-MM-DD
type: daily
tags: [daily]
---
```

## License

MIT. Pakai, modif, sebarin bebas.
