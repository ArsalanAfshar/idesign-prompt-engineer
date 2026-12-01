# Quiz Bank — iDesign Prompt Engineer (mapped to p47 shortcuts)

Single-message quiz. Pick CORE + one MODE SET. Total ≤ 8 questions.
Notation: `★` = recommended default (pre-fill from context). `D` = all ★.
`/N` after an option = bank number — user may answer with ANY bank number
(e.g. `سبک ۴۷`, `نور ۴`, `گرید ۳`). `Z` = custom (always allowed).
Render in the user's language; keep numbers + letters stable (`1A 2C …`).

## Answer-code parser

- `D` / `defaults` / `پیش‌فرض` / `همه` → all ★.
- `1B 2A 3-متن` → per-question pick; text after `-` = custom.
- Bank-number answers (`3-سبک47`, `نور ۱۵`) override the letter for that question.
- Missing numbers → ★ silently. Persian digits/letters accepted (`۱ب` = `1B`).
- Unparseable → ★ + one-line note. Never re-ask a full round.

---

## CORE (always 3)

**C1. Mode?** *(omit if 100% clear from request — pick silently)*
A) ★ Simple · B) Portrait · C) Product · D) Poster · E) Cinematic · F) Full 14-step

**C2. Medium (p03)?**
A) ★ Photo / Photorealistic `medium-1` · B) Cinematic still `medium-22` · C) 3D render `medium-6` · D) Illustration `medium-2` · (any 1–35 by number)

**C3. Output size / aspect?** *(practical — not in slides)*
A) ★ Square 1:1 · B) Portrait 4:5 (IG post) · C) Story 9:16 · D) Wide 16:9 (banner/cover)

**C4. Target model?** *(practical — ask only if unknown; else ★ = Nano Banana 2.1)*
A) ★ Nano Banana 2.1 (all-round + editing) · B) GPT Image 2.6 Sunburst (design/text-heavy) · C) GPT Image 2.6 Flare (fast drafts) · D) Other (MJ/SDXL/Flux…)

---

## SIMPLE — Subject + Environment + Lighting + Style (pick 2–3)

**S1. Subject?** → Open one-liner (who/what, count, key attributes). Never leave empty.
**S2. Environment?** → Open one-liner (place + time of day).
**S3. Lighting?** A) ★ Soft natural `light-1/3` · B) Golden hour `light-4` · C) Cinematic moody `light-cine-6` · D) Neon `light-13`
**S4. Style?** A) ★ Photorealistic · B) Cinematic `style?→grade-1` · C) Minimalist `style-1` · D) By number (1–60)

## PORTRAIT — Subject + Appearance + Pose + Camera + Lens + Lighting + Style (pick 4–5)

**T1. Subject/appearance?** → Open: gender, age range, look, wardrobe (only what user gives).
**T2. Pose (p05–p07)?** A) ★ Front standing `pose-1` · B) 3/4 standing `pose-2` · C) Sitting `pose-11` · D) By number (1–40)
**T3. Camera + lens?** A) ★ Medium shot + 85mm `shot-16/lens-5` · B) Close-up + 85mm `shot-17` · C) Full shot + 35mm `shot-15/lens-3` · D) Custom combo
**T4. Lighting?** A) ★ Soft window `light-p-20` · B) Rembrandt `light-15` · C) Golden hour `light-4` · D) By number
**T5. Style?** A) ★ Photorealistic editorial · B) Cinematic `grade-1` · C) Beauty high-key `light-p-17` · D) By number (1–60)

## PRODUCT — Product + Materials + Environment + Composition + Camera + Lighting + Color + Commercial (pick 4–5)

**P1. Product + materials?** → Open: what + color + material bank numbers (1–65), e.g. `glass-23 + chrome-19`.
**P2. Environment?** A) ★ Studio podium, infinite gradient · B) Lifestyle in-use · C) Luxury dark + reflections · D) Open custom
**P3. Composition + camera?** A) ★ Centered hero + 3/4 view `comp-1/shot-2` · B) Rule of thirds + eye level `comp-2/shot-1` · C) Top-down flat-lay `comp-12/shot-9` · D) Custom
**P4. Lighting?** A) ★ Soft studio high-key `light-p-17` · B) Dramatic low-key `light-p-16` · C) Golden rim `light-8` · D) By number
**P5. Color grade?** A) ★ Natural balanced · B) Luxury black-gold `grade-20` · C) Cinematic `grade-1` · D) By number (1–20)

