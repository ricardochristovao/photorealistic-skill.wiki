## General

### What is Photorealistic Skill?
A systematic framework and post-processing toolkit that makes AI-generated images indistinguishable from real photographs. It replaces guesswork with a repeatable 4-step methodology: scene planning → capture-style prompting → defect review → render finish degradation.

### Does it work with my image model?
Yes. Photorealistic Skill is model-agnostic. It includes specific notes for Midjourney, Flux, DALL-E / GPT Image, Stable Diffusion, Magnific, Nano Banana, and Seedream — but the methodology works with any image generation tool.

### Is this a prompt library?
No. It's a *methodology* with example prompts. The examples in `references/examples.md` are starting points to adapt, not copy-paste templates. The value is in understanding *why* each prompt element exists so you can apply it to any subject.

### Can I use this commercially?
Yes. The project is MIT licensed. Images you generate using this methodology belong to you (subject to your image model's terms of service). The skill itself can be used in commercial workflows.

### Do I need Python?
Only for the `degrade.py` script (Step 4). If you don't have Python, the README and wiki include equivalent manual adjustments for Lightroom / Camera Raw. Steps 1–3 (planning, prompting, reviewing) require no code at all.

## Claude Desktop Integration

### How do I install the skill in Claude Desktop?
Copy the entire `photorealistic-skill/` folder into your Claude Desktop skills directory. Restart Claude Desktop. The skill auto-triggers on photorealism-related requests. See [[Getting Started](app://localhost/cowork/Getting-Started.md)](Getting-Started.md) for detailed instructions.

### What triggers the skill automatically?
Phrases like "foto real", "realista", "não parecer IA", "parece fake", "pele de plástico", "mão estranha", "photorealistic", "looks fake", "AI artifacts", or any request for a photo of a person or real-world scene.

### Can Claude run degrade.py for me?
Yes, if Claude has access to a shell environment. Ask Claude to "run degrade.py" after generating an image and it will execute the script with the appropriate preset.

### Does it work with Claude's built-in image generation?
Yes. The skill integrates with Magnific, Nano Banana, and Seedream through Claude's MCP tools. It also guides prompts for external models when you're using Claude as a prompt assistant.

## Technical

### Why does the degrade step exist?
Every AI model produces output that is too clean: over-sharpened, HDR micro-contrast, saturated color, noise-free shadows. Prompts alone can't reliably remove this. Post-processing is the only consistent fix. The script automates what would otherwise be a tedious manual workflow.

### Can I modify degrade.py?
Yes. The script is intentionally simple (Pillow + NumPy only, ~70 lines). Add new presets, adjust parameters, or integrate it into your own pipeline. Contributions welcome via PR.

### Why not just use ControlNet / IP-Adapter / etc.?
Those tools solve different problems (pose control, style transfer, identity preservation). Photorealistic Skill addresses the *finish* problem — the uncanny cleanliness that persists regardless of how well-composed the image is. Use both together for best results.

### My model already has a "realistic" mode. Do I still need this?
Yes. Model-native realistic modes reduce the worst artifacts but don't eliminate the render finish. The 4-step methodology and degrade script address failure modes that model settings alone can't fix.

### How often is this updated?
Model versions and best practices change frequently. Check the [[releases page](https://github.com/ricardochristovao/photorealistic-skill/releases)](https://github.com/ricardochristovao/photorealistic-skill/releases) for updates. Community contributions via PRs are the fastest way to keep model-specific notes current.

## Contributing

### How can I contribute?
See [[CONTRIBUTING.md](app://localhost/CONTRIBUTING.md)](../CONTRIBUTING.md). Most valuable contributions: new genre entries, model-specific tips, additional example prompts, translations, and `degrade.py` improvements.

### Can I add a new language to the README?
Yes. The README is currently bilingual (English/Portuguese). PRs for additional languages are welcome.

### I found a mistake in the references. Should I open an issue or a PR?
PR preferred if you know the fix. Issue if you're unsure. Either way, cite the model version and date — these details change fast.