# Design Premium Skill

**Buat antarmuka terasa natural, bukan sekadar penuh animasi.**

Agent Skill open-source untuk membantu AI coding agent memindai, mengaudit, mencocokkan, mengusulkan, menerapkan, dan menguji motion design serta microinteraction pada aplikasi mobile maupun web.

[English README](README.md) · [SKILL.md](skills/design-premium/SKILL.md)

## Lima prinsip utama

| Efek | Parameter awal | Contoh komponen |
| --- | --- | --- |
| Easing | Ease-out untuk animasi masuk | Bottom sheet, toast, modal |
| Stagger | Jeda 50 ms per item yang relevan | List, grid, hasil pencarian |
| Press feedback | Scale 0.96 lalu spring ke 1.00 | Tombol, card interaktif |
| Duration | 200–300 ms pada transisi biasa | Modal, dropdown, tab |
| Origin | Berasal dari posisi pemicu | Popover, dropdown, menu FAB |

Parameter tersebut dapat disesuaikan dengan design system, platform, preferensi aksesibilitas, dan kebutuhan pengguna. Animasi tidak harus dipasang pada semua komponen.

## Alur kerja

1. Pindai source code dan seluruh UI yang dapat dijangkau sesuai ruang lingkup, tanpa mengubah file aplikasi.
2. Inventarisasi halaman, komponen, state, animasi, dan bukti.
3. Cocokkan setiap efek dengan komponen yang benar-benar ditemukan.
4. Laporkan efek yang sudah sesuai, belum optimal, belum tersedia, tidak konsisten, tidak relevan, atau belum dapat diverifikasi.
5. Tanyakan kepada pengguna satu usulan perubahan pada satu waktu atau tampilkan daftar dengan jawaban terpisah per ID.
6. Implementasikan hanya usulan yang disetujui secara eksplisit.
7. Uji hasil, tunjukkan before/after jika tersedia, dan tanyakan apakah pengguna menerima, ingin revisi, atau ingin mengembalikan perubahan.

Contoh format konfirmasi:

> **MOTION-03-001 — Press feedback**  
> Komponen: [nama komponen dan halaman yang ditemukan]  
> Kondisi: [temuan nyata]  
> Usulan: scale 1.00 → 0.96 → 1.00 dengan spring terkendali.  
> Efek ini mau diimplementasikan pada tombol tersebut dengan parameter itu?  
> Jawab: Ya / Tidak / Sesuaikan / Preview / Tunda.

## Cara menggunakan

```sh
git clone https://github.com/Layentino/Design-Premium-Skill.git
```

Salin folder `skills/design-premium` secara utuh ke direktori skill yang didukung AI agent Anda, atau arahkan agent untuk membaca `skills/design-premium/SKILL.md` beserta referensinya. Instruksi pemasangan berbeda antar-agent; lihat [README utama](README.md#quick-start).

Contoh prompt:

> Gunakan skill design-premium untuk audit seluruh UI aplikasi saya, termasuk semua tombol, toggle, list, dialog, transisi, dan komponen reusable. Cocokkan masing-masing dengan efek yang relevan. Jangan mengubah source code sebelum saya menyetujui usulan berdasarkan ID. Tanyakan setiap usulan dalam Bahasa Indonesia dan verifikasi lagi setelah implementasi.

Skill ini tidak perlu API key atau library animasi tertentu. Framework yang dibahas meliputi Flutter, React Native, SwiftUI, UIKit, Jetpack Compose, Android Views, dan web/PWA. Agent harus menyesuaikan instruksi dengan teknologi yang benar-benar digunakan.

Lihat [contoh hasil audit](examples/audit-example.md) dan [lisensi MIT](LICENSE).
