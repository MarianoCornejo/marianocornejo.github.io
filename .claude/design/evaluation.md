# Evaluation — abstraxlab.com (current, commit 30419c3)

Shots: `boards/shots/current/index-{390,1280}-part*.png`. Read for substance first, judged after the
blind proposal (directions board) existed.

## Substance kept (the brief)
- Name **AbstraX Lab**, the X as the brand's mark; domain abstraxlab.com; contact mcornejo@abstraxlab.com.
- Founded 2013 (→ 13 years in 2026). Services: iOS, web, AI/ML, backend, cloud/DevOps, consulting.
- Job of the page: a technical buyer (CTO, founder, product lead) believes this small studio can
  build their system — AI included — and writes to it.
- Hard constraints: GitHub Pages, one static `index.html`, no form backend; English site.
- Unused asset `new-hero-image-abstrax.png`: a red X. Evidence that the owner sees the brand X as red.

## Flow & navigation (costs the user most)
- **Path to contact**: land → 5 screenfuls of scroll (1280) / 9 (390) → 4-field form → `mailto` with
  `method=get`: opens the visitor's mail app with a mangled body, or nothing if no mail client is set.
  The visitor's typed text is lost in that case. **Change**: a prefilled `mailto` link plus the
  address shown in full with a copy button, reachable from the header at every scroll position.
  Cost: small (markup only).
- Nav "Tech Stack" points to a section with fake logos (letters in squares): a destination that
  answers nothing. **Change**: nav = Work · Services · AI · Process · Contact.
- At 390 the nav wraps under the logo and takes 129 px of the first screen. **Change**: compact
  header, one action.

## Information architecture
- No proof anywhere: no work shown, no cases. "100% client satisfaction", "24/7 support", "Fortune 500
  standards" are unattributable; a senior buyer discounts the whole page for them. **Change**: drop
  them; show what was built (selected work) and how the studio works.
- AI is one card of six, equal weight to "Cloud & DevOps". The brief asks for AI emphasis. **Change**:
  services become the four layers of a system, AI as the centre layer, plus an AI section.

## States
- No empty/error states to speak of (static). The mailto failure is the one unhappy path: handled by
  showing the address and a copy action.

## Look & voice
- First median exactly: gradient-text headline "Enterprise Software Solutions", violet-blue gradient
  button, emoji service cards, stat tiles, Inter everywhere, navy page. Could be any agency.
- Voice: "transform", "cutting-edge", "something amazing": nothing a competitor could not sign.
- **Change**: full revamp of look and copy (user authorized). Cost: rewrite of `index.html`.

## Verdict
A redesign is warranted in every dimension. Nothing in the execution passes the deliberateness test
except the name, the X and the dark page (the owner chose dark deliberately: commit 64b203e), which
the new design keeps in a different material (warm graphite, no navy).
