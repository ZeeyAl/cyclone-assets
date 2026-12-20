# cyclone-assets

Repo aset untuk **Cyclone: Empat Musim** (judul kerja), game 2D action RPG
platformer — desa hub NPC/quest/toko, zona hutan/pantai/gua/kastel, boss
per zona — yang dibuat di Google AI Studio (akun alalva817).

Repo ini publik supaya game bisa memuat sprite langsung lewat raw URL:

```
https://raw.githubusercontent.com/ZeeyAl/cyclone-assets/main/<path>
```

Contoh: `https://raw.githubusercontent.com/ZeeyAl/cyclone-assets/main/tilesets/four-seasons/four-seasons-tileset.png`

## Struktur

- `tilesets/four-seasons/` — tileset 16x16 empat musim (RottingPixels)
- `tilesets/castle/` — tileset 16x16 kastel (RottingPixels)
- `tilesets/nature/` — tileset 16x16 alam/desa (RottingPixels)
- `tilesets/cave/` — tileset 16x16 gua (RottingPixels)
- `tilesets/temple/` — tileset 16x16 kuil (RottingPixels)
- `tilesets/dungeon/` — tileset 16x16 dungeon ungu-emas (RottingPixels)
- `characters/hero/` — 2 hero tampak samping 16x32 (RottingPixels)
- `characters/npc/minifolks/` — 10 NPC MiniFolks Villagers 32x32,
  versi `outline/`, `without-outline/`, dan sumber `aseprite/` (LYASeeK)
- `enemies/` — slime, kelelawar mata satu, laba-laba 20x20 (RottingPixels)
- `fonts/boldpixels/` — font utama 16px (judul/menu/dialog/nama), CC BY-SA 4.0
- `fonts/monogram/` — font monospace HUD/angka/kode room, CC0
- `previews/` — screenshot/promo asli pack + `contact-sheets/` hasil
  inspeksi grid frame
- `docs/` — manifest aset terverifikasi (ukuran frame, baris animasi,
  skala render) dan desain + prompt AI Studio
- `licenses/` — catatan lisensi dan kredit tiap pack

## Kredit & lisensi

- **RottingPixels** — https://rottingpixels.itch.io/
  Four Seasons, Castle, Nature, Cave, Temple, Dungeon, 2D Platformer
  Characters, Enemy Characters. (Sci-Fi dan Mario-Like tidak diambil:
  di luar tema game.)
  Lisensi tertulis di halaman pack: boleh dipakai di proyek gratis maupun
  komersial, boleh dimodifikasi, kredit dihargai.
- **LYASeeK (MiniFolks - Villagers)** — https://lyaseek.itch.io/minifvillagers
  Boleh dipakai sesuka hati, **jangan dijual ulang**, kredit dihargai.

- **BoldPixels Font by Yūki (@YukiPixels)** — https://yukipixels.itch.io/boldpixels
  CC BY-SA 4.0, gratis personal/komersial, kredit wajib.
- **Monogram by datagoblin** — https://datagoblin.itch.io/monogram
  CC0, bebas tanpa wajib kredit.

Detail di `licenses/CREDITS-AND-LICENSES.md`. Kredit dalam game wajib
menyebut RottingPixels, LYASeeK (MiniFolks), dan BoldPixels Font by Yūki.

## Aturan pakai di game

- Render pixel-perfect: `image-rendering: pixelated`, skala integer,
  kamera dibulatkan, tanpa smoothing.
- Skala saran: tile 16px di 3x, hero 16x32 di 3x, NPC 32x32 di 2x,
  musuh 20x20 di 3x. Boss = musuh diperbesar integer 2x/3x.
- MiniFolks tampak depan: NPC desa (dialog/quest/toko), bukan hero.
- Hero tidak punya frame menyerang: serangan = frame condong + efek
  tebasan alat/senjata digambar kode.
- Jangan ganti nama/pindah path file yang sudah dipakai game tanpa
  memperbarui referensi URL di proyek AI Studio.
