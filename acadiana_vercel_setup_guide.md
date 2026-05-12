# Acadiana Rentals — Live Website Setup Guide
## Cursor + GitHub + Vercel · Free to $0/month

---

## What you'll have when done
- A live website at a real URL (e.g. acadianarentals.com)
- The ability to tell Claude in Cursor "add a new property" or "update the copy"
  and have it live on the internet in under 2 minutes
- Zero monthly cost to start (upgrade only when you need a custom domain)

---

## Step 1 — Set up your accounts (10 minutes)

Do these in order. All are free.

1. **GitHub** → github.com → Sign up
   - This is where your website files live

2. **Vercel** → vercel.com → Sign up with your GitHub account
   - This turns your GitHub files into a live website automatically

3. **Cursor** → cursor.com → Download and install
   - This is your code editor with Claude built in
   - Free tier gives you 50 Claude requests/month
   - Pro is $20/month for unlimited — worth it once you're building actively

---

## Step 2 — Create your website folder (5 minutes)

On your computer, create a folder called `acadiana-rentals`.

Inside it, create this structure:
```
acadiana-rentals/
├── index.html          ← your homepage (the file Claude built)
├── images/
│   ├── 213_cypress/
│   │   ├── 15_dsc08075.jpg          (hero — golden hour porch)
│   │   ├── 3_010_dsc08033_reedit_d36495a0.jpg  (card image — living room)
│   │   └── 8_013_dsc08051_autoremove_26218653.jpg (bedroom)
│   ├── 108_7th/
│   │   ├── 1_001_dsc09248_reedit_45e7ebee.jpg  (card image — exterior)
│   │   ├── 8_014_dsc09236_autoremove_28475059.jpg (master suite)
│   │   └── 30_dsc09253.jpg          (pergola)
│   └── 506_elizabeth/
│       ├── 2_006_dsc08629_reedit_5f076fb6.jpg  (card image — living room)
│       ├── 4_007_dsc08632_reedit_aa1b0de5.jpg  (bedroom/TV)
│       └── 9_dsc08650.jpg           (bathroom)
└── README.md           ← optional, describe the project
```

1. Copy `acadiana_rentals_homepage_final.html` into the folder and rename it `index.html`
2. Copy your property photos into the matching subfolders above

---

## Step 3 — Replace image placeholders (10 minutes)

Open `index.html` in Cursor. Search for `REPLACE THIS BLOCK` (there are 4 instances).

For each one, replace the placeholder div with a real img tag.

**Example — Hero image:**
```html
<!-- BEFORE (delete this) -->
<div class="hero-img-placeholder">
  <span class="ph-label">Hero image</span>
  <span class="ph-file">images/15_dsc08075.jpg</span>
</div>

<!-- AFTER (paste this) -->
<img
  src="images/213_cypress/15_dsc08075.jpg"
  alt="Covered front porch at golden hour — Acadiana Rentals short-term rental in Lafayette Louisiana near downtown"
  style="width:100%; height:240px; object-fit:cover;"
>
```

**Card 1 — 213 E Cypress:**
```html
<img
  src="images/213_cypress/3_010_dsc08033_reedit_d36495a0.jpg"
  alt="Living room with shiplap ceiling and monstera plant at 213 E Cypress Street Lafayette Louisiana short-term rental near UL Lafayette"
  style="width:100%; height:220px; object-fit:cover;"
>
```

**Card 2 — 108 W 7th St:**
```html
<img
  src="images/108_7th/1_001_dsc09248_reedit_45e7ebee.jpg"
  alt="Solar-powered craftsman home with covered porch at 108 W 7th Street Lafayette Louisiana 4 bedroom vacation rental walkable to downtown"
  style="width:100%; height:220px; object-fit:cover;"
>
```

**Card 3 — 506 Elizabeth Ave:**
```html
<img
  src="images/506_elizabeth/2_006_dsc08629_reedit_5f076fb6.jpg"
  alt="Bright living room with original hardwood floors and crown moulding at 506 Elizabeth Avenue Lafayette Louisiana cottage rental near downtown cafes"
  style="width:100%; height:220px; object-fit:cover;"
>
```

---

## Step 4 — Push to GitHub (5 minutes)

1. Open Cursor's built-in terminal: View → Terminal
2. Run these commands one at a time:

```bash
cd ~/Desktop/acadiana-rentals    # or wherever you saved the folder
git init
git add .
git commit -m "Initial site launch"
```

