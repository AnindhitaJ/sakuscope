# SakuScope Design System (`DESIGN.md`) — Pastel Pink & Lavender Chibi Edition

Panduan desain antarmuka SakuScope — gaya **Pastel Pink & Lavender Kawaii** yang lembut, feminin, gemes, dan ditemani maskot chibi cewek cantik **Saku-chan** berambut lavender dengan pita pink di setiap halaman.

---

## 1. Prinsip Desain

1. **Palet Pink Pastel & Ungu Pastel (Lavender)**: Latar krem-pink lembut dengan polkadot lavender halus, kartu putih empuk, dan gradien hero sakura-pink ke ungu lavender.
2. **Maskot Chibi Cewek Cantik (Saku-chan)**: Karakter chibi cewek dengan rambut lavender bergelombang, pita pink, mata anime berbinar dengan bulu mata, dan 8 ekspresi yang bereaksi sesuai kondisi keuanganmu (`happy`, `sweat`, `rich`, `think`, `chart`, `note`, `clock`, `heart`).
3. **Keterbacaan Angka Tetap Utama**: Teks memakai warna plum gelap (`#2d2238`) dengan kontras tinggi, `font-variant-numeric: tabular-nums`, dan format Rupiah.

---

## 2. Palet Warna & Token CSS

### Mode Terang (Default)
| Token | Nilai | Penggunaan |
|---|---|---|
| `--bg` | `#fdf7fb` | Kanvas latar krem-pink (dengan pola polkadot lavender tipis) & stat pill |
| `--cd` | `#ffffff` | Kartu, daftar, bottom sheet, navbar |
| `--tx` | `#2d2238` | Teks utama & nominal (plum gelap lembut) |
| `--mu` | `#837196` | Subjudul & label (ungu abu lembut) |
| `--bd` | `#f0e2f5` | Border pink-lavender tipis |
| `--ac` | `#c85a98` | Aksen sakura-rose utama |
| `--gn` | `#279b7a` | Pemasukan, aman, hemat |
| `--wn` | `#e39224` | Peringatan (80% anggaran), rutin |
| `--rd` | `#e04c73` | Melebihi anggaran, peringatan |
| `--pk` | `#ff9ec4` | Pink pastel highlight |
| `--lv` | `#b892ff` | Ungu lavender pastel highlight |

### Gradien Hero Pink–Lavender
```css
background: linear-gradient(135deg, #d66ba0 0%, #b779e0 55%, #9c88f5 100%);
box-shadow: 0 10px 26px rgba(183, 121, 224, .28);
```

### Lencana Ikon Pastel
| Kelas | Latar (Light) | Warna Ikon | Penggunaan |
|---|---|---|---|
| `.ic-gn` | `#ffe8f3` | `#c85a98` | Anggaran, cash, utama (sakura pink) |
| `.ic-wn` | `#fff0e0` | `#d47824` | Rutin, kartu kredit (peach) |
| `.ic-bl` | `#f0e8ff` | `#8456d6` | Dompet, bank, tanya (lavender) |
| `.ic-rd` | `#ffe4ec` | `#dc466f` | Alert, peringatan (stroberi) |

---

## 3. Tipografi & Komponen

- **Font**: `"Nunito", "Plus Jakarta Sans", system-ui, sans-serif`
- **Hero Card + Chibi (`.hero`, `.mh`)**: Radius `24px`, gradien pink–lavender, teks putih, chibi cewek melayang lembut (`@keyframes floaty`) di sisi kanan.
- **Soft Card (`.c`, `.lst`, `.tg`)**: Radius `20px`, border `1.5px solid var(--bd)`, bayangan lembut bernuansa lavender.
- **Tombol Primer (`.b`) & FAB**: Gradien pink–lavender (`#d66ba0` → `#a976e6`), radius `14px` / bulat penuh, efek membal saat ditekan.
