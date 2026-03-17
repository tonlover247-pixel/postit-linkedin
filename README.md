# PostIT LinkedIn Skill

> Voice-matched LinkedIn posts, carousels, and thought leadership content — scheduled via Postiz. Zero setup. Just talk.

A Claude Code skill that handles your entire LinkedIn content workflow. Long-form posts, carousels, short punchy takes — all voice-matched, all formatted for LinkedIn's algorithm, all scheduled via Postiz.

**2 API keys minimum. 90 seconds setup. Always asks what format you want — never assumes.**

---

## What It Does

- **Smart Format Selection** — Asks every time: long-form, carousel, or short post. You decide, or let Claude pick based on the topic.
- **Long-Form Posts** — 1,500–3,000 char storytelling posts, hook-first, dwell-optimised with line breaks
- **Carousels** — Slide-by-slide content (text default → paste into Canva, or AI-generated slides via fal.ai)
- **Short Posts** — Under 300 chars, bold take, drives comments fast
- **Voice Matching** — Every post sounds like *you*, not generic LinkedIn AI slop
- **Algorithm Rules Built In** — No links in body, 3-5 hashtags, comment CTAs, Tue/Wed/Thu posting
- **Weekly Calendar** — 3 posts/week (the optimal LinkedIn cadence), researched and scheduled
- **Competitor Analysis** — Decode any profile's strategy, get 3 angles to outperform them
- **Analytics Reports** — Plain English insights on what's driving real reach

---

## LinkedIn Algorithm Rules (Baked Into Every Output)

| Rule | Why |
|------|-----|
| No links in post body | LinkedIn penalises external links — always in first comment |
| Never start with "I" | Algorithm deprioritises posts starting with "I" |
| Line breaks every 2-3 lines | Dwell time = reach — white space keeps people reading |
| Comments > reactions | Comments are the #1 reach signal — all CTAs optimised for this |
| 3-5 hashtags max, at the end | More than 5 looks spammy and kills reach |
| Post Tue/Wed/Thu only | Mon and Fri have 40% lower B2B engagement |
| First 2 lines are everything | LinkedIn cuts off at "see more" — win there or lose |

---

## Requirements

- [Claude Code](https://claude.ai/code) installed
- [Postiz](https://postiz.com) account with LinkedIn connected (free tier works)
- [Groq](https://console.groq.com) API key (free)
- [fal.ai](https://fal.ai) API key (optional — only needed for AI-generated carousel slides)

---

## Install

```bash
/skill install github:tonlover247-pixel/postit-linkedin
```

Then just say:

```
"Write me a LinkedIn post about why most founders underprice their product"
```

Claude will ask your preferred format, then generate everything.

---

## Usage

```
"Write me a LinkedIn post about [topic]"
"Make a carousel on [topic]"
"Short post about [topic]"
"Plan my LinkedIn week"
"Analyse [competitor profile]"
"How am I doing on LinkedIn?"
"I want to sound more human and less corporate"
```

---

## Carousel Options

**Default (no extra key needed):**
Claude writes all slide content + visual notes. You paste into [Canva LinkedIn Carousel template](https://www.canva.com) to design.

**With fal.ai key (optional upgrade):**
Claude generates actual slide images. Just add your fal.ai key during setup.

---

## Privacy & Security

- API keys stored locally in `config/config.json` (gitignored)
- Never sent anywhere except Postiz, Groq, and fal.ai (if enabled)
- Never commit your `config/` folder

---

## Roadmap

- [x] LinkedIn (v1)
- [ ] Cross-platform repurposing (postit-repurpose)
- [ ] Newsletter content generation
- [ ] LinkedIn article (long-form) support
- [ ] A/B hook testing

---

## Part of the PostIT Skill Ecosystem

| Skill | Platform | Status |
|-------|----------|--------|
| [postit-tiktok](https://github.com/tonlover247-pixel/postit-tiktok) | TikTok | ✅ Live |
| [postit-x](https://github.com/tonlover247-pixel/postit-x) | X / Twitter | ✅ Live |
| postit-linkedin | LinkedIn | ✅ Live |
| postit-repurpose | All platforms | Coming |

---

## License

MIT-0 — do whatever you want with it.

---

Built with Claude Code. Part of the [PostIT](https://github.com/tonlover247-pixel) project ecosystem.
