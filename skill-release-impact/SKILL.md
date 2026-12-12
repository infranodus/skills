---
name: release-impact
description: >-
  Measure what each production release did to sign-ups, engagement, purchases
  and cancellations, from the data a product already has, whatever the
  providers. On first use it interviews the user about their setup (where
  releases, accounts, usage, billing and analytics live), inspects what it can
  reach, saves a profile, and writes counting scripts for that stack. On later
  runs it lists what went live, compares equal periods before and after each
  release, sorts the changes into what worked, what was neutral and what made
  things worse, and writes a dated report with re-check dates. With the
  InfraNodus MCP server connected it also explains the numbers from what users
  write, compares what was shipped with what users ask for, keeps its findings
  in a memory graph across reports, and proposes the next experiments from the
  gaps. Use when the
  user asks "what did our last releases change", "did X affect conversions,
  retention or churn", "set up release impact tracking", "run the release
  impact report", or wants a regular product-changes readout. Trigger:
  /release-impact
---

# Release impact

Answers one question on a regular basis: what did each production release change for users, and did the numbers move?

The work has two parts, kept apart on purpose:

- **Counting** is done by scripts and saved queries, written once for the user's stack and run the same way every time.
- **Judging** (what a release was for, which step it touches, which comparison is fair, what to conclude) is done by
  you, following `references/method.md`.

Read `references/method.md` before interpreting any number. Every rule in it exists because breaking it produced a
confident wrong conclusion.

With the InfraNodus MCP server connected there is a third part, for text: why the numbers moved, whether the work
matches what users ask for, what earlier reports concluded, and what to try next. It is optional and described in
`references/infranodus.md`; the steps below say where it comes in. Without the server the skill does everything else.

## What a good report looks like

The failure to avoid is a report that says "nothing moved beyond chance" for every release. That happens when each
change is judged only on outcomes (bought, cancelled), which are too few to react to one release. A good report:

- reads every A/B test by arm, first;
- judges each change on **the step it touches** (was it seen, was it acted on, did the next step follow), where there
  are hundreds of accounts, and only then on the outcome;
- reaches back before the period's big changes, so each has a "before";
- names the biggest changes one by one and gives each a verdict with two counts behind it;
- shows feature use next to the core features, so a number has a scale.

## Modes

Look for a profile at `.claude/release-impact/profile.md` in the project root.

- **No profile:** run Setup (below), then a first report.
- **Profile exists:** run Report. Run Setup again only if the user asks, or a source in the profile no longer answers.
- **`/release-impact check`:** validate the profile, scripts and queries against the live sources and change nothing.

## Setup

The aim is a profile precise enough that the counting needs no guessing. Inspect, then ask, then confirm.

### 1. Look before asking

Read the project first: deploy workflows, schema files, analytics snippets and every analytics token or project id in
the code **and in its own packages** (a component library often reports to its own analytics project), billing client
code, experiment and feature-flag code, the changelog. Write down what you found per topic below.

### 2. Interview

Use a question tool if one is available. Batch: one dialog per group below, three or four questions each, so the
whole interview is four or five dialogs, not a dozen. For each question state what you found and offer it as the
default; ask open questions only where the project gave no answer. A topic the project fully answers is confirmed in
one line, not skipped.

**A. Access and scope (first, because everything else depends on it)**
- Which product is measured, when one deploy ships several?
- For each source, which route may you use: a direct read-only connection, an API key, a connector, a logged-in
  browser session? Say what each route costs before the user chooses (see "Routes" below).
- Can a run be unattended, or does something need unlocking each time?
- What may never leave the machine or appear in a report (emails, names, free text)? May login names be used to join
  systems (as a salted hash, never stored plain)?

**B. Releases and history**
- Where is "this went to production" recorded? Is there a staging step? Which deployables are released separately
  (app, backend, packages, plugins, an API or MCP server), and which of those should be judged, which only listed?
- What changed who signs up or how they pay (pricing, trial, sign-up flow), and when? These are **watersheds**.
- How far back to read. Default: at least one full comparison window before the earliest change to judge, and at
  least six months of billing history. A watershed is a cut to compare across, with a warning; it is never the start
  of the data. Starting at a watershed removes the "before" of the largest change.
- Anything outside the code that moved sign-ups (campaigns, launches, a video)?

