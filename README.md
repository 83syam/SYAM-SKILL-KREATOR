# Koleksi ChatGPT Skills

Repositori ini berisi kumpulan *custom skills* (`SKILL.md`) siap pakai untuk mengotomatisasi berbagai alur kerja di ChatGPT.

## Daftar Skill Tersedia

| Nama Skill | Folder | Fungsi Utama | Contoh Perintah Pemanggilan |
| :--- | :--- | :--- | :--- |
| **`konten-medsos`** | `/konten-medsos` | Membuat paket konten media sosial multi-platform (TikTok/Reels, IG Carousel, & Threads/X) lengkap dengan *hook* dan *caption*. | `@konten-medsos Buatkan konten edukasi tentang tips mengatur gaji bulanan untuk karyawan baru.` |
| **`rekap-keuangan`** | `/rekap-keuangan` | Mengekstrak dan mengategorikan transaksi keuangan dari catatan atau struk menjadi tabel siap salin ke Excel/Sheets. | `@rekap-keuangan Rapikan daftar pengeluaran minggu ini berikut: [tempel catatan/struk]` |

---

## Struktur Repositori

Setiap *skill* disimpan dalam foldernya masing-masing sesuai standar format ChatGPT:

```text
.
├── konten-medsos/
│   └── SKILL.md
├── rekap-keuangan/
│   └── SKILL.md
└── README.md
```

---

## Cara Menggunakan di ChatGPT

1. Salin URL repositori GitHub ini.
2. Buka **ChatGPT**, lalu masuk ke menu **Plugin** > tab **Keterampilan (Skills)**.
3. Klik tombol **Tambah (Add)** dan impor menggunakan tautan repositori GitHub ini.
4. Pilih *skill* yang ingin diaktifkan.
5. Panggil *skill* di dalam obrolan menggunakan simbol **`@`** diikuti nama *skill* (contoh: `@konten-medsos`).

## Lisensi

Bebas digunakan dan dimodifikasi untuk kebutuhan pribadi maupun tim.
