# Spec — Landing (home), abstraxlab.com

Surface: landing / marketing home (`03-surface-patterns.md` §1). Visual reference:
`boards/landing.html` and `boards/shots/landing-*`. The spec governs; the board shows. The board is
written as production-grade static HTML, so the build is a direct port to `index.html`.

## 1. Feature intent
- **Job**: a technical buyer or founder understands what AbstraX Lab builds (AI, services, apps,
  data), sees it is real (one platform in production, products in the lab, a company building since
  2013), understands the engagement, and writes an email.
- **Entry**: a link (LinkedIn, GitHub, a referral), a search for the name. Sceptical, comparing studios.
- **Done**: the visitor's mail app is open with the prefilled template, or the address is copied.
- **Constraints**: GitHub Pages, one static file, no backend, English, no clients to name (owner,
  2026-11-28: the only public product is Skulyma).

## 2. Flow
Single screen. Land → (optional scroll through stage → services → AI → work → process) → Describe
your problem (mailto) | Copy address. Unhappy path: no mail client → the address is visible and
copyable; clipboard denied → "Couldn't copy. Select the address and copy it."

2a. Single screen: path counted instead. Contact: 1 tap from the first screenful at 390 and 1280
(header action at every scroll position). Current product: 9 screenfuls of scroll + 4 fields + a
broken mailto. Conventional (studio site with contact page): 2 taps.

2b. Navigation map

| screen | route pattern | outbound links |
|---|---|---|
| Home | `/` (anchors `#services` `#ai` `#work` `#process` `#contact`) | Mail app (`btn "Describe your problem"`) · skulyma.com (`btn "Visit skulyma.com"`) · GitHub (`link "GitHub"`) · anchors (header nav, phone "On this page", footer) |

2d. Mutations: none (static page). Clipboard copy is local only.

## 3. Purpose & primary action
Make the visitor believe one studio builds the whole system, AI at its centre, and write to it.
Primary action: **Describe your problem**.

## 4. IA
- Primary: headline + lede (what, since 2013, who builds); the CTA; the exploded stack.
- Secondary: services as four layers; AI approach; shipped + lab work; process; contact.
- Tertiary: tool list, footer.

## 5. Layout
- Regions: sticky header · stage (hero text 5 cols, stack 7 cols) · services rows · AI (5/7) · work
  (shipped full-width, lab 2×2) · process (4 steps) · since 2013 (5/7) · contact (5/7) · footer.
- Density: spacious between sections (96–128 px), tight within (8–16): evaluative visit.
- Responsive: ≤760 px: single column; header = wordmark + "Describe your problem" (15 px);
  stage unpinned, layers stacked vertically and fully exploded, leads moved into each layer's label;
  "On this page:" text links under the hero.
- Hierarchy: the 64/40 px headline and the paper CTA are the only light masses on the left; the stack
  is the dominant element on the right.
- Composition: hero as a split with the system drawn as the image; services as ruled rows aligned
  to the stack's numerals (content is a set of four + one); the signature appears in the stage, the
  AI row/heading (jewel) and the work entries (layer ticks).

