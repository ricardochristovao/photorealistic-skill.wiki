Diagnostic guide organized by symptom. Find what's wrong, identify the cause, and apply the fix.

## Images still look AI after running degrade.py

### Symptoms
Smooth skin despite degradation, overly clean shadows, HDR-like midtone glow, everything sharp to the pixel.

### Diagnosis
1. Are you exporting at final size? Upscaling after degrading brings back the render look.
2. Is the preset correct for the genre? Using `portrait` on a night event won't add enough noise.
3. Is strength too low? Default 1.0 may not be enough for very clean model output.

### Fixes
- Increase `--strength` to 1.2–1.5
- Switch to a stronger preset (`event` > `film` > `portrait` > `daylight` > `phone`)
- Ensure `--width` and `--height` match final display dimensions
- Add more capture flaws to the original prompt (the script can't fix what wasn't captured)
- Apply additional manual adjustments in Lightroom after degrading

## Hands are consistently wrong

### Symptoms
Extra/missing fingers, fused digits, impossible joint angles, two left hands, fingers merging into objects.

### Diagnosis
Hands are the #1 failure point for every image model. Complex hand poses multiply the failure rate exponentially.

### Fixes
**In the prompt:**
- Give hands ONE simple job: holding a cup, resting on table, in pocket, at side
- Avoid: interlaced fingers, hand-on-face, gripping complex objects, counting gestures, people holding hands
- Add "relaxed hand, five fingers, natural knuckles" briefly

**After generation:**
- Inpaint the hand region with "natural relaxed hand, five fingers"
- Crop to hide the hand if it's not essential to the composition
- Try a different variant — hand quality varies significantly between seeds
- Use ControlNet OpenPose (SD) or character reference (Midjourney) to constrain hand structure

## Faces look plastic or waxy

### Symptoms
Skin has no pores, uniform tone, embossed wrinkles, crunchy HDR texture, or airbrushed smoothness.

### Diagnosis
Usually caused by either too much skin detail in the prompt ("highly detailed skin, pores, texture") or the model's default beauty filter.

### Fixes
**In the prompt:**
- Describe skin briefly and age-appropriately: "normal skin for a 40-year-old: pores, slight shine on the nose, uneven tone"
- Don't overload with texture adjectives — less is more
- Add capture flaws that affect skin appearance: mixed white balance, slight overexposure, high-ISO noise

**After generation:**
- Run `degrade.py` — the anti-clarity and noise steps specifically target the waxy look
- If pores turned to noise, lower `--strength` to 0.7–0.85
- Switch from `event` to `portrait` preset for better skin preservation

## Background looks like a cutout

### Symptoms
Subject razor-sharp while foreground AND background are equally melted. No gradual focus transition. Looks composited.

### Diagnosis
The prompt asked for "shallow depth of field" or "bokeh" without specifying distance, focal length, and what should be in/out of focus. The model defaulted to a fake cutout effect.

### Fixes
**Rewrite the prompt:**
- Describe focal planes explicitly: "she and the bookshelf two meters behind her are both readable, the shelf only slightly soft"
- Match DOF to genre: phone = almost everything in focus; 85mm f/2.8 at 3m = moderate blur with recognizable background
- Name the distance between subject and background
- Consult `references/genres.md` for correct DOF per genre

## Lighting looks fake or composited

### Symptoms
Face lit from one direction, body from another. Shadows pointing in different directions. Rim light from no visible source. Golden hour indoors.

### Diagnosis
Prompt described lighting that doesn't exist in the scene, or stacked incompatible light descriptors.

### Fixes
- Name ONLY light sources that physically exist in the described location
- Indoor office: window daylight + overhead fluorescent/LED panels (not "studio lighting")
- Restaurant: warm ambient ceiling lights + window (not "golden hour")
- Event: overhead spot + LED screen spill (not "cinematic rim light")
- If you want flattering light, change the SCENE to one that has it (e.g., move subject near a window)

## Text is gibberish or duplicated

### Symptoms
Misspelled words, repeated phrases, wrong font weights, nonsensical characters.

### Diagnosis
Text generation is unreliable across all models. Even models known for good text fail on complex strings.

### Fixes
**Prevention:**
- Avoid text entirely when possible — add it later in design software
- If text is required: keep it short (1-4 words), large, quoted exactly, and say "appears once"
- Use models known for text: GPT Image, Nano Banana, Flux Pro

**After generation:**
- Inpaint the text region and add correct text in Photoshop/Figma/Canva
- Discard variants with duplicated text — this defect rarely inpaints cleanly
- For signs/labels: generate without text, add in post

## degrade.py crashes or produces errors

### Common errors and fixes

**`ModuleNotFoundError: No module named 'PIL'`**
```bash
pip install Pillow numpy
```

**`MemoryError` on large images**
- Resize input before running: `--width 1920 --height 1080`
- Process at final output size, not original AI resolution

**Output is completely black or white**
- Input image may be corrupted or in unsupported format
- Convert to PNG first: `convert input.webp input.png`
- Check that input has valid pixel values (not all-zero or all-255)

**Colors look wrong / shifted too far**
- WB shift is intentional (simulates real camera imperfection)
- Reduce `--strength` to 0.7 if shift is excessive
- Different seeds produce slightly different color shifts

## Claude Desktop skill isn't triggering

### Symptoms
Asking for a realistic photo but Claude doesn't follow the 4-step methodology.

### Diagnosis
1. Is the skill installed in the correct directory?
2. Does the request contain a trigger phrase?
3. Has Claude Desktop been restarted since installation?

### Fixes
- Verify skill folder is in Claude Desktop's skills directory with correct structure (`SKILL.md` at root)
- Use explicit trigger phrases: "foto real", "realista", "photorealistic", "não parecer IA", "looks fake"
- Restart Claude Desktop after installing/updating the skill
- Check that `SKILL.md` frontmatter has correct `name` and `description` fields
- If using via plugin, verify plugin is enabled in settings

## Still getting stock photo / cinematic aesthetic

### Symptoms
Creamy bokeh, rim light, glossy skin, centered composition, perfect exposure, teal-orange grade.

### Diagnosis
Prompt is using gear-list approach ("85mm f/1.4, golden hour, Portra 400, cinematic") instead of genre-sentence approach.

### Fixes
- Start prompt with plain-language genre sentence from `references/genres.md`
- Remove all cinematic/stock descriptors: "cinematic", "editorial", "magazine", "professional lighting"
- Add 2-4 capture flaws: slight tilt, off-center, blown highlight, mixed WB, mild motion blur
- Add ordinary clutter: charger cable, crumpled napkin, parked scooter
- Run `degrade.py` — the stock look is primarily a finish problem