# Halves: build handoff

Use this file to start the build on your own PC with Claude Code.
The full visual plan is `side-hustles/halves/plan.html` (open it in a browser).
This file is the short build spec. If the two do not agree, this file wins for code. The plan wins for product and brand.

---

## 1. What you are building

A website that sells small, emotional love reports to people in the US, UK and EU.

| Code | Product | User does | Price |
|---|---|---|---|
| **P1** | **The Unspoken Test** (build first) | Alex answers 18 questions and sends a link. Sam answers 18 questions made from Alex's answers. | $6.99 one time. Unlocks both copies. |
| P2 | The Missing Half ("Why am I still single?") | Answers 24 questions | $3.99 |
| P3 | Read Between (chat report) | Uploads a WhatsApp export. The phone reads it. | $5.99 |
| P0 | Is This Safe? | 12 questions. Help lines. Therapy referral link. | Free |

**Rule for scope:** P1 must work end to end before you start P2 or P3. If time runs out, ship P1 alone.

---

## 2. Decisions already made

| Item | Decision |
|---|---|
| Name | **Halves**. Domain first choice `halves.love`. Handle `@halves.test`. |
| Owner location | Saudi Arabia. Sells to the US, UK and EU. Prices in USD. English only. |
| Payments | **Polar** (Merchant of Record). Backup: Paddle. Emergency: Gumroad. Not Stripe direct. Not Lemon Squeezy. |
| AI | **None at launch.** Reports come from scoring rules + a written text bank + the user's own answers. |
| Hosting | **Cloudflare Pages + Pages Functions + D1.** Not Vercel Hobby (no commercial use). |
| Email | Resend (free tier). |
| Analytics | PostHog (free tier) for funnels. |
| Theme | Dark by default. |
| Couple names | Use first names everywhere. Never "he/she/boyfriend/girlfriend". |

---

## 3. Get the files

Plan branch (this repo):
https://github.com/wilder-frog/luna-little-universe/tree/claude/relationship-report-side-hustle-7lznn2

```bash
git clone -b claude/relationship-report-side-hustle-7lznn2 https://github.com/wilder-frog/luna-little-universe.git
```

**Build the app in a new, separate repo.** Do not build it inside the LUNA game repo.

```bash
npm create vite@latest halves -- --template react-ts
cd halves
git init
mkdir -p docs
cp ../luna-little-universe/side-hustles/halves/HANDOFF.md docs/
cp ../luna-little-universe/side-hustles/halves/plan.html docs/
```

Then make a new GitHub repo named `halves` and push to it.

**Planner skill on every project:** copy the skill to your user folder so it works in all repos:

```bash
mkdir -p ~/.claude/skills
cp -r ../luna-little-universe/.claude/skills/side-hustle-planner ~/.claude/skills/
```

---

## 4. Day 0: before you write code (1 to 2 hours)

1. Buy the domain on Cloudflare Registrar (`halves.love`, else `gethalves.com`).
2. Make accounts: Cloudflare, Polar, Paddle, Resend, PostHog.
3. Apply to Polar and Paddle on the same day. Describe the product as "digital self-reflection reports". Do not use astrology or psychic words.
4. Ask Polar: "Do you accept an individual seller who lives in Saudi Arabia?" Ask Paddle the same.
5. Ask your bank the fee for incoming USD transfers.
6. Claim `@halves.test` on Instagram, TikTok and YouTube. Post 1 short video a day.
7. Install Node 20 or newer and the Wrangler CLI (`npm i -g wrangler`).

---

## 5. Stack and folders

| Part | Tool |
|---|---|
| Front end | Vite + React + TypeScript |
| Server | Cloudflare Pages Functions (`/functions/api/*`) |
| Database | Cloudflare D1 (SQLite) |
| Payments | Polar checkout + webhook |
| Email | Resend |
| Unzip (iPhone chat export) | `fflate` |
| Sentiment (chat) | `vader-sentiment` (MIT) |
| Share image | Canvas → PNG 1080×1920 |

```
halves/
  docs/                 HANDOFF.md, plan.html
  public/               favicon, og images
  src/
    brand/tokens.css    colors, fonts (section 9)
    engine/             runner + scoring (pure TS, tested)
    content/
      p1.questions.json
      p1.textbank.json
      p2.questions.json
      p2.textbank.json
      p3.textbank.json
    pages/              Landing, Test, Share, Invite, Teaser, Report, Safety, Legal
    chat/               WhatsApp parser (Web Worker)
  functions/api/        test.ts, answers.ts, report.ts, checkout.ts, webhook.ts
  migrations/0001_init.sql
  wrangler.toml
```

**Security rule:** the text bank for paid sections lives on the server only (`functions/`). The browser never gets paid text before payment. Free teaser text may be in the client.