**C. Accounts and the steps of the first days**
- Where do accounts live, which timestamp is "signed up", which accounts are internal or test?
- The **steps** a new account goes through in its first days, in order, each with how it is recorded. Typically four
  to eight: saw the first screen, did the first real action, reached the result that shows the point of the product,
  saw the offer to pay, started paying. Keep every step separate. Do not accept or build one composite "activated"
  definition (this OR that OR that): it stays flat while its parts move in opposite directions.
- What "came back" means, as a dated action on later days.
- Other channels (API, integrations, plugins) and where their use is logged.

**D. Billing and cancellations**
- Provider and access. Which field means "started paying", and does a failed first charge count there?
- How a cancellation by choice is told from a failed payment, and which date it carries: the day it was decided or
  the day the term ended. Pick one and record it.
- How a billing customer links to an account, and the second key (usually email) when the first is partial.
- Refunds: counted apart?
- Are cancellation reasons collected, and where?

**E. Analytics, experiments, output**
- Every analytics tool and project, which one owns behaviour, which is only a check.
- Every experiment that ran in the period: its arms, its dates, and **which identity carries the arm** (a visitor
  cookie, the account, a property on events). An arm on a visitor id that is never merged with the account is still
  readable, on the events of that visitor id.
- Where the changes table and reports go, what is committed, the cadence (default: weekly, and 14 days after each
  release).
- InfraNodus (only when its MCP server is connected): see step 4 of Inspect. Do not ask for upload consent before you
  know how much text exists.

### Routes

Say this to the user when they choose how a source is read; it decides how thin the result will be:

| Route | Gives | Costs |
|---|---|---|
| Direct read-only database connection | every table and field, any cut, fast | a credential on the machine (read from env, never printed) |
| Provider API with a key | full history | request limits, often shared with the live product |
| Admin or back-office routes of the app | what the screens show | row caps, per-row lookups, a logged-in session, slow; often no history |
| Connector in the chat | ad-hoc queries | results must be saved to disk by you; cannot run unattended |

Prefer the first that the user allows. If the route offered cannot answer a step (capped rows, no history, one request
per account), say so and ask once for a better route before accepting a thinner report.

### 3. Inspect

For every source, look before you believe:

- **Releases:** list the last two months and show five with their times. Confirm these are production times.
- **Timestamps:** read the schema or a few rows of each table you will count from; check each timezone.
- **First-seen dates:** for every event **and every table field** you plan to use, find its first date. One that
  started mid-period cannot give a "before": use another source for the earlier part or say so.
- **Coverage:** count accounts in the account store and in the analytics tool for the same recent week. The gap is the
  share analytics misses: write it in the profile.
- **Links:** join billing customers to accounts and report the match rate. Below about 95%, find a second key before
  going on. A partial link is rarely a fair sample.
- **Experiments:** for each one, confirm the arm is on the events you will count, the arms are balanced, and since
  when. List the event properties that look like flags or arms; an experiment the user forgot shows up there.
- **Volume:** count outcomes per week (new subscriptions, cancellations) and releases per week. If releases outnumber
  outcomes, say so: single releases will be judged on steps, and outcomes only over groups of releases or longer
  periods. This is a reason to measure steps, not a reason to stop.
- **Rate limits:** find out whether a provider's request limit is shared with the live product. If it may be, pace
  every read and never run two readers of that provider at once.

Then tell the user, before writing any script: what can be measured, what cannot and which tracking is missing, and
what the chosen routes will cost in depth and time.

**InfraNodus text (when connected):** count the usable text first (after removing system markers, empty and
identifying items; text written by agents or staff is not user voice and goes in its own category). Then ask for
upload consent, stating the counts. See `references/infranodus.md`.

### 4. Write the profile and the definitions

Save `.claude/release-impact/profile.md` from `references/profile-template.md`, and next to it `definitions.json`:
the machine-readable half (watersheds, dated changes, the steps with their events or fields, windows, exclusions,
experiment keys and arms). Scripts and queries read `definitions.json`; people read the profile. No secrets in either:
name the environment variable or config key that holds a credential, never its value.

### 5. Write the counting

Write to `.claude/release-impact/`: scripts in `scripts/` in the language the project uses, and, for sources only a
connector or browser session reaches, saved queries in `queries/` with a note on how to run each and where its result
is written. Leave out what the data cannot support and list it in the profile.

