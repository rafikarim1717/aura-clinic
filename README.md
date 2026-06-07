# Aura Clinic — Website Dummy

Website dummy klinik kecantikan **Aura Clinic** — dibuat oleh **Websync** sebagai proyek portofolio / presentasi klien. Dibangun sebagai static multi-page HTML menggunakan React (inline bundle), tidak memerlukan server atau build process.

---

## Overview

| | |
|---|---|
| **Nama Klien** | Aura Clinic |
| **Jenis Proyek** | Dummy / Portofolio Website |
| **Bahasa Konten** | Bahasa Indonesia |
| **Tipe** | Static Multi-Page HTML |
| **Pembuat** | Websync |

---

## Information Architecture (IA)

```
Aura Clinic
├── Beranda             index.html
│   ├── Hero
│   ├── Treatments (teaser)
│   ├── Features / Keunggulan
│   ├── Testimonials
│   └── CTA + Footer
│
├── Tentang Kami        about.html
│   ├── Hero About
│   ├── Story (Cerita Klinik)
│   ├── Visi & Misi
│   ├── Doctors (Tim Dokter)
│   ├── Gallery
│   └── CTA + Footer
│
├── Treatment           treatments.html
│   ├── Hero
│   ├── Treatment Grid
│   │   ├── Facial Brightening  → facial-brightening.html
│   │   ├── Laser Treatment     → laser-treatment.html
│   │   ├── Hydrafacial         → hydrafacial.html
│   │   ├── Botox & Filler      → botox-filter.html
│   │   ├── Chemical Peeling    → chemical-peeling.html
│   │   └── Acne Treatment      → acne-treatment.html
│   └── Footer
│
├── FAQ                 faq.html
│   ├── Hero
│   ├── FAQ Section (accordion)
│   ├── CTA
│   └── Footer
│
└── Kontak              contact.html
    ├── Hero
    ├── Form & Info
    ├── Maps
    ├── WhatsApp CTA
    ├── Social Links
    └── Footer
```

### Halaman Detail Treatment

Setiap halaman detail treatment memiliki struktur yang seragam:

| Komponen | Deskripsi |
|---|---|
| `Hero` | Judul treatment + deskripsi singkat |
| `StatBar` | Statistik / angka kunci |
| `Manfaat` | Manfaat utama treatment |
| `Proses` | Tahapan prosedur |
| `DescCocok` | Deskripsi & siapa yang cocok |
| `FaqMini` | FAQ singkat spesifik treatment |
| `CTA` | Call-to-action booking |
| `Footer` | Footer standar |

---

## Struktur File

```
Aura Clinic/
│
├── index.html                  Beranda
├── about.html                  Tentang Kami
├── treatments.html             Daftar Treatment
├── faq.html                    FAQ
├── contact.html                Kontak
│
├── facial-brightening.html     Detail: Facial Brightening
├── laser-treatment.html        Detail: Laser Treatment
├── hydrafacial.html            Detail: Hydrafacial
├── botox-filter.html           Detail: Botox & Filler
├── chemical-peeling.html       Detail: Chemical Peeling
└── acne-treatment.html         Detail: Acne Treatment
```

> Setiap file HTML adalah self-contained (React + semua aset sudah di-bundle inline). Tidak ada dependensi eksternal yang perlu di-install.

---

## Navigasi Antar Halaman

Navbar di semua halaman memiliki 5 item yang konsisten:

| Label | File Tujuan |
|---|---|
| Beranda | `index.html` |
| Tentang Kami | `about.html` |
| Treatment | `treatments.html` |
| FAQ | `faq.html` |
| Kontak | `contact.html` |

Di halaman beranda (`index.html`), link "Beranda" mengarah ke `#top` (anchor dalam halaman yang sama).

---

## Design System

### Warna (CSS Variables)

| Variable | Nilai | Penggunaan |
|---|---|---|
| `--navy` | `#1B3A5C` | Navbar, header, elemen utama |
| `--sage` | `#A8C5B5` | Aksen, highlight, dekorasi |
| `--bg` | `#F7F5F2` | Background halaman |
| `--text` | `#1A1A2E` | Teks utama |
| `--muted` | `#7A8499` | Teks sekunder / caption |
| `--footer` | `#111E35` | Background footer |
| `--border` | `#E8EDF2` | Border, garis pemisah |
| `--wa` | `#25D366` | Tombol WhatsApp |

### Tipografi

| Variable | Nilai | Penggunaan |
|---|---|---|
| `--serif` | `'Cormorant Garamond'`, Georgia, serif | Heading, judul, display text |
| `--sans` | `'DM Sans'`, system-ui, sans-serif | Body text, navigasi, UI |

### Logo

Logo terdiri dari huruf **"A"** bergaya serif di dalam lingkaran dengan warna sage (`#A8C5B5`) di atas background navy (`#1B3A5C`), diikuti wordmark *"Aura Clinic"* dengan font serif italic.

---

## Cara Membuka

Buka langsung di browser — tidak perlu server lokal:

```
index.html  →  buka di browser
```

Atau gunakan Live Server (VS Code extension) untuk pengalaman yang lebih nyaman saat pengembangan.