3. Go to github.com → New repository
   - Name: `acadiana-rentals`
   - Keep it Public
   - Don't add README (you already have files)
   - Click Create repository

4. GitHub will show you two commands. Copy and run the ones that start with:
```bash
git remote add origin ...
git push -u origin main
```

Your files are now on GitHub.

---

## Step 5 — Deploy on Vercel (3 minutes)

1. Go to vercel.com → Add New Project
2. Click "Import Git Repository" → select `acadiana-rentals`
3. Leave all settings as default
4. Click Deploy

Vercel gives you a free URL like `acadiana-rentals.vercel.app`.
Your site is live.

**Every time you make a change and push to GitHub, Vercel rebuilds in ~30 seconds automatically.**

---

## Step 6 — Connect your custom domain (optional, ~$15/year)

1. Buy `acadianarentals.com` from Namecheap or Google Domains
2. In Vercel → your project → Settings → Domains → Add domain
3. Follow their DNS instructions (takes ~10 minutes to propagate)

---

## How to update the site with Claude in Cursor

This is the whole point. Once set up, updating takes 2 minutes.

### Add a new property card

Open Cursor. Press Cmd+L (Mac) or Ctrl+L (Windows) to open Claude chat.
Type something like:

> "Add a new property card after the Elizabeth Cottage card.
> Property name: The Jefferson House
> Address: 1608 Jefferson St, Freetown neighborhood
> Bedrooms: 4, Bathrooms: 2
> Rating: 5.0
> Description: Historic Freetown home with a crystal chandelier in the parlor,
> yellow velvet wingback chair, and original dark hardwood floors.
> Walk to the arts district.
> Specs: 4 bedrooms, 2 bathrooms, garden, off-street parking, walk to arts district
> Hero photo: images/jefferson/dsc0026.jpg
> Badge text: ★ 5.0 rated"

Claude edits the file. You review it. Then run:
```bash
git add .
git commit -m "Add Jefferson House property card"
git push
```
Site updates in 30 seconds.

### Update copy on an existing card

> "Update the description for The Cypress Cottage to mention
> it's pet friendly and has a Keurig in the kitchen."

### Change a photo

> "Replace the hero image src with images/213_cypress/new_hero.jpg
> and update the alt text to describe a sage green cottage exterior
> at golden hour in Lafayette Louisiana."

### Update pricing or seasonal copy

> "Add a line to the Why Book Direct section that says
> 'Festival International weekend special rates available — contact us directly.'"

---

## File structure reference for Claude prompts

When asking Claude to edit, mention these section markers
(they're in the HTML as comments):

- `<!-- HERO -->` — hero section
- `<!-- WHY BOOK DIRECT -->` — perks section
- `<!-- PROPERTY CARDS -->` — the 3 property cards
- `<!-- CARD 1: 213 E Cypress -->` — specific card
- `<!-- CARD 2: 108 W 7th St -->` — specific card
- `<!-- CARD 3: 506 Elizabeth Ave -->` — specific card
- `<!-- LOCAL LAFAYETTE -->` — bottom culture section
- `<!-- CTA STRIP -->` — book direct strip
- `<!-- FOOTER -->` — footer

---

## Color reference (for Framer or future redesign)

| Name  | Hex     | Used for                    |
|-------|---------|-----------------------------|
| Moss  | #2E4632 | Nav, hero, local section bg |
| Rust  | #A63D2F | Accents, CTA, eyebrows      |
| Gold  | #C49A3C | Highlights, stats, badges   |
| Mist  | #F7F3EC | Page background             |
| Ink   | #1A1612 | Body text, footer bg        |
| White | #FEFCF8 | Card backgrounds            |

**Fonts:**
- Display: Cormorant Garamond (Google Fonts — free)
- Body: Jost (Google Fonts — free)

---

## Confirmed property data reference

| Property         | BR | BA | Rating      | Address              |
|------------------|----|----|-------------|----------------------|
| Cypress Cottage  | 1  | 1  | New listing | 213 E Cypress St     |
| 7th Street House | 4  | 1  | New listing | 108 W 7th St         |
| Elizabeth Cottage| 1  | 1  | 4.33        | 506 Elizabeth Ave    |

---

## Questions? Contact

Acadiana Rentals · contact@acadianarentals.com · Lafayette, Louisiana
