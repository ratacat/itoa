# ASCII Art Enhancements

## Brightness Buckets
- Pre-render multiple candidate glyphs grouped by overall stroke density rather than using a single linear lookup string.
- For each downsampled image patch, match its average luminance to the closest bucket, then pick the glyph whose rendered bitmap best fits the patch (compare ink coverage, gradient direction, or variance).
- Weigh local contrast so edge-heavy patches gravitate toward inkier characters while flat areas stay minimal; this keeps the output readable and preserves detail.
- Implementation hook: render each glyph once to an off-screen canvas to collect brightness/gradient stats, then reuse those metrics during conversion.

## ASCII Molecules
- Treat each sampled region as a small motif (e.g., 2×2 or 3×3 characters) rather than a single glyph to create richer textures.
- Maintain a library of motif templates with known tone and contrast profiles, and choose the one whose aggregate stats best match the image patch.
- Enables stylized patterns (cross-hatching, stippling, circuitry) without changing the overall grid, and can be combined with the brightness bucket logic.

## Advanced Color Treatments
- Convert sampled colors to HSL/HSV or Lab, quantize saturation/lightness, and reconvert to RGB for deliberate palette control.
- Optionally remap hues to a curated palette (duotone, CRT-inspired) or keep hue but tie lightness to glyph density so dense characters naturally darken shadows.
- Use adaptive saturation boosts for flat areas and clamps for oversaturated highlights; experiment with applying color to text shadows or outlines instead of glyph fill for neon-like effects.
- Centralize the color logic in a helper so on-screen rendering and PNG export share the same stylization pipeline.

### Ordered Dithering
- Apply a fixed threshold matrix (e.g., Bayer 4×4 or 8×8) to modulate each patch’s luminance before glyph lookup.
- The matrix introduces controlled high-frequency variation, breaking up banding and giving smoother gradients when viewed from a distance.
- Minimal code: `adjustedLuma = luma + (threshold[idx] - 0.5) * strength`, then fall back to the existing brightness-to-glyph mapping.

### Blue-Noise (Error Diffusion) Dithering
- Process patches in scan order; after selecting a glyph, distribute the luminance error to unprocessed neighbors using weights like Floyd–Steinberg’s `7/16, 3/16, 5/16, 1/16`.
- This converts quantization artifacts into high-frequency “blue” noise that the eye blends into a smoother tone than ordered dithering can produce.
- Originates from Floyd & Steinberg (1976) work on digital halftoning; the same principle transfers to ASCII blocks—each glyph still represents one tone, but propagated error ensures surrounding glyphs balance out to the intended brightness.
