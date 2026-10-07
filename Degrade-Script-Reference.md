<p>Full reference for <code>scripts/degrade.py</code> — parameters, presets, tuning guide, and manual equivalents.</p>
<h2>Usage</h2>
<pre><code class="language-bash">python scripts/degrade.py input.png output.jpg \
  --width 1200 --height 675 \
  --preset phone \
  --strength 1.0 \
  --seed 7
</code></pre>
<h2>Parameters</h2>

Parameter | Required | Default | Description
-- | -- | -- | --
input | Yes | — | Path to the AI-generated image (PNG, JPEG, WebP)
output | Yes | — | Output path (JPEG recommended for final delivery)
--width | No | Original width | Final output width in pixels
--height | No | Original height | Final output height in pixels
--preset | No | event | One of: event, phone, portrait, daylight, film
--strength | No | 1.0 | Multiplier for all degradation effects (0.5–2.0 typical range)
--seed | No | 7 | Random seed for noise generation (change for variation)


<p>Export at the exact final display size. Do not upscale after export.</p>
<h2>Dependencies</h2>
<ul>
<li>Python 3.8+</li>
<li>Pillow (<code>pip install Pillow</code>)</li>
<li>NumPy (<code>pip install numpy</code>)</li>
</ul>
<p>No GPU required. Processing a 2K image takes 1-3 seconds on modern hardware.</p></body></html>