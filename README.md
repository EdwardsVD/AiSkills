# AiSkills

Repositori ini menyimpan paket skill **IncludeMath** untuk membantu membuat video tutorial penyelesaian soal matematika.

## Paket

- [`release/skill.Zip`](release/skill.Zip) — arsip ZIP yang berisi `SKILL.md`.

Skill tersebut menjelaskan alur pembuatan video vertikal dengan Manim, spesifikasi hasil MP4, gaya visual, kode dasar, pemeriksaan hasil, dan storyboard contoh soal.

## Persyaratan skill

Untuk menggunakan alur pembuatan videonya, skill mencantumkan Python 3, Manim Community, LaTeX dengan `dvisvgm`, FFmpeg, Pillow, dan NumPy.

## Melihat isi arsip

```bash
unzip -l release/skill.Zip
unzip -p release/skill.Zip SKILL.md
```

## Lisensi

Repositori ini menggunakan lisensi MIT. Lihat [`LICENSE`](LICENSE).

## Struktur repositori

```text
AiSkills/
├── LICENSE
├── README.md
└── release/
    └── skill.Zip
```
