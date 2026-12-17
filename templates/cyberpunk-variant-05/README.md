# Cyberpunk Bio Template · Variant 05 — «Viola "Siren"»

A cyberpunk **subject bio-file** for JanitorAI: the character bio is styled as a classified dossier stored in the Net — `SYS://BIO_OS`, CRT scanlines, terminal monospace, cyan / magenta / acid-yellow accents.

`variant-cyber.html` is a **ready-to-paste HTML fragment** for the character bio (Description / Bio) field on JanitorAI: open the file, copy everything, and paste it into the field.

> [!NOTE]
> This template is **inline-styles only** — every element carries its own `style="…"`, no external CSS and no `<style>` block. That makes it safe for bios that strip stylesheets, and easy to edit block by block.

## Preview

Open `preview.html` in a browser to see the bio framed the way it will look on JanitorAI. If you open `variant-cyber.html` directly, the text outside the 640px column may sit on a white page — that is only the missing page background, not a file error.

## What's inside

| # | Section | What it is |
|---|---|---|
| 1 | **System bar** `SYS://BIO_OS v2.7.1` | Top terminal strip with `NET: STABLE` indicator |
| 2 | **File header** | `DECRYPTOR: BIOGRAPHICAL FILE` + the subject's name with chromatic-aberration text shadow, role line |
| 3 | **`[ ! ] WARNING: MEMORY WIPE`** | Red-cut-corner 18+ / content warning box |
| 4 | **`FILE_01 // INTRO.DAT`** | 6 horizontally scrolling cards: First Impression, Tone, Pace, Sound, Details, Format |
| 5 | **`ARCHIVE // SECTOR_FAMILY`** | Portrait banner with the clan name, slogan, two paragraphs of lore |
| 6 | **`LINKS // BONDS.SYS`** | 4 bond cards with status tags (`[ IN THE NET ]`, `[ NEARBY ]`, `[ ON CALL ]`, `[ OFFLINE ]`) |
| 7 | **`DIR: CHARACTERS/`** | Three folders — `NETWORK/`, `CLINIC/`, `SHADOWS/` — each with character cards (status: `ONLINE`, `OPEN`, `NPC`, `SOON`) and action links |
| 8 | **`INPUT // YOUR ROLE`** | Terminal prompt describing the user's role and boundaries (`/STOP`) |
| 9 | **`ENV // ENVIRONMENT`** | Era / Location / Allegiance rows |
| 10 | **`SUBJECT // THE SUBJECT`** | Main dossier: portrait block, name, age / height / status, bio paragraph and a quote |
| 11 | **`UPLINK // EXTERNAL CHANNELS`** | Discord and Telegram cards with `[ ESTABLISH LINK ↗ ]` / `[ OPEN CHANNEL ↗ ]` buttons |
| 12 | **`MSG // INCOMING`** | Author's note styled as a message `FROM: ARCHITECT TO: EVERYONE`, ending with `END OF LINE █` |

## What to replace before publishing

Search and replace across the whole file (Ctrl+H in any editor):

| Find | Replace with |
|---|---|
| `YOUR LINK` (3 times) | Direct image URL inside `url('YOUR LINK') center/cover` for the `PORTRAIT` blocks (archive photo, subject portrait, and the third portrait block) |
| `your_handle` | Your Telegram / social handle |
| `VIOLA "SIREN"`, `neuro-courier`, `Sector 7`, `Whisper Clan` | The subject's name, role, district, clan |
| `BOT LINK HERE` (3 times) | Links to your bots' JanitorAI pages (the character cards' connect actions) |
| `DISCORD LINK HERE`, `TELEGRAM LINK HERE` | Your Discord invite and social/Telegram links (uplink buttons) |
| All body text, names, statuses, card titles | Your own character, NPCs, lore and intros |

The example character (Viola "Siren", her clan, bonds, folders) is demo content — replace it with your own or keep it as inspiration.

## Main colors (if you want to recolor)

| Role | Color |
|---|---|
| Page background | `#05070d` |
| Card / panel background | `#0a0f1a` / `#070c16` |
| Panel border | `#16405a` / `#12304a` |
| Primary cyan accent | `#00e5ff` |
| Magenta accent | `#ff2bd6` |
| Alert red | `#ff3b3b` |
| Acid yellow accent | `#eaff00` |
| Main text | `#c9d6e8` / `#eaf6ff` |
| Muted terminal text | `#4d6a86` / `#8fa8c4` |

Quick recolor: replace `#00e5ff` (cyan), `#ff2bd6` (magenta) and `#eaff00` (yellow) across the whole file — the panels and text shades will still match. Scanlines and vignette are the first two `<div>`s at the top; delete them if you prefer a clean screen.

## Character limits

The template itself is a single self-contained block around 28 KB. The `ARCHIVE PHOTO · PORTRAIT` and `SUBJECT PORTRAIT` blocks currently use CSS gradients as placeholders — swap in direct image links (catbox, imgur, your CDN) when you have the art ready.
