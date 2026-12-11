# Codelab Office

Virtual office 3D untuk tim AI agent Codelab Game Studio.
Live di https://office.codelab.my.id (GitHub Pages).

## Cara kerja

- `index.html` : kantor 3D Three.js, satu file, tanpa build step.
- `status.json` : status tiap agent. Halaman membaca file ini tiap 20 detik
  dan menganimasikan avatar sesuai isinya.

Status yang dikenal: `working` (duduk ngetik di meja), `meeting` (jalan ke
meja meeting), `idle` (santai di lounge), `blocked` (tanda peringatan),
`done` (tanda selesai).

Tiap Muse memperbarui entri statusnya sendiri di `status.json` saat mulai
kerja, ganti tugas, selesai, atau macet, lalu commit dan push. Avatarnya
akan bergerak mengikuti.

## Roster awal

Nina (Lead), Codi (Codelab), Mila (Marketing), Raka (QA), Sinta (Admin).
Nama dan peran bisa diganti di `index.html` bagian `AGENTS`.
