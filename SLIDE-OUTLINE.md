---
type: workshop-slide-outline
workshop: workshop-20260515-ftu2-ai-design-thinking
session: talk
status: built-shipped
created: 2026-05-13
updated: 2026-05-13
duration_on_stage: 45 min (Part A 30 min · Part B 15 min)
duration_content_built: ~59 min — 14 min over budget, Tony paces/skips live
target_count: 24 slides total (cover + intro-me + agenda + 13-slide Part A + bridge + 3-slide Part B + close)
build_skill: frontend-design
slides_html: slides.html (2100+ lines, semantic ids, presenter chrome ported from workshop-20260504/session-2)
brand: FTU2-respectful — FTU institutional red (#cc0000, scraped from ftu.edu.vn) as primary accent; subtle red-to-warm-white gradient backgrounds on keystone slides (1, 3, 10, 15, 18, 19, 21, 24); charcoal text on warm off-white; red as accent only, never as background flood.
title: AI × Đổi mới sáng tạo trong doanh nghiệp — 14 case + bản đồ phiên dịch sang Tư duy thiết kế
design_principles:
  - one idea per slide (honored strictly)
  - speaker notes ≠ slide content (script in .stage-strip, audience sees idea + image)
  - image-rich on Part A (7 editorial-academic illustrations); Part B intentionally image-light (CSS structure carries it)
  - 22pt minimum body, breathing room, generous whitespace
  - presenter chrome: Esc/G = grid · S = stage toggle · F = fullscreen · arrows/space = nav · @media print
  - PhD audience at top VN business school — every slide earns the room
  - 5 credibility moves baked in (see below)
  - NO real client names — anonymized (Hồ Tràm/Maia internal/Vy/SellKit stripped); "Maia Villa landing page" retained on C9 only because it's a PUBLIC URL faculty will scan live
  - Visual demos prioritized for Cat 3 (Marketing/Truyền thông is Dung's bộ môn's strongest visual mảng)
honors_both_dung_asks:
  - "Ứng dụng AI cho đổi mới sáng tạo trong Marketing hay HRM" (round 1, May 6)
  - "Ứng dụng AI cho design thinking trong các hoạt động của DN" (round 2, May 12)
five_credibility_moves:
  - Q4 honest moment — admit Q4 is mostly BI-tools, AI minor (meta-view slide 19)
  - X1 off-map sales quote — admit AI is sometimes the wrong answer (slide 17)
  - HRM synthetic framed upfront — "data mình tự tạo, không phải khách thật" (slide 15)
  - AI-không list (5 capabilities AI doesn't have) — second column of slide 18
  - "Có khi answer là KHÔNG dùng AI" — reinforced in slide 24 takeaways
---

# FTU2 Workshop — AI × Đổi mới sáng tạo trong DN · Slide Outline (final · built)

> **Status:** ✓ slides.html built (24 slides) · ✓ 7 images generated via Codex / image-gen skill · ✓ Tony intro avatar + profile.md saved to assets/ · ⏳ 8 video clips pending (4 from BĐS workshop tomorrow, 2 from Maia public deck, 2 for Part B) · ⏳ Discord QR pending.
>
> **Title:** *"AI × Đổi mới sáng tạo trong doanh nghiệp — 14 case + bản đồ phiên dịch sang Tư duy thiết kế."* Phrase chosen to honor both of Dung's asks at once (innovation framing R1 + DT translation R2).
>
> **Timing reality:** Content built = ~59 min. On-stage budget = 45 min. **14 min of pace-skip room** — Tony decides live which Cat 3 demos to deep-dive vs skim based on audience energy. The 4 visual demos in Cat 3 (C3 handbook, C9 landing, C10 image-chain, C11 video reel) are the most flex-able — any one can be cut to 60-90s without breaking the arc.
>
> **Intellectual architecture — 3 nested teaching artifacts:**
> 1. **Atomic layer (slide 18):** 12 năng lực AI (7 có + 5 không) — primary screenshot, the lens
> 2. **Spatial layer (slide 19):** 2×2 work-shape × DT-stage — practical companion to the lens
> 3. **Procedural layer (slide 21):** 3-skill pipeline (`/me` + `/jobs-to-tasks` + `/task-extractor`) — Track B keystone, how to apply the lens to your own work
>
> Cases (slides 4–17) = evidence the lenses work in real DN. VinUni + NotebookLM (slides 22, 23) = worked examples of the pipeline applied. Two credibility moves (Q4 honest + X1 off-map) prove the lens admits its boundary.
>
> **Why this matters for FTU faculty:** breaks the "case-by-case copy" mental model. Faculty walk away with **3 transferable artifacts** (lens + spatial map + pipeline) — they go find/build new cases in their own work, ahead of students, not behind.

## Visual system

> Built via **`frontend-design` skill**. Bespoke visual layer; presenter chrome ported from `workshop-20260504/session-2/slides/slides.html` and adapted for semantic ids (`slide-1-cover`, etc., not numeric `slide-1`).
>
> **External asset rule (now baked into creating-slide SKILL.md):** any avatar/PDF/image Tony provides outside the deck gets `cp`'d into `slides/assets/` silently, with PDF→md extraction in the same step. Reference only local paths. Decks must self-contain.

- **Palette (FTU2 institutional):**
  - **FTU red `#cc0000`** — primary accent, sparingly. Title keyword underline, ★ on Q1, deep-demo dots, mono kicker, category-card top-border, pipe-card top-border, demo-frame live-tag, me-metric top-border, agenda-col top-border.
  - **Subtle gradient** on 8 slides (1, 3, 10, 15, 18, 19, 21, 24): `linear-gradient(135deg, #fff5f5 0%, #fafaf7 60%)` — whisper, not flood.
  - Charcoal `#1a1a1a` (primary text + axis lines)
  - Mid-gray `#666666` (secondary text)
  - Off-white `#fafaf7` (default background)
  - Soft border gray `#e5e5e5` (axis ticks, dividers)
  - Reserved: NO yellow, teal, navy, or other accent — competes with red
- **Fonts:**
  - Headings: **Be Vietnam Pro** 700/800 (VN-native), fallback Arial
  - Body: Be Vietnam Pro 400/500
  - Mono: **JetBrains Mono** (kickers in red, slide-num in charcoal)
- **Layout blocks built:**
  - `hero` (slide 1 — image-led, gradient bg)
  - `intro-me` (slide 2 — avatar + tagline + lede + 4 metric chips + 4 role bullets)
  - `agenda` (slide 3 — 2-col Part A/B side-by-side, gradient bg)
  - `bigquote` (slides 17, 20 — typographic big moments)
  - `category-intro` (slides 4, 7, 10, 15 — gradient bg, mono kicker, image accent, chip case list)
  - `demo-slide` (slides 5, 8, 11, 12, 13, 14, 16 — demo-frame headline + pain-line + delta + 16:9 video frame)
  - `name-drop-grid` (slides 6, 9 — 4-up / 2-up output cards + accent image)
  - `capability-list` (slide 18 — two-column CÓ/KHÔNG, the lens)
  - `2x2-grid` (slide 19 — meta-view matrix, 14 dots + DT-stage labels per quadrant)
  - `pipeline-diagram` (slide 21 — 3-card horizontal flow, red arrows, callout box)
  - `demo-slide` for Part B (slides 22, 23 — same headline pattern, video frame)
  - `setup` (slide 24 — close, QR card, 5 takeaways)
- **Image style (Part A only):** Editorial-academic, HBR magazine cover feel. Clean line work in charcoal, single FTU red accent only when needed, on warm off-white. No faces, no Moleskine sketch. Generated 2026-05-13 via image-gen skill (Codex CLI imagegen).
- **Part B is image-light by design:** slide 21 (pipeline) is pure CSS — the diagram IS the visual. Slides 22+23 carry video clips. Slide 24 is typographic + QR card. Adding decorative images would compete with structure.

---

## Slide-by-slide map (45 min on stage · 24 slides · ~59 min content)

### Front matter — 3 slides (5 min)

| #   | Slide                                                                  | Type             | Asset                                                  | Min  | Speaker note hook (excerpt)                                                                                                |
| --- | ---------------------------------------------------------------------- | ---------------- | ------------------------------------------------------ | ---- | -------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Cover** — "AI × Đổi mới sáng tạo trong DN"                            | hero (gradient)  | Img-01 — hero-cases-and-meta.png ✓                     | 2    | Honest frame: *"Cô Dung mời mình tới chia sẻ về AI cho đổi mới sáng tạo trong DN — và cho Tư duy thiết kế..."*                |
| 2   | **Intro · Tony Bùi** — avatar + 4 metric chips + 4 roles                | intro-me         | assets/toan-avatar.jpg ✓ + assets/toan-profile-26.md ✓ | 1.5  | *"Mình điều hành 2 agency và 1 studio. Goha, Van Tay Media, Vibery. Đã train 1.000+ pros. Mang tới hệ thống thật, số thật, thất bại thật."* |
| 3   | **Agenda 45 phút** — Part A + Part B side-by-side                       | agenda (gradient)| none (CSS 2-col)                                       | 1.5  | *"45 phút, 2 phần. Part A 30 phút cases + lens. Part B 15 phút áp lens lên việc của chính anh/chị."*                          |

### Part A — cases by business function + 2 teaching artifacts · 16 slides (~37 min, target 30)

> **Pacing note:** Part A is the most over-budget half — 37 min of content into 30 min on stage. Cat 3 has 4 demos (C3 + C9 + C10 + C11) totalling 11.5 min on its own. Drop or skim any 1 of the 4 to recover 3 min; drop 2 to recover 6 min. C11 video reel is the most demo-heavy and easiest to skim ("link in Discord, anh/chị xem sau") if room energy is low. C9 landing-page-live-on-phones is the most audience-impressive — keep deep.

| #   | Slide                                                                  | Type             | Asset                                                  | Min  | Speaker note hook (excerpt)                                                                                                |
| --- | ---------------------------------------------------------------------- | ---------------- | ------------------------------------------------------ | ---- | -------------------------------------------------------------------------------------------------------------------------- |
| 4   | **Cat 1 — Vận hành & quy trình** (5 cases)                              | category-intro (gradient)  | Img-03 — cat1-ops-documents-to-dashboard.png ✓ | 0.5  | *"Mảng đầu tiên khảo sát picked. 5 case: báo cáo đại lý, hợp đồng, audit, scorecard, wiki."*                                  |
| 5   | **C1 deep demo — Báo cáo đại lý**                                       | demo-slide       | video clip (~5 min, BĐS workshop 14.05) ⏳            | 5    | *"1 dự án BĐS, 30 đại lý, mỗi tuần đống file mixed-format. Sales Admin tay 6h → AI 8 phút."*                                  |
| 6   | **Cat 1 name-drops — C2 · C5 · C7 · C8**                                | name-drop-grid   | Img-05 — cat1-namedrops-4up.png ✓                      | 2.5  | *"Cùng mảng Ops — 4 case khác. Tóm tắt nhanh."*                                                                              |
| 7   | **Cat 2 — Ra quyết định & phân tích** (3 cases)                         | category-intro (gradient) | Img-06 — cat2-streams-to-brief.png ✓          | 0.5  | *"Cả 2 anh/chị trong khảo sát đều picked. 3 case: KH brief, account brief, CRM segmentation."*                                |
| 8   | **C6 deep demo — KH brief trước cuộc gặp**                              | demo-slide       | video clip (~4 min, BĐS workshop) ⏳                  | 4    | *"Manager đọc 20 email + 15 chat + 3 PDF báo giá. 30–45 phút → 3 phút."*                                                       |
| 9   | **Cat 2 name-drops — X2 · C4**                                          | name-drop-grid   | Img-08 — cat2-namedrops-2up.png ✓                      | 1    | *"X2 account brief (1 công ty SaaS, cùng shape). C4 CRM segmentation."*                                                       |
| 10  | **Cat 3 — Sáng tạo nội dung** (4 cases, mảng visual mạnh nhất)          | category-intro (gradient) | Img-09 — cat3-content-handbook.png ✓          | 0.5  | *"R1 picked mảng này. 4 case visual: handbook · landing page · image edit-chain · video reel orchestration."*                  |
| 11  | **C3 walkthrough — KB → Sales handbook**                                | demo-slide       | output screenshots / 60s clip ⏳                      | 2.5  | *"1000 sales × 30 objection × 0 chuẩn hoá = chaos. AI đọc SOP + policy → handbook 30 trang."*                                 |
| 12  | **C9 walkthrough — Docs → Live landing page** ★ visual crowd-pleaser    | demo-slide       | live URL `20ca8800.maia-villa-agents.pages.dev` ✓     | 3    | *"Bundle docs khách → Claude Code → landing page deploy Cloudflare Pages. 1 buổi. Mở trên điện thoại trong khi mình nói."* |
| 13  | **C10 walkthrough — Image edit-chain** (visual)                         | demo-slide       | video clip (~3 min, source Maia deck slide 03/13) ⏳  | 3    | *"GPT Image 2 multi-turn: ảnh gốc + 1 lệnh đổi → đổi 1 biến, brand đứng nguyên. Chụp lại 1-2 ngày → 30s/variation."*           |
| 14  | **C11 walkthrough — 30s video reel · orchestration** (visual)            | demo-slide       | video clip (~3 min, source Maia deck slide 04/04) ⏳  | 3    | *"1 dòng brief → Claude Project điều phối Leonardo + ElevenLabs + CapCut → 30s reel ready post. 5tr/reel → ~0₫."*               |
| 15  | **Cat 4 — HRM / Tuyển dụng** (1 synthetic case)                         | category-intro (gradient) | Img-11 — cat4-hrm-cvs-shortlist.png ✓         | 0.5  | *"Case mình tự tạo synthetic, data không phải khách thật. Mục đích: show shape."* **Credibility move #3.**                  |
| 16  | **H1 deep demo — Recruiting first-pass**                                | demo-slide       | video clip (~3 min, fresh today) ⏳                   | 3    | *"50 CV → ranked shortlist + tailored interview questions cho top-5. Tay 3 ngày → AI 6 phút."*                                |
| 17  | **X1 off-map — AI KHÔNG phải đáp án**                                   | bigquote         | none (typographic)                                     | 2    | *"Founder muốn AI quoting tool. Mình framing lại — bottleneck là duyệt giá, không phải soạn. AI không sửa bước duyệt."* **Credibility move #2.** |
| 18  | **12 NĂNG LỰC AI (CÓ 7 + KHÔNG 5)** ← SCREENSHOT #1 (the lens)          | capability-list (gradient) | none (CSS two-column)                        | 4    | *"Cái mình muốn anh/chị nhớ nhất. Bên trái 7 năng lực AI có. Bên phải 5 thứ AI không. Bước 2 trong công thức 4 bước = dùng list này."* |
| 19  | **META-VIEW 2×2 + DT bridge** ← SCREENSHOT #2 (the spatial map)         | 2x2-grid (gradient) | none (CSS matrix · 14 dots placed)                  | 3    | *"12 năng lực sắp theo input/output shape. Q1 = DT Empathize→Define. Q2 = Define→Ideate. Q3 = Prototype→Test. Q4 = Implement loop. 14 case là evidence."* |

### Part B — apply the lens to teaching work · 5 slides (~16 min, target 15)

| #   | Slide                                                                  | Type             | Asset                                                  | Min  | Speaker note hook (excerpt)                                                                                                |
| --- | ---------------------------------------------------------------------- | ---------------- | ------------------------------------------------------ | ---- | -------------------------------------------------------------------------------------------------------------------------- |
| 20  | **Bridge to Part B**                                                    | bigquote         | none (typographic)                                     | 1    | *"Lecturer có 20–30 việc lặp/tuần. Mình build sẵn 3 skill để chạy quy trình 4 bước cho anh/chị."*                              |
| 21  | **3-SKILL PIPELINE** ← SCREENSHOT #3 (the procedural artifact)          | pipeline-diagram (gradient) | none (CSS · 3 cards + red arrows + callout)  | 4    | *"3 skill: /me → me.md, /jobs-to-tasks → tasks-list.md (PASS 2 challenge 6 anti-patterns), /task-extractor → task-N.md. Paste vào AI nào cũng dùng được. Discord = thư viện skill chung của bộ môn."* |
| 22  | **B2 — NotebookLM = tool cho 1 sub-step** (workflow: viết paper)        | demo-slide       | video clip (~60s, fresh today) ⏳                     | 4    | *"Sau /jobs-to-tasks, row 'viết paper' bị PASS 2 challenge — split thành 6 sub-step. NotebookLM nhúng vào sub-step 'synthesize 20 PDF' — tool cho 1 step."* |
| 23  | **B3 — VinUni: 3 skill áp end-to-end** (workflow: feedback 11 team)     | demo-slide       | video clip (~3 min, existing artifacts) ⏳            | 5    | *"/me + /jobs-to-tasks + /task-extractor áp đủ end-to-end. 1 dòng lệnh, 11 output khác nhau. Phán đoán là anh/chị; AI là leverage."* **The silent answer to rating-pressure anxiety.** |
| 24  | **Close + Discord QR** (5 takeaways)                                    | setup (gradient) | QR placeholder (generate from Discord invite) ⏳       | 2    | *"5 điều mang về: 14 case, 12 năng lực, bản đồ work-shape+DT, 3-skill pipeline, X1 off-map. Discord — buổi này không kết thúc ở đây."* |

> **Total content: ~59 min · Stage budget: 45 min · Pace-skip room: 14 min.** Cut levers (in order of cheapness): C11 video reel (-3), C10 image-chain (-3), C3 handbook (-2.5), C1 name-drops (-2.5), bridge (-0.5), Cat 3 intro (-0.3). To stay strict 45: skim 4 of these 6.

---

## Three screenshot artifacts faculty take home

1. **Slide 18 — 12 năng lực AI (CÓ 7 + KHÔNG 5)** — the lens. Atomic vocabulary for tagging any sub-task in any workflow.
2. **Slide 19 — META-VIEW 2×2 + DT bridge** — the spatial map. How the 12 năng lực distribute across input/output shape, with DT-stage labels per quadrant (Empathize → Test). 14 cases placed as evidence.
3. **Slide 21 — 3-SKILL PIPELINE** — the procedural artifact. `/me` + `/jobs-to-tasks` + `/task-extractor`. How to apply the lens to your own work.

Plus the workshop's narrative arc: Cover → Intro → Agenda → Cases (4–16) → Off-map credibility (17) → Lens reveal (18) → Spatial map (19) → Bridge (20) → Pipeline reveal (21) → Pipeline applied (22, 23) → Discord library (24).

---

## Asset status (final)

### Images — all 7 shipped ✓ (Part A only)

Generated 2026-05-13 18:55 via `image-gen` skill (Codex CLI imagegen). Editorial-academic style — HBR magazine cover feel. Total ~6.2 MB.

| Slide | File | Size | Subject |
|---|---|---:|---|
| 1 | slide-01-hero-cases-and-meta.png | 822 KB | 4 category cards → 2×2 grid with red threads |
| 4 | slide-03-cat1-ops-documents-to-dashboard.png | 1.08 MB | Mixed documents → red arrow → clean dashboard |
| 6 | slide-05-cat1-namedrops-4up.png | 956 KB | 4 output thumbnails (contract / audit / leaderboard / handbook) |
| 7 | slide-06-cat2-streams-to-brief.png | 858 KB | Email/Chat/PDF/CRM streams → red filter → 1-page brief |
| 9 | slide-08-cat2-namedrops-2up.png | 919 KB | 2 output panels (account brief + segmented emails) |
| 10 | slide-09-cat3-content-handbook.png | 891 KB | Scattered fragments → bound handbook with red spine |
| 15 | slide-11-cat4-hrm-cvs-shortlist.png | 818 KB | 50 anonymized CVs → red dotted line → top-5 shortlist |

### Speaker assets ✓

| File | Source | Purpose |
|---|---|---|
| `assets/toan-avatar.jpg` | `/Users/bnqtoan/Downloads/toan_avatar.jpg` (copied in) | Slide 2 intro-me avatar |
| `assets/toan-profile-26.pdf` | `90-inbox/inputs/BuiNguyenQuocToan-Profile-26.pdf` (copied in) | Source reference |
| `assets/toan-profile-26.md` | Extracted from PDF | Re-usable text for future decks/sites |

### Video clips — 8 pending ⏳

| Slide | Clip | Length | Source / status |
|---|---|---|---|
| 5 | C1 báo cáo đại lý | ~5 min | Record during BĐS workshop 2026-05-14 (tomorrow) |
| 8 | C6 KH brief | ~4 min | Record during BĐS workshop 2026-05-14 |
| 11 | C3 KB → handbook | ~2.5 min | Output screenshots or short clip from BĐS workshop |
| 12 | C9 landing page walkthrough | ~3 min | Live URL exists (`20ca8800.maia-villa-agents.pages.dev`); recording optional — Tony walks live on stage |
| 13 | C10 image edit-chain | ~3 min | Pull from Maia public deck slide 03/13 OR re-record from `maia-villa-agents` source |
| 14 | C11 video reel orchestration | ~3 min | Pull from Maia public deck slide 04/04 OR re-record |
| 16 | H1 synthetic recruiting | ~3 min | **Generate fresh today** (Block 2.5 — 50 synthetic CVs + JD + agent loop record) |
| 22 | NotebookLM MCP (cô Dung's chap1–4 PDFs) | ~60s | Fresh recording |
| 23 | VinUni 11-team mentoring → /team-feedback skill | ~3 min | Existing VinUni artifacts |

### Other ⏳

- **Slide 24 Discord QR** — create Discord channel + generate invite QR, paste into slide

---

## Build artifacts in this folder

```
slides/
├── SLIDE-OUTLINE.md           ← this file (status: built-shipped, 24 slides)
├── slides.html                ← the deck (2100+ lines, 24 slides, semantic ids)
├── image-prompts.md           ← Codex batch input (7 prompts, editorial-academic style)
├── assets/
│   ├── toan-avatar.jpg        ← Tony intro avatar
│   ├── toan-profile-26.pdf    ← Source profile PDF
│   └── toan-profile-26.md     ← Profile extracted to markdown (re-usable)
└── images/
    ├── slide-01-hero-cases-and-meta.png
    ├── slide-03-cat1-ops-documents-to-dashboard.png
    ├── slide-05-cat1-namedrops-4up.png
    ├── slide-06-cat2-streams-to-brief.png
    ├── slide-08-cat2-namedrops-2up.png
    ├── slide-09-cat3-content-handbook.png
    └── slide-11-cat4-hrm-cvs-shortlist.png
```

Companion skill built today: `40-artifacts/skills/jobs-to-tasks/` (sibling of `me` + `task-extractor`).
Skill rule baked in today: `40-artifacts/skills/creating-slide/SKILL.md` — external assets always copied in-place + PDF→md extracted, silently, no asking.

---

## The 14 cases (final catalog)

| # | Case | Cat | Quadrant | Depth |
|---|---|---|---|---|
| C1 | Báo cáo đại lý | Vận hành | Q1 reconcile | DEEP DEMO |
| C2 | Hợp đồng đặt cọc | Vận hành | Q3 draft+signoff | name-drop |
| C3 | KB → Sales handbook | Nội dung | Q2 synthesize | DEEP DEMO |
| C4 | CRM segmentation + emails | Quyết định | Q3 draft+signoff | name-drop |
| C5 | Agency review/audit | Vận hành | Q1 reconcile | name-drop |
| C6 | KH brief trước cuộc gặp | Quyết định | Q2 synthesize | DEEP DEMO |
| C7 | Scorecard đại lý | Vận hành | Q1 reconcile | name-drop |
| C8 | Internal wiki Q&A | Vận hành | Q2 synthesize | name-drop |
| C9 | Docs → Landing page (live URL) | Nội dung | Q2 synthesize | **DEEP DEMO ★** |
| C10 | Image edit-chain (brand-consistent variations) | Nội dung | Q2 synthesize | **DEEP DEMO ★** |
| C11 | 30s video reel · multi-tool orchestration | Nội dung | Q2 synthesize | **DEEP DEMO ★** |
| H1 | Recruiting first-pass (synthetic) | HRM | Q1 reconcile | DEEP DEMO |
| X1 | Sales quote off-map (AI was NOT the answer) | n/a | OFF-MAP | credibility move |
| X2 | CSM account brief (cxo source) | Quyết định | Q2 synthesize | name-drop |

**Distribution:** 7 deep demos (C1, C3, C6, C9, C10, C11, H1) · 6 name-drops (C2, C4, C5, C7, C8, X2) · 1 off-map (X1).

**Q2 is now Q2-heavy:** 6 cases land in Q2 synthesize (C3, C6, C8, C9, C10, C11, X2). This is honest — synthesis is where AI has its strongest leverage in 2026, and the visual demos (C9 + C10 + C11) all live here.

---

## Anonymization audit ✓

All real client/project/persona names stripped from slides.html. Zero hits for: Hồ Tràm, Vy Trần, SellKit. "Maia Villa landing page" retained ONLY on slide 12 (C9) because it's a public Cloudflare Pages URL faculty will scan live — not an internal client identifier. "Vibery" retained on intro slide as Tony's own company (legitimate self-reference). "VinUni" retained on slide 23 (Part B) as Tony's prior teaching engagement — a credential, not a confidential client.

---

## What's left to ship the deck

1. Record + embed the 8 video clips (mostly from BĐS workshop tomorrow + Maia public deck pulls + Part B fresh)
2. Create Discord channel + generate invite QR for slide 24
3. Browser preview pass — sanity check images + 2×2 layout + pipeline diagram + intro-me layout render correctly
4. Live pacing decision: which 1-2 Cat 3 demos to skim to hit 45 min on stage
5. Optional: re-narration voice-overs for BĐS clips if they're too industry-specific (decide after watching tomorrow afternoon)
