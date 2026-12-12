# Method

Rules for counting and for judging. Each one is here because breaking it once produced a confident wrong conclusion.

## When a change went live
- Use the moment a change reached production. Commit and merge dates are not release dates; a staging deploy is not
  a release.
- Deployables released separately (app, backend, packages) each have their own time. A dependency goes live with the
  release whose lockfile holds it.
- Keep every time in UTC and check each source's timezone before comparing them.

## Comparing
- Compare equal-length periods before and after a release, cut at the release time.
- Give every account the same time to act: "bought within 3 days of sign-up", "cancelled within 65 days of first
  payment". Leave out accounts too young to have had that time. Never compare "ever did X" across cohorts of
  different ages: older cohorts always look better.
- Report counts next to percentages, and say for each difference whether it could be chance (a two-proportion test is
  enough). With 5-20 purchases per period only large differences are detectable: say "cannot tell yet", not "no
  effect".
- Name every other release inside the same window. Do not credit a change with an effect another release explains.
  Changes shipped together cannot be separated: say so, and recommend shipping the next one alone.
- If something changed who signs up or how they pay (pricing, trial, sign-up flow), a window that straddles it compares
  two different audiences. Say so, and add a comparison window that stays on one side of it.
- A release under 7 days old is "too early". Give the date to check again (release + 14 days).
- A real A/B test outweighs any before/after comparison. Check that the arms are balanced and that the arm is recorded
  on the events you count.

## Which source owns which number
- The account store owns sign-ups and what accounts made. The billing system owns payments and cancellations. Use
  analytics events only for behaviour nothing else records.
- Measure how many accounts analytics misses before using it for anything per-account. The missing ones are rarely a
  random sample: buyers and technical users are often over-represented among them.
- Use outside the main interface (API, integrations, plugins) is usually invisible to product analytics. A customer
  who looks inactive there may be an active API user. Count every channel before calling anyone inactive.
- Events recorded from development or staging machines inflate counts. Filter by host or environment.

## Linking systems
- Report the match rate whenever records from two systems are joined. Below about 95%, find another key before
  concluding anything: the matched part is rarely a fair sample of the whole.
- A link that only exists for recent records selects survivors. Check the match rate by cohort month and by outcome.

## Subscriptions and cancellations
- "Became active" is not "paid". A trial that converts on a card that cannot be charged becomes active and is cancelled
  as unpaid a few weeks later. Count those apart: they never paid.
- Separate first-time subscribers from returning ones; reactivations often move the "started" date.
- Separate cancelling by choice from failed payments. They have different causes and different remedies.
- Judge established customers (paying 60+ days) as a share of those at risk at the start of the window.
- Before concluding that inactivity predicts cancellation, measure how inactive the customers who stayed are. In many
  subscription products most paying customers are dormant, and cancellers are no more so.
- A cancellation recorded only when the subscription ends hides scheduled cancellations. Say which one a source gives.

## Feature use
- Give every feature number a scale: its users as a share of active users, next to two or three core features.
- A feature that has no event cannot be measured. List it under "cannot be measured" with the event it needs.
- Where possible, split new accounts from long-time ones. New features are often used mainly by existing power users.
- Look for side effects on neighbouring features (a new confirmation step that halves the use of what it guards).

## Reporting
- State the two periods, both counts, and the source for every finding.
- Keep "what the data shows" apart from "what it may mean". Mark inferences.
- When a new run reverses an earlier conclusion, say so at the top and explain what changed (usually the sample).
- Do not put names, emails or identifying free text into a report. Quote a customer comment only when it says nothing
  about who wrote it.
