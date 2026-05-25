# Personal Profile — Rizky Pratama

Website profil pribadi yang dibangun dengan Next.js 14, TypeScript, dan Tailwind CSS.

## ✨ Fitur

- **Hero Section** — Intro dengan animasi dan statistik
- **Tentang Saya** — Timeline perjalanan dan nilai-nilai personal
- **Keahlian** — Skill bars animasi per kategori + marquee tech stack
- **Proyek** — Portfolio karya dengan hover interaction
- **Kontak** — Form kontak + link media sosial
- **Responsif** — Mobile-friendly di semua ukuran layar
- **Dark theme** — Estetika gelap dengan aksen terracotta dan sage

## 🚀 Cara Menjalankan

### Prerequisites
- Node.js 18+
- npm / yarn / pnpm

### Install & Run

```bash
# Install dependencies
npm install

# Jalankan development server
npm run dev

# Buka browser di
# http://localhost:3000
```

### Build untuk Production

```bash
npm run build
npm run start
```

## 🎨 Kustomisasi

### Ganti Data Personal

Edit komponen berikut sesuai data Anda:

| File | Isi yang perlu diubah |
|------|----------------------|
| `components/Hero.tsx` | Nama, deskripsi, statistik |
| `components/About.tsx` | Bio, timeline karir |
| `components/Skills.tsx` | Daftar skill & level |
| `components/Projects.tsx` | Daftar proyek |
| `components/Contact.tsx` | Email & media sosial |
| `app/layout.tsx` | Metadata SEO |

### Ganti Warna Tema

Edit `tailwind.config.js`:

```js
colors: {
  cream: '#F5F0E8',      // Warna teks utama
  charcoal: '#1A1A1A',   // Background utama
  sage: '#8A9E85',       // Aksen hijau
  terracotta: '#C4714A', // Aksen oranye (highlight)
  sand: '#D4C5A9',       // Teks sekunder
  deep: '#0D1117',       // Background section gelap
}
```

### Tambah Foto Profil

Di `components/Hero.tsx`, ganti blok SVG avatar dengan:

```tsx
import Image from 'next/image'

<Image
  src="/profile.jpg"
  alt="Foto Profil"
  width={320}
  height={384}
  className="object-cover"
/>
```

Letakkan file foto di `/public/profile.jpg`.

## 🛠 Tech Stack

- **Framework** — Next.js 14 (App Router)
- **Language** — TypeScript
- **Styling** — Tailwind CSS
- **Font** — Playfair Display + DM Sans + JetBrains Mono
- **Animasi** — CSS custom animations + Intersection Observer API
- **Deploy** — Vercel (recommended)

## 📦 Deploy ke Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

Atau connect repository GitHub ke [vercel.com](https://vercel.com) untuk auto-deploy.

---

Dibuat dengan ♥ di Surabaya, Indonesia.
