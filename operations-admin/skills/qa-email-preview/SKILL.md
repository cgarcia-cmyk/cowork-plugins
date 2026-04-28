---
name: qa-email-preview
description: >
  Audit a Klaviyo email preview against the campaign brief and approved copy doc,
  walking the Omaze module-by-module QA taxonomy. Captures errors with element
  type, module, severity, category, expected vs actual, and recommendation.
  Produces a pass/fail Slack reply for the PM and appends one row per preview
  to the Audits Google Sheet. Handles single previews or batches (e.g. UK + DE
  variants in one PM email). Trigger phrases: "QA the preview from [PM name]",
  "review this email preview", "audit this preview against the brief", "qa email
  preview", "preview QA for [campaign]", "check the preview Natalia just sent",
  "run preview QA on this email", "audit the latest PM preview email".
---

# QA Email Preview

This skill runs the Email Preview QA process used by the QA team for Omaze campaigns. It expects the user to have a PM email in Gmail containing one or more email previews (Klaviyo preview link, rendered HTML, or screenshot) plus references to the campaign brief and approved copy doc. The skill pulls those artifacts, walks the Omaze module taxonomy, compares the preview against the brief and copy, logs errors in the standard Omaze QA schema, and outputs a pass/fail-per-checklist-item Slack reply to the PM along with one Sheet row per preview. The current QA Type scope is **Preview QA only** — Design/Figma, Klaviyo, Payment Page, Push, and SMS QA will be added later as parameters.

The skill assumes you are the QA reviewer (Chris Garcia, or whoever runs Email Preview QA at Exactius). It does not auto-decide pass/fail without your sign-off — it surfaces findings, you confirm severity and approve before posting.

---

## Workflow

### 1. Capture the preview bundle

When invoked, ask the user to point you at the PM's Gmail thread (link, subject line, or "the latest one from Natalia"). Read the email and extract:

- **Preview source(s):** Klaviyo preview link, inline HTML, attached screenshot/PDF — there may be more than one (UK + DE variants are common)
- **Brief link:** Google Doc URL, usually called out in the email body
- **Copy doc link:** Google Doc URL with approved copy per module
- **House / campaign identifiers:** house name, campaign name, campaign phase (House Launch, EB, House Close, MSCD, Flow, OFD, SEFD, Cash Draw, Charity), campaign type (Feature, Last Chance, Winning Number, Winner Celebration), country (UK/DE)
- **PM and CCs:** PM name, anyone copied who should also receive the reply

If any of these can't be inferred, ask the user once with an elicitation form. Do not guess.

For each preview, fetch the rendered content:

- **Klaviyo preview link** → fetch via WebFetch (preview links are public/tokenized; the rendered HTML is the source of truth)
- **Inline HTML** → use the email body
- **Screenshot/PDF** → read directly; OCR if needed

### 2. Load Omaze QA context

⚠️ **Pending — to be ticketed.** The following Omaze context should live in Brain AI's ClickUp Omaze space so the skill can read it at runtime. Until that's done, the skill accepts these as input parameters or reads from a user-supplied Drive folder:

- **QA Rules** (e.g. "Yellow is primary", location-specific rules) — pending in ClickUp; for now, read from `Drive: Omaze/QA/Rules.md` or accept as input
- **House Database** (current house metadata: name, charity, prize, dates, EB info, naming convention, segmentation test, "to remember" notes) — pending; for now, read from `Drive: Omaze/QA/Houses.md` or accept as input
- **Module Taxonomy & Definitions** (the 30+ Omaze modules and what should appear in each) — pending; for now, hard-coded reference at the bottom of this skill
- **QA Glossary** (CTA, Hero Module, etc.) — pending; for now, hard-coded reference

### 3. Reconcile each preview

For each preview, walk the Omaze module taxonomy in **top-down content order** — the sequence the recipient reads the email. Mobile rendering and Klaviyo settings come last as separate sweeps after the content walk. For each module that appears in the preview, compare against the brief and copy doc:

| Order | Module group | What to check |
|---|---|---|
| 1 | Subject / Preview Text | Subject line and preview text match brief; character lengths reasonable; no placeholder copy |
| 2 | Hero Module | House name, charity, prize value, hero image alt text, hero CTA URL + UTMs match brief |
| 3 | Intro Module | Copy matches approved copy doc verbatim; greeting tone consistent; no orphaned variables (`{{ first_name }}` etc.) |
| 4 | Grand Prize Module | Prize value, prize image, EB prize (if applicable), launch/end dates match house DB |
| 5 | Offer Module | Pricing tiers match brief; offer URLs and UTMs correct; no broken or stale offer links |
| 6 | House & Charity / Charity Module | Charity name and copy match house DB; charity logo present; impact stats accurate |
| 7 | Sign Off / Shield Module | Sign-off matches voice guide; shield image present; legal text intact |
| 8 | Disclaimer | Disclaimer text matches approved version for the country (UK/DE); no missing legal required language |
| 9 | Mobile rendering | Spot-check critical modules render on mobile (hero, CTA, disclaimer); no overflow or broken layouts |
| 10 | Klaviyo settings (where visible from preview) | Sender name, recipients segment, exclusion list — flag if anything looks wrong |

For each discrepancy, capture an **error record** with the Omaze schema:

- **Error Type (Element):** Image & Design · Text (Copy, Alt, Font) · CTA / Links / Offers · Mobile View · Charity / Disclaimer · Klaviyo Settings · General
- **Module / Location:** one of the 30+ modules (see reference below)
- **Severity:** Low · Medium · High · Critical (use heuristics in the reference section)
- **Category:** Design · Copy · Technical · Process
- **Issue Short:** one-line summary
- **Full Description:** what's wrong
- **Expected:** what the brief or copy doc says
- **Actual:** what's in the preview
- **Recommendation:** suggested fix
- **Location in email:** module + position (e.g. "Hero CTA, top of email")
- **Image Link:** screenshot URL if a visual issue (note if not yet captured)
- **Klaviyo Link:** the preview link

If there are no discrepancies for a module, mark it **PASS** and move on. The output format is pass/fail-per-item, so every module checked produces a result.

### 4. Confirm with the user

Before posting anything, surface the findings to the user (you):

> "Found N issues across [preview labels]. Severity breakdown: X Critical, Y High, Z Medium, W Low. Ready to post to Slack and append to the Sheet, or want to adjust severity / drop any?"

Allow the user to:
- Adjust severity on any error
- Drop a false positive
- Add a manually-noted issue the skill missed
- Edit the Slack message wording

Iterate until the user confirms.

### 5. Output

**Slack reply to PM:**

Format as pass/fail per checklist item, sectioned by preview if multiple. Example shape:

```
QA: [Campaign Name] — [Country/Variant]

Subject / Preview Text — PASS
Hero Module — FAIL · 2 issues
  • [HIGH] Hero CTA URL missing utm_content — expected `utm_content=hero_cta`
  • [LOW]  Hero alt text empty
Intro Module — PASS
Grand Prize Module — FAIL · 1 issue
  • [CRITICAL] Prize value shows £4.5M; brief says £5M
Offer Module — PASS
House & Charity — PASS
Sign Off — PASS
Disclaimer — PASS
Mobile rendering — PASS
Klaviyo settings — PASS

Summary: 3 issues (1 Critical, 1 High, 1 Low). Please fix Critical + High before scheduling. — Chris
```

Post via Slack connector to the channel/DM the PM uses, threaded under the original PM message if reachable.

**Audits Google Sheet — two-tab structure:**

The Audits Sheet has two tabs so analytics work cleanly without parsing JSON. Default location: `Drive: Omaze/QA/Audits` (Sheet ID configured at first run).

**Tab 1 — `Audits`** (one row per audit / per preview). Mirrors the Omaze QA Form's audit-level metadata plus a rollup of error counts:

`Audit ID · QA Date · QA Status (Initial QA, 2nd QA, …) · QA Type (Preview QA) · Country (UK/DE/Both) · House Name · Campaign Name · Campaign Phase · Campaign Type · PM · CC1 · CC2 · Total Errors · Critical · High · Medium · Low · Pass/Fail · Slack Message URL · Klaviyo Preview URL · Brief URL · Copy Doc URL · Reporter · Notes`

**Tab 2 — `Errors`** (one row per error, foreign-keyed by Audit ID). This is the analytics-friendly flat table — filter by severity, group by module, count errors per PM, etc.:

`Error ID · Audit ID · QA Date · House Name · Campaign Name · Error Type (Element) · Module · Severity · Category · Issue Short · Description · Expected · Actual · Recommendation · Location · Image Link · Klaviyo Link · Resolved? · Resolution Date`

This shape replicates the analytics your existing HTML form already produces (errors by category, top problematic modules, failures by PM, etc.) — straight pivot tables off Tab 2 give you all of it. The `Resolved?` column on Tab 2 lets you track which flagged errors the PM actually fixed in the next preview round, which is otherwise impossible to see.

⚠️ **Pending — to be ticketed.** The Audits Google Sheet doesn't exist yet. First run of the skill should prompt the user to confirm or create the Sheet ID, then store it as a setting.

