<p align="center">
  <img src="assets/icon.png" width="96" alt="Restaura logo" />
</p>

<h1 align="center">Restaura — Restaurant Landing Page</h1>

<p align="center"><b>An animated, responsive one-page website for a restaurant: video hero, dish showcase, story, mission, cuisines, customer review and contact details.</b></p>

<p align="center">
  <img alt="Platform: Web" src="https://img.shields.io/badge/platform-Web%20(desktop%20%2B%20mobile)-FDA4AF" />
  <img alt="React 18" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" />
  <img alt="Vite 8" src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" />
  <img alt="Tailwind CSS 3" src="https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white" />
  <img alt="Framer Motion 11" src="https://img.shields.io/badge/Framer%20Motion-11-0055FF?logo=framer&logoColor=white" />
  <img alt="Vercel" src="https://img.shields.io/badge/Hosted%20on-Vercel-000000?logo=vercel&logoColor=white" />
</p>

> 🇮🇩 **Ringkasan:** Restaura adalah landing page satu halaman untuk sebuah restoran di Banjarnegara: hero dengan video latar, galeri hidangan, cerita, misi, keahlian masakan, ulasan pelanggan, dan kontak (WhatsApp dan Grab). Dibuat dengan React, Vite, Tailwind CSS dan Framer Motion. Repositori ini adalah *showcase* publik; kode sumber bersifat privat.

<p align="center">
  <img src="assets/promo.gif" width="720" alt="Restaura landing page walkthrough" />
</p>

## Preview

| | | |
|:---:|:---:|:---:|
| <img src="assets/preview-1.png" width="280" alt="Hero with video background" /><br/>Hero with video background | <img src="assets/preview-2.png" width="280" alt="Our Dishes" /><br/>Our Dishes | <img src="assets/preview-3.png" width="280" alt="About Us" /><br/>About Us |
| <img src="assets/preview-4.png" width="280" alt="Our Mission" /><br/>Our Mission (scroll-animated video) | <img src="assets/preview-5.png" width="280" alt="Our Expertise" /><br/>Our Expertise | <img src="assets/preview-6.png" width="280" alt="Customer review" /><br/>Customer review |

## About

Restaura is a marketing website that gives a restaurant a strong first impression online. Visitors
land on a full-screen cooking video, scroll through the signature dishes and the story behind the
kitchen, and end at the contact section with the address and ordering channels (WhatsApp and Grab).

It is a fast static front end with no backend: there is no online ordering or booking, so it can be
hosted anywhere cheaply and loads quickly on phones.

## Features

- **Video hero**: full-screen looping background video with a poster image and the Restaura logo.
- **Navigation**: fixed, blurred navbar with smooth scrolling to every section and a mobile menu.
- **Our Dishes**: a grid of 10 dish cards with responsive images and a hover zoom.
- **About Us**: the restaurant's story with scroll-triggered text animation.
- **Our Mission**: a tall video that scales and fades on scroll, with parallax text.
- **Our Expertise**: a numbered list of cuisines (Italian, Japanese, Indian).
- **Review**: a featured customer testimonial plus a strip of customer photos.
- **Contact**: address, WhatsApp and Grab details, with social links in the footer.
- **SEO and sharing**: Open Graph and Twitter card tags, sitemap and robots file.
- **Security and speed**: strict security headers (CSP, HSTS and more), long-term asset caching,
  modern WebP images and off-screen animations that load only when needed.

## Tech stack

| Area | Technology |
| --- | --- |
| Front end | React 18, Vite 8 |
| Styling | Tailwind CSS 3, self-hosted Poppins font |
| Motion | Framer Motion 11 (lazy-loaded features) |
| Icons | React Icons |
| Quality | ESLint 9, Vitest tests |
| Hosting | Vercel static build with security and cache headers |

## Architecture

```
Static single-page site (React + Vite)
 ├─ Sections: Hero · Dishes · About · Mission · Expertise · Review · Contact · Footer
 ├─ Content kept as plain data, separate from the layout, so text and dishes are easy to edit
 ├─ Optimised media: WebP images in two sizes, compressed MP4 videos
 └─ Animations: Framer Motion, triggered on scroll
        │  npm run build
        ▼
Vercel (static hosting, HTTP security headers, long-term caching)
```

## Screenshots

**Desktop (1440 × 900)**

| | |
|:---:|:---:|
| <img src="assets/screenshots/07-contact-desktop.png" width="420" alt="Contact section" /> | <img src="assets/screenshots/08-footer-desktop.png" width="420" alt="Footer" /> |

**Mobile (390 × 844)**

| | | | |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/09-hero-mobile.png" width="180" alt="Hero on mobile" /> | <img src="assets/screenshots/10-menu-mobile.png" width="180" alt="Mobile menu" /> | <img src="assets/screenshots/11-dishes-mobile.png" width="180" alt="Dishes on mobile" /> | <img src="assets/screenshots/12-about-mobile.png" width="180" alt="About on mobile" /> |
| <img src="assets/screenshots/13-expertise-mobile.png" width="180" alt="Expertise on mobile" /> | <img src="assets/screenshots/14-review-mobile.png" width="180" alt="Review on mobile" /> | <img src="assets/screenshots/15-contact-mobile.png" width="180" alt="Contact on mobile" /> | |

All images come from the production build. Full-resolution files and the promo video are also in the
[Google Drive showcase folder](https://drive.google.com/drive/folders/1UZvxHmGsJcEj3dt7VcztcFBtOOmNgyMM).

## Demo

- **Live site:** [restauran-web.vercel.app](https://restauran-web.vercel.app/)
- **Promo video (MP4):** [Google Drive](https://drive.google.com/file/d/1sxyq6vn224a68u-KVYCnRyNssCe-euVL/view)

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in a **private repository**. It is available on request for hiring and
technical review; please get in touch through GitHub.

<p align="center">
  <img src="assets/source/private-repo.png" width="800" alt="The private Restauran source repository on GitHub" />
</p>

## Contact

GitHub: [@qalvinahmad](https://github.com/qalvinahmad)

## License

The text and images in this showcase repository are © 2026 Alvin Ahmad, shared for portfolio
viewing. The application source code is private and is not licensed through this repository.
