# The InfraNodus layer

Optional. The scripts answer "did the numbers move". With the InfraNodus MCP server connected, the skill also answers
"why" and "what next" from text: what users write, what was shipped, and what earlier reports concluded. Without the
server, skip this file and leave the four sections it feeds out of the report.

Check once per run that the tools are there (`list_graphs` answers). If not, say in one line that the text layer was
skipped and how to connect it, and carry on.

## Consent and privacy (setup, once)

User text leaves the machine when it is uploaded to the user's InfraNodus account. Ask before the first upload and
record the answer in the profile under "InfraNodus":

- which text sources may be uploaded (cancel reasons, support requests, feedback, search or prompt inputs);
- whether findings may be kept as a memory graph.

Count before asking. First find how much usable text there is: remove system markers stored as text ("cancelled",
"subscription ended"), empty and duplicate items. Text written by agents, bots or staff (tool feedback, admin notes) is
not user voice: keep it in its own category and say so in the report. Ask for consent with the counts in hand; under
about 20 usable items per source, say the "why" comparison will not be possible yet.

Before any upload, in memory:

- remove names, emails, phone numbers, addresses, account ids, URLs with ids, and anything that says who wrote it;
- drop items that are only an identifier or a greeting, and items a person could be recognised from;
- never put a username or customer id in a category.

Graphs are created private. Do not make one public. Every tool call takes a `context` argument: 15-25 words, third
person, no personal data.

## Graph names

Lowercase, dashes, at most 28 characters. `<p>` is a short project slug from the profile.

| Graph | Holds | Written by |
|---|---|---|
| `<p>-user-voice` | What users wrote, one statement per item | `create_knowledge_graph` |
| `<p>-shipped` | One statement per user-visible change | `create_knowledge_graph` |
| `<p>-impact` | Findings of every report, as relations | `memory_add_relations` |

Write the names into the profile. On later runs append to the same names; never create a second graph for the same
purpose.

## 1. Why: what users write, before and after a release

**Build.** Collect the text items the profile allows since the last upload date (kept in the profile). One statement
per item, cleaned as above, under 1000 characters, with:

- `categories`: the source (`cancel-reason`, `support`, `feedback`, `request`) and, where known, the plan
  (`free`, `paying`). Pass them from the first upload: a graph keeps the settings it was created with.
- `timestamps`: when the user wrote it (ISO 8601).

Upload with `create_knowledge_graph` (`graphName: <p>-user-voice`, `statements`, `categories`, `timestamps`). Update
the last upload date in the profile.

**Read.** For each release worth explaining (a mover, or something that got worse), compare the same graph with
itself, cut at the release time, in windows equal to the ones the scripts used:

- What appeared after: `difference_between_texts` with `contexts` =
  `[{graphName, statementFilter: {from: <start>, to: <release>}}, {graphName, statementFilter: {from: <release>, to: <end>}}]`.
  The first item is the one examined for what it lacks, so this returns what the period after has and the period
  before did not.
- What disappeared: the same call with the two items swapped.
- What stayed: `overlap_between_texts` with the same two items.
- Narrow to one source with `statementFilter.categories` (for example only `cancel-reason`).

For the period as a whole, `generate_topical_clusters` on the latest window gives the themes to name in the report.

**Check the direction.** In a trial run, `difference_between_texts` with two `graphName` items returned the same
result whichever came first. So: run the comparison both ways and confirm the two results differ. If they do not,
pass the two sides as `statements` (you have the text locally) instead of graph names and check again. If the results
still match, do not report a difference: run `generate_topical_clusters` on each side and compare the clusters
yourself, and say that this is your reading.

**Judge.** A theme that appears right after a release is a lead, not a cause. Report it next to the number it may
explain, with the count of items behind it. Under about 20 items in a window, say there is too little text to compare
and list the themes without comparing. A filter that matches nothing is an error from the server: treat it as
"no text in this window".

## 2. Roadmap against demand: what was shipped, and what users ask for

**Build.** One statement per user-visible change from the releases script: its short name and one or two sentences of
what changed for the user, in the user's words where the changelog has them. `categories`: the area (`onboarding`,
`billing`, `import`, ...) and the release date. `timestamps`: the release time. Upload to `<p>-shipped` and append on
later runs.

**Read.** Over the report period, or a longer one the user asks for:

- Asked for, not built: `difference_between_texts` with `contexts` =
  `[{graphName: <p>-shipped, statementFilter: {from, to}}, {graphName: <p>-user-voice, statementFilter: {from, to}}]`.
- Built, not asked for: the same call with the items swapped.
- Where they meet: `overlap_between_texts`.

Apply the same direction check as in section 1 before reporting either list.

**Judge.** Put this next to the feature-use numbers. "Built, not asked for" together with low use is the finding worth
stating; either one alone is weak. Users rarely ask for infrastructure, fixes or pricing changes, so leave those areas
out of "built, not asked for".

## 3. Memory: what earlier reports concluded

**Recall, at the start of every report.** Before judging, read `<p>-impact`:

- `memory_get_relations` with `memoryContextName: <p>-impact` and `entityName` set to each change or feature in this
  run that existed before (`[[upgrade_prompt]]`, `[[onboarding_guide]]`), to get what was concluded about it.
- For a whole view of one topic, `get_node_neighborhood` on the graph.

Use what comes back in three ways: to fill "previously" in the report, to notice a re-check that has fallen due, and
to notice a reversal.

**Save, at the end of every report.** One statement per finding, after the user has seen the report:
`memory_add_relations` with `graphName: <p>-impact`, `statements`, `categories`, `timestamps`.

- Shape: `[[change]] <what happened to> [[metric]]: <from> to <to>, <period>, <chance or not>`. Two to four
  `[[wikilinks]]` per statement; reuse the exact entity names already in the graph so findings connect.
- `categories`: the verdict (`worked`, `neutral`, `worse`, `no-verdict`, `too-early`), the kind of evidence
  (`ab-test`, `before-after`) and the report date.
- `timestamps`: the release time of the change, so the graph can be read as a timeline.
- Numbers and dates only. No names, no customer text.

**Reversals.** The graph is a record, so do not delete. When a new run contradicts an earlier finding, add a
statement that says so and why (`[[early_use]] does not reduce [[voluntary_cancellation]]: replaces the earlier
finding, which rested on a half-linked sample`), with the category `reversed`, and say it at the top of the report.
When recalling, a `reversed` statement on an entity outranks older ones.

## 4. What next: experiments from the gaps

After saving, look for what has never been examined together:

- `generate_research_questions` on `<p>-impact` (default `optimize`; `useSeveralGaps: true` for more than one) gives
  questions that bridge clusters of findings which do not connect yet, for example the guide and paying subscribers.
- `generate_content_gaps` on the same graph names the clusters behind each question.
- `generate_research_questions` on `<p>-user-voice` with `optimize: 'gap'` gives questions from what users say.

Turn at most three into experiment proposals for "What to do next". For each: the change to make, the one number it
should move, whether that number can be measured with the tracking that exists, and how long a fair test needs at
current volumes. Drop a question that cannot be tested. Mark every proposal as an idea from the gap analysis, not a
finding. With fewer than about 15 findings in the graph, skip this step: there is nothing to bridge yet.
