# SakuScope Design System (`DESIGN.md`) — Kawaii Chibi Edition

Panduan desain antarmuka SakuScope — gaya **Pastel Mint Kawaii** yang gemes, hangat, membulat lembut, dan ditemani maskot chibi **Saku-chan** di setiap halaman, sambil tetap menjaga keterbacaan angka keuangan.

---

## 1. Prinsip Desain

1. **Gemes tapi tetap rapi**: Sudut membulat lembut (`20px–24px`), tipografi bulat (`Nunito`), warna pastel, dan maskot chibi ekspresif — tanpa mengorbankan kejelasan nominal Rupiah.
2. **Maskot Saku-chan yang ekspresif**: Setiap hero card dan status penting ditemani chibi Saku-chan yang bereaksi terhadap kondisi keuanganmu:
   - `happy` — ceria & memegang koin (Beranda aman, Lainnya)
   - `sweat` — berkeringat gemes (melebihi anggaran / sisa gaji ketat)
   - `rich` — mata berbinar penuh bintang (Dompet, sisa gaji aman)
   - `think` — pose berpikir + gelembung `?` (Tanya SakuScope)
   - `chart` — berkacamata bulat (Analitik)
   - `note` — memegang pensil (Transaksi & empty state)
   - `clock` — lonceng pengingat (Rutin)
   - `heart` — memeluk hati pink (Insight & Keluarga)
3. **Permukaan empuk (Soft Squircle)**: Kartu putih di atas latar pastel lembut dengan pola titik halus, border tipis, dan bayangan lembut.
4. **Lencana ikon pastel**: Ikon garis dalam kotak membulat pastel (mint, peach, lavender-biru, stroberi).

---

## 2. Palet Warna & Token CSS

### Mode Terang (Default)
| Token | Nilai | Penggunaan |
|---|---|---|
| `--bg` | `#f5f7f6` | Kanvas latar (dengan pola polkadot pastel tipis) & stat pill |
| `--cd` | `#ffffff` | Kartu, daftar, bottom sheet, navbar |
| `--tx` | `#1c2638` | Teks utama & nominal |
| `--mu` | `#6c788b` | Subjudul & label |
| `--bd` | `#e4ece8` | Border lembut |
| `--ac` | `#167c68` | Aksen mint-emerald utama |
| `--gn` | `#169670` | Pemasukan, aman, hemat |
| `--wn` | `#e08e16` | Peringatan (80% anggaran), rutin |
| `--rd` | `#df4d57` | Melebihi anggaran, peringatan |
| `--pk` | `#ff8fab` | Aksen pipi merah / kawaii highlight |

### Gradien Hero Pastel-Emerald
```css
background: linear-gradient(135deg, #167c68 0%, #249b82 58%, #41b59b 100%);
box-shadow: 0 10px 26px rgba(22, 124, 104, .2);
```

### Lencana Ikon Pastel
| Kelas | Latar (Light) | Warna Ikon | Penggunaan |
|---|---|---|---|
| `.ic-gn` | `#e3f7f0` | `#167c68` | Anggaran, cash, aman |
| `.ic-wn` | `#fff2db` | `#c4760a` | Rutin, kartu kredit |
| `.ic-bl` | `#e9f0ff` | `#3a6ad4` | Dompet, bank, tanya |
| `.ic-rd` | `#ffe8ee` | `#d9455a` | Alert, keluarga/hati |

---

## 3. Tipografi

- **Font**: `"Nunito", "Plus Jakarta Sans", system-ui, sans-serif` (bulat, ramah, gemes)
- **Angka**: `font-variant-numeric: tabular-nums`
- **Skala**:
  - Hero figure: `28px–32px`, `font-weight: 900`, putih
  - Card primary figure (`.big2`): `24px`, `font-weight: 900`
  - Section title (`h2`): `18px`, `font-weight: 800`
  - Body / Row title: `15px`, `font-weight: 700`

---

## 4. Komponen Inti

- **Hero Card + Chibi (`.hero`, `.mh`, `.mh-w`)**: Radius `24px`, padding `20px`, gradien mint-emerald, tata letak teks kiri + chibi Saku-chan melayang pelan (`@keyframes floaty`) di kanan.
- **Soft Card (`.c`, `.lst`, `.tg`)**: Radius `20px`, border `1.5px solid var(--bd)`, bayangan halus.
- **Icon-Badge List Row (`.li`, `.tr`)**: Lencana ikon squircle `44×44` (`border-radius: 15px`) atau `36×36` (`border-radius: 12px`), subjudul hidup, chevron `.cv` rata tengah kanan.
- **Tombol & Input**: Radius `14px`, tombol primer (`.b`) dan chip (`.chip`) membulat ramah, FAB `+` dengan efek membal lembut.
- **Animasi**: Gerakan mengambang halus pada chibi (otomatis nonaktif saat `prefers-reduced-motion: reduce`).
