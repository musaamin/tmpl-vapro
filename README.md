# VAPro - Professional Virtual Assistant Services

Template website portfolio untuk Virtual Assistant profesional yang dibangun dengan HTML, Tailwind CSS v4, dan Alpine.js.

## Fitur

- **Responsive Design** - Tampilan optimal di desktop, tablet, dan mobile
- **Hero Section** dengan background image dan overlay gradient
- **About Section** - Tentang saya dengan skills showcase
- **Services Section** - 3 layanan utama (Admin Support, Social Media, Data Entry)
- **Portfolio Section** - Showcase proyek dengan hover effects
- **Testimonials Section** - Review dari klien dengan rating
- **Contact Section** - Form kontak terintegrasi WhatsApp
- **Go to Top Button** - Tombol kembali ke atas dengan scroll smooth
- **Mobile Navigation** - Menu hamburger dengan Alpine.js
- **SEO Optimized** - Meta tags, Open Graph, Twitter Card

## Teknologi

- **HTML5** - Semantic markup
- **Tailwind CSS v4** - Utility-first CSS framework
- **Alpine.js** - Lightweight JavaScript framework
- **Inter Font** - Custom font dengan variasi weight

## Struktur Folder

```
.
├── index.html             # Halaman utama
├── src/
│   └── input.css          # File CSS source (Tailwind)
├── assets/
│   ├── css/
│   │   └── style.css      # Compiled CSS
│   ├── js/
│   │   ├── app.js         # Custom JavaScript
│   │   └── alpine.min.js  # Alpine.js library
│   ├── images/            # Gambar website
│   └── fonts/             # Font Inter
└── tailwindcss-linux-x64  # Tailwind CLI binary
```

## Sections

1. **Navigation** - Fixed navbar dengan mobile menu
2. **Hero** - Full-screen hero dengan CTA buttons
3. **About** - Deskripsi dan skills
4. **Services** - 3 layanan dengan icon dan checklist
5. **Portfolio** - Grid gallery dengan hover overlay
6. **Testimonials** - Card review dengan foto klien
7. **Contact** - Info kontak dan form WhatsApp
8. **Footer** - Links dan social media

## Customization

### Ganti Konten

Edit file `index.html` untuk mengganti:
- Nama brand dan logo
- Informasi kontak (email, phone, location)
- WhatsApp number
- Social media links
- Images di folder `assets/images/`

### Ganti Warna

Edit warna di `src/input.css` pada section `@theme`, lalu rebuild CSS.

### Ganti Font

Font sudah di-setup dengan Inter. Untuk mengganti:
1. Tambahkan font files ke `assets/fonts/`
2. Update `@font-face` declarations di `src/input.css`
3. Update `--font-inter` variable