---

## Brand & Output

This skill leans on Omaze's voice and copy conventions to evaluate copy modules — specifically whether the rendered preview matches the approved copy doc and the brief's intent. It does not produce a customer-facing branded artifact (output is internal Slack feedback + an audit log).

⚠️ **Pending — to be ticketed.** Confirm whether an Omaze Brand / Voice doc exists in Brain AI's ClickUp Omaze space. If not, this skill works fine for verbatim copy comparison but cannot make "is this on-brand?" judgement calls. Add the Brand doc to upgrade this capability.

---

## Connectors used

- **Gmail** — read PM email and extract preview/brief/copy references
- **Google Drive / Docs** — read brief, copy doc, optional Drive-hosted Omaze QA context
- **Google Sheets** — append audit row
- **Slack** — post pass/fail reply to PM
- **WebFetch** — fetch Klaviyo preview HTML from public preview links

No N8N — invocation is manual (user triggers after PM email arrives).

---

## Reference — Omaze QA taxonomy (v1, hard-coded)

These lists are extracted from the Omaze Internal QA Form v7.0. Once they live in ClickUp (see Pending notes above), this section becomes a runtime lookup instead of a hard-coded reference.

**Error Types (Elements) — Preview QA scope:**
Image & Design · Text (Copy, Alt, Font) · CTA / Links / Offers · Mobile View · Charity / Disclaimer · Klaviyo Settings · General

**Modules:**
General · Hero · Intro · Offer · Grand Prize · Sign Off / Shield · Total Raised / Impact · Disclaimer · Sale Configuration · Subject / Preview · Recipients · Exclusion List · Preview Text · Conversion · Thank You · Upsell · House & Charity · Winning Entry Code · Winner Celebration · Subscription · Monthly Millionaire · Charity · Customer Focused · Naming Convention · Offers Page · Checkout Page · Winner Quote · Secondary Prizes Winner · Testimonial · Early Bird · Pricing · Timeline · Contact

**Severity heuristics (decisive — pick the highest tier that applies):**

- **Critical** — would make the email un-sendable or cause real damage if shipped:
  - Wrong house, wrong charity, wrong country segment
  - Wrong prize value, wrong winner, wrong launch/end dates
  - Primary CTA broken or pointing to the wrong campaign / 404
  - Missing required legal disclaimer
  - Wrong sender or reply-to that breaches deliverability/compliance
- **High** — must fix before scheduling; affects customer experience or attribution:
  - Copy diverges from approved copy doc on a customer-facing claim or offer detail
  - Missing or wrong UTM parameters on primary CTA
  - Mobile rendering broken on hero or primary CTA
  - Hero image missing alt text
  - Subject line or preview text materially different from brief
- **Medium** — should fix; safe to negotiate with PM:
  - Minor copy variance from copy doc where intent is preserved (synonyms, light rewording)
  - Missing alt text on non-hero image
  - Secondary CTA UTM issue
  - Subject line on-brand but not exact match to brief
- **Low** — nice to fix; won't block scheduling:
  - Formatting / spacing nit
  - Capitalisation inconsistency
  - Image alignment slightly off
  - Footer copy minor variance

Rule of thumb: if you'd push back on the PM about it, it's at least **Medium**. If you'd block the send, it's **Critical** or **High**.

**Categories:** Design · Copy · Technical · Process

**Campaign Phases:** House Launch · EB · House Close · MSCD · Flow · OFD · SEFD · Cash Draw · Charity

**Campaign Types:** Feature · Last Chance · Winning Number · Winner Celebration · Others

**Countries:** UK 🇬🇧 · DE 🇩🇪 · BOTH

---

## Pending gaps (summary)

| Gap | Type | Workaround until ticketed |
|---|---|---|
| Omaze QA Rules in ClickUp | L4 Context | Read from `Drive: Omaze/QA/Rules.md` or input parameter |
| Omaze House DB in ClickUp | L4 Context | Read from `Drive: Omaze/QA/Houses.md` or input parameter |
| Omaze QA Glossary in ClickUp | L4 Context | Hard-coded glossary in this skill |
| Module Taxonomy in ClickUp | L4 Context | Hard-coded list in this skill (above) |
| Omaze Brand / Voice doc | L2 Brand | Verbatim copy comparison only; no voice judgement |
| Audits Google Sheet | Tooling | Prompt user to create/confirm Sheet ID on first run |

These gaps are stubbed inline so the skill works today. Each should be migrated to its proper Brain AI home as the corresponding ClickUp content gets added.
