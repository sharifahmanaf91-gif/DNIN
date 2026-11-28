# DNIN – Simulasi Klinikal Hyperthermia

Simulasi 2.5D (permainan pelayar) untuk pelajar Diploma in Nursing: intervensi kejururawatan bagi
**Hyperthermia berhubung dengan jangkitan virus** (pesakit dewasa, Wad Perubatan 3, Katil 5).

Pelajar menggerakkan jururawat dengan joystick / kekunci anak panah, pergi ke lokasi tugasan dan tekan
**INTERAKSI**. Setiap tugasan ialah satu soalan keputusan klinikal dengan maklum balas dan rasional.

| # | Tugasan | Lokasi | Jenis |
|---|---|---|---|
| 1 | Assess menggigil, berpeluh, ketidakselesaan | Katil 5 | Independent |
| 2 | Vital signs setiap 4 jam & dokumentasi | Troli Vital Signs → Katil | Independent |
| 3 | Tepid sponging (air suam) untuk keselesaan | Sinki → Katil | Independent |
| 4 | Kipas (tidak dihala terus) / rendahkan aircond | Panel Aircond | Independent |
| 5 | Pakaian ringan, tukar linen basah | Almari Linen → Katil | Independent |
| 6 | Paracetamol 1 g ikut preskripsi (maks 4 g/24 jam) | Troli Ubat → Katil | Kolaboratif |
| 7 | Cecair oral 2–3 L/hari & carta I/O | Loker & Jag Air | Independent |
| 8 | Penilaian, dokumentasi & lapor jika perlu | Kaunter Jururawat | Independent |

## Ciri
- Pesakit berubah keadaan: menggigil → berpeluh → selesa; vital signs dikemas kini selepas setiap intervensi.
- Anak panah kuning + jarak (m), peta mini, bintang (★ untuk jawapan betul cubaan pertama), Pencapaian.
- Ringkasan akhir: nursing diagnosis, penilaian, jadual intervensi & rasional.
- Berfungsi di telefon (joystick sentuh) dan komputer (anak panah/WASD + E/Space).

## Guna / kongsi dengan pelajar (percuma)
Satu fail sahaja: `index.html`. Tiada pemasangan.

1. **GitHub Pages:** repo **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
   Pautan: `https://sharifahmanaf91-gif.github.io/DNIN/`
2. Atau buka `index.html` terus dalam Chrome.

## Ubah kandungan
Semua soalan, pilihan, rasional dan nilai vital signs berada dalam senarai `M` di dalam `index.html`
(cari `const M=[`). Setiap pilihan: `['teks', 1]` untuk betul, `['teks', 0, 'sebab salah']` untuk salah.

> Nota: Dos dan nilai ialah contoh pengajaran. Sentiasa ikut preskripsi doktor dan protokol hospital.
