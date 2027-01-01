---
name: realism-cartoon
description: Buat video vertikal kartun karton dengan suasana realistis (hujan, malam, pagi, kabut, badai), tokoh berjalan diikuti kamera, latar blur, atau video bedah produk berlapis. Pakai saat diminta realism cartoon.
---

# Realism Cartoon by Jhonsescobar

Keluaran MP4 1080x1920 30 fps. Three.js dirender di Chrome. Dua template:

| Folder | Untuk |
|---|---|
| `template/` | Tokoh kartun di kota bersuasana realistis: sembilan cuaca, pantulan basah, blur jarak, kamera mengikuti |
| `template-bedah-dan-kota/` | Bedah produk (laptop, PC), cerita warung, dan kota Medan dari aset gambar |

## Menjalankan
```bash
cp -r <skill>/template <proyek> && cd <proyek>
npm install
python3 audio.py presenter                      # tambah --vo vo.wav bila ada narasi
node render.mjs presenter --cek 30,200,450      # still dulu
node render.mjs presenter --pratinjau           # draf 15 fps setengah resolusi
node render.mjs presenter                       # hasil/presenter.mp4, bisa dilanjutkan
```
Butuh Node 18+, Chrome atau Edge, FFmpeg, Python dengan numpy. Di Windows pakai `python`.
Tanpa GPU sekitar 2 sampai 5 detik per frame 1080p: render panjang dipecah dengan `timeout`, lalu jalankan lagi.
Hapus `frame/<adegan>` setelah adegan diubah.

## Wajib: pratinjau dulu
Cek still, kirim pratinjau ke pengguna, tunggu "acc", baru render penuh.

## Membuat video dari VO pengguna
1. `python3 mulut.py vo.wav` (mulut mengikuti suara).
2. Transkripsikan VO untuk mendapat waktunya, lalu isi `NASKAH` di `adegan/presenter.js` (`*kata*` = sorot, `/` = baris baru).
3. Sesuaikan `durasi`, `CUACA`, `JALAN`, `KAMERA`. Di `audio.py` sesuaikan `D`, jadwal `P`, dan rentang langkah kaki.
4. `python3 audio.py presenter --vo vo.wav`.

## Adegan baru
```js
import { kota, hidup } from '../dunia.js';
export const durasi = 10;
export function bangun(E) {
  const K = kota(E);                         // bangun sekali
  return (s) => ({ cuaca: 'hujan', fokus: 7.6, kamera: { pos: [0, 1.8, 7], lihat: [0, 1.19, 0], fov: 36 },
    lukis: (g) => { /* teks layar, kanvas 1080x1920 */ },
    gerak: (c) => { hidup(E, K, s, c); K.aku.set({ pos: [-0.45, 0, 0], s, wajah: 'senyum' }); } });
}
```
- Cuaca: pagi, siang, sore, malam, mendung, gerimis, hujan, badai, kabut (atur di `cuaca.js`).
- Tokoh: `E.karakter({...})`; `set({ pos, s, wajah, kiri, kanan, jalan, bicara, miring })`.
- `fokus` = jarak yang tajam; yang lebih jauh atau dekat jadi buram.
- Dunia ada di `dunia.js`; untuk tempat lain, salin lalu ubah.

## Jebakan
- Still `--cuaca` memaksa cuaca dan tidak menggambar teks layar.
- Tokoh di malam hari butuh `muka` (lampu isi wajah) di `cuaca.js`; terlalu besar membuatnya pucat.
- Tokoh yang berjalan jangan menutupi properti utama dari arah kamera.
- Tanpa logo, merek, atau karakter milik orang lain. Katakan bila audio belum didengarkan.

---

# Template bedah dan kota (`template-bedah-dan-kota/`)

Bagian di bawah berlaku untuk folder itu. Dasar: `npm install`, `python3 audio.py warung 12`, `node render.mjs warung`.

## Bedah produk (`adegan/bedah_laptop.js`, 18 detik, loop)
Alur: benda utuh tampil, ditutup, terurai jadi 7 lapis, label muncul satu per satu, dirakit lagi, dibuka.
```bash
python3 audio_laptop.py                      # BGM 100 bpm + SFX sinkron: tutup, pisah, label, rakit
node render.mjs bedah_laptop --pratinjau
```
- Tiap lapis satu grup; tabel `L` = [grup, tinggi rapat, tinggi terurai, detik mulai]. `LABEL` = judul, sisi kiri/kanan, titik jangkar.
- Suasana `studio` (gelap dingin). Di studio, logam dibuat lewat `E.tepi(E.std(...), '#8fc8ff', ...)`; `E.logam` bawaan bercahaya tepi jingga sehingga tampak tembaga.
- Layar/permukaan bergambar digambar di kanvas; cek arah bidangnya pada still pertama.
- Jadwal SFX di `audio_laptop.py` harus diubah bila waktu di adegan diubah.

## Membuat adegan baru
Buat `adegan/<nama>.js`; jangan ubah `inti.js` kecuali menambah kemampuan.
```js
export const durasi = 12;
export const subtitle = [[0.3, 3.8, 'BARIS SATU / KATA *SOROT*']];   // detik; / ganti baris
export function bangun(E) {
  // bangun dunia dan tokoh sekali
  return (s) => ({ kamera: { pos, lihat, fov }, suasana: 'sore' /* siang, malam */, judul: ['A', 'B'], label: { alfa, daftar: [[nama, objek, [x,y,z], [dx,dy]]] } });
}
```
Kamera berkunci: `E.jalur(s, [[detik, pos, lihat, fov], ...])`.

