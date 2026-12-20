# Action RPG Platformer — Design + Prompt AI Studio

Akun AI Studio: alalva817@gmail.com (proyek BARU, terpisah dari Fidoria)
Status: konsep disetujui pengguna 2026-12-20 15.27 WIB. Belum publish.

## Referensi aset (dikirim pengguna)
- RottingPixels (itch.io): Four Seasons / Castle / Nature / Cave / Temple / Dungeon
  platformer tileset 16x16 [FREE], 2D Platformer Characters 16x32 [FREE],
  Enemy Characters 20x20 [FREE] (lisensi tertulis: boleh proyek gratis &
  komersial, boleh dimodifikasi, kredit dihargai).
- MiniFolks - Villagers oleh LYASeeK: 10 karakter 32x32, dengan/tanpa outline,
  animasi idle/walk/hit/attack. Boleh dipakai sesuka hati, jangan dijual ulang,
  kredit dihargai. Name your own price.
- Kredit di dalam game: RottingPixels + LYASeeK (MiniFolks).

## Konsep v1 (playable dulu, jangan overload)
Judul kerja: "Cyclone: Empat Musim" (bisa diganti pengguna).
Hero petualang di desa kecil; kristal musim pecah, tiap zona dikuasai boss.
Zona: Desa (hub NPC/quest/toko) -> Hutan Semi -> Pantai Panas -> Gua/Dungeon
-> Kastel (boss akhir). Four Seasons untuk zona luar, Castle/Dungeon untuk akhir,
MiniFolks untuk NPC desa, Enemy pack untuk musuh.

Sistem:
- Gerak platformer enak: coyote time, jump buffer, lompat variabel, dash,
  double jump terkunci sampai dapat item/skill.
- Combat: serangan pedang 3 combo, skill pusaran angin (MP), dash i-frame singkat,
  musuh HP bar + angka damage + crit, knockback, hit-stop kecil.
- RPG: level/XP, HP/MP, ATK/DEF, gold, potion, equipment drop (senjata/armor/
  cincin) yang benar-benar mengubah stat, inventaris + equip sederhana.
- Quest lurus per zona dari NPC, dialog kotak teks, toko potion/equipment dasar.
- Boss per zona dengan pola serangan terbaca (bukan cuma HP tebal).
- Checkpoint + save otomatis localStorage (level, gold, equipment, zona, quest).
- Kontrol: keyboard (A/D atau panah, Space/W lompat, J serang, K dash, L skill,
  E interaksi, I tas) + tombol sentuh besar di HP (kiri/kanan, lompat, serang,
  dash, skill, interaksi). Portrait tidak diblokir; landscape disarankan halus.
- Pixel-perfect: image-rendering pixelated, skala integer, kamera dibulatkan,
  tanpa smoothing. Ringan di HP Android kelas Tecno Pova 6: canvas 2D, tanpa
  library berat, tanpa blur/aurora, partikel dibatasi.
- UI bahasa Indonesia, panel kayu-krem pixel yang rapi, HUD HP/MP/XP/gold/potion,
  minimap tidak wajib v1. Menu judul: Lanjut / Baru / Cara Main / Kredit aset.
- Audio: SFX prosedural WebAudio (lompat, serang, kena, koin, level up) +
  backsound chiptune loop sederhana, tombol mute. Audio mulai sesudah interaksi.
- QA wajib sebelum bilang jadi: main beneran (jalan, lompat, serang, kena damage,
  mati/respawn checkpoint, quest selesai, boss kalah, save-load), nol error console.

JANGAN v1: online/multiplayer, party, market, PvP, login, gacha, iklan.

## Prompt AI Studio (isi manifest aset sesudah sheet diperiksa)
Build a complete, playable 2D action RPG platformer web game in Indonesian,
titled "Cyclone: Empat Musim". Use the attached pixel-art spritesheets exactly
as provided (asset manifest with frame sizes/coordinates will be supplied);
do not redraw, recolor, or invent replacement sprites, and do not stretch
sprites non-uniformly. Render pixel-perfect (image-rendering: pixelated,
integer scaling, rounded camera, no smoothing) on a lightweight Canvas 2D
engine that runs smoothly on a mid-range Android phone.

[MANIFEST ASET: nama file, ukuran frame, baris animasi idle/walk/attack/hit,
tile mana untuk tanah/platform/duri/pintu — diisi sesudah download & inspeksi.]

Gameplay: side-view platforming with coyote time, jump buffering, variable
jump height, dash with brief i-frames, 3-hit sword combo, a cyclone wind
skill costing MP, enemies with HP bars, floating damage numbers, crits and
knockback. RPG systems: level/XP, HP/MP, ATK/DEF, gold, potions, equipment
drops (weapon/armor/ring) that really change stats, simple inventory/equip UI,
NPC quests with dialog boxes in a village hub, a small shop, one boss per zone
with readable attack patterns, checkpoints, and localStorage save/load.
Zones: village hub, spring forest, summer beach, cave/dungeon, castle finale.
Controls: keyboard (A/D/arrows, Space/W jump, J attack, K dash, L skill,
E interact, I inventory) and large touch buttons for mobile; portrait must
not be blocked. Title menu: Lanjut / Baru / Cara Main / Kredit (credit
RottingPixels and LYASeeK MiniFolks). Procedural WebAudio SFX and a simple
chiptune loop with mute, starting only after user interaction. No online,
no login, no multiplayer, no ads. Make sure the game is actually beatable:
test movement, combat, death/respawn, quest completion, boss defeat and
save/load, with zero console errors.

## Update arah 2026-12-20 15.38 WIB: seperti Terraria

Pengguna mengubah arah menjadi sandbox 2D ala genre Terraria: dunia
prosedural tile, mining blok pakai pickaxe (retak bertahap, drop masuk
inventaris stack), tebang pohon, pasang blok/bangun rumah, hotbar +
inventaris, crafting workbench/furnace (ore -> ingot -> upgrade),
siang-malam, obor bercahaya, NPC guide MiniFolks, boss malam original,
save dunia + inventaris. Nama/aset/boss original, bukan menyalin
sprite/nama Terraria. Aset repo: ZeeyAl/cyclone-assets.
