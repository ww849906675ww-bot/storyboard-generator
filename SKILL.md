---
name: storyboard-generator
description: "Generate professional cinematic storyboard images via gpt-image-2. Use the director template from Douyin."
version: 2.1.0
author: Hermes Agent (橙子)
tags: [storyboard, gpt-image-2, image-generation, film, pre-production]
---

# Storyboard Generator

Generate professional cinematic storyboard images using gpt-image-2 on ToAPIs. Two templates available: full director layout and simple panel-only layout.

**Cost**: 3 credits per image.

## Trigger

When the user wants to create a storyboard (故事板/分镜).

## Workflow

### Step 1: Gather requirements

Ask the user:
- Story concept / scene description
- **Template choice:**
  - **A** = Full director layout (project bar, characters, scene design, 8 shots, notes) — 16:9 only
  - **C** = Standalone Character Bible Image — clean multi-view reference for production use
- Style (中国风玄幻, 赛博朋克, 日系动漫, 商业广告, etc.)
- Any specific character descriptions

### Template identification rules

- If the user says "角色圣经图" / "圣经图" / "三视图" / "角色参考图" / "全方位角色板" → use **Template C**
- If the user says "故事板" / "分镜" / "导演版" → use **Template A**

### Step 2: Write the optimized storyboard prompt

**Template A: Professional Director's Storyboard (16:9, full layout)**

```
A 16:9 horizontal professional film director pre-production storyboard in Chinese. Clear grid layout, modular typography. Real cinematic/commercial photography feel — NOT comic style, NOT rough sketches.

Layout structure from top to bottom:

1. TOP PROJECT BAR: Include project title | genre | duration | shot count | character count | scene count | overall mood | constraints. Clean information bar style.

2. CHARACTER REFERENCE ZONE: Main characters shown in front view, side view, back view, close-up portrait, natural pose. Include clothing details, hairstyle, temperament notes. Photography style, consistent across all views.

3. SCENE DESIGN ZONE: Main scene environment, key props, spatial relationships, top-down schematic view with camera positions and movement routes marked with arrows. Blueprint/architectural reference style.

4. STORYBOARD ZONE: 8 numbered shots in a grid. Each shot panel includes: shot type label | camera movement | visual description | character action | emotion | brief dialogue/narration in Chinese | lighting notes. Shots varied and not similar. Character/clothing/scene/prop consistency across panels.

5. BOTTOM NOTES ZONE: Lighting, mood keywords, style description, audio notes, cinematography notes. Clean typographic footer.

Rules: 15-second short film default. 8 shots default. All text in Chinese. Auto-fill details reasonably. No camera equipment visible in shots. Professional film pre-visualization quality, 2K.
```

**Template C: Standalone Character Bible Image (16:9, clean reference)**

This is NOT a creative design sheet with expressions and action poses. It's a production reference tool — the character equivalent of a prop master's catalog photo. The goal is a clean, stable, neutral image that can be fed as `reference_images` to lock character appearance across all future storyboards and video generations.

```
A clean 16:9 horizontal character reference sheet / model sheet for film production. Photorealistic, neutral studio lighting, plain light gray background. NOT a creative design sheet — this is a production reference tool.

Layout: 4 equal panels in a horizontal row, clean separation:
- Panel 1 (left): Front view, full body, standing straight, neutral pose, arms at sides
- Panel 2: Side profile (right-facing), full body, neutral
- Panel 3: Back view, full body, neutral
- Panel 4 (right): Close-up portrait, shoulders up, neutral expression, direct gaze

Character: [DETAILED description: name, age, build, face, hair, skin, clothing top-to-bottom, accessories, posture].

All four panels show the EXACT same character with EXACT same clothing, hairstyle, and proportions. Zero variation across panels. Clothing must be identical in cut, color, fit, and condition. Hair must be identical in style, length, and color.

Style: Professional film pre-production quality, photorealistic, like a costume department reference photo. No text labels needed. No expressive poses. No props beyond character's own accessories. No background detail.
```

**When to use Template C vs. Template A's Character Reference Zone:**
- Template C → standalone, clean, optimized for `reference_images`. Generate before any storyboards are made. Each major character gets one.
- Template A's Character Reference Zone → embedded in the first storyboard, quick-and-dirty. Acceptable if you're only doing one segment.

**For multi-segment productions, always generate standalone bible images (Template C) first.**

Do NOT generate until user says yes (行/生/可以).

## Multi-Segment Production (AI Drama Series)

When the user wants to produce a multi-segment AI film/short drama:

### Character Bible System

Two tiers of character reference, in order of preference:

**Tier 1: Standalone Bible Image (recommended for multi-segment)**

