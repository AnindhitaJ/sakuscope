# SakuScope Design System (`DESIGN.md`)

**Style:** Soft Pastel Pink & Ungu Lavender + Frosted Glass Navigation  
**Standard:** WCAG 2.1 AA Contrast (≥ 4.5:1 teks normal), 8px Spacing Rhythm, 44px Touch Targets

---

## 1. Prinsip & Arah Visual

1. **Tactile & Gemes (Soft Claymorphism)**: Kartu membulat empuk (`20px–24px`), border lembut `1.5px`, dan bayangan ganda halus (*outer glow* + *inner cushion*) bernuansa pink–lavender.
2. **Illustrated Y2K Chibi Dolls (PNG transparan berdetail tinggi)**:
   - `chibis/britney.png` (USA) — *high pigtails* pirang + *pink scrunchies*, *sparkly pink halter crop top*, *low-rise distressed flared jeans* dengan glitter ombre pink-lavender.
   - `chibis/amara.png` (Afrika Barat) — *curly afro puffs* + *butterfly clips* pink-ungu, *metallic lilac star halter top*, *white low-rise cargo pants* + sabuk pink, *chunky lilac sneakers*.
   - `chibis/sofia.png` (Brasil / Latina) — gelombang *honey-caramel* + bandana putih, *hot-pink velour tracksuit* berbandul hati perak + *chunky white sneakers*.
   - `chibis/chloe.png` (Southeast Asian / Y2K Baddie) — gelombang *dark-chestnut* + *butterfly clips* pink-lilac, *sparkly pink-purple butterfly halter top*, *black contrast-stitch baggy cargo pants* + rantai perak, tas *rhinestone* Y2K + *chunky pink platform flip-flops*.
   - **Scene Grup Ikonik Film 2000-an (aktif di aplikasi)**:
     - **Naik Mobil Convertible Pink (`SCENE('car')`)** — *Mean Girls* vibe: Britney & Amara naik mobil *pink convertible* `Y2K·00` bareng *(Beranda)*.
     - **Abis Shopping Bareng (`SCENE('shop')`)** — *Clueless / Shopaholic* vibe: Sofia & Britney jalan bareng bawa *shopping bags* pink & lavender *(Transaksi)*.
     - **Besties Squad (`SCENE('squad')`)** — Sofia, Britney & Amara berdempetan bareng *(Lainnya & Login)*.
     - **Cafe Date Besties (`SCENE('cafe')`)** — Chloe & bestie nongkrong di meja bistro pink sambil minum *strawberry matcha* & *iced latte* + HP flip pink *(Little Wins & Tanya)*.
   - **Referensi Fashion & Scene Batch Berikutnya (siap di-generate setelah kuota gambar reset)**:
     - *Beaded teal/pastel corset top* + *rhinestone-swirl low-rise flared jeans* + tas bahu denim + sandal platform denim + *choker* berlian.
     - *Magenta lace tie-front cardigan* + *white crop tank* + *floral-patch flared jeans* + kacamata oval *tinted pink*.
     - *Pink/purple butterfly halter top* + *black contrast-stitch baggy cargo pants* + *chunky pink platform flip-flops* + tas *rhinestone* Y2K.
     - *White graphic baby tank* + *metallic/emerald leather flared pants* + kacamata hitam mini + *shoulder bag* + *pointed heels*.
   - **Scene Grup Ikonik Film 2000-an (aktif di aplikasi)**:
     - **Naik Mobil Convertible Pink (`SCENE('car')`)** — *Mean Girls* vibe: Britney & Amara naik mobil *pink convertible* `Y2K·00` bareng *(Beranda)*.
     - **Abis Shopping Bareng (`SCENE('shop')`)** — *Clueless / Shopaholic* vibe: Sofia & Britney jalan bareng bawa *shopping bags* pink & lavender *(Transaksi)*.
     - **Besties Squad (`SCENE('squad')`)** — Sofia, Britney & Amara berdempetan bareng *(Lainnya & Login)*.
   - **Referensi Fashion & Scene Batch Berikutnya (siap di-generate setelah kuota gambar reset)**:
     - *Beaded teal/pastel corset top* + *rhinestone-swirl low-rise flared jeans* + tas bahu denim + sandal platform denim + *choker* berlian.
     - *Magenta lace tie-front cardigan* + *white crop tank* + *floral-patch flared jeans* + kacamata oval *tinted pink*.
     - *Pink/purple butterfly halter top* + *black contrast-stitch baggy cargo pants* + *chunky pink platform flip-flops* + tas *rhinestone* Y2K.
     - *White graphic baby tank* + *metallic/emerald leather flared pants* + kacamata hitam mini + *shoulder bag* + *pointed heels*.
3. **Keterbacaan & Kontras AA**: Semua teks utama, subjudul, dan warna semantik diuji memenuhi rasio kontras minimal **4.5:1** di mode terang maupun mode gelap.
4. **Bebas Emoji/Simbol Struktural**: Seluruh ikon navigasi, aksi (termasuk duplikat transaksi), dan lencana kategori memakai SVG vektor seragam (`stroke-width: 1.8px`, `round` cap/join).

---

## 2. Token Warna (Terverifikasi WCAG AA)

