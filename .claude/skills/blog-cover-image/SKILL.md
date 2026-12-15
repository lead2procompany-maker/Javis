---
name: blog-cover-image
description: "Create 800×500 (8:5) split-screen editorial blog cover banners from a supplied article title and product reference image using 3-tier Vietnamese typography, product-extracted colors, and rotatable geometric dividers."
group: Marketing
updated: '2026-12-15'
---

# Blog Cover Image (8:5 Split-Screen Editorial Standard)

Create a publication-ready `800×500 px` (`8:5` landscape) blog cover banner whenever an article title and product reference image are provided. Follow the master specification in `wiki/cong-thuc-tao-anh-bia-blog-gemini-style.md`.

## Inputs and assumptions

- Require the article title and at least one verified product reference image (white-background 2Pro reference preferred).
- Break the title into **3 concise visual tiers** (preserving exact Vietnamese meaning and spelling):
  1. **Tier 1 (Hook / Action Phrase)**: Bold ALL CAPS (`"CÁCH CHỌN..."`, `"1 THÙNG..."`).
  2. **Tier 2 (Core Product / Keyword)**: Bold ALL CAPS in a high-contrast accent color (`"TROLLEY PHÙ HỢP"`, `"DỤNG CỤ VỆ SINH"`).
  3. **Tier 3 (Supporting Context / Spec)**: Sentence-case bold/medium text inside a contrasting solid ribbon strip or rounded pill (`"chuẩn 5S"`, `"500ml và 880ml"`).
- Keep product packaging, logo, color, proportions, and real-life `1:1` scale faithful to the reference. Do not invent product claims, prices, or promotional badges.

## Visual & Diversity Rules

- **Split-Screen Layout (42–46% Left / 54–58% Right)**:
  - **Left Panel**: Flat graphic editorial panel (NOT frosted glass). Rotate through **4 geometric divider styles** across consecutive articles so no two consecutive covers look alike:
    - **A**: Angled Diagonal Cut (10–18° slant, optional subtle folded ribbon)
    - **B**: Organic Curved Wave + subtle corner blobs
    - **C**: Layered Horizontal Ribbon Strips + soft feather blend
    - **D**: Clean Vertical Split + narrow left-edge accent bar & thin hairline rules
  - **Micro-Details**: Include subtle hairline divider rules (`1–2px`) and `2–3` minimalist stroke-only line-art icons related to the topic in clean corners. Generous safe margins (`>= 45px`).
  - **Product-Extracted Color Palette**: Extract dominant + accent colors directly from the attached product reference, paired with high-contrast dark neutrals (`#0F2A3D`, `#134B32`, `#232B32`, `#5D2614`) or warm cream (`#F5EFE6`). Never repeat the same generic navy template on every post.
- **Right Side (Realistic Photography)**:
  - Eye-level or slight 3/4 candid editorial shot (`50mm`, `f/1.8`, `~5500K` natural daylight, soft natural shadows, authentic Vietnamese B2B/commercial setting). Avoid top-down bird's-eye angles unless explicitly requested.
  - Maintain `1:1` real-life scale relative to staff/hands/furniture. Enforce strict human anatomy rules (`=2` hands, `=2` feet, `5` fingers, single natural action) or use a clean still-life / hands-only composition for complex metal frames.

## Quality check and handoff

- Inspect every output via `javis_describe_image` before delivery: verify accurate Vietnamese diacritics across all 3 tiers, crisp split-screen hierarchy, product-matched colors, `1:1` product fidelity & scale, and zero gibberish text or anatomy defects.
- Export final asset via ImageMagick to exact `800×500 px` (`8:5`), `WebP`, `< 60 KB`.
