<div align="center">

# 🎨 iDesign Prompt Engineer

**A Claude Skill implementing the iDesign course method — from vague idea to complete, copy-paste-ready AI image prompts with a single quiz message.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-orange.svg)](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview)
[![Persian + English](https://img.shields.io/badge/Lang-FA_%2B_EN-blue.svg)](#-راهنمای-فارسی)

[English](#english) · [فارسی](#-راهنمای-فارسی) · [Examples](examples.md) · [Skill](SKILL.md)

</div>

---

## English

### What is this?

**iDesign Prompt Engineer** is a plug-and-play Skill for Claude that implements the
**iDesign course method by Sina Immani** — faithfully, slide by slide:

- 📜 **The doctrine**: Law of One (WHAT→WHERE→HOW→LOOK) · 10-step chain ·
  14-step magic formula · 5 mode shortcuts (Simple / Portrait / Product / Poster / Cinematic)
- 📚 **Full vocabulary banks**: 35 mediums · 40 poses · 18 shots · 20 compositions ·
  16 perspectives · lenses + aperture + DoF · 46 lights · 20 atmospheres · 60 design styles ·
  20 color grades · 65 materials · Negative-prompt bank
- 🎯 **One-message quiz** mapped to the formula steps, with smart defaults (`D` = accept all)
  and bank-number answers (`style 47`, `grade 3`)
- 🖼️ **Create + Edit**: images from scratch and prompts for editing uploaded photos
- 🤖 **Model-aware output** (practical appendix): **Nano Banana 2.1**, **GPT Image 2.6 (Flare/Sunburst)**, plus Midjourney/SDXL/Flux/Ideogram/Firefly
- ⚡ **Token-optimized**: progressive disclosure — Claude loads only the banks the mode needs

### Slide-fidelity map

| Slides | Skill section |
|---|---|
| p01 Law of One, p02 10-step chain | `references/idesign-chain.md` §1–2 |
| p46 14-step formula + Negatives + KTM example | `idesign-chain.md` §3/§6, `vocab-look.md` negatives |
| p47 shortcuts + 13-question breakdown | `idesign-chain.md` §4, `examples.md` |
| p03 mediums · p05–07 poses · p08–10 shots · p12–13 compositions · p14–15 perspectives | `references/vocab-core.md` |
| p17 lenses · p18 aperture · p19 DoF · p21–25 lights | `references/vocab-camera-light.md` |
| p27–28 atmospheres · p30–33 styles · p35–36 grades · p38–45 materials | `references/vocab-look.md` |
| Model syntax · edit recipes | `models.md` · `edit-playbook.md` (marked **extensions** — the slides are model-agnostic) |

### Install

```bash
# Copy the skill folder into your skills directory, e.g.:
cp -r idesign-prompt-engineer ~/.claude/skills/
# (Claude Desktop / claude.ai → Settings → Skills → upload the folder)
```

Manual: paste `SKILL.md` as project instructions, keeping the `references/` files alongside it.

### Usage

1. Describe what you want — with or without an uploaded image:
   - *"A cinematic scene of a KTM motorcycle"* → CINEMATIC mode (the slides' own recipe)
   - *"Sale poster for sneakers, IG post"* → POSTER mode
   - [photo] + *"turn the background into a sunset beach"* → EDIT mode
2. Answer the **single quiz message** in one line (`1B 2A 3-…`, `D` for defaults, or bank numbers like `grade 3`).
3. Copy-paste the delivered bracket-style prompt + Negative line. Done.
4. Iterate with `PATCH: <change>` — no re-quiz, ever.

### Output shape (every time)

```text
🎯 FINAL PROMPT (copy-paste, 14-step order)
🚫 NEGATIVE (p46 categories)
⚙️ SETTINGS (mode · model · size · preserve/strength)
📝 NOTES (max 3) · 🔁 VARIATIONS (2 one-liners)
```

### Who is it for?

Anyone creating or editing images with AI: designers, marketers, shop owners,
content creators, photographers — especially Persian-speaking users (full FA quiz support).

### Credits

- **Creator:** [Arsalan Afshar](https://github.com/ArsalanAfshar)
- **Method:** the *iDesign* course by **Sina Immani** (faithful slide-by-slide implementation)
- License: MIT — free for personal and commercial use.

---

## 🇮🇷 راهنمای فارسی

### این اسکیل چیه؟

**iDesign Prompt Engineer** یه اسکیل آماده برای Claudeـه که **متد دوره iDesign آقای سینا ایمانی**
رو اسلایدبه‌اسلاید پیاده می‌کنه — نه یه چیز الهام‌گرفته‌ی کلی:

- 📜 **دکترین**: قانون واحد (WHAT→WHERE→HOW→LOOK) · زنجیره ۱۰ مرحله‌ای ·
  فرمول جادوی ۱۴ مرحله‌ای · ۵ میانبر حالت (ساده / پرتره / محصول / پوستر / سینمایی)
- 📚 **بانک کامل واژگان دوره**: ۳۵ مدیوم · ۴۰ پوز · ۱۸ نما · ۲۰ ترکیب‌بندی ·
  ۱۶ پرسپکتیو · لنز + دیافراگم + عمق میدان · ۴۶ نور · ۲۰ اتمسفر · ۶۰ سبک ·
  ۲۰ کالرگریدینگ · ۶۵ متریال · بانک نگاتیو پرامپت
- 🎯 **کوئیز تک‌پیامی** منطبق بر مراحل فرمول؛ با `D` همه پیش‌فرض‌ها، یا با شماره بانکی
  جواب بده (مثل `سبک ۴۷` یا `گرید ۳`)
- 🖼️ **ساخت + ادیت**: هم ساخت عکس از صفر، هم پرامپت ادیت برای عکس آپلودشده
- 🤖 **خروجی متناسب با مدل** (ضمائم کاربردی): **Nano Banana 2.1** ،**GPT Image 2.6 (Flare/Sunburst)** و ضمیمه Midjourney/SDXL/Flux/Ideogram/Firefly
- ⚡ **بهینه در توکن**: فقط بانک‌های موردنیاز هر حالت لود می‌شن

### نصب

```bash
cp -r idesign-prompt-engineer ~/.claude/skills/
# یا در Claude Desktop / claude.ai از Settings ← Skills پوشه رو آپلود کن
```

### روش استفاده

1. خواسته‌ت رو بنویس — با عکس یا بدون عکس:
   - «یه صحنه سینمایی از موتور KTM» ← حالت سینمایی (همون رسپی اسلایدها)
   - «پوستر فروش ویژه کفش برای پست اینستا» ← حالت پوستر
   - آپلود عکس + «بک‌گراند رو ساحل غروب کن» ← حالت ادیت
2. به **تک‌پیام کوئیز** در یک خط جواب بده: `1B 2A` یا `D` یا شماره بانکی (`گرید ۳`)
3. پرامپت آماده (به‌سبک براکتی p46 + خط نگاتیو) رو کپی کن. تمام!
4. اصلاح بدون کوئیز مجدد: `PATCH: <تغییر>`

### ⚠️ نکته متن فارسی داخل عکس

هیچ مدل تصویری‌ای (از جمله Nano Banana 2.1 و GPT Image 2.6) متن فارسی/عربی رو قابل‌اعتماد رندر نمی‌کنه. اسکیل با فضای منفی (ترکیب‌بندی شماره ۳ دوره) جای متن رو
تمیز رزرو می‌کنه تا در Canva/Figma/Photoshop اضافه‌اش کنی.

### سوالات پرتکرار

| سوال | جواب |
|---|---|
| دقیقاً از روی دوره‌ست؟ | بله — جدول انطباق اسلایدها بالاست؛ فقط سینتکس مدل‌ها و رسپی‌های ادیت «ضمیمه» مشخص شدن |
| بدون آپلود عکس کار می‌کنه؟ | بله، ۶ حالت ساخت از صفر داره |
| حوصله جواب ندارم؟ | فقط `D` بفرست |
| پرامپت فارسی می‌ده یا انگلیسی؟ | کوئیز فارسی، خودِ پرامپت انگلیسی (مدل‌ها انگلیسی رو بهتر می‌فهمند) |

### سازنده

- **سازنده:** [ارسلان افشار](https://github.com/ArsalanAfshar)
- **متد:** دوره *iDesign* آقای **سینا ایمانی** (پیاده‌سازی وفادار اسلایدبه‌اسلاید)
- لایسنس MIT — آزاد برای استفاده شخصی و تجاری.

---

<div align="center">

**اگه به کارت اومد، به ریپو ⭐ بده!**

One quiz · Zero missing pieces · 100% iDesign.

</div>