## 6. Component tree
- Header: Wordmark (link #top) · Nav [Services, AI approach, Work, Process] · PrimaryButton
- Stage: Hero (h1, lede, PrimaryButton, MailLine [text, mail link, CopyButton, live status], PhoneJump, SkipLink) · Stack (figure: Layer×4 with labels, Lead×4, caption)
- Services: SectionHead · Row×5 (numeral, h3, body, stack line); row 02 = AI (jewel, tint)
- AI: h2 with jewel · UsesList×5 · Tenet×4
- Work: SectionHead · TicksLegend · ShippedCase (Skulyma + "Visit skulyma.com") · LabCase×4 (label, ticks, h3, body)
- Process: SectionHead (same team from first call to last deploy) · Step×4
- Since: h2 · paragraph · tool line
- Contact: h2 · PrimaryButton · MailLine · checklist×3
- Footer: © · nav · email

## 7. States
- Copy: default "Copy" → success "Copied" (2 s, min-width reserved) → failure message in the live
  region, address left visible.
- No JS: stack renders fully exploded (resting state), stage not pinned; all content visible.
- Reduced motion / phone: resting state, no pin.
- Fonts failing: fallback "Helvetica Neue", Arial; layout holds (no fixed-width text boxes).
- No empty/error data states (static).

## 8. Interaction & motion
Hover: buttons change background/border in 120 ms. Focus: 2 px `jewel-text` ring. Anchor scroll is
smooth unless reduced motion.

### 8a. Travelled behaviour

| stretch | what holds | what moves | what it shows | at rest / motion off | phone | assets |
|---|---|---|---|---|---|---|
| Stage (desktop ≥761 px, motion allowed) | hero text + CTA (sticky, 100vh−64) | the four layers separate from a closed stack (26 px apart) to 126 px apart; lower layers' contents and leads appear in order; layer 04 narrows and steps right | the messy input becomes a system: data, model, service, app, built by one studio | fully exploded, all leads visible | no pin, exploded column | CSS only |

Peak: the only stretch, 220vh tall = 1.2 screenfuls of travel; the stack holds the right 7/12
columns, 640 px tall. Change starts when the stage's top reaches the header (p=0) and ends at 92% of
its travel (p=1); the last 8% holds the finished state before unpinning. Lead *i* appears when
p ≥ 0.22·i; layer *i*'s contents appear between p = (i−1)/5 and i/5. The CTA and email are in the
pinned left column at every position; "Skip to services" sits at the stage start. Technique:
scroll listener writing `--p`; no scroll hijack.

## 9. Microcopy
As in the board, verbatim. Action name everywhere: "Describe your problem". Mail subject "Problem
description"; body template "What's messy today: / Who suffers it: / What done looks like: / Company:".

## 10. A11y & edge
Stack is a `figure` with an aria-label; decorative stamp and jewels `aria-hidden`; ticks carry
aria-labels ("Layers built: 1, 3 and 4"). Wordmark X at 4.0:1 is a logotype (WCAG exempt). Long
email wraps on its own line at 390.

## 11. Rationale
- **The generic version**: gradient headline "Enterprise Software Solutions", two buttons, stat
  strip, six emoji cards, tech-logo grid, contact form (it was the current site).
- The stack shows the whole-system claim instead of stating it; services read as layers of one
  system, so AI is the centre, not one card of six.
- Proof is honest: one live platform with a link, lab products labelled as such, a company building since 2013, instead of "100% satisfaction" and "Fortune 500 standards".
- Contact costs one tap from anywhere and never depends on a mail client.

**What this improves over the current**: broken mailto form → prefilled mailto + copyable address;
9 screenfuls to contact → 1 tap; unattributable stats and fake logos → a dated company, live product;
AI one-of-six → the centre layer with its own section.

## 12. Revision 2026-11-29 — company framing
Owner: AbstraX Lab is a software company; AI is one of four lines of work. The hero example changed
from an AI customs pipeline to an illustrative school case (grade sheets → logic → service → report
cards on parents' phones). Layer 02 is **Logic** ("What decides"); its jewel is hollow: the AI slot
exists and is used only where it pays off ("Here, rules are enough"). Work ticks: input, logic (red =
the logic uses AI), service, app. Services = Web platforms, Mobile apps, Backends and cloud,
AI-powered software; nav Services · Work · AI · Process.
Revision 2 (same day, owner: "too technical for marketing"): the hero example speaks the buyer's
language. Layers are 01 Today / 02 Rules / 03 Behind the scenes / 04 Result, with leads "What you have
today / What we automate / What runs on its own / What people see"; no code, no endpoint, no mono
type in the stack. The Work legend uses the same four words.
Revision 3: Services rows in plain business language, technology lists removed from the rows (the tool list stays only under 'Building since 2013').
Revision 4: AI, Process and Work copy in plain business language (no model/test set/slice/repository/serverless jargon).
Revision 5 (owner: the school example read as 'we only do schools'): the hero shows the general path from idea to product, as a thought process: 01 Your idea (What you bring) / 02 Refined (We shape it; hollow jewel: where AI helps, and where it doesn't) / 03 Built (We build it) / 04 Your product (You launch it). Caption 'How an idea becomes a product with us.' The Work tick legend stands on its own (data, rules, behind the scenes, what people see).
