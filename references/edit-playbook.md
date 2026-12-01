# Edit Playbook — EXTENSION (the slides are generation-focused; these recipes apply the same chain vocabulary to photo edits)

EDIT mode: describe the CHANGE through chain steps + anchor the unchanged. Always state Preserve-list + Strength in SETTINGS.

## Universal rules

1. Default preserve = face/identity + clothing + pose unless quiz says otherwise.
2. Name the tool-path in NOTES: Nano Banana 2.1 (refs + mask, multi-turn), GPT Image 2.6 Sunburst (markup/mask + saved refs), legacy: MJ Vary/--cref, SDXL inpaint, Photoshop Generative Fill.
3. Never promise pixel-perfect identity from text alone — state the closest achievable ladder.

## Identity ladder (pick highest available)

1. Saved character refs + mask/markup edit on NB 2.1 / Sunburst (pixels outside mask untouched) — best
2. Multi-turn conversational edit (NB: ≤4 character refs · GPT: ≤16 refs) with identity re-anchored each turn
3. Legacy: MJ `--cref --cw 100`, IP-Adapter face, LoRA of the person
4. Text-only ("same face") — weakest, say so honestly

## Recipes (Preserve → Strength → Skeleton → ⚠️)

**1. Background/scene swap** — P: subject+pose+light-on-subject · S: mask/inpaint or denoise ≤0.35
`same <subject>, identical pose and outfit, now in <new environment + time>, realistic contact shadows,
relight subject to match <light-direction>, seamless edge blend, photorealistic`
⚠️ Match light direction + grade (vocab-look grades) or it looks pasted.

**2. Add element** — P: everything · S: masked inpaint
`add <object + material-# + color>, placed <position>, natural scale, soft shadow,
matching perspective (vocab-core perspectives) and lighting, photorealistic blend`
⚠️ One object per prompt; exact placement ("left foreground").

**3. Remove/cleanup** — P: everything else · S: masked fill — prompt the FILL, not the removal
`clean <surface> texture continuing naturally, no object, no trace, seamless pattern, matching grain and light`
⚠️ Power lines/watermarks: manual tools beat AI.

**4. Restyle (same content, new look)** — P: composition + subject identity · S: 0.45–0.65 / style-#
`same composition and subject, restyled as <style-# + grade-#>, keep pose and framing`
⚠️ Faces drift at high strength → add face-lock (ladder step 3).

**5. Light/grade fix** — P: all geometry · S: low / instructive edit models
`same photo, relight: <light-# from side>, <grade-#> grade, fix exposure, recover shadows,
natural skin tones, everything else identical`
⚠️ Dull originals need subtle strength or artifacts bloom.

**6. Beauty retouch** — P: identity 100% · S: minimal
`same face identical features, natural skin texture with pores, remove blemishes, even tone,
keep face shape and moles, no plastic look, no face slimming, no eye enlargement`
⚠️ The last three forbids are mandatory — models default to them.

**7. Expression/pose tweak** — P: identity + scene · S: masked region
`same person and scene, change only <mouth: gentle smile / arms crossed>, natural anatomy, matching light`
⚠️ Hands = highest fail rate; keep hands out of frame or accept retries.

**8. Outfit change** — P: face + pose + scene · S: masked garment region
`same person, same pose, wearing <garment + fabric material-# + color + fit>, natural folds,
realistic fabric physics, matching scene lighting`

**9. Product scene swap** — P: product shape + label zone · S: mask outside product
`same <product> identical shape and label position, now on <new set + environment>,
studio lighting <light-#>, realistic reflections/shadows, premium commercial photo`
⚠️ Logos redraw wrong → keep logo small/angled or composite manually.

**10. Text/label fix** — ⚠️ AI re-renders text unreliably: inpaint a CLEAN blank label, add real text in
Photoshop/Canva. If must try: Sunburst/NB 2.1 + verbatim spec + expect 3+ retries. Persian text → manual only.

**11. Extend/outpaint** — P: original pixels locked
`extend scene beyond <edges>: continue <ground/wall/sky> with matching perspective, light and grain,
no new subjects, no duplicated <subject>`
⚠️ Watch for duplicated people/objects at seams.

**12. Upscale/enhance** — not a prompt job: Topaz/Flux-Upscaler/SDXL-Ultimate. Prompt add-on only:
`high-resolution detail pass, natural texture, no oversharpening halos, no plastic skin`
⚠️ Never "enhance" ID documents — say why.

**13. Photo → vector/logo/cartoon** — P: 2–3 locked traits (colors, pose, feature) repeated verbatim
`<style-# flat vector logo>, simplified shapes, max 3 colors <HEX>, bold silhouette readable at 32px,
no gradients, no photo texture`

**14. Combine two images** — P: subject A + subject B identity
`person A (ref1) and person B (ref2) together in <scene>, consistent scale, shared lighting <direction>,
single coherent photo, natural interaction`
⚠️ Faces blend — use per-face refs (NB: up to 4 character refs / GPT: saved refs per face) or composite manually.

## When NOT to use AI (NOTES + manual path)

Exact logo redraw · official documents/IDs · long readable in-image paragraphs ·
Persian/Arabic display text · pixel-exact brand assets · real-person deepfakes (refuse).
