# Report template

```
## Report on the changes of <period> (<date>)

<One or two sentences: what moved, what did not.>

### Biggest movers
- **<Change> (<release date>):** <before -> after, with counts and periods>. <Chance or not>. <What else was in the window>.

### Mostly neutral
- **<Change> (<date>):** <what it was, in a clause>. <The numbers>.

### Made things worse
- **<Change> (<date>):** <the numbers>. <Reverted or still live>.

### No verdict yet
- **<Change> (<date>):** <why: too early, too few purchases, shipped with something else>. Check again on <date>.

### Feature use
<Table: feature, people, share of active users; core features first, new ones marked.>

### How far to trust this
- Method, small numbers, overlapping releases, sources and what they miss.

### What to do next
| When | What to do or check | What to look for |
```

Rules for filling it in:

- Every finding carries both periods and both counts.
- "Biggest movers" is for effects unlikely to be chance, or from a real A/B test. Everything else is neutral or has no
  verdict.
- A change that helped one number and hurt another goes where its effect on paying customers puts it, with both
  stated.
- "What to do next" has at most five rows, each with a date.
