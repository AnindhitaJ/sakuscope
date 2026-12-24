# SakuScope Design System (`DESIGN.md`)

Panduan desain antarmuka SakuScope — gaya **Emerald Soft-Card** yang bersih, tenang, lapang, dan mudah dipindai, terinspirasi dari tampilan halaman **Lainnya**.

---

## 1. Prinsip Desain

1. **Satu jangkar visual per halaman**: Setiap halaman utama diawali **Emerald Hero Card** berisi angka utama dan konteks singkatnya.
2. **Permukaan lembut, batas halus**: Kartu putih (`#fff`) di atas kanvas abu-abu sangat muda (`#f3f5f7`), border tipis `1px`, sudut membulat `16px–18px`, dan bayangan lembut.
3. **Keterangan hidup, bukan teks statis**: Subjudul di tiap baris menu dan kartu selalu menampilkan data nyata (mis. *"Lebih Rp15.500 bulan ini"*, *"3 dompet · 18 kategori"*).
4. **Ikon dalam lencana pastel**: Setiap menu atau entitas penting memakai ikon garis (stroke `1.8px`) di dalam kotak membulat (`border-radius: 13px`) dengan warna pastel semantik.
5. **Angka sejajar & mudah dibaca**: Semua nominal memakai `font-variant-numeric: tabular-nums` dan format Rupiah (`Rp7.907.300`).

---

## 2. Palet Warna & Token CSS

### Mode Terang (Default)
| Token | Nilai | Penggunaan |
|---|---|---|
| `--bg` | `#f3f5f7` | Kanvas latar belakang & inner stat pills |
| `--cd` | `#ffffff` | Permukaan kartu, daftar, bottom sheet, navbar |
| `--tx` | `#162033` | Teks utama, judul, angka utama |
| `--mu` | `#6a7587` | Subjudul, label kecil, ikon tidak aktif |
| `--bd` | `#e5e9ee` | Garis pemisah kartu, input, divider |
| `--ac` | `#0e5a4a` | Aksen brand utama (emerald), tombol primer |
| `--gn` | `#12805c` | Pemasukan, status aman, penghematan |
| `--wn` | `#d98a0b` | Peringatan (80% anggaran), rutinitas |
| `--rd` | `#c8372d` | Melebihi anggaran, peringatan bahaya |

### Gradien Hero
```css
background: linear-gradient(135deg, #0e5a4a, #12805c);
box-shadow: 0 8px 22px rgba(14, 90, 74, .18);
```

### Lencana Ikon Pastel (Icon Badges)
| Kelas | Latar (Light) | Warna Ikon | Penggunaan |
|---|---|---|---|
| `.ic-gn` | `#e6f4ef` | `#0e5a4a` | Anggaran, pemasukan, cash, aman |
| `.ic-wn` | `#fdf2dd` | `#b4710a` | Rutin, kartu kredit, perhatian |
| `.ic-bl` | `#e8effc` | `#2f5fc4` | Dompet, bank, data, pertanyaan |
| `.ic-rd` | `#fdecec` | `#c8372d` | Pengeluaran berlebih, peringatan |

*Di mode gelap, latar lencana otomatis beralih ke versi transparan (`rgba(..., .16)`) agar kontras tetap nyaman.*

---

## 3. Tipografi

- **Font**: `"Plus Jakarta Sans", system-ui, -apple-system, "Segoe UI", sans-serif`
- **Angka**: `font-variant-numeric: tabular-nums`
- **Skala**:
  - **Hero Big Number**: `28px–32px`, `font-weight: 800`, `letter-spacing: -0.025em`, putih
  - **Card Primary Figure (`.big2`)**: `24px`, `font-weight: 800`, `letter-spacing: -0.02em`
  - **Section Title (`h2`)**: `18px`, `font-weight: 700`, `letter-spacing: -0.015em`, `margin: 24px 0 10px`
  - **Body / Row Title**: `15px`, `font-weight: 600–700`, `line-height: 1.5`
  - **Subtitle / Meta (`small`)**: `13px`, warna `var(--mu)`

---

## 4. Komponen Inti

### A. Emerald Hero Card (`.hero`, `.mh`)
- Radius `18px`, padding `20px`, gradien emerald, teks putih, subteks `rgba(255,255,255,.82)`.
- Dipakai di bagian atas: **Beranda**, **Transaksi**, **Analitik**, **Tanya**, **Lainnya**, **Anggaran**, **Rutin**, **Dompet & Data**.

### B. Soft Elevated Card (`.c`, `.lst`, `.tg`)
- Latar `var(--cd)`, border `1px solid var(--bd)`, radius `16px`, bayangan halus `0 2px 10px rgba(22, 32, 51, .03)`.

### C. Icon-Badge List Row (`.li`, `.tr`)
- Layout flex horizontal (`align-items: center; gap: 14px; padding: 15px 16px`).
- Kiri: `.ic` (`44×44px`, radius `13px`) atau `.ic-sm` (`36×36px`, radius `11px`).
- Tengah: `.lt` (`flex: 1; min-width: 0`) berisi judul tebal + subjudul kontekstual.
- Kanan: nominal rata kanan (`.am`) atau chevron `.cv` (`20px`, warna `var(--mu)`).

### D. Soft Metric Pills (`.gs`)
- Grid 2 kolom di dalam kartu, latar `var(--bg)`, radius `12px`, padding `10px 12px`.
- Dipakai untuk menampilkan batas aman harian, daya tahan sisa gaji, atau ringkasan metrik.

### E. Kontrol & Input
- Input, select, dan tombol primer (`button.b`): `border-radius: 12px`, `min-height: 44px`.
- Chip filter (`.chip`): `border-radius: 999px`; kondisi aktif (`.chip.on`) memakai latar `var(--ac)` dan teks `#fff`.
- Bottom sheet (`.sh`): radius atas `22px`, animasi naik halus `0.2s ease-out`.
