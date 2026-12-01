# Model Cheatsheets — EXTENSION (practical appendix; the iDesign slides are model-agnostic — all craft/vocabulary comes from the slides, this file only translates finished prompts into tool syntax)

Primary models: **Nano Banana 2.1** (Google) + **GPT Image 2.6 Flare/Sunburst** (OpenAI).
Load ONLY the target model's section at delivery time.

## Decision guide (which model?)

| Need | Pick |
|---|---|
| Everyday generation + conversational editing + character consistency | ★ Nano Banana 2.1 |
| Text-heavy design, posters, typography, precise multi-round edits | GPT Image 2.6 Sunburst |
| Fast drafts, batch variations, live iteration (~6s) | GPT Image 2.6 Flare |
| Animated GIF from a scene | GPT Image 2.6 (Sunburst for quality) |
| Vector icons / simple graphics (SVG) | GPT Image 2.6 SVG export |
| Ultra-wide/panoramic banners (up to 8:1) | Nano Banana 2.1 (exclusive ratios) |
| Max artsy aesthetics / local control / commercial-safe stock | Legacy appendix: MJ / SDXL-Flux / Firefly |

## How to prompt both (conversational multimodal models)

- Write **natural sentences in 14-step formula order** (Subject → … → Output). Long detailed prompts welcome (NB: 131K-token context).
- **No negative field:** express exclusions inline — `no text, no watermark, no extra fingers, single subject only`.
- Combination tip still applies: 2–3 short phrases per step (p25/p28).
- Bank numbers are for the QUIZ only — the delivered prompt uses plain English terms (models don't know bank IDs).
- PATCH = multi-turn edit: both models refine across turns with consistency; Sunburst/NB keep identity best.
- Reference images: attach refs (face / product / style / layout) and name them in the prompt (`the woman in ref 1, same face`).
- ⚠️ Persian/Arabic display text: neither model claims reliable FA/AR rendering → same fallback: clean negative space (comp-3) + manual text in Canva/Photoshop. Latin text (≤5 words ideal): both handle well, Sunburst best.

## Nano Banana 2.1 (Google · Gemini 3.6 Flash · Oct 2026)

- **Resolutions:** 1K / 2K / 4K (uppercase `K`; no 512 tier). Draft cheap at 1K, final at 2K/4K.
- **Ratios:** 15 total — 1:1, 3:2, 3:4, 4:5, 2:3, 9:16, 16:9, 21:9 + panoramics 1:4, 4:1, 1:8, 8:1, 9:21.
- **References:** up to 14 images per job — max 4 characters + 10 objects; multi-turn character consistency.
- **Editing:** conversational multi-turn refinement + mask-based edits (only the marked area changes).
- **Text:** improved rendering + typography + infographic layouts (Latin).
- **Thinking level:** minimal / medium / high — complex compositions → high.
- **Grounding (optional):** Google Search/Image grounding for real-world subjects; SynthID watermark on outputs.
- **Cost/speed:** ~$0.0336 per 1K image; Flash-class speed.
- **Deliver with prompt:** resolution · ratio · refs used (`ref1=face…`) · thinking level · grounding on/off.

## GPT Image 2.6 — "ChatGPT Images 2.6" (OpenAI · Nov 2026)

- **Two API models:** `gpt-image-2.6-flare` (speed, ~6s drafts) / `gpt-image-2.6-sunburst` (detail + edit consistency).
- **Size:** auto / 15 aspect ratios / exact pixels · **Resolution:** 1K/2K/4K (default 1K).
- **Quality:** low / medium / high / xhigh / max / auto · **Complexity:** low / medium / high (default high; low for quick edits, high for multi-object scenes).
- **Editing:** markup overlay (circle/scribble on transparent PNG marks the edit zone) or mask; reusable saved character refs (save once, reuse across jobs); up to 16 reference images.
- **Outputs:** PNG / JPEG / WebP + animated GIF (2–16 frames) + static SVG for simple graphics.
- **Provenance:** C2PA metadata + invisible SynthID watermark.
- **Deliver with prompt:** variant (Flare/Sunburst) · size · quality · complexity · refs/mask note · output format.

## Aspect-ratio quick map

| Use | Ratio | Nano Banana 2.1 | GPT Image 2.6 |
|---|---|---|---|
| IG post | 4:5 | ✅ native | ✅ native |
| Story/Reel | 9:16 | ✅ native | ✅ native |
| Square/thumb | 1:1 | ✅ native | ✅ native |
| Banner/cover | 16:9, 21:9 | ✅ native | ✅ native |
| Poster | 2:3 | ✅ native | ✅ native |
| Ultra-wide banner | 4:1, 8:1 | ✅ exclusive | ⚠️ crop from 21:9 |
| Tall strip | 1:4, 1:8, 9:21 | ✅ exclusive | ⚠️ crop from 9:16 |

## Legacy appendix (condensed — use only if user explicitly picks)

| Model | Syntax | Best for |
|---|---|---|
| Midjourney | Dense phrases + `--ar --style raw --stylize --no --cref/--cw --sref`; ≤~120 words | Max aesthetics, portraits, product heroes |
| SDXL / Flux | Tags + `(w:1.2)`, CFG/steps/sampler; Flux prefers natural-first | Local control, inpaint, LoRAs, custom characters |
| Ideogram | Verbatim text spec + placement + Magic Prompt | Latin typography posters/logos |
| Adobe Firefly | Plain prompt + Generative Fill flow | Commercial-safe assets, Photoshop integration |
