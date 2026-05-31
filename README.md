# Nordblad 🌿

A cozy online bookshop built by two friends in Sweden.

**Live site:** *(coming soon at nordblad.dev)*

---

## What's here

Nordblad is a complete book-shopping website — a single HTML file with no build step, no server, no dependencies. Open `index.html` in any browser and the whole shop just works.

### Features

- 📚 **300+ real books** across three age groups (Teens, Adults, Seniors) and many genres
- 🔍 **Live search** by title or author
- 🌐 **Bilingual** — toggle the whole site between Swedish and English instantly
- 🛒 **Shopping cart** with quantity management, persists across page reloads
- 📖 **Order in either language** — every book can be added to cart as the Swedish or English edition
- 💳 **Checkout** with Swedish payment options (Klarna, Swish, card)
- 👤 **Customer accounts** with order history and saved address
- ⭐ **Top 10 most-read books of all time** as a dedicated section, with gold ribbons on matching catalog books
- 🖼️ **Real book covers** fetched live from Open Library, Google Books, and Apple Books (with a Penguin-Classics-style fallback when no cover is found)
- 🍪 **GDPR-compliant** privacy policy and cookie consent banner
- 📱 **Fully responsive** — works on phones, tablets, and desktops

### Marketing assets

- `nordblad-ad.html` — 30-second vertical (9:16) ad for TikTok / Instagram Reels
- `nordblad-ad-fullscreen.html` — 30-second full-screen ad with a 36-book wall
- `nordblad-ad-demo.html` — 60-second feature-demo ad showing search, age tabs, cart, payments, etc.
- `nordblad-ad-guide.md` — recording instructions and ready-to-paste social captions

## Running it

Just open `index.html` in any browser. There's no `npm install`, no build step, no server required. Everything is a single HTML file.

## Deploying

This site is designed for static hosting. We deploy to **Cloudflare Pages** connected to this GitHub repo — every commit auto-deploys in about 30 seconds. See `deploy-guide.md` for step-by-step instructions.

Other hosts that work just as well: Netlify Drop, Vercel, GitHub Pages.

## Tech notes

- **No framework.** Pure HTML, CSS, and vanilla JavaScript. About 4,500 lines.
- **No backend.** All data (cart, account, orders, settings) lives in the browser's `localStorage`. This means accounts only work on the device they were created on — fine for a demo, but a real business launch would need a backend like Firebase or Supabase.
- **No real payments.** The Klarna/Swish/Card options are visual mockups. Real payments need a server-side integration (Stripe is the recommended next step).
- **Privacy-friendly.** No analytics, no tracking pixels, no third-party scripts. The only outgoing requests are to Open Library / Google Books / Apple for book cover images.

## About

Built by two friends learning to code together. Nordblad means "north page" in Swedish — like the first page of a book at the top of the world.

If you find a bug or have a suggestion, open an issue on this repo.

---

*Nordblad är byggt av två vänner i Sverige som lär sig programmera tillsammans. Tack för att du tittar!*