| Piece | Output |
|---|---|
| `releases` | Every production release with its exact time and the user-visible changes in it |
| `steps` | Each step of the first days, before and after each release, per new-account cohort; and every experiment by arm |
| `accounts` | New accounts before and after each release: signed up, came back, bought |
| `subscriptions` | Billing linked to accounts: new paying, cancelled by choice, failed payment, net, established customers |
| `churn` | Cancellations against use in every channel, with a control sample of customers who stayed, and stated reasons |
| `features` | People using each feature as a share of active users, with first-seen dates |
| `messages` | Emails and in-app messages: sent or shown, opened, acted on |

Requirements for all of them:

- Read-only: a read-only connection or role where one exists, the session set read-only where the database allows.
- Paced: one reader per provider at a time, a pause between pages, back off on a refusal.
- Output ids, dates and counts only. Personal data used for linking stays in memory, or is stored as a salted hash.
- Each prints the periods compared, in UTC, and the counts behind every percentage, with whether a gap could be chance.
- Each reads its own history: enough for an equal "before" window. When a "before" would run past the first data,
  shorten both sides to the same length and say so.
- Each states its match rates and what it could not read. A partial read fails loudly.

Run each once against real data. Check at least two numbers per piece against the source **by a different path** than
the script used (the provider's own dashboard or a hand-written query, not the same API call again). Tell the user
which numbers you verified and which you could not.

## Report

1. **Collect.** Run the scripts and queries one at a time. Period: since the last report minus 14 days; for a first
   report, the whole range agreed in Setup.
   *InfraNodus:* recall what earlier reports concluded about the changes in this run, and append the period's new user
   text and shipped changes to their graphs (`references/infranodus.md`, sections 3, 1 and 2).
2. **Read what each release was for.** From pull requests, commits, the changelog. Group changes released minutes
   apart into one release. One row per change a user could notice; skip internal work. When no expected outcome is
   stated, infer one, mark it as your inference, and ask the user to correct it.
3. **Experiments first.** Report every A/B test that ran in the period by arm: exposure, the steps, the outcome.
4. **Find the step each change touches.** For every change name the chain it acts on and measure each link: was it
   seen, was it acted on, did the next step follow, did the outcome follow. Use the `steps`, `features` and `messages`
   output; if the step a change touches is in none of them, write the query for it. A change whose own step has no
   event goes under "cannot be measured", with the event it needs.
5. **Feature use.** For a new or changed feature, its users as a share of active users, next to the core features.
   Where the data allows, split new accounts from long-time ones.
6. **Judge** each change, following `references/method.md`: worked, no visible change, made things worse, too early
   (with the re-check date), or cannot be measured. "Purchases did not move" is never the whole verdict: say which
   step moved and which did not. "No visible change" needs every link of the chain to be flat.
   *InfraNodus:* for each mover and each change that made things worse, compare what users wrote before and after it;
   for the period, compare what was shipped with what users ask for; check each verdict against the recalled ones.
7. **Check completeness** before writing. The report is not done until it has: every experiment by arm; a row and a
   verdict for every user-visible change, the largest ones (pricing, sign-up, design, onboarding) named in the
   summary; for each verdict the step that moved and two counts; new subscriptions against cancellations and
   established customers for the period; the feature table; what cannot be measured and why.
8. **Write.** Update the changes table (date, change, expected outcome, real outcome) and add a dated report in the
   shape of `references/report-template.md`. Never overwrite an outcome a person wrote; add to it.
9. **Remember and look ahead.** *InfraNodus:* once the user has seen the report, save its findings to the memory
   graph and derive at most three experiment proposals from the gaps (sections 3 and 4).
10. **Reply.** Experiments first, then the biggest changes of the period one by one with their verdicts, then what did
    not move. A summary that leaves out the largest release is wrong even when the report file has it. Then what is
    too early and when to look again, and what cannot be measured without new tracking. If a result reverses an
    earlier conclusion, say that first.

## What this skill does not do

- It does not prove causes. Before/after comparisons have no control group; only a real A/B test does. Say which kind
  each finding is.
- It does not change the product, the tracking or any production data. Missing tracking is reported, not added,
  unless the user asks.
- It does not run on a schedule by itself. Offer to set one up with whatever scheduler the user's agent has.