---

## 6. Data (D1)

```sql
CREATE TABLE tests (
  id TEXT PRIMARY KEY,
  product TEXT NOT NULL,            -- 'p1' | 'p2'
  a_name TEXT, b_name TEXT,
  a_token TEXT UNIQUE NOT NULL,     -- 128-bit random, base64url
  b_token TEXT UNIQUE,
  a_answers TEXT, b_answers TEXT,   -- JSON
  b_questions TEXT,                 -- JSON list of question ids picked for Sam
  a_message TEXT, b_message TEXT,
  a_email TEXT, b_email TEXT,
  status TEXT NOT NULL DEFAULT 'a_started', -- a_started | a_done | b_done | paid
  order_id TEXT,
  reminders_sent INTEGER NOT NULL DEFAULT 0,
  created_at INTEGER NOT NULL, paid_at INTEGER
);
CREATE TABLE chat_reports (
  id TEXT PRIMARY KEY,
  token TEXT UNIQUE NOT NULL,
  stats TEXT NOT NULL,              -- JSON, numbers only, never message text
  email TEXT,
  status TEXT NOT NULL DEFAULT 'new',
  order_id TEXT,
  created_at INTEGER NOT NULL, paid_at INTEGER
);
```

Delete rows older than 60 days (Cloudflare Cron Trigger, daily).

---

## 7. API

| Call | Does |
|---|---|
| `POST /api/test` | Body: product, a_name, b_name. Makes a test. Returns `a_token`. |
| `POST /api/answers` | Body: token, answers, message?, email?. Saves. When Alex finishes: picks Sam's questions, makes `b_token`, returns the share link. When Sam finishes: emails Alex. |
| `GET /api/test?t=` | Returns what the token holder may see: names, own questions, status. |
| `GET /api/report?t=` | Builds the report on the server. Not paid: teaser only. Paid: full report. Either token works after payment. |
| `POST /api/checkout` | Makes a Polar checkout. Put the test id in metadata. Returns the checkout URL. |
| `POST /api/webhook` | Verifies the Polar signature. On a paid order: set `status='paid'`, email both people. Ignore repeats. (check event name in Polar docs) |

Env vars (Cloudflare secrets, never in git): `POLAR_ACCESS_TOKEN`, `POLAR_WEBHOOK_SECRET`, `POLAR_PRODUCT_P1`, `POLAR_PRODUCT_P2`, `POLAR_PRODUCT_P3`, `RESEND_API_KEY`, `SITE_URL`. PostHog key can be public.

---

## 8. Report engine (P1)

### Question format

```json
{
  "id": "d1_heard_self",
  "dim": "D1",
  "who": "A",
  "type": "scale",
  "text": "When we argue, I feel heard.",
  "reverse": false,
  "mirror": "d1_heard_mirror"
}
```

`type`: `scale` (1 to 5) · `guess` (Alex guesses Sam's answer to a linked item) · `mirror` (Sam rates Alex's side) · `choice` (1 of 5 to 6) · `message` (one free sentence, shown as written).

Dimensions: **D1** Feeling heard · **D2** Feeling loved · **D3** Safety + trust · **D4** Future · **D5** Effort balance · **D6** Holding back.
D2 choices: more time together · words said out loud · help with life · touch · space · to feel chosen.

Alex: 12 self items + 6 guesses (+ optional message).
Sam: 15 mirror/self items + **3 deep items from Alex's lowest dimension** (+ optional message).

### Scoring

```
score      = (answer − 1) × 25            # 0–100; reverse items: 100 − score
dimension  = average of its items, per person
gap        = | Alex self − Sam's mirror of Alex |   (and the other way)
guess %    = right guesses ÷ all guesses × 100
sync       = round(0.6 × (100 − avg |A − B| over D1–D6) + 0.4 × guess %)
band       = Low < 40 · Mid 40–69 · High ≥ 70
pattern    = both_high | both_low | a_higher | b_higher   (difference ≥ 25 = higher)
```

### Couple type (check in this order)

| Type | Rule |
|---|---|
| The Mirror | guess % ≥ 80 |
| The Chaser and the Runner | D5 gap ≥ 25 |
| The Quiet Storm | D6 High for both |
| The Safe Harbor | sync ≥ 75 and no Low dimension |
| The Slow Burn | sync 60–74 |
| The Almost | sync < 60, or D4 answers do not match |

### Report sections

| # | Section | Free? |
|---|---|---|
| 1 | Sync score + couple type | Free |
| 2 | Where you meet (2 best dimensions, 1 card open) | 1 card free |
| 3 | Where you miss each other (top 3 gaps, quote both answers) | Paid |
| 4 | What Alex guessed wrong | Paid |
| 5 | 6 dimension cards (text bank: 6 dims × 4 patterns × 2 versions) | Paid |
| 6 | Messages from each other | Paid (teaser says "Sam left you a message 🔒") |
| 7 | Talk tonight: 3 questions from weakest dimensions | Paid |
| 8 | If this hurt to read: help links | Always free |

