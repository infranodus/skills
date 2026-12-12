# Release impact profile

Filled in by `/release-impact` during setup. Edit it when the setup changes. No secrets here: name where a credential
lives, never its value.

## Access and scope
- Product measured: (when one deploy ships several)
- Route per source: (direct read-only connection / API key / admin routes / connector / browser session) and its limits
- Unattended run possible: yes / no, what needs unlocking
- Request limits shared with the live product: (provider, pacing used)

## Product
- What it is:
- Plans: (free plan / trial with or without card / paid tiers)
- Steps of a new account's first days, in order, each recorded separately (never one composite):
  | Step | Event or field | First recorded on |
  |---|---|---|
- "Came back" means:
- Watershed dates: (changes to pricing, trial or sign-up that altered who signs up, with exact times)
- Data read from: (at least one window before the earliest change judged; billing at least six months back)
- Volume: new subscriptions a week / cancellations a week / releases a week

## Releases
- Source of production release times:
- Deployables released separately:
- Where the content of a release is described: (pull requests, changelog)
- Staging step between merge and production: yes / no

## Accounts and usage
- Store and access: (read-only connection, where its credential is named)
- Sign-up timestamp and its timezone:
- Internal and test accounts are excluded by:
- Tables or events for: first meaningful result / core actions / return

## Billing
- Provider or tables, and access:
- "Started paying" field, and whether a failed first charge counts there:
- Cancelled by choice vs failed payment is told apart by:
- A cancellation by choice is dated at: the decision / the end of the term
- Refunds:
- Link from billing customer to account: (keys, in order) / match rate at setup:

## Analytics
- Tools and projects:
- Share of accounts missed: (measured on which week)
- Environment or host filter:
- Experiments: | Name | Arms | From | To | Identity that carries the arm | Events to count |

## Other channels
- API / integrations / plugins and where their use is logged:

## Cancellation reasons
- Collected in:

## Windows
- New-account maturity: 3 days (purchase, first result), 8 days (return)
- Subscriber outcome window: 65 days from first payment
- Established customer: paying for 60+ days
- Re-check after a release: 14 days

## Output
- Changes table:
- Reports:
- Cadence:

## Privacy
- Never in output:

## InfraNodus (optional)
- MCP server connected: yes / no
- Project slug for graph names:
- User text that may be uploaded: (sources) / none
- Graphs: user voice `<slug>-user-voice` / shipped `<slug>-shipped` / findings `<slug>-impact`
- Findings may be kept as memory: yes / no
- Last upload of user text: / of shipped changes:

## Definitions
- Machine-readable copy of the steps, windows, watersheds, exclusions and experiments: `definitions.json` (scripts and
  queries read this file)

## Scripts and saved queries
| Piece | Path | How it runs | Last verified against the source (by which other path) |
|---|---|---|---|

## Cannot be measured yet
| What | Tracking it needs |
|---|---|
