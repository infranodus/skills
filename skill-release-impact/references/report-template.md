# Report template

```
## Report on the changes of <period> (<date>)

<One or two sentences: what moved, what did not.>

### Experiments
- **<Test> (<from> to <to>):** <arm A: n, step, outcome> against <arm B: ...>. <Chance or not.>

### Trends across the period
- **<Finding not tied to one release>:** <new subscriptions against cancellations, established customers, net>.

### Biggest movers
- **<Change> (<release date>):** <the step it touches: before -> after, with counts and periods>. <The next step and the outcome.> <Chance or not>. <What else was in the window>.

### Mostly neutral
- **<Change> (<date>):** <what it was, in a clause>. <The numbers>.

### Made things worse
- **<Change> (<date>):** <the numbers>. <Reverted or still live>.

### No verdict yet
- **<Change> (<date>):** <why: too early, too few purchases, shipped with something else>. Check again on <date>.

### What users say (InfraNodus)
- **After <change>:** <themes that appeared / disappeared, with the number of items behind them>. <The number it may explain.>

### Shipped against asked for (InfraNodus)
- **Asked for, not built:** <themes>. **Built, not asked for:** <themes, with their use>.

### Feature use
<Table: feature, people, share of active users; core features first, new ones marked.>

### How far to trust this
- Method, small numbers, overlapping releases, sources and what they miss.

### What to do next
| When | What to do or check | What to look for |

Ideas from the gap analysis (InfraNodus), not findings:
- <change to make> -> <the one number it should move>; <measurable now? how long a fair test takes>
```

Rules for filling it in:

- "Experiments" comes first and lists every test of the period, including ones with no winner yet.
- Every user-visible change of the period appears in exactly one of the four verdict sections. The largest ones
  (pricing, sign-up, design, onboarding) are named in the opening sentences.
- A verdict names the step that moved. "Purchases within chance" alone is not a verdict.

- Every finding carries both periods and both counts.
- "Biggest movers" is for effects unlikely to be chance, or from a real A/B test. Everything else is neutral or has no
  verdict.
- A change that helped one number and hurt another goes where its effect on paying customers puts it, with both
  stated.
- "What to do next" has at most five rows, each with a date, and at most three gap-analysis ideas below it.
- The two InfraNodus sections appear only when the server is connected and the user allowed the upload. A theme from
  user text is a lead, not a cause: put it beside the number it may explain, with the count of items behind it.
- When a finding reverses an earlier one, the first line of the report says so: "Previously: ... Now: ... Because: ...".