Template placeholders: `{A}` `{B}` `{A_val}` `{B_val}` `{A_guess}`. Example:
`{B} gave "feeling heard" {B_val}/5. {A} guessed {A_guess}. This is the biggest gap in your report.`

**Write the engine as pure functions with unit tests (Vitest).** Same answers must always give the same report.

### P2 and P3

- **P2:** 24 items on 5 axes (fear of being left, fear of being close, standards, exposure, old wound). 8 types: Fortress, Chaser, Ghost, Perfectionist, Busy Heart, Keeper, Giver, Almost. Rules are in plan chapter 05. Three landing pages with the same engine.
- **P3:** parse in a Web Worker. Send only numbers to the server. Measures and red-flag word list are in plan chapter 06. v1 = WhatsApp only (iPhone `.zip`, Android `.txt`). Test date formats from several phone languages.

---

## 9. Brand tokens

```css
:root {
  --you: #E0475B;      /* Raw Heart: the starter, buttons */
  --them: #7B6CF6;     /* Cold Lilac: the partner */
  --ink: #1A1424;      /* 2 AM Ink: background */
  --blush: #F9E3E6;    /* soft text */
  --paper: #FBF9FB;    /* light mode */
  --font-display: "Bricolage Grotesque", system-ui, sans-serif; /* 800 */
  --font-body: "Inter", system-ui, sans-serif;                  /* 400/600 */
}
```

Logo: a heart in two halves (red left, violet right, right half dropped 5%). The SVG paths are in `plan.html` (`<symbol id="heart">`). Wordmark: lowercase "halves", Bricolage Grotesque 800.

**UX rules:** one question per screen · tap moves on · "2 min left" progress · back button · autosave (localStorage + server) · no sign-up · all taps in the bottom half · loads under 2 s on 4G · Apple Pay / Google Pay first.

---

## 10. Must-do rules (legal and safety)

- [ ] Price line under Alex's start button: "Free to take. Full report $6.99 when you both finish."
- [ ] Sam's tick box: "I am 18 or older. My answers go into one report that Alex and I can both see."
- [ ] 18+ tick box on every product.
- [ ] Safety page is free, with a "Leave this page fast" button. Help lines: US 1-800-799-7233 · UK Refuge 0808 2000 247.
- [ ] "For self-reflection. Not therapy. Not a diagnosis." on every report.
- [ ] No questions about sex, health or religion.
- [ ] Do not use "5 Love Languages". Do not copy published psychology scales.
- [ ] Chat text never leaves the phone. Only numbers go to the server.
- [ ] Max 2 reminder emails per test.
- [ ] "Affiliate link" next to every therapy link.
- [ ] Terms, Privacy, Refund, Disclaimer pages live before the MoR review.

---

## 11. Build days

| Day | Build | Done when |
|---|---|---|
| 1 | Vite app, brand tokens, landing (3 tiles), JSON quiz runner, D1 tables, deploy to the real domain | You take a sample quiz on your phone, live |
| 2 | P1 questions (Claude drafts, you edit), part A, share screen + Story image + DM text, part B with mirror/deep logic, email on Sam done, teaser | You and a friend finish both halves on 2 phones |
| 3 | Polar checkout + webhook, scoring, P1 text bank, full report, Sam's copy, share card, reminders | A test payment unlocks both reports |
| 4 | P2 on the same runner + 3 landing pages, WhatsApp parser + P3 report, P0 safety page | Your own WhatsApp export gives a correct report |
| 5 | Legal pages, 18+ gate, PostHog funnels, test on a cheap Android + iPhone, record 6 videos, links in bios | A stranger pays |

---

## 12. First message to Claude Code

Paste this in a new Claude Code session inside the `halves` repo:

> Read `docs/HANDOFF.md` and `docs/plan.html`. We build Halves. Today is Day 1. Do only the Day 1 row in section 11. Use the stack in section 5 and the brand tokens in section 9. Write the scoring engine as pure functions with tests when we reach it. Stop when Day 1 is done and tell me how to check it on my phone.

Each next day: "Today is Day N. Do the Day N row."

---

## 13. Still to check (marked "(check)" in the plan)

- Polar and Paddle accept an individual seller in Saudi Arabia, and their current fees.
- Polar webhook event name and signature method (read Polar docs on Day 3).
- Freelance Document (freelance.sa) or commercial registration, and zakat: ask a Saudi accountant once.
- Domain and "Halves" trademark search (USPTO, EUIPO).
