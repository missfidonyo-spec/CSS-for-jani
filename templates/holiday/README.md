# 3 Holiday Bio Templates for JanitorAI

Christmas / New Year variants in the same inline-HTML/CSS style as the feminine templates (Georgia, gradient headings, cards, link buttons), but **with no story, lore, NPCs, or characters** — just styling and "Text text…" placeholders for you to fill in for your own character.

Each file is a **ready-to-paste HTML fragment** for the character bio (Description / Bio) field on JanitorAI: open the file, copy everything, and paste it into the field.

| File | Theme | Mood | Background / accents |
|---|---|---|---|
| `01-winter-wonderland.html` | Winter Wonderland | Light, frosty, quiet snowfall | Icy white-to-blue gradient, snowflakes, blue accents `#2f6b9a` / `#8cc0e8` |
| `02-cozy-christmas.html` | Cozy Christmas | Warm, candlelit, "gingerbread & pine" | Cream-to-soft-green gradient, pine needles, red and gold accents `#b33a3a` / `#1f5c43` / `#c79a3d` |
| `03-midnight-gold.html` | Midnight Gold | Dark, elegant, New Year's Eve | Midnight-navy night sky with stars, fireworks banner, champagne-gold accents `#f7e3b4` / `#f0c97a` |

## What's inside each template

1. Ornament garland and a **large photo banner**.
2. Small overline, **name** in a gradient, and a short hook in quotes.
3. **"Before You Start"** — a dashed warning box with a bullet-style list.
4. **About Her** — three mini columns (age / height / zodiac), "Name / Role / Location" rows, and a paragraph.
5. **Appearance** — a paragraph + "Hair / Eyes / Style / Special Details" rows.
6. **Personality** — 5 tag pills and a paragraph.
7. **Relationship with You** — two paragraphs separated by an ornament.
8. **Intros** — three numbered cards, `01.` `02.` `03.` (title + description).
9. **Quote** — a card with quotation marks and a signature name.
10. **Where to Find Me** — a Discord community card with a button and a Telegram card with a button.
11. **Author's Note** — a card with an image, a subheading, and two paragraphs.
12. Final garland and a closing holiday line.

The closing line is different in each variant: `Wishing you a bright and cozy winter ♡` (01), `Merry Christmas and a happy New Year ♡` (02), `Cheers to new beginnings ♡` (03).

## What to replace before publishing

Search and replace across the whole file (Ctrl+H in any editor):

| Find | Replace with |
|---|---|
| `#URL` | Link URL in the button `href`s (2 times: Discord and Telegram) |
| `SERVER NAME` | Name of the Discord community |
| `Telegram.` | Name of your social platform (if it is not Telegram) |
| `LINK` (small caption on the Discord button) | A short caption, e.g. `discord.gg/…` or `our server` |
| `@HANDLE` | Your social handle (caption on the second button) |
| `Title` | Titles of the three intro cards (3 times) |
| `TEXT TEXT TEXT`, `Text`, `Text text…` | Your own text and headings |

Field labels such as `AGE`, `HEIGHT`, `ZODIAC`, `Name`, `Role`, `Location`, `Hair`, `Eyes`, `Style`, `Special Details` are field names. Change them only if you want a different structure.

> Note: the character's name spots (the large gradient heading and the quote signature) are left blank on purpose — just type your character's name inside those two empty tags. The `Name` label inside the About section is a separate field label.

## Images

The templates already use working direct Unsplash URLs (banners, backgrounds, and note images). To swap in your own, change the URL in **both places at once**: inside `background-image:…url('…')` and in the nearby `<img src="…">` (the invisible `<img>` sets the block height, so both URLs must match).

| File | Where | Image | URL (Unsplash) |
|---|---|---|---|
| `01-winter-wonderland.html` | Banner | Snow-covered forest and a small wooden cabin | `https://images.unsplash.com/photo-1517299321609-52687d1bc55a?auto=format&fit=crop&w=1200&q=80` |
| `01-winter-wonderland.html` | Author's Note | Pine branches, red berries, and eucalyptus on a snow-white table | `https://images.unsplash.com/photo-1512389142860-9c449e58a543?auto=format&fit=crop&w=1200&q=80` |
| `02-cozy-christmas.html` | Banner | Snowy log cabin with warm glowing windows in a winter forest | `https://images.unsplash.com/photo-1510798831971-661eb04b3739?auto=format&fit=crop&w=1200&q=80` |
| `02-cozy-christmas.html` | Author's Note | Golden Christmas ornament on a pine branch with warm bokeh lights | `https://images.unsplash.com/photo-1482517967863-00e15c9b44be?auto=format&fit=crop&w=1200&q=80` |
| `03-midnight-gold.html` | Whole-template background | Night starfield | `https://images.unsplash.com/photo-1489549132488-d00b7eee80f1?auto=format&fit=crop&w=1200&q=60` |
| `03-midnight-gold.html` | Banner | New Year's Eve fireworks over the water | `https://images.unsplash.com/photo-1498931299472-f7a63a5a1cfa?auto=format&fit=crop&w=1200&q=80` |
| `03-midnight-gold.html` | Author's Note | Sparklers glowing at dusk | `https://images.unsplash.com/photo-1467810563316-b5476525c0f9?auto=format&fit=crop&w=1200&q=80` |

Tip: use a landscape image (roughly 16:9 or 3:2) for the banner. The `02-cozy-christmas.html` banner block is taller (340px) to fit the cabin composition; the other two use auto height with a 210px minimum.

## Main colors (if you want to recolor)

| Variant | Background (gradient) | Cards | Main text/accent | Bright accent | Lines/borders |
|---|---|---|---|---|---|
| Winter Wonderland | `#f7fbff` → `#eaf4fd` → `#dfeefb` | `#ffffff` | `#2f6b9a`, `#3c78a8`, `#2f6b9a` | `#8cc0e8` | `#d5e7f5`, `#c7dff2` |
| Cozy Christmas | `#fffaf2` → `#fbf4e6` → `#f1f4e7` | `#fffdf8` | `#1f5c43`, `#b33a3a`, `#5a4a3c` | `#c79a3d`, `#d97a6c` | `#eadcc3`, `#e3d2b3` |
| Midnight Gold | `rgba(7,10,24,.94)` → `rgba(14,20,46,.95)` → `rgba(5,7,16,.97)` (over stars) | `rgba(255,255,255,.055)` | `#fff3d6`, `#f7e3b4`, `#ece4d2` | `#f0c97a` | `rgba(240,201,122,.35)` |

Quick recolor: replace the main accents and background colors across the whole file — the other shades are matched to them.

## How to preview

Open `preview.html` in a browser: use the buttons at the top to switch between the three variants; below is the template framed the way it will look in a bio. The preview adjusts its height to fit the content.

> The `01-…html`, `02-…html`, and `03-…html` files are fragments without `<html>`/`<head>`/`<meta charset>`. If you open them directly in a browser, non-ASCII characters (emoji, punctuation) may look garbled — this is not a file error (the files are UTF-8), just how a fragment without meta is displayed locally. On JanitorAI everything displays correctly when pasted; use `preview.html` for local viewing.