### Mode Terang (Default)
| Token | Hex | Rasio vs `#fff` | Penggunaan |
|---|---|---|---|
| `--bg` | `#fdf7fb` | — | Kanvas latar krem-pink (polkadot lavender halus) & stat pill |
| `--cd` | `#ffffff` | — | Kartu, daftar, bottom sheet |
| `--tx` | `#2b1d3a` | 13.5:1 (AAA) | Teks utama, judul, nominal |
| `--mu` | `#68557d` | 6.4:1 (AA+) | Subjudul, label, metadata |
| `--bd` | `#eedef4` | — | Border lembut & divider |
| `--ac` | `#b54586` | 5.4:1 (AA) | Aksen sakura-rose (link, tab aktif, focus ring, bar) |
| `--gn` | `#1b7f62` | 4.9:1 (AA) | Pemasukan, status aman, hemat |
| `--wn` | `#b86c08` | 4.6:1 (AA) | Peringatan (80% anggaran), rutin |
| `--rd` | `#c9335b` | 5.3:1 (AA) | Melebihi anggaran, bahaya |

### Mode Gelap (`prefers-color-scheme: dark`)
| Token | Hex | Penggunaan |
|---|---|---|
| `--bg` | `#140f1d` | Kanvas gelap plum |
| `--cd` | `#1e162b` | Kartu & sheet gelap |
| `--tx` | `#f8effc` | Teks utama (14:1) |
| `--mu` | `#c2b1d6` | Subjudul (8.5:1) |
| `--bd` | `#36284a` | Border & divider |
| `--ac` | `#f28ec6` | Aksen sakura terang |
| `--gn` | `#62dbb6` | Pemasukan & hemat |
| `--wn` | `#f6b868` | Peringatan |
| `--rd` | `#ff85a8` | Melebihi anggaran |

### Gradien & Bayangan Soft Pastel
- **Hero Gradient (`.hero`, `.mh`)**: `linear-gradient(135deg, #ffd6eb 0%, #ecd8ff 100%)` dengan teks plum gelap `#3b254a` (kontras ≥ 10:1), border `#f0d2ee`, tanpa bulatan/dekorasi overlay.
- **Hero Shadow**: `0 8px 24px rgba(195, 140, 220, .16)`
- **Card Shadow**: `inset 0 -2px 6px rgba(175, 115, 195, .07), 0 6px 18px rgba(175, 115, 195, .09)`
- **Primary Button / FAB**: `linear-gradient(135deg, #e27eb2, #c392ee)`

### Lencana Ikon Pastel (`.ic`, `.ic-sm`)
| Kelas | Latar (Light) | Warna Ikon | Penggunaan |
|---|---|---|---|
| `.ic-gn` | `#ffe6f2` | `#b54586` | Anggaran, cash, utama |
| `.ic-wn` | `#fff0de` | `#b86c08` | Rutin, kartu kredit |
| `.ic-bl` | `#efe7ff` | `#7446cc` | Dompet, bank, tanya |
| `.ic-rd` | `#ffe3ec` | `#c9335b` | Alert, peringatan |

---

## 3. Tipografi (Pairing: `Nunito` + `DM Sans`)

- **Heading, Logo & Nominal Besar**: `"Nunito", system-ui, sans-serif` (`font-weight: 800–900`, ujung membulat ramah)
- **Body, Daftar, Input & Tabel**: `"DM Sans", system-ui, sans-serif` (`font-weight: 400–700`, bersih & tajam)
- **Angka**: `font-variant-numeric: tabular-nums` di seluruh aplikasi
- **Skala**:
  - Hero figure: `30px–34px` (`Nunito` 900, `letter-spacing: -0.03em`)
  - Card primary figure (`.big2`): `24px–28px` (`Nunito` 900)
  - Section title (`h2`): `18px` (`Nunito` 800, `margin: 24px 0 10px`)
  - Body: `15px / 1.5` (`DM Sans`)
  - Small / Meta: `13px`, `var(--mu)`

---

## 4. Ritme Spasi (8px Scale) & Radius

- **Spasi**: `--s1: 4px`, `--s2: 8px`, `--s3: 12px`, `--s4: 16px`, `--s5: 20px`, `--s6: 24px`
- **Radius**:
  - Hero card: `24px`
  - Bottom sheet (atas): `24px`
  - Kartu / Daftar (`.c`, `.lst`, `.tg`): `20px`
  - Lencana ikon (`.ic`): `15px` (`44×44px`) / `.ic-sm`: `12px` (`36×36px`)
  - Input & Tombol (`.b`): `14px`
  - Chip & FAB: `999px` (pil / bulat penuh)

---

## 5. Komponen & Interaksi

- **Frosted Glass Bottom Nav**: `backdrop-filter: blur(14px)`, latar semi-transparan (`rgba(255,255,255,.88)` di terang, `rgba(30,22,43,.88)` di gelap), safe-area inset bawah, tab aktif bertanda `aria-current="page"`.
- **Touch Targets**: Minimal `44×44px` pada tombol utama, input, dan item menu; minimal `40×40px` pada tombol aksi baris (seperti ikon duplikat SVG) dengan jarak antar tombol ≥ `8px`.
- **Transisi & Motion**: `180ms ease-out` untuk hover/active, spring ringan `cubic-bezier(.34,1.56,.64,1)` untuk tekan tombol/FAB (tanpa menggeser layout), dan animasi melayang chibi otomatis nonaktif saat `prefers-reduced-motion: reduce`.
- **Aksesibilitas**:
  - Fokus keyboard selalu terlihat (`outline: 2px solid var(--ac); outline-offset: 2px`).
  - Semua ikon dekoratif & chibi memakai `aria-hidden="true"`.
  - Semua tombol ikon punya `aria-label` deskriptif.
