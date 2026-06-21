# Pastry Corner — Business Website

A full-stack, production-ready website for **Pastry Corner**, a bakery inside Transcorp Hilton, Wuse, Abuja. Built with Next.js 16 (App Router), TypeScript, Tailwind CSS, and Framer Motion.

Business data (name, address, hours, reviews, rating) was sourced from this business's Google Maps listing. Photos are placeholder graphics — swap them for real photos in `public/images/` before launch.

## Features
- Home, About, Menu/Services, Gallery, Blog (Journal), Contact pages
- Google Maps embed + WhatsApp floating chat button
- Contact form that saves messages to the database file
- SEO: metadata, Open Graph tags, sitemap.xml, robots.txt
- Smooth scroll-reveal animations (Framer Motion), respects reduced-motion
- Fully responsive, mobile-first
- Admin dashboard at `/admin` to edit business info, services, testimonials, and view contact messages — no code required

## Getting Started

```bash
npm install
npm run dev
```

Visit http://localhost:3000

## Admin Dashboard

Go to **/admin**

- Username: `admin`
- Password: `pastrycorner123`

**Change this before going live** — edit `lib/auth.ts`, generate a new bcrypt hash:
```bash
node -e "console.log(require('bcryptjs').hashSync('your-new-password', 10))"
```
and set it as `ADMIN_PASSWORD_HASH`, or pass it via environment variables (`.env.local`):
```
JWT_SECRET=replace-with-a-long-random-string
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH=your-generated-hash
```

## Data Storage

Content lives in `data/content.json` (business info, services, gallery, testimonials, blog posts, and contact messages). This keeps the project dependency-free and easy to inspect/edit directly, and is fully swappable for a real database (Postgres, MySQL, etc.) later — the data access layer is isolated in `lib/data.ts`.

## Before You Launch
1. Replace placeholder images in `public/images/` with real photos.
2. Update `business.phone`, `business.whatsapp`, and `business.email` in `data/content.json` (or via the admin dashboard).
3. Change the admin password (see above).
4. Update the domain in `app/sitemap.ts` and `app/robots.ts`.
5. Set a strong `JWT_SECRET` in production.

## Deploying
Works out of the box on **Vercel**, **Render**, or **Railway**:
```bash
npm run build
npm run start
```
Note: since content is stored in a JSON file on disk, use a host with persistent storage (Render/Railway disk, or a VPS) if you want admin edits to survive deploys. On Vercel's serverless filesystem, edits won't persist between deployments — migrate `lib/data.ts` to a hosted database (e.g. Postgres via Supabase/Neon) for that case.

## Tech Stack
- Next.js 16 (App Router, Turbopack)
- TypeScript
- Tailwind CSS v4
- Framer Motion (animations)
- lucide-react (icons)
- JWT + bcrypt (admin auth)
