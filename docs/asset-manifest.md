# Manifest aset terverifikasi (inspeksi visual 2026-12-20)

Semua pack diunduh $0 dari itch.io, tanpa akun/pembayaran.
Lisensi RottingPixels (semua pack di bawah): boleh proyek gratis & komersial,
boleh dimodifikasi, kredit dihargai. MiniFolks: boleh dipakai sesuka hati,
jangan dijual ulang, kredit dihargai. Kredit dalam game: RottingPixels +
LYASeeK (MiniFolks).

## tilesets/four-seasons/four-seasons-tileset.png — 176x256, tile 16x16, 11 kolom x 16 baris
- Baris 0-1: tile tanah permukaan + isian untuk musim/bioma berbeda
  (rumput hijau, tanah cokelat, pasir pucat, tanah merah muda, gugur oranye,
  es biru, salju, batu abu), jamur besar di kolom kanan.
- Baris 2: blok tanda tanya / tanda seru per bioma, blok es.
- Baris 3-6: pohon, semak, papan tanda, tangga kayu, pohon palem (kolom 2-4,
  multi-tile), pohon gugur oranye, manusia salju, pohon pinus.
- Baris 7-8: platform batu melayang, botol potion (hijau/oranye/biru/merah muda),
  labu, semak.
- Baris 9-15: latar/gradasi langit per musim + air + buah-buahan (apel, anggur,
  jeruk, persik, stroberi) di kolom 6-8.
Pakai tile yang koheren per zona; jangan campur musim dalam satu zona.

## tilesets/castle/castle-tileset.png — 128x256, tile 16x16, 8 kolom x 16 baris
- Baris 0-2: bata cokelat + bata pucat berbintik; panji merah kolom 6.
- Baris 3: dinding gelap interior; peti harta kolom 6-7.
- Baris 4-7: platform & balok kayu, penyangga diagonal, pilar.
- Baris 7-8: peti kayu, tong, meja, kursi, vas bunga; koin emas baris 8 kolom 1.
- Baris 9-11: lemari, pintu kayu (kolom 2), pintu gelap melengkung (kolom 5),
  pintu berengsel (kolom 7), kunci emas baris 11 kolom 2.

## characters/hero/hero-characters.png — 128x256, frame 16x32, 8 kolom x 8 baris
Dua hero tampak samping. Hero A (rambut cokelat, baju hijau) baris 0-3;
Hero B (rambut ungu) baris 4-7. Per hero: baris+0 idle/jalan pelan 8 frame,
baris+1 jalan 8 frame, baris+2 lari 8 frame, baris+3 jongkok 4 frame +
terluka 2 frame (kolom 4-5). Tidak ada animasi menyerang: serangan memakai
frame lari condong + efek tebasan pedang yang digambar kode.
Pilihan hero A/B di menu judul.

## enemies/enemies.png — 80x240, frame 20x20, 4 kolom x 12 baris
4 frame per baris. Baris 0-3 slime (merah muda/biru/hijau/oranye),
baris 4-7 kelelawar mata satu (ungu/biru/hijau/merah),
baris 8-11 laba-laba (merah muda/biru/hijau/oranye).
Warna = tingkat zona/bahaya. Boss = versi diperbesar integer (2x/3x) +
pola serangan, bukan sprite baru.

## characters/npc/minifolks/outline/Mini*.png — MiniFolks Villagers (Outline), frame 32x32, 6 kolom
10 NPC: MiniNobleMan, MiniNobleWoman, MiniOldMan, MiniOldWoman, MiniPeasant
(192x192), MiniPrincess, MiniQueen, MiniVillagerMan, MiniVillagerWoman,
MiniWorker (192x224). Umumnya 192x160 = 5 baris:
baris 0 idle 4 frame, baris 1 jalan 6 frame, baris 2 kena hit 3 frame,
baris 3 serang 3 frame, baris 4 mati 4 frame.
MiniPeasant (garpu rumput): baris 3 serang tusuk 6 frame, baris 4 hit,
baris 5 mati. MiniWorker (beliung): baris 3-4 serang alat, baris 5 hit,
baris 6 mati.
Karakter MiniFolks tampak depan: pakai sebagai NPC desa yang menghadap
pemain (dialog/quest/toko), bukan hero platformer tampak samping.
Skala: tile 16px dirender 3x (48px), hero 16x32 dirender 3x (48x96),
NPC 32x32 dirender 2x (64x64, karakter di dalamnya kecil), musuh 20x20
dirender 3x (60x60). Semua skala integer, pixelated, tanpa smoothing.

## tilesets/nature/nature-tileset.png — 112x176, tile 16x16, grid 7x11
Tanah berumput + isian tanah, bata cokelat, pintu gua, tangga kayu,
tanaman rambat, pohon, semak, air biru, papan kayu, potion warna-warni,
permata. Cocok zona desa/hutan semi.

## tilesets/cave/cave-tileset.png — 128x176, tile 16x16, grid 8x11
Batu gua cokelat kemerahan (permukaan + isian + platform), dinding latar
gelap, rantai, papan tanda, jamur warna-warni, permata, stalaktit.
Cocok zona Gua Kristal.

## tilesets/temple/temple-tileset.png — 160x128, tile 16x16, grid 10x8
Balok pasir/oranye, isian pasir dan batu abu, permata, hati, peti emas,
kunci emas, tali, potion. Cocok zona kuil/pantai dan hadiah peti.

## tilesets/dungeon/dungeon-tileset.png — 96x160, tile 16x16, grid 6x10
Bata ungu, platform emas, pilar ungu, duri kristal, rantai, lava.
Cocok zona dungeon akhir sebelum kastel.