**Tokoh**: `const t = E.karakter({...})`, tiap frame `t.set({ pos, s, wajah, kiri, kanan, jalan, miring })`.
- Opsi: kulit, baju, celana, sepatu, warnaRambut, kerudung, tinggi; rambut (pendek, keriting, panjang, hijab, botak, helm); motif 'kotak'; dalaman, celemek, kumis (warna); kalung, kacamata, gelas.
- wajah: santai, senyum, tawa, kaget, bingung, sedih, sinis.
- lengan: turun, pinggang, lambai, pegang, tunjuk, bawah, kepala.
- Tokoh baru dari foto referensi: cocokkan opsi di atas; bila perlu bentuk baru, tambahkan di `karakter.js`.

**Dunia**: `E.lantai({ulang, genang})`, `warung`, `ruko`, `pohon`, `motor` dari `dunia.js`, atau susun dari `E.box, cyl, bola, grup, add, papan, kontak, lampu` dan material `E.cat, kayu, batu, logam, neon`.

**Mode bedah**: salin `bedah_pc.js`. Ganti daftar lapisan (`layer`), geseran dan label (`EX`), serta judul. Sebar lapisan ke atas dan samping agar tidak tumpang tindih di layar vertikal. Cek nama dan urutan komponen. Untuk loop, semua gerak harus periodik; periksa dengan `python3 cek_loop.py <nama>`.

## Aturan visual
Sudah dikerjakan mesin: noise prosedural, bump, kekasaran basah-kering, ambient occlusion, bayangan sore, pantulan genangan, cahaya tepi, kabut jarak, bloom, ACES. Tembus cahaya pada daun hanya tiruan lewat emissive.

## Jebakan
- Lampu titik dekat wajah membuat tokoh hangus; jauhkan atau kecilkan.
- Kerudung atau rambut yang sewarna kulit terlihat seperti lingkaran polos; beri warna kontras.
- Tokoh tidak boleh berdiri menembus properti, dan subtitle menempati y sekitar 1500.
- Tanpa logo, merek, atau karakter milik orang lain.
- Katakan bila audio belum didengarkan.

## Menghidupkan aset gambar milik pengguna
Untuk lembar berisi banyak aset (gedung, kendaraan) di latar putih atau transparan:
1. Buat `daftar.json`: `{"lembar.png": {"nama": [x0,y0,x1,y1,lubang]}}`, koordinat pecahan 0..1, `lubang` 1 untuk benda berjeruji. Lalu `python3 potong.py daftar.json` (butuh OpenCV). Periksa hasil di `aset/` pada latar berwarna.
2. Di adegan: `import { muat as muatAset, aset } from '../aset.js'`, `export const muat = () => muatAset([...])`, lalu `const k = aset(E, grup, nama, lebar, x, z)`. Tiap frame `k.hadap(camera)`; `k.lampu(u, v, warna, ukuran)` menaruh titik cahaya.
3. Hidupkan dengan gerak: muncul membal, kendaraan melaju searah hadap gambarnya, lampu berkedip, partikel air.
- Sebelum-sesudah: gambar aset asli lewat `lukis(g)` di sisi kiri garis geser, pada posisi proyeksi kartunya.
- Adegan beraset banyak: `export const ao = false`. Malam: turunkan `k.mat.emissiveIntensity` sekitar 0.13 dan kecilkan lampu agar tidak hangus.
- `lukis(g, txt)` juga bisa dipakai dengan `tanpa3D: true` untuk layar gambar datar. `t.set({ bicara: true })` menggerakkan mulut.

## Aset bawaan: kota Medan
`template-bedah-dan-kota/aset/` berisi 20 aset siap pakai (nama file = nama untuk `aset()`): bioskop, menara, ruko, kantorpos, paviliun, taman, jalanan, bianglala, komidi, bentor, bentor2, becak, angkot, metro, kereta, akap, taksi, elf, tingkat, ojek. Contoh pemakaian semuanya: `adegan/medan.js` (penjelasan, 33,6 detik) dan `adegan/teaser.js` (cerita pagi sampai malam, 44,4 detik). Suara: `python3 audio.py teaser 44.4 --vo vo.wav`.
Lembar sumbernya di `template-bedah-dan-kota/sumber/`; potong ulang dengan `python3 potong.py daftar.json`.

## Gaya utama untuk cerita tempat: kota diam, kamera bergerak (`adegan/teaser.js`)
Ini susunan yang diminta pemilik skill untuk teaser; jangan memunculkan atau mengganti aset per adegan.
- Semua aset ditata sekali di satu kota (jalan, rumah, pohon sebagai pengisi) dan tetap di tempatnya. Hanya kendaraan yang disebut "lewat" yang melaju.
- Kamera mengikuti VO: daftar bidikan `[detik, a, b, tinggi, jarak, judul]`, zoom mundur sejenak saat berpindah jauh.
- Sumbu kota miring 45 derajat dan kamera menunduk sekitar 31 derajat supaya cocok dengan aset isometrik.
- Pencerita diletakkan menurut posisi layar di kanan bawah; subtitle di bawahnya (`export const subtitleY = 1700`).
- Suasana berganti halus: `['emas','sore', 0..1]`.
