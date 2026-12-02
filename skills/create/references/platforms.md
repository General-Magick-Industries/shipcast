# Platforms

**The numbers live in `formats` — always run it; never size or place from memory.**

```
<toolkit> formats            # all
<toolkit> formats <id>       # one
```

Each format gives `width`/`height`, `safe` (px from each edge the platform covers — **all text and
key visuals stay inside**), `kind` (image · carousel · video), `duration` for video, `slides` for
carousels, and the `vibe`, `caption` style, `maxHashtags` and `maxChars` (the caption length limit; `count:
"x-weighted"` means X's own weighted count). Show the user the format's `why` when you pick it for them.

**Check every caption** before you deliver it — never count by eye:

```
<toolkit> caption --format <id> --text "<the caption>"     # or: caption <file.txt> --format <id>
```

It returns the length against the limit, the links and hashtags it found, and `issues` to fix.

| Format id | Use for |
|---|---|
| `instagram-feed` | Single image: a feature, a moment, an announcement |
| `instagram-carousel` | Guides, walkthroughs, "5 things…", before/after — gets saved and shared |
| `instagram-reel` | Short video: the product in motion, a quick demo, a launch |
| `tiktok-video` | Native-feeling short video: "watch this", POV, quick tip |
| `tiktok-photo` | Swipeable vertical slides: tips and steps |
| `linkedin-image` / `linkedin-square` | Announcements, the problem/solution story, team milestones |
| `linkedin-video` | Calm product walkthrough with captions |
| `x-image` | One sharp visual that stops a fast scroll: a feature, a launch, a result |
| `x-landscape` | Announcements and screenshots that should look the same on web and phone |
| `x-photos` | 2–4 photos in one post: steps, a before/after, a mini tour |
| `x-video` | A quick square demo with on-screen captions |

## Hard rules learned in practice

- **Instagram allows at most 5 hashtags.** A 6th is dropped silently. LinkedIn: 3 is the norm.
- **Only the first line shows before "more" / "see more".** It must carry the hook on its own.
- **Instagram's profile grid crops feed posts to 3:4** — keep the headline and subject away from the
  top and bottom edges.
- **Video plays muted.** Every spoken idea must be on-screen text. Captions are part of the design.
- **Carousels:** slide 1 = hook (it's the cover), last slide = name + call to action, consistent layout.
- **One media type per post on X and LinkedIn.** A post holds images **or** one video, never both
  (X: up to 4 photos, or 1 video, or 1 GIF). If the user wants a video and images, that is two posts —
  say so and plan them as two.
- **X counts characters by weight.** 280 per post; every link counts 23 however long it is, every emoji
  counts 2, and CJK (and most non-Latin scripts) count 2 per character — a Japanese post fits about
  140. Hashtags count. Attached media counts 0. Run `caption` on every X caption.
- **X's grid crops photo sets.** With 2–4 photos each tile is cropped; keep each photo's headline and
  subject in the middle (`x-photos` has a deep safe area for this).

## Captions — the structure that works

**Instagram:** Hook line → 2–4 short lines (benefit, how, proof from the product) → one call to action →
blank line → hashtags (≤5: 1–2 broad, 2–3 specific, 1 branded).

**TikTok:** One casual line like a person talking ("POV: your dog finally gets it 🐶") → 3–5 hashtags.

**LinkedIn:** A strong first line (a fact or a tension, not a greeting) → 3–6 short lines: the problem,
what the team built, what it means → a question or call to action → ≤3 hashtags. No emoji walls.

**X:** One post, not a paragraph: the hook as the first line (a concrete claim or a surprising detail
from the product) → one line on what it does → the link → 1–2 hashtags. Short sentences, at most one
emoji. If it doesn't fit in 280, cut words — don't split it into a thread unless the user asks for
one. For a thread, every post must stand alone and pass `caption` on its own.

**Alt text** for every image: one plain sentence describing what's visible.

**Language:** write in the language the user asks for. If the product's audience is non-English (check
the brief), offer a version in that language.
