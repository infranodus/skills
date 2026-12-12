# Method

Rules for counting and for judging. Each one is here because breaking it once produced a confident wrong conclusion.

## When a change went live
- Use the moment a change reached production. Commit and merge dates are not release dates; a staging deploy is not
  a release.
- Deployables released separately (app, backend, packages) each have their own time. A dependency goes live with the
  release whose lockfile holds it.
- Keep every time in UTC and check each source's timezone before comparing them.

## Steps before outcomes
- Judge a change first on the step it touches: was it seen, was it acted on, did the next step follow. Outcomes
  (bought, cancelled) come last. A product with a handful of purchases a week cannot show one release's effect on
  purchases, but the steps have hundreds of accounts behind them and do react.
- Keep steps separate. A composite "activated" number (this or that or that) can stay flat while one part doubles and
  another halves.
- "Too few outcomes to judge single releases" is a finding about outcomes, not a conclusion about the releases.
  Report the steps, and judge outcomes over groups of releases or longer periods.
- A verdict of "no visible change" needs every link of the change's chain to be flat, not only the last one.

## History
- Read back at least one full window before the earliest change judged, and at least six months of billing.
- A watershed (a change to who signs up or how they pay) is a cut to compare across, with the warning that the
  audience changed. It is never the first day of the data: that leaves the largest change without a "before".
- When a "before" window would run past the first data, shorten both sides to the same length and say so.
- Outcomes that take weeks (kept after two payments) need cohorts that started months ago. The newest cohorts can
  only be judged on steps.

## Experiments
- Read each experiment on the identity that carries its arm. A landing-page arm on a visitor id that is never merged
  with the account is read from that visitor id's own events (visit, sign-up). "The arm cannot be joined to the
  account" does not make a test unreadable.
- Compare only those exposed after the experiment started. Existing accounts given an arm later are not a fair test.
- Before reading a lower count in one arm as behaviour, check that both arms send the same events.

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

## Reading without breaking anything
- A read is not harmless. A provider's request limit is often shared with the live product: pace every read, run one
  reader per provider at a time, and stop on a refusal. Tell the user at once if a limit was hit, with the times, so
  they can check for affected customers.
- Never print, quote or store a connection string, key or token. Scripts read them from the environment.
- A table field can start mid-period just as an event can. Check its first date before using it as a "before".

## Linking systems
- When the only shared key is personal (a login name, an email), join on a salted hash kept for the run and store
  neither the key nor an unsalted hash.
- Report the match rate whenever records from two systems are joined. Below about 95%, find another key before
  concluding anything: the matched part is rarely a fair sample of the whole.
- A link that only exists for recent records selects survivors. Check the match rate by cohort month and by outcome.

## Subscriptions and cancellations
- "Became active" is not "paid". A trial that converts on a card that cannot be charged becomes active and is cancelled
  as unpaid a few weeks later. Count those apart: they never paid.
- Separate first-time subscribers from returning ones; reactivations often move the "started" date.
- Separate cancelling by choice from failed payments. They have different causes and different remedies.
- Judge established customers (paying 60+ days) as a share of those at risk at the start of the window.
- Date a cancellation by choice either at the decision or at the end of the term, record which in the profile, and
  use it everywhere.
- Count use before a cancellation from real work (things made, messages sent, API calls), not from logins or page
  views, and leave out the day of the cancellation: the visit to cancel is itself activity.
- Draw the control sample from all active customers (every nth), never from "the newest N" a capped search returns.
- Before concluding that inactivity predicts cancellation, measure how inactive the customers who stayed are. In many
  subscription products most paying customers are dormant, and cancellers are no more so.
- A cancellation recorded only when the subscription ends hides scheduled cancellations. Say which one a source gives.

## Feature use
- Give every feature number a scale: its users as a share of active users, next to two or three core features.
- A feature that has no event cannot be measured. List it under "cannot be measured" with the event it needs.
- Where possible, split new accounts from long-time ones. New features are often used mainly by existing power users.
- Look for side effects on neighbouring features (a new confirmation step that halves the use of what it guards).

## Reporting
- Lead with experiments, then the largest changes by name. A report or summary that omits the period's biggest
  release is wrong.
- A finding not tied to one release (a shrinking base, a seasonal shift) goes in its own section, with the releases
  that could not explain it.
- State the two periods, both counts, and the source for every finding.
- Keep "what the data shows" apart from "what it may mean". Mark inferences.
- When a new run reverses an earlier conclusion, say so at the top and explain what changed (usually the sample).
- Do not put names, emails or identifying free text into a report. Quote a customer comment only when it says nothing
  about who wrote it.
