# Refinancever1 — Quick Choice Home Loans Landing Page

Static HTML landing page + multi-step survey for home loan lead capture.

## Files
- `index.html` — Landing page (hero, slider, lenders, reviews, FAQ, footer disclaimer)
- `quiz.html` — Multi-step home loan qualification survey
- `hero1.jpg` — Family hero image (187 KB)
- `*.png` — 12 lender logos

## Deploy

### Vercel (recommended)
1. Push to GitHub
2. Connect repo at vercel.com → Deploy (no build config, static site)
3. Point your subdomain at the Vercel deployment

### GitHub Pages
1. Push to repo
2. Settings → Pages → Source: `main` branch → root
3. Site lives at `https://[username].github.io/refinancever1/`

### Netlify drop
Drag this whole folder onto https://app.netlify.com/drop

## Quiz flow
1. **Location** — state pills + suburb (optional)
2. **Buyer type** — First home / upgrader / investor
3. **Employment** — Employed / self-employed / business owner / unemployed
   - *(If unemployed)* property → deposit → deposit size (<$80k = soft DQ)
4. **Has partner?** → if yes, partner employment
5. **Income** — slider $30k–$300k+ (steps of $5k)
6. **Owns property?** → if yes, **property value** slider $200k–$5M+ (steps of $25k)
7. **Deposit** — slider $0–$1M+ (steps of $5k)
8. **Timeline to purchase**
9. **Credit self-rating**
10. **First name** — "Who do we have the pleasure of speaking with today?"
11. **Loading screen** (animated ~4s)
12. **Contact** — "Good news [name] — we can help!" + phone + email + consent → submit
13. **Submitted** confirmation

**Behaviour:**
- Forward-only (no back buttons)
- Auto-advance on every option pill click (320ms delay)
- Pressing Enter in any text field advances
- Progress bar shows % only
- Saves to localStorage on every change. Resumes for 7 days. Cleared on submission.

## Pre-launch TODO

1. **Wire lead delivery** in `quiz.html` (~line 1020):
   ```js
   console.log('SUBMISSION:', answers);
   // TODO: wire to Formspree / GHL webhook
   ```
   Replace with `fetch()` to your endpoint. The `answers` object contains:
   `loanAmount, state, suburb, buyerType, employment, hasPartner, partnerEmployment, income, ownsProperty, propertyValue, deposit, timeline, credit, firstName, email, phone`.

2. **Phone verification** — Telnyx integration not built. Phone captured as plain text.

3. **Meta Pixel** — ID `1977675273118337` is hardcoded in `index.html`. Verify it's the right pixel before going live.

4. **Compliance review** — Footer disclaimer covers "we're a comparison tool" framing. The "$8,496/yr saved" claim is footnoted with Finder/ABS source. Get reviewed by ASIC/credit-licensing.

5. **Privacy Policy / Terms** — Links point to `#` — replace with real URLs.

6. **Copyright year** — Update in footer if launching past 2026.
