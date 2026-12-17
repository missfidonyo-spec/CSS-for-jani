# 3 JanitorAI bios in the "Mafia Bot Bio Template" style

Each file is **complete, ready-to-paste HTML** that goes straight into a character's bio field (Description / Bio) on JanitorAI. Just open the file, copy everything and paste it into the field.

| File | Theme | Main character | Mood |
|---|---|---|---|
| `01-vampire-clan.html` | Gothic dark fantasy | Adrian Valmont — head of the vampire House | "House Valmont": burgundy-violet gothic, 10 characters in 3 groups |
| `02-cyberpunk-syndicate.html` | Cyberpunk / neon noir | Kai Vale — curator of the "Omega-9" syndicate | Neon blue with teal and magenta, 10 characters in 3 groups |
| `03-witch-coven.html` | Slavic dark fantasy | Miroslava Vetrova — high priestess of the "Black Rowan" coven | Forest green-and-gold, 10 characters in 3 groups |

## What's inside every template

- A hook line and a **Trigger Warning** block
- **6 intros** in a horizontal scroll (265px cards)
- A **"House / Syndicate / Coven" overview**: large banner image, tagline, history, lore, quote
- **Bonds** (4 status cards)
- **Characters**: collapsible groups (`<details>`) containing character cards: main character, NPC, "planned", a character with 1 bot (link), a character with several bots (collapsible list of links)
- **Your Role** + **Freedom of Creation**
- **Setting** (time / place / allegiance)
- **Who is NAME?**: banner, name, age/height/sign, description, quote with caption
- **Beyond the story**: Discord community card and social media card
- **Author's note**

## What to replace before publishing

Find and replace across the whole file (Ctrl+H in any editor):

| Placeholder | What to put in |
|---|---|
| `FAMILY IMAGE LINK HERE` | direct link to the group/House banner (appears 2 times: in the CSS `url(...)` and in `<img src>`) |
| `CHARACTER IMAGE LINK HERE` | direct link to the main character's art (2 times) |
| `IMAGE LINK HERE` | links to character art in the cards (once per card) |
| `ICON LINK HERE` | community icon/logo (square, 256×256 works best) |
| `BOT LINK HERE` | links to your bot pages (JanitorAI) |
| `DISCORD LINK HERE` | Discord server invite link |
| `SOCIAL LINK HERE` | link to Telegram / Boosty / your social network |
| `@username` | your handle on that social network |
| `Telegram.` | the name of your social network/platform, if it isn't Telegram |

The cards also contain demo filler texts — replace the names, roles, descriptions and bot titles with your own.

> The background texture (`https://files.catbox.moe/v8bzft.png`) comes from the original template linked above. If you want your own, just replace this URL across the whole file with your direct link (a dark semi-transparent PNG works best).

## Main colors (if you want to recolor)

| Variant | Background | Main accent | Bright accent | Text | Borders | Symbol |
|---|---|---|---|---|---|---|
| Vampires | `#060409` / `#08060c` | `#b3244a` | `#c72c53` | `#cbc2d2` | `#453a4e` | ❦ |
| Cyberpunk | `#050a12` | `#18c5e0` | `#35e0f5` / `#ff3b86` | `#c2cfdc` | `#26384d` | ◈ |
| Coven | `#060b08` | `#d4a24a` | `#6fb37f` | `#c3cec0` | `#33463a` | ❧ |

Quick recolor: replace the main accent (`#b3244a` / `#18c5e0` / `#d4a24a`) and the background (`#060409` / `#050a12` / `#060b08`) across the whole file with your own colors — the other shades are matched to them.

## How to preview

Open `preview.html` in a browser — there are buttons at the top to switch between the three variants. Inside, it looks the same as it will in the bio.

> If you open the `01-...html`, `02-...html` or `03-...html` files directly in a browser, non-ASCII text (Cyrillic, emoji) may look garbled — that is not a file error (the file is UTF-8); the fragment simply has no `<meta charset>`. On JanitorAI everything renders correctly when pasted. Use `preview.html` for local viewing.