Use **Template C** to generate a clean standalone character bible image for each major character BEFORE any storyboards. This is a clean front/side/back/portrait reference optimized for `reference_images`.

1. Generate bible images for all main characters via Template C
2. For every storyboard generation (Template A), include the bible image as `reference_images`
3. For every video generation (Seedance 2.0), include the bible image as `reference_image`

**Tier 2: Storyboard-extracted Bible (acceptable for single-segment)**

The first storyboard's CHARACTER REFERENCE ZONE doubles as the bible.

1. **Generate Segment 1 storyboard** — save the character reference zone as the "bible image"
2. **For every subsequent segment**, include the bible image as `reference_images` to lock character appearance
3. **For every video generation (Seedance 2.0)**, also include the bible image as `reference_image`

**Important: do NOT confuse a "character design sheet" (busy, multi-expression, action poses, detail callouts) with a "bible image" (clean, neutral, three-view, reference-only).** When the user says "圣经图" or "角色参考图", they want the clean reference — use Template C, not a creative design sheet.

**However**, the user also frequently asks for "全方位角色板" or "角色设计板" (like the 阿鸡 and 肥婶 designs generated in 2026-05-11). These are rich creative design sheets with:
- Multi-angle: front, side, back views
- Expression gallery: 3-4 different facial expressions
- Action poses: dynamic movement shots
- Detail callouts: accessories, weapons, clothing details
- Info panel: character name, age, height, weapon, personality keywords

These design sheets are NOT Template C and are NOT useful as `reference_images`. They're for creative visualization and discussion. When the user says "全方位角色板" or references 阿鸡/肥婶, generate a rich design sheet — NOT Template C.

### First-Frame / Last-Frame Bridging

Seedance 2.0 supports `first_frame` and `last_frame` roles for seamless stitching:

| Segment | first_frame | last_frame |
|---------|-------------|------------|
| Video 1 | Storyboard 1 opening shot | Storyboard 1 closing shot |
| Video 2 | **Video 1 last_frame URL** | Storyboard 2 closing shot |
| Video 3 | **Video 2 last_frame URL** | Storyboard 3 closing shot |
| Video 4 | **Video 3 last_frame URL** | Storyboard 4 closing shot |

The last frame of each video becomes the first frame of the next — zero jump cuts.

### Assembly

Drag all video segments into 剪映/CapCut in order. The first-frame/last-frame bridging means no visible seams. Add crossfade transitions for polish.

**Cost for 1-minute production (4 × 15s)**

| Item | Qty | Unit Cost | Total |
|------|-----|-----------|-------|
| Storyboard images | 4 | ~¥0.2 | ~¥0.8 |
| Seedance 2.0 videos | 4 | ~¥35 | ~¥140 |
| Bible image (Template C) | 1 | already incl | — |
| **Total** | | | **~¥140** |

Notes: Pricing depends on API provider. gpt-image-2 via weelinking (sync, fast) is the active provider; Seedance via ToAPIs if needed.

## Copyright & Ethics

- **NEVER use celebrity names or likenesses** (周星驰, 成龙, etc.) in character descriptions. Create original characters.
- When user mentions a specific film/series as style reference (e.g., "周星驰功夫那种"), extract the visual style only — do not replicate the characters.
- Replace celebrity-inspired characters with original names, clothing, and features while preserving the genre/style.

## Pitfalls

### Step 4: Generate via image provider

Use the `toapis-image-generation` skill for actual generation — it knows the current provider (weelinking sync or ToAPIs async), size formats, and delivery method. Load it with `skill_view(name='toapis-image-generation')` before generating.

Quick reference for current provider (weelinking, sync mode):
```bash
python3 /tmp/hermes_gen.py "...prompt..." --size "16:9"
```
30-60 seconds, direct download with retry. If upstream fails, retry once.

**Always deliver images via `send_message` to Feishu DM** — MEDIA tags in chat are unreliable.
**Always show prompt to user and wait for approval before generating.**

## Pitfalls

- **ALWAYS show the prompt before generating.** User confirmation is mandatory.
- **6-8 panel complex storyboards can take 3-5 minutes to generate.**
- **Template A is very complex** — may lose detail in 2K. Accept imperfection.
- **Chinese text in images is unreliable** — model may garble characters. Check result.
- **Character consistency across 8 panels is hard** — gpt-image-2 may vary details.
- **Cost**: 3 credits per image.
- **Design sheet ≠ Bible image.** If the user asks for "圣经图" or "角色参考图", generate a clean Template C (front/side/back/portrait, neutral pose). Do NOT generate a busy creative design sheet with expressions, action poses, and detail callouts — those are useless as `reference_images`.