## POSTER — Subject + Message/Text + Composition + Typography + Style + Color + Lighting + Output (pick 4–5)

**B1. Placement (locks ratio)?** A) ★ IG post 4:5 · B) Story 9:16 · C) Wide 16:9 cover · D) Square 1:1
**B2. Headline (verbatim + language)?** → Open exact words. ⚠️ Persian script → no reliable model support; default = clean space + text-added-later plan (Latin ≤5 words: Sunburst/NB handle well).
**B3. CTA / sub-elements?** A) ★ None · B) Short CTA (verbatim) · C) Price/badge · D) Logo space reserved
**B4. Composition?** A) ★ Negative space top for headline `comp-3` · B) Centered hero `comp-1` · C) Z-layout `comp-18` · D) Custom
**B5. Style + grade?** A) ★ Modern ad + vibrant `style-48/grade-8` · B) Luxury + black-gold `style-47/grade-20` · C) Minimal + clean `style-1` · D) By numbers
**B6. Lighting?** A) ★ Studio clean · B) Cinematic `grade-1` · C) Neon `grade-14` · D) By number

## CINEMATIC — Subject + Action + Environment + Composition + Camera + Lens + Lighting + Atmosphere + Grade (pick 4–5)

**N1. Subject + action?** → Open one-liner (who + doing what).
**N2. Environment + atmosphere?** A) ★ Night city + foggy `atmo-1` · B) Mountain road + sunset `atmo-15` · C) Rainy street + reflections `atmo-6` · D) Custom + atmo number (1–20)
**N3. Composition + camera + lens?** A) ★ Hero + low angle + 35mm (KTM recipe) `comp?shot-13/shot-5/lens-3` · B) Wide cinematic + aerial `comp-11/shot-14` · C) Symmetry + eye level `comp-4/shot-1` · D) Custom
**N4. Lighting?** A) ★ Cinematic + rim `light-cine-6 + light-8` · B) Golden hour `light-4` · C) Neon night `light-cine-5` · D) By number
**N5. Grade?** A) ★ Teal & Orange `grade-3` · B) Cinematic `grade-1` · C) Moody `grade-7` · D) By number (1–20)

## FULL 14-step — for "everything / maximum detail" (pick 5–6)

Ask S1(subject) + T2(pose if person) + P1(materials if object) + N3(camera block) + N4(lighting) + N5(grade) + atmosphere pick. Assemble all 14 in order.

## EDIT (extension) — image attached (pick 3–4 after intake)

**E1. Edit type? (multi-pick `1AB`)** A) Background/scene swap · B) Add element · C) Remove/cleanup · D) Restyle (same content, new style number)
**E2. Preserve? (multi-pick, ★ = face+identity)** A) ★ Face/identity · B) ★ Clothing/pose · C) Light+grade mood · D) Everything except target
**E3. Strength?** A) ★ Natural blend (same-photo feel) · B) Bold transformation · C) Full re-imagination
**E4. Framing?** A) ★ Keep original · B) Re-crop (ratio?) · C) Extend/outpaint · D) Enhance details only

## DEFAULTS TABLE (`D`)

| Item | SIMPLE | PORTRAIT | PRODUCT | POSTER | CINEMATIC | FULL |
|---|---|---|---|---|---|---|
| Medium | Photo-1 | Photo-1 | Photo-1 | Graphic-7 | Cinematic-22 | Photo-1 |
| Ratio | 1:1 | 4:5 | 1:1 | per placement | 16:9 | 1:1 |
| Lighting | Soft-1 | Window-20 | High-key-17 | Studio clean | Cine+Rim | Cine+Rim |
| Style/Grade | Photoreal | Editorial | Commercial | Modern-48/Vibrant-8 | KTM recipe | KTM recipe |
| Text | None | None | None | Headline+space | None | None |
