Detailed setup, settings, and best practices for each AI image generation tool. Model versions change frequently — verify current docs if something below doesn't match.

## Midjourney

### Recommended settings
- `--style raw` — disables Midjourney's default aesthetic bias
- `--stylize 0-100` — lower values reduce the model's own polish; start at 50
- `--no plastic skin, airbrushed, extra fingers, HDR, cinematic lighting` — use the negative field instead of writing exclusions in the prompt
- `--ar 3:2` or `--ar 4:3` — photographic aspect ratios avoid the square-format AI look

### Identity preservation
- Use `--cref` (character reference) with a URL to maintain face/clothing consistency
- Combine with `--cw 50-80` to control how much of the reference carries over
- For recreating existing AI images: pass the original as `--cref` and describe changes in the prompt

### Workflow
1. Write prompt following SKILL.md Step 2 structure
2. Move "not" items to `--no` parameter
3. Generate 4 variants (`--v 6.0` or latest)
4. Pick best variant, upscale with `--quality 2` if needed
5. Download full-size, run through defect checklist
6. Run `degrade.py` with matching preset at final output size

## Flux

### Key differences
- **No negative prompt support** in most implementations — phrase everything positively
- Instead of "no plastic skin" → "matte skin with normal pores and slight shine on the nose"
- Instead of "no HDR" → "natural contrast, muted midtones, soft shadow detail"
- Lower guidance scale (3.5–5.0) produces less rendered-looking output than defaults (7.0+)

### Best models for photorealism
- Flux Pro 1.1 — strongest photographic output
- Flux Dev — good balance of speed and quality
- Avoid Flux Schnell for final output (too compressed)

### Workflow
1. Write fully positive prompt (no negations)
2. Set guidance 3.5–5.0
3. Generate 2-4 variants
4. Review at 100%, inpaint local defects
5. Run `degrade.py` — Flux output tends to be cleaner than SD, so strength 1.0–1.2 is typical

## DALL-E / GPT Image

### Characteristics
- Excellent at text rendering and layout composition
- Tends toward polished, commercial finish — lean harder on genre, capture flaws, and degrade step
- Strong instruction following for edits on reference images

### Settings
- Use "photograph" or "real photo" in system prompt, not "image" or "illustration"
- Request specific aspect ratio via API or interface
- Generate multiple variations rather than iterating on one

### Workflow
1. Open prompt with genre sentence (critical — GPT defaults to stock aesthetic without it)
2. Explicitly request capture flaws (tilt, off-center, mixed WB)
3. Generate 2-4 variants
4. Review carefully — GPT's polish can hide defects at thumbnail size
5. Run `degrade.py` at strength 1.0–1.3; GPT output often needs stronger degradation

## Stable Diffusion Family

### Recommended checkpoints
- Juggernaut XL, RealVisXL, Photon — trained specifically for photographic output
- Avoid anime/illustration checkpoints even with realistic prompts
- Use VAE from checkpoint author or `sdxl_vae.safetensors`

### Negative prompt
```
plastic skin, airbrushed, extra fingers, deformed hands, oversaturated, HDR, 
cartoon, 3d render, illustration, painting, drawing, rim light, studio lighting, 
stock photo, perfect symmetry, centered composition
```

### Settings
- CFG Scale: 5–7 (higher increases over-processed look)
- Sampler: DPM++ 2M Karras or Euler A
- Steps: 25-35 (diminishing returns above 40)
- Resolution: native model resolution (1024×1024 for SDXL), then resize

### Inpainting for fixes
- Use photo-trained checkpoint for inpainting (not the base model)
- Mask hands, teeth, eyes separately — don't try to fix everything in one pass
- Denoising strength 0.4-0.6 for local fixes; lower preserves surrounding context
- ControlNet OpenPose helps maintain hand/arm structure during inpainting

### Workflow
1. Write prompt + negative prompt
2. Generate batch of 4-8
3. Filter at 100% zoom using defect checklist
4. Inpaint best variant's local defects
5. Upscale if needed (before degrading)
6. Run `degrade.py` with matching preset

## Magnific (MCP)

### With reference image
- Model: `imagen-nano-banana-2` (Nano Banana Pro) or `seedream-5-pro`
- Reference type: `image`
- Count: 2-4 variants
- Resolution: 2K

### Without reference
- Model: `seedream-5-pro` or `recraft-v4-1`
- Avoid GPT design family for photos (listed as non-photorealistic in agentRecommendation)

### Local fixes
- `images_retouch` with mask (white = area to change)
- `images_crop` for edge cleanup
- Never use `images_upscale` after degrading; upscale first if needed

### File workflow
1. Upload local files: `creations_request_upload` → PUT bytes → `creations_finalize_upload`
2. Generate with chosen model and reference
3. Wait for results: `creations_wait` → download URLs
4. Download full-size outputs
5. Run defect checklist
6. Run `degrade.py` at final output size

## Nano Banana / Gemini Image

### Strengths
- Excellent at following edit instructions on reference images ("keep everything, change only X")
- Good text rendering (still check for duplicated words)
- Natural-language prompting works well

### Limitations
- No separate negative prompt field — write exclusions as short "not X" phrases at end of prompt
- Can produce glossy/commercial finish without explicit capture flaws

### Workflow
1. For edits: pass reference image + specific change instructions
2. For new generation: follow SKILL.md prompt structure with "not" items at end
3. Generate 2-4 variants
4. Review text carefully (duplication is the most common failure)
5. Run `degrade.py` — typically `phone` or `portrait` preset

## Seedream

### Notes
- Strong photographic output, especially for portraits and people
- Works well as Magnific backend model
- Natural-language prompting; responds to genre sentences and capture flaw descriptions
- Less prone to stock aesthetic than some competitors

### Workflow
Same as Magnific when used through MCP, or follow standalone model workflow above.

## General tips across all models

- **Generate 2-4 variants minimum.** Change the prompt (not just seed) if all variants share the same defect.
- **Always review at 100% zoom.** Thumbnails hide structural failures.
- **Upscale before degrading, never after.** Upscaling a degraded image reintroduces the render look.
- **Export at final size.** The degrade script should be the last step in the pipeline.
- **When recreating a specific person,** always pass their image as reference. Text alone won't preserve identity.
- **Model versions change fast.** If settings above don't match current behavior, check the tool's latest documentation.