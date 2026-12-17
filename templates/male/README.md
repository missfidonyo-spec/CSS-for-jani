# 3 Male Bio Templates for JanitorAI

Dark, masculine templates in the same inline-HTML/CSS style as the feminine and holiday sets (Georgia, gradient headings, cards, link buttons), but **with no story, lore, NPCs, or characters** — just styling and "Text text…" placeholders for you to fill in for your own character.

Each file is a **ready-to-paste HTML fragment** for the character bio (Description / Bio) field on JanitorAI: open the file, copy everything, and paste it into the field.

| File | Theme | Mood | Background / accents |
|---|---|---|---|
| `01-ashen-crown.html` | Ashen Crown (dark fantasy) | Brooding, medieval, ember-lit | Near-black umber with a faint gold glow, castle banner, gold and ember accents `#e6c98a` / `#e08a4f` / `#c9a35c` |
| `02-neon-syndicate.html` | Neon Syndicate (cyberpunk) | Night city, neon, terminal | Deep navy with a subtle cyan grid, neon street banner, cyan and magenta accents `#00e5ff` / `#ff3df2` / `#9d7bff` |
| `03-nocturne-coven.html` | Nocturne Coven (witchcraft / occult) | Dark forest, moonlit, arcane | Black-moss gradient, misty forest banner, **dark vines creeping over every card**, moss and moonlight accents `#a9c795` / `#cdb983` |

## What's inside each template

1. Ornament garland (theme symbols: swords, hexagons, or moon phases) and a **large photo banner**.
2. Small overline, blank **name** spot in a gradient, and a short hook in quotes.
3. **"Before You Start"** — a dashed warning box with a bullet-style list.
4. **About Him** — three mini columns (age / height / zodiac), "Name / Role / Location" rows, and a paragraph.
5. **Appearance** — a paragraph + "Hair / Eyes / Style / Special Details" rows.
6. **Personality** — 5 tag pills and a paragraph.
7. **Relationship with You** — two paragraphs separated by an ornament.
8. **Intros** — three numbered cards, `01.` `02.` `03.` (title + description).
9. **Quote** — a card with quotation marks and a blank signature.
10. **Where to Find Me** — a Discord community card with a button and a Telegram card with a button.
11. **Author's Note** — a card with an image, a subheading, and two paragraphs.
12. Final garland and a closing line.

The closing line is different in each variant: `May your blade stay sharp ✦` (01), `Connection established ◆` (02), `May the moon keep your secrets ✦` (03).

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

> Note: the character's name spots (the large gradient heading near the top and the quote signature) are left blank on purpose — just type your character's name inside those two empty tags. The `Name` label inside the About section is a separate field label. Field labels such as `AGE`, `HEIGHT`, `ZODIAC`, `Name`, `Role`, `Location`, `Hair`, `Eyes`, `Style`, `Special Details` are field names; change them only if you want a different structure.

## Images

The templates already use working direct Unsplash URLs (banners and note images). To swap in your own, change the URL in **both places at once**: inside `background-image:…url('…')` and in the nearby `<img src="…">` (the invisible `<img>` sets the block height, so both URLs must match — for `01-ashen-crown.html` the banner is fixed at 300px, so only the CSS `url(...)` and the `<img src>` need the same new link).

| File | Where | Image | URL (Unsplash) |
|---|---|---|---|
| `01-ashen-crown.html` | Banner | Foggy medieval castle with a stone bridge and gate | `https://images.unsplash.com/photo-1518709268805-4e9042af9f23?auto=format&fit=crop&w=1200&q=80` |
| `01-ashen-crown.html` | Author's Note | Torch-lit stone archway in a dark vault | `https://images.unsplash.com/photo-1519074069444-1ba4fff66d16?auto=format&fit=crop&w=1200&q=80` |
| `02-neon-syndicate.html` | Banner | Neon-lit city street at night in blue and magenta | `https://images.unsplash.com/photo-1519608487953-e999c86e7455?auto=format&fit=crop&w=1200&q=80` |
| `02-neon-syndicate.html` | Author's Note | Retro computer, joystick, and keyboard in neon light | `https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&w=1200&q=80` |
| `03-nocturne-coven.html` | Banner | Misty dark forest with ferns and pale light | `https://images.unsplash.com/photo-1448375240586-882707db888b?auto=format&fit=crop&w=1200&q=80` |
| `03-nocturne-coven.html` | Author's Note | Open old book lit by warm fairy lights in dim blue fabric | `https://images.unsplash.com/photo-1519791883288-dc8bd696e667?auto=format&fit=crop&w=1200&q=80` |

Tip: use a landscape image (roughly 16:9 or 3:2) for the banner.

## Dark vines in `03-nocturne-coven.html`

Each card in the occult template has two embedded vine drawings (bottom-left and top-right corner) applied as CSS background layers — no external files, everything is inlined as tiny SVG data URIs inside `background-image:url('data:image/svg+xml,…'),url('data:image/svg+xml,…')`. They sit behind the text and use a muted dark moss green so the text stays readable.

- To make the vines more or less visible, change the `background-size` values (currently `122px auto`).
- To remove the vines from a card, delete the `background-image:url('data:image/svg+xml,…'),url('data:image/svg+xml,…');background-position:…;background-repeat:…;background-size:…;` part from that card's `style` (the `background-color` and `border` stay).

## Main colors (if you want to recolor)

| Variant | Background (gradient) | Cards | Main text/accent | Bright accent | Lines/borders |
|---|---|---|---|---|---|
| Ashen Crown | `#141114` → `#1a1518` → `#120e0e` | `#1a1619` | `#e6c98a`, `#e08a4f`, `#c9a35c` | `#d9a155`, `#ffe2ab` | `#3b2f2d`, `#5a4030` |
| Neon Syndicate | `#04070e` with cyan grid, radial `#0d1d38` | `#0a1322` | `#00e5ff`, `#ff3df2`, `#9d7bff` | `#00c8ea`, `#38e1ff` | `#1b3d57`, `#1c5f7a` |
| Nocturne Coven | `#0d110d` → `#121812` → `#0b0d0b` | `#141c15` | `#d8c88f`, `#a9c795`, `#cdb983` | `#9fbf8a`, `#e6dcb2` | `#34483a`, `#2b3d2d` |

Quick recolor: replace the main accents and background colors across the whole file — the other shades are matched to them.

## How to preview

Open `preview.html` in a browser: use the buttons at the top to switch between the three variants; below is the template framed the way it will look in a bio. The preview adjusts its height to fit the content.

> The `01-…html`, `02-…html`, and `03-…html` files are fragments without `<html>`/`<head>`/`<meta charset>`. If you open them directly in a browser, non-ASCII characters (emoji, punctuation) may look garbled — this is not a file error (the files are UTF-8), just how a fragment without meta is displayed locally. On JanitorAI everything displays correctly when pasted; use `preview.html` for local viewing.
