# 3 Feminine Bio Templates for JanitorAI

Lightweight templates in the same inline-HTML/CSS style as the mafia bio example (Georgia, gradient headings, cards, link buttons), but **with no story, lore, NPCs, or characters** — just styling and "Text text…" placeholders for you to fill in for your own character.

Each file is a **ready-to-paste HTML fragment** for the character bio (Description / Bio) field on JanitorAI: open the file, copy everything, and paste it into the field.

| File | Theme | Mood | Background / accents |
|---|---|---|---|
| `01-sakura-pink.html` | Pink Sakura | Light, soft, spring-like | Cream-to-pink gradient, petals, pink accents `#d65c86` / `#f39bb5` |
| `02-amethyst-night.html` | Amethyst Night | Dark, starry, dreamy | Deep violet with a starfield background, lilac-pink accents `#c9a4ff` / `#ff9ee0` |
| `03-flora-garden.html` | Flower Garden | Light, "flower shop", cozy | Cream-to-lilac gradient, rose bouquet, plum-lilac accents `#7a4d8e` / `#b58ac9` |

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
12. Final garland and the line "Thank you for stopping by ♡".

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

The templates already use working direct Unsplash URLs (banners and background). To swap in your own, change the URL in **both places at once**: inside `background-image:…url('…')` and in the nearby `<img src="…">` (the invisible `<img>` sets the block height, so both URLs must match).

| File | Where | Image | URL (Unsplash) |
|---|---|---|---|
| `01-sakura-pink.html` | Banner | Pink sakura blossoms against a blue sky | `https://images.unsplash.com/photo-1522383225653-ed111181a951?auto=format&fit=crop&w=1200&q=80` |
| `01-sakura-pink.html` | Author's Note | Close-up of a sakura branch | `https://images.unsplash.com/photo-1462275646964-a0e3386b89fa?auto=format&fit=crop&w=1200&q=80` |
| `02-amethyst-night.html` | Whole-template background | Starry night sky | `https://images.unsplash.com/photo-1534796636912-3b95b3ab5986?auto=format&fit=crop&w=1200&q=60` |
| `02-amethyst-night.html` | Banner | Night mountains and the Milky Way | `https://images.unsplash.com/photo-1519681393784-d120267933ba?auto=format&fit=crop&w=1200&q=80` |
| `02-amethyst-night.html` | Author's Note | Galaxy / starfield | `https://images.unsplash.com/photo-1502134249126-9f3755a50d78?auto=format&fit=crop&w=1200&q=80` |
| `03-flora-garden.html` | Banner | Bouquet of cream roses with lilac and greenery | `https://images.unsplash.com/photo-1487530811176-3780de880c2d?auto=format&fit=crop&w=1200&q=80` |
| `03-flora-garden.html` | Author's Note | Pink tulip on a pink background | `https://images.unsplash.com/photo-1520763185298-1b434c919102?auto=format&fit=crop&w=1200&q=80` |

Tip: use a landscape image (roughly 16:9 or 3:2) for the banner, and a calm texture without large details for the background.

## Main colors (if you want to recolor)

| Variant | Background (gradient) | Cards | Main text/accent | Bright accent | Lines/borders |
|---|---|---|---|---|---|
| Sakura | `#fff7fa` → `#ffeef4` → `#ffe5ee` | `#ffffff` | `#d65c86`, `#c2557a`, `#b94a70` | `#f39bb5`, `#f29cb8` | `#ffd3e1`, `#f6bdd0` |
| Amethyst | `#1c112e` / `#150c25` (over stars) | `rgba(255,255,255,.055)` | `#c9a4ff`, `#e6ccff`, `#f0e4ff` | `#ff9ee0` | `rgba(201,164,255,.24)` |
| Flora | `#fffaf5` → `#f7f0ff` → `#fdf3ee` | `#fffdfb` | `#7a4d8e`, `#8a5aa3`, `#6b4a78` | `#b58ac9`, `#c58bb8` | `#e4d4f2`, `#d9c2e8` |

Quick recolor: replace the main accents and background colors across the whole file — the other shades are matched to them.

## How to preview

Open `preview.html` in a browser: use the buttons at the top to switch between the three variants; below is the template framed the way it will look in a bio. The preview adjusts its height to fit the content.

> The `01-…html`, `02-…html`, and `03-…html` files are fragments without `<html>`/`<head>`/`<meta charset>`. If you open them directly in a browser, Cyrillic or other non-ASCII characters may look garbled — this is not a file error (the files are UTF-8), just how a fragment without meta is displayed locally. On JanitorAI everything displays correctly when pasted; use `preview.html` for local viewing.
