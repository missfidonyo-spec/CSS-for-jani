# Moonlight Profile · Miss Fidonyo

A night-sky **profile / about-me block** in the same family as the bio templates: starfield background, a cover banner with an animated crescent moon, shooting stars, drifting clouds and a light sweep, a glowing **moon plaque** with your short "about me", a status box, link pills, a gallery line, and a **Characters** showcase with linked character cards.

`moon-profile.html` is a **self-contained HTML fragment** (markup + `<style>` together) made for the **JanitorAI profile page**: it plugs into the profile's own grid containers (`.profile-page-flex`, `.pp-uc-*`, `.css-8g8ihq`) and lays itself out as cover → moon plaque → characters on desktop, tablet and mobile, with `prefers-reduced-motion` support. Copies of the same file are also easy to adapt for any page that accepts HTML & CSS.

Open `preview.html` in a browser to see it the way it looks on a page (standalone fragment stacks the blocks in one column, like the mobile layout).

## What's inside

| Block | Class | What it does |
|---|---|---|
| Star layer | `.stars` | Fixed, softly twinkling starfield pattern behind everything |
| Cover banner | `.cover` | Unsplash night-sky photo with gradient overlay, drifting clouds, animated halo + crescent moon, orbit ring, twinkling stars, two shooting stars and a sheen sweep |
| Moon plaque | `.moon-plaque` | Round glowing moon disc with orbit ring, light halo and floating animation — holds `☾ ABOUT ME`, pronouns, a short line, and a note |
| Status box | `.status-box` | Small monospace terminal-style pill, e.g. `☾ ASTRAL LINK // ONLINE` |
| Link pills | `.mp-links` | Telegram and Discord buttons |
| Gallery line | `.mp-gal` | Links to your art galleries (Tensor.Art, Civitai) |
| Characters | `.creators-box` | Grid of character cards — each card has an astro-chart / constellation decoration, an avatar and a name, linking to the bot page |

## What to replace before publishing

| Find | Replace with |
|---|---|
| `she / her` | Your pronouns |
| `AI author — free bio & styling templates for everyone.` | Your short "about me" line |
| `✦ bots &amp; characters in progress` | Your note / status |
| `ASTRAL LINK` / `your short note or status` | Status title and short line |
| `https://t.me/mfaiauthor` | Your Telegram link |
| `https://discord.com/users/424187311303950337` | Your Discord link |
| `Tensor.Art`, `Civitai` links | Your gallery links |
| Demo character cards (`Malakhir | Mal`, `Cyberpunk style bio` — names, avatar URLs, JanitorAI links) | Your characters' names, avatars and bot pages. The block already contains two `<a class="creator">…</a>` cards: duplicate or remove them to taste |

## Main colors

| Role | Color |
|---|---|
| Page background | radial `#131c49` → `#080c20` → `#04050e` |
| Moon / star cream | `#f7f0da`, `#f6f0dc` |
| Moon disc shadows | `#e3dcc2` → `#bfb9a5` → `#9a968c` |
| Moon plaque text | `#2a2f58`, `#343a63`, kicker `#545a8e` |
| Link / glow blue | `rgba(196,212,255,…)`, `rgba(120,150,255,.18)` |

Quick recolor: change the `.moon-plaque` disc gradient and the `#f7f0da` cream accent to shift the whole palette; glow and ring shades follow `rgba(196,212,255,…)`.

## Layout & motion

- **Breakpoints:** `<768px` single column, `768–1023px` two columns (cover on top, moon plaque + links side by side), `≥1024px` three-column profile grid (`cover cover cover` / `left center right`).
- **Motion:** twinkling stars, drifting clouds, halo pulse, orbit rotation, two shooting stars and a cover sheen — all pure CSS `@keyframes` (`mnStars`, `mnCloud`, `mnHalo`, `mnOrbit`, `mnShoot`, `mnSheen`, …), disabled automatically under `prefers-reduced-motion: reduce`.
- The stars and vignette layers use `position: fixed`, so the fragment looks best on a profile page where it can fill the viewport; in the standalone `preview.html` it is framed in a dark column.
