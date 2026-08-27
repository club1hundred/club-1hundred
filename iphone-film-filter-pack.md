# iPhone Film Filter Pack — Build Plan
### Reference: "Apple Film Grade 2.0" (iPhone LUTs / Apple Log / PowerGrade, $29 one-time, iphoneigor.com)

---

## 1. What the reference product actually is

Breaking down the screenshot into its real components:

| Element | What it is |
|---|---|
| **Product** | A LUT + PowerGrade pack that turns flat iPhone footage (Apple Log or standard) into a film-emulated look |
| **Format** | `.cube` LUTs (universal) + app-native presets (Premiere `.lut`/preset, DaVinci PowerGrade `.drx`/`.cube`, CapCut filter, Final Cut effect, LumaFusion preset, Lightroom/Camera preset, After Effects LUT, VN preset, Focos preset) |
| **Compatibility row** | Icons for Premiere Pro, DaVinci Resolve, CapCut, Final Cut Pro, native Camera/Photos, After Effects, VN, LumaFusion, Focos — this row exists to answer "will this work with what I already edit in?" before the buyer scrolls further |
| **Packaging graphic** | A "CD jewel case" mockup — nostalgic album-art framing signals a curated, finished product rather than a raw file dump |
| **Offer structure** | Anchor price ($69) crossed out, sale price ($29), "SAVE $40" badge, "SALE ENDS SOON" urgency tag, "One-Time Payment. No Subscription." trust line, checklist bullets (Instant Download, works on any iPhone, works in Blackmagic Camera app) |
| **Trust signal** | Star rating + "Trusted by 3000+ creators" |

So there are three separate deliverables, not one: **(A)** the actual color-grading files, **(B)** the product/marketing graphic, **(C)** the store listing built around that offer structure.

---

## 2. (A) Building the actual filter/LUT files

### Option 1 — Grade real footage into LUTs (highest quality, most work)
1. Shoot or source sample clips on iPhone in **Apple Log** (iPhone 15 Pro+) and standard HDR/SDR, across a few lighting conditions (daylight, golden hour, indoor, low light) — LUTs need real footage to be graded against, not synthetic gradients alone.
2. Grade in **DaVinci Resolve** (free): white balance/exposure correction node → creative look node (contrast curve, split-tone shadows/highlights, saturation) → grain/halation node.
3. Reference actual film stocks for the "recipes" (Kodak Portra warmth, Fuji cool greens, Cinestill halation, bleach-bypass contrast) rather than inventing looks from scratch — this is what makes a pack feel "film" rather than "Instagram filter."
4. Export each look as a `.cube` LUT (Color > Generate LUT). This is the universal file every other app format derives from.
5. Re-package the same `.cube` into each app's native format:
   - **Premiere Pro / After Effects**: `.cube` drops directly into Lumetri.
   - **DaVinci Resolve**: also ship as a PowerGrade (node group saved to Gallery) so users get adjustable layers, not just a baked LUT.
   - **CapCut / VN / LumaFusion**: these need either a filter-strip export or a written "manual settings" recipe, since none natively import `.cube` — check each app's current LUT-import support before promising compatibility (this changes with app updates).
   - **Camera/Photos (iOS)**: ship as an **iOS Camera Preset** (`.camerapreset`, iOS 18+) for native in-camera application, and a Shortcuts-based Lightroom preset for gallery editing.

### Option 2 — License or commission a base set, then customize
Faster to a sellable v1: buy a commercial-use LUT base pack, re-grade/tweak the curves so it's not a resale of someone else's exact IP, rename/rebrand the looks, and re-export. Only viable if the license explicitly allows redistribution in a derivative product — read the license before selling.

### Option 3 — Hybrid (recommended)
Grade 3–5 signature looks yourself from real Apple Log footage (this is your IP and differentiator), fill out the rest of the pack (10–15 total looks) faster using licensed bases, tweak all of them to a single consistent contrast/grain signature so the pack reads as one cohesive product.

### What to actually name the looks
Buyers respond to filmic/nostalgic naming, not technical names: e.g. "Kodak Gold '96," "Cinestill Night," "Bleach Fade," "Analog Portra," "Ektachrome Cool" — evocative, not "LUT_03."

---

## 3. (B) The packaging/marketing graphic

This is a straightforward design deliverable — I can build this directly:
- A "jewel case" mockup (or a cleaner modern alternative — floating device mockup, or a stacked-cards look) with your product name, a hero image showing the grade applied, and the app-compatibility icon row.
- A gallery of 4–6 before/after or applied-look thumbnails (matches the reference's swipeable image strip).
- Trust bar (star rating + customer count) and the offer block (price, strikethrough, savings badge, urgency tag).

**To build this well I need from you:**
1. Your product/brand name and the actual look names you're shipping.
2. 1–2 sample photos or video stills (preferably iPhone-shot) to show the grade applied — real "after" images sell far better than a generic mockup.
3. Where this is going (Shopify listing, Gumroad, Instagram post, etc.) — that decides exact dimensions and whether it needs to be a static image or an interactive product page.

Once I have those, I can generate the actual graphic (via the design/canvas-design skill) or build it as a live Shopify product page if you want it storefront-ready.

---

## 4. (C) The store listing / offer

Structure to copy (proven pattern, not exclusive to this seller):
- Anchor price shown crossed out at ~2.3x the sale price, sale price large and bold.
- "One-time payment, no subscription" directly under price — removes the #1 objection for a digital pack.
- 3–5 line checklist: instant download, device compatibility, app compatibility, license terms (personal/commercial).
- Urgency element (sale ends soon / limited bundle) — use honestly; fake countdowns erode trust with repeat buyers.
- Social proof line as soon as trust allows ("Trusted by X creators") — don't fabricate a number; start with real early buyers/beta testers.

If you want this live on your Shopify store, I can build the product listing directly with the Shopify tools once the grading files and graphic exist — say the word and I'll set up the product, images, and discount code.

---

## Suggested order of operations
1. **Decide the look set** (how many LUTs, what names, what film references) — 30 min decision, unblocks everything else.
2. **Grade or source the LUTs** (Option 3 above) — the actual product.
3. **Send me 1–2 sample "after" images/clips** — I build the marketing graphic around real output, not a mockup.
4. **Build the Shopify listing** using the offer structure above.
5. **Launch + promote** using the same content-distribution playbook already in `instagram-content-strategy.md` (reels showing before/after grade, carousels for the look gallery).
