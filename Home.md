---
aliases: [Home, Dashboard, Start]
tags: [MOC]
cssclass: dashboard
---

# 🏠 Home

> *Second brain kamu. Capture. Organize. Retrieve.*

---

## 📥 Inbox
> Catatan baru yang belum diproses.

- [[0-inbox/daily/2026-07-30|📅 Daily Note]]

---

## 🎯 Active Projects
> Yang lagi dikerjain sekarang.

| Project | Status | Updated |
|---------|--------|---------|
| 🎙️ [[1-projects/example-podcast-launch/README\|Podcast Launch]] | Active | 2026-07-30 |

---

## 🗺️ Maps of Content
> Navigasi per topik.

| Area | Notes |
|------|-------|
| 📊 [[2-areas/example-content-review\|Content Review]] | 1 note |
| 🎧 [[3-resources/example-gear-checklist\|Gear Checklist]] | 1 note |

---

## 🔖 Recent Notes

```dataview
TABLE file.mtime as "Modified"
FROM ""
WHERE file.name != "Home"
SORT file.mtime DESC
LIMIT 10
```

---

*Butuh plugin Dataview biar tabel di atas bisa jalan, lihat README.*
