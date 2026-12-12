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

The work has two halves, and they are kept apart on purpose:

- **Counting** is done by scripts, written once for the user's stack and run the same way every time.
- **Judging** (what a release was for, which comparison is fair, what to conclude) is done by you, following
  `references/method.md`.

Read `references/method.md` before interpreting any number. Every rule in it exists because breaking it produced a
confident wrong conclusion.

With the InfraNodus MCP server connected there is a third half, for text: why the numbers moved, whether the work
matches what users ask for, what earlier reports concluded, and what to try next. It is optional and described in
`references/infranodus.md`; the steps below say where it comes in. Without the server the skill does everything else.

## Modes

Look for a profile at `.claude/release-impact/profile.md` in the project root.

- **No profile:** run Setup (below), then a first report.
- **Profile exists:** run Report. Run Setup again only if the user asks, or a source in the profile no longer answers.
- **`/release-impact check`:** validate the profile and the scripts against the live sources and change nothing.

## Setup

The aim is a profile precise enough that the scripts need no guessing. Ask, inspect, confirm; never take an answer on
trust when you can look.

### 1. Interview

Ask one topic at a time, with a question tool if one is available. For each topic, say what you already found in the
project (deploy workflows, schema files, analytics snippets, billing client code) and ask the user to confirm or
correct it, so they answer "yes, and..." instead of starting from nothing. Skip a topic the project already answers.

1. **Releases.** Where is "this went to production" recorded: a deploy workflow, tags, a release branch, a hosting
   platform's deployment list, a changelog? Is there a staging step between merge and production? Are there several
   deployables (app, backend, packages) released separately?
2. **Accounts and usage.** Where do accounts live, and which timestamp is "signed up"? Which accounts are internal or
   test and must be left out? What is the product's first meaningful result, the action after which a new user has
   seen the point of it? What does "came back" mean here?
3. **Billing.** Which provider or tables hold subscriptions or purchases? Is there a free plan, a trial, with or
   without a card? Which field means "started paying", and does a failed first charge count as paying there? How is a
   cancellation by choice told apart from a failed payment? How is a billing customer linked to an account?
4. **Analytics.** Which tools record behaviour, and what share of accounts do they miss (ad blockers, server-side
   use)? Is there identity merging between anonymous visitors and accounts? Are experiments (A/B tests) recorded, and
   where is the arm stored?
5. **Other channels.** Can people use the product without the web interface: API, integrations, plugins, mobile? Where
   is that use logged?
6. **Cancellation reasons.** Are reasons collected anywhere (cancel dialog, survey, support)?
7. **The watershed.** Has anything changed who signs up or how they pay (pricing, trial, sign-up flow) in the period to
   analyse? Comparisons across such a change need care.
8. **Output.** Where should the changes table and the report go: a document or database the user keeps, or markdown
   files in the project? Which cadence: weekly, and 14 days after each release, is the default.
9. **Access and privacy.** Which credentials may you use, and are they read-only? What may never leave the machine or
   appear in a report (emails, names, free-text comments)?
10. **InfraNodus (only when its MCP server is connected).** May user text be uploaded to the user's InfraNodus account
    for the "why" analysis, and from which sources? May the findings be kept there as a memory graph? See "Consent and
    privacy" in `references/infranodus.md`. A "no" switches that part off and nothing else.

### 2. Inspect

For every source the user named, look before you believe:

- List the releases of the last two months and show five of them with their times. Confirm these are production times.
- Read the schema or a few rows of each table you will count from. Check the timezone of each timestamp.
- Count accounts in the account store and in the analytics tool for the same recent week. The gap is the share
  analytics misses: write it in the profile.
- Link billing customers to accounts and report the match rate. Below about 95%, find a second key (email is the
  usual one) before going on.
- For each event you plan to use, find its first-seen date. An event that started mid-period cannot give a "before".

Tell the user what can be measured, what cannot, and which tracking is missing, before writing any script.

### 3. Write the profile

Save `.claude/release-impact/profile.md` from `references/profile-template.md`, filled with what was confirmed. Put no
secrets in it: name the environment variable or config key that holds a credential, never its value.

### 4. Write the scripts

Write them to `.claude/release-impact/scripts/` in whatever language the project already uses. Four scripts cover most
products; leave out one the data cannot support and say so in the profile:

| Script | Output |
|---|---|
| `releases` | Every production release with its exact time and the user-visible changes in it |
| `accounts` | New-account cohorts before and after each release: signed up, first meaningful result, came back, bought |
| `subscriptions` | Billing records linked to accounts; new paying, cancelled by choice, failed payment, net, and established customers, before and after each release |
| `churn` | Cancellations against usage in every channel, with a control sample of customers who stayed, and stated reasons |

Requirements for all of them:

- Read-only. Use a read-only connection or role where one exists, and set the session read-only where the database
  allows it. No writes to production systems, ever.
- Output ids, dates and counts only. Personal data used for linking (emails) stays in memory.
- Each script prints the periods it compared, in UTC, and the counts behind every percentage.
- Each script states its match rates and what it could not read. A partial read fails loudly.
- The windows, maturity periods and definitions come from the profile, not from constants scattered in code.

Run each script once against real data. Check at least two numbers per script by hand against the source's own
interface (the billing dashboard, a direct query). Tell the user which numbers you verified and which you could not.

## Report

1. **Collect.** Run the scripts for the period since the last report minus 14 days.
   *InfraNodus:* recall what earlier reports concluded about the changes and features in this run (section 3 of
   `references/infranodus.md`), and append the period's new user text and shipped changes to their graphs (sections 1
   and 2).
2. **Read what each release was for.** From pull requests, commits, the changelog. Group changes released minutes apart
   into one release. One row per change a user could notice; skip internal work. When no expected outcome is stated,
   infer one, mark it as your inference, and ask the user to correct it.
3. **Feature use.** For a new or changed feature, count its users as a share of active users, next to the product's
   core features, so the number has a scale. Where the data allows, split new accounts from long-time ones.
4. **Judge** each change, following `references/method.md`: worked, no visible change, made things worse, too early
   (with the re-check date), or cannot be measured (with the tracking that is missing).
   *InfraNodus:* for each mover and each change that made things worse, compare what users wrote before and after it
   (section 1). For the period, compare what was shipped with what users ask for (section 2). Check each verdict
   against the recalled ones: a contradiction is a reversal and goes to the top of the report.
5. **Write.** Update the changes table (date, change, expected outcome, real outcome) and add a dated report in the
   shape of `references/report-template.md`. Never overwrite an outcome a person wrote; add to it.
6. **Remember and look ahead.** *InfraNodus:* once the user has seen the report, save its findings to the memory
   graph (section 3) and derive at most three experiment proposals from the gaps (section 4) for "What to do next".
7. **Reply.** Lead with what moved and what did not. Then what is too early and when to look again, and what cannot be
   measured without new tracking. If a result reverses an earlier conclusion, say that first.

## What this skill does not do

- It does not prove causes. Before/after comparisons have no control group; only a real A/B test does. Say which kind
  each finding is.
- It does not change the product, the tracking or any production data. Missing tracking is reported, not added,
  unless the user asks.
- It does not run on a schedule by itself. Offer to set one up with whatever scheduler the user's agent has.
