<div align="center">

# Sajni — Pinterest Affiliate Automation Pipeline

**End-to-end automated Pinterest affiliate system for Amazon India (`?tag=ramxddd-21`)**  
*Zero paid SaaS dependencies • Viral Pin Scouting • 2K Lifestyle & Product Generation • Canva-Calibrated Color Grading • Pinterest Bulk CSV Export*

<p align="center">
  <img src="docs/images/sajni_profile_preview_1.jpg" alt="Sajni Pinterest Profile & Scheduled Pins" width="48%" />
  &nbsp;
  <img src="docs/images/sajni_analytics_overview.png" alt="Sajni Pinterest 60-Day Analytics Overview" width="48%" />
</p>

</div>

---

## Account & Pipeline Analytics (Last 60 Days: 10/22/2026 – 12/21/2026)

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Pinterest Profile** | **Sajni** (`@sajneee`) | Indian Gen-Z Fashion, Nails, Office & Ethnic Inspo |
| **Monthly Views** | **155.14k** total audience | Growing daily via 12-Pin mixed-category scheduling |
| **Total Pin Assets Hosted** | **235** | `1536×2752` styled JPEGs hosted on GitHub Pages (`sajni-site`) |
| **60-Day Impressions** | **212.49k** | Scaling toward **500k+ by Jan 1, 2027** |
| **Engagements & Saves** | **9.45k** engagements / **856** saves | **0.40% save rate** |
| **Outbound Clicks** | **53** | **155.14k** total audience • **6.57k** engaged audience |
| **Device Impressions Split** | **170,187** Mobile (80.1%) • **34,130** Desktop (16.1%) • **8,170** Tablet (3.8%) | Mobile-first vertical `9:16` framing & frontloaded SEO hooks |
| **Active Posting Cadence** | **12 Pins / day** | Staggered **6:00 AM – 11:30 PM IST** (6 products × 2 distinct poses) |

---

## Key Features

- **Viral Scout & Mimic (`src/viral_scout.py`):** Scouts high-engagement Pinterest Pins (**>20 likes/reactions**) and uses Gemini Vision to extract reusable pose, lighting, and background blueprints into `data/viral_library.json`.
- **Real Product Injection & 2K Generation:** Combines consistent model identity (`assets/models/default_model_v2.jpg`), curated location templates (`data/scouted_pins/`), and real Amazon India product images (`data/scouted_products/`) via Google Flow (`Nano Banana 2.1`, `x1`, `2K`).
- **Automated Watermark Trim & Color Grading (`src/color_grade.py`):** Proportionally trims bottom-right AI watermarks, applies calibrated tone-curve color grading + radial vignette, and upscales with Lanczos + unsharp masking to `1536×2752`.
- **Automated Collage Builder (`src/collage.py`):** Generates clean `9:16` "Shop the Look" lifestyle + product cutout grids with zero text overlays.
- **Rich Pinterest SEO & Bulk CSV Export (`src/gemini_pipeline.py`, `src/run_pipeline.py`):** Produces 90–98 char titles, 350–450 char lifestyle/fabric/styling descriptions with CTAs and 6 hashtags, long-tail `Keywords`, and UTC-scheduled Pinterest Bulk Upload CSVs with `?tag=ramxddd-21`.

---

## Content Categories & Daily Mix

Every daily batch (**12 Pins/day**) rotates across **6 distinct Amazon India products** (2 poses each, 4.2★+ rated):
1. **Press-On Nails** *(Solo-hand close-ups on knit/denim/ceramic dish)*
2. **Office Workwear** *(Blazers, satin shirts, wide-leg pleated trousers & pointed heels — mirror selfies)*
3. **Winter College Wear** *(Oversized sweatshirts, knit cardigans & turtlenecks — mirror/gym/casual)*
4. **Ethnic & Festive Wear** *(Short kurtis, Anarkali & Farshi salwar suits — outdoor corner wall + sunglasses + matching tote bag + mojaris)*
5. **Party & Date Night** *(Sequin bodycon & puff-sleeve maxi dresses — mirror selfies)*
6. **Zero-Sizing Accessories** *(Crossbody crescent bags, baguette bags, gold hoops, pendant necklaces & claw clips)*

---

## Project Structure

```text
pinterest-affiliate-automation/
├── assets/
│   ├── models/                 # Consistent model reference (default_model_v2.jpg)
│   └── locations/              # Curated indoor & outdoor backdrops
├── data/
│   ├── viral_library.json      # Proven >20-like pose & lighting blueprints
│   ├── scouted_pins/           # Saved viral & user reference templates
│   └── scouted_products/       # Downloaded Amazon India product images
├── docs/images/                # README preview screenshots
├── output/
│   ├── flow_ready/             # Raw 2K Flow outputs staged for manual review/edits
│   ├── flow_uploads/           # Reference + product images staged for Flow upload
│   ├── styled/                 # Watermark-free, color-graded 2K JPEGs
│   └── pinterest_bulk_*.csv    # UTC-scheduled Pinterest Bulk Upload CSVs
└── src/
    ├── viral_scout.py          # Pinterest >20-like scout & Gemini Vision blueprint extractor
    ├── gemini_pipeline.py      # Outfit planner & rich Pinterest SEO generator
    ├── color_grade.py          # Watermark strip, Canva tone curve, vignette & 2x upscale
    ├── collage.py              # Automated 9:16 Shop-the-Look collage builder
    ├── pinterest_client.py     # Pinterest API / CSV utilities
    └── run_pipeline.py         # End-to-end CLI pipeline & Bulk CSV exporter
```

---

## Quick Usage

```bash
# List saved >20-like viral blueprints
python src/viral_scout.py list

# Extract a new blueprint from a winning Pin screenshot (>20 likes)
python src/viral_scout.py add-image --image path/to/pin.jpg --category nails --likes 85

# Apply watermark removal, Canva color grade, and 2K upscale to an image
python src/color_grade.py apply --input raw.png --output styled.jpg
```
