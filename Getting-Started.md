# Getting Started

## Prerequisites

- Python 3.8+ with Pillow and NumPy (for `degrade.py`)
- Access to any AI image generation model (Midjourney, Flux, DALL-E, Stable Diffusion, Magnific, Nano Banana, Seedream, etc.)
- Optional: Claude Desktop with skills support (for native integration)

## Installation

### Option A: Claude Desktop skill (recommended)

1. Copy the entire `photorealistic-skill/` folder into your Claude Desktop skills directory
2. Restart Claude Desktop
3. The skill auto-triggers on photorealism-related requests — no manual setup needed

### Option B: Standalone toolkit

```bash
git clone https://github.com/ricardochristovao/photorealistic-skill.git
cd photorealistic-skill
pip install Pillow numpy
```

## Your first photorealistic image

### Step 1 — Plan the scene

Decide what kind of photo you're making. Open `references/genres.md` and pick the closest capture genre. For example, a family dinner → "Phone snapshot". This determines your camera settings, depth of field, lighting approach, and degrade preset.

Simplify before prompting: give hands one simple job, limit sharp subjects to 1–3 people, avoid complex text, and make sure every light source you describe actually exists in the scene.

### Step 2 — Write the prompt

Follow the structure in `SKILL.md`:

```
[Genre sentence] → [Subject + action, mid-moment] → [Camera specs]
→ [Focal planes] → [Light from real sources + flaws]
→ [Environment with ordinary clutter] → [Capture flaws]
→ [Skin, hands, text — brief] → [4-6 "not" items]
```

Open with plain language ("A casual phone photo a friend took…"), not a gear list. See `references/examples.md` for complete prompts you can adapt.

### Step 3 — Generate and review

Generate 2–4 variants. Download at full size. Zoom to 100% on faces, hands, text, and background. Run through the checklist in `references/defects.md`. Pick the variant with the fewest structural defects. Inpaint local issues; rewrite the prompt for global ones.

### Step 4 — Degrade the finish

This step is mandatory. Every model's output is too clean.

```bash
python scripts/degrade.py input.png output.jpg --width 1200 --height 675 --preset phone
```

Use the preset that matches your genre (see `references/genres.md`). Export at the final size the image will be used. If it still looks too clean, increase `--strength` to 1.4. If muddy, decrease to 0.7.

## What if I don't have Python?

Apply equivalent adjustments manually in Lightroom or Camera Raw: Texture −20, Clarity −15, Dehaze −5, Saturation −10, Vibrance −5, Grain 20–30 (size 25, roughness 50), light vignette −8, export JPEG quality ~80 at final size.

## Next steps

- Read the [[Genre Guide](app://localhost/cowork/Genre-Guide.md)](Genre-Guide.md) for deeper guidance on each capture situation
- Check [[Model-Specific Workflows](app://localhost/cowork/Model-Specific-Workflows.md)](Model-Specific-Workflows.md) for tips tailored to your tool
- Browse [[Troubleshooting](app://localhost/cowork/Troubleshooting.md)](Troubleshooting.md) if something isn't working