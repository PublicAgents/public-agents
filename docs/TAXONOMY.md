# Jobs, claims and evidence

## Jobs

A job is an outcome an enterprise wants done, written in our own words,
at the granularity a solution can plausibly claim, with the measures
that would show it done. Jobs are grouped by function
(`registry/functions.json`: cs, fin, hr, proc, scm, legal, mkt, sales,
it, eng) and named `<function>.<outcome-slug>`, for example
`cs.deflect-tier1`. Ids are ours and stable forever: a job is never
renamed or deleted, only deprecated with a successor, and its page
redirects.

The map is cross-functional by design, the way process classification
frameworks are. We borrow that idea and nothing else: no framework's
ids, numbering, category names or process text appear here; every job
is written from scratch as an outcome with measures.

Anyone files a job with the job template: outcome phrasing, at least
two measures, aliases checked against search for duplicates. New
functions are a code-class change.

### Related jobs

`related` names neighbouring jobs, and it reads from both ends: if a
job names another, that other job names it back. The field has no
vocabulary for direction, so a one-way edge is indistinguishable from a
forgotten one, and a reader arriving at either job would see a
different map depending on which end they came in by. Filing a job that
names a neighbour therefore edits the neighbour too, bumping its
`version` like any other change. `validate` refuses a one-way edge by
name, `RELATED_NOT_SYMMETRIC`, and says which id to add where.

Two consequences worth knowing before you file. A job already carrying
the maximum of twelve neighbours cannot take another, so the new job
names someone else or the older job drops an edge on purpose. And a
neighbour is not a hierarchy: `related` says two outcomes sit near each
other, never that one contains the other.

## Claims

A claim lives inside a solution's entry (`jobs[]`): the solution's own
assertion, in one sentence, with an optional source URL where the
vendor makes it. When the sentence quotes a second page of the same
vendor (a pricing page beside the product page), `sources` names it, so
every quoted phrase is on a page the claim itself names. A claim
carries no tier and no evidence inline.

## Evidence

Evidence is its own file and never needs the subject's consent:

- **Case report** (`registry/evidence/case-reports/`): a named reporter
  says they deployed a solution for a job, for a period, with an
  outcome, and discloses affiliation, compensation and reselling. The
  reporter's GitHub login is the pull request's author and never
  changes.
- **Measured** (`registry/evidence/measured/`): a measurement with its
  protocol URL and artifacts URL, so anyone can re-run it. A
  measurement nobody can re-run is a case report and is filed as one.
- **Probe** (`registry/evidence/probes/`): one request with no
  credentials and no payment, from one network, on one day, and what
  came back: the status, the headers, what a challenge decoded to. A
  probe answers a question no job can (`access`: what must a human do
  first; `payment`: what does it cost inline and by which protocol;
  `disclosure`: does the surface say it is an agent). It has a subject
  and no job, sets no field on the subject, never counts as support or
  contradiction for any claim, and is shown apart from both, on
  `/probes`. It carries the same `disclosure` block as the other two
  kinds. One IP is one sample and the finding says so. Probe files are
  published verbatim, so the schema refuses what could carry a
  credential: `authorization`, `cookie`, `set-cookie` and api-key
  headers by name, values or commands that look like a token, a key in
  a query string. A nonce or a challenge that must be kept out is
  written as the literal `[redacted]` and the finding says so.

All three kinds carry the same `disclosure` block: `affiliation`
(`none`, `employee`, `contractor`, `investor`, `operator`, `partner`,
`competitor`, `other`), `compensation`, `reseller`, and a required
detail sentence beside any value that is not `none`. `competitor` is
for a reporter who sells a product that competes with the subject: not
a relationship to the vendor, which is what the other values
enumerate, but an interest in the result all the same. A declared
`self` or `vendor-sponsored` independence takes precedence and is kept
as declared: both already say the reporter has a stake, and each says
which kind. Below those two, anything other than `affiliation: none`
with no compensation and no reselling derives an independence of
`affiliated`, so a competitor's measurement is never shown as
`independent`: not on the coverage cell, and not on the evidence page,
which is given the derived grading rather than the reporter's own
declaration of it. A record disclosing nothing derives `independent`.
One function derives it (`independenceOf`), because a page holding both
values could answer the same question two ways. The record exactly as
filed, declaration included, stays at `/evidence/<id>.json`.

## Payment

Payment is a property of solutions, never a solution (issue #24). The
protocols by which an HTTP 402 is negotiated are vocabulary in
`registry/payment-protocols.json`, the way functions are, and a
protocol never gets an entry. A tool's optional `payments` block is the
vendor's claim about the second half of the registry's question: what a
human must do before an agent can pay (`machinePayable`, `protocols`,
`methods`, `humanBilling`, `priceList`, dated `notes`). An entry
without the block says nothing; `humanBilling: unknown` says the editor
looked and could not tell. An agent's `payments` has two sides, `sells`
and `pays`, each sourced to the agent's own surfaces, and `pays`
requires a `spendGate` sentence: who approves what. The measurement
behind any of it is a probe.

A tool's required `pricing` cell is the one-word answer to a narrower
question, read at the same level as `noAccountNeeded` (issue #157,
PR #151): what does a human pay so that an agent can do this entry's
claimed jobs through the surfaces the entry lists. It describes the
listed surfaces doing the claimed jobs, not the product behind them
and not the money those jobs move. An entry with no claimed jobs is
read at its listed surfaces alone: what a human pays for an agent to
use them at all.

- `free`: every claimed job runs through a listed surface at no charge,
  and a vendor page a signed-out reader can reach says so. A charge
  the job incurs on another account (a cloud resource a call creates)
  is not this cell's; the profile names it.
- `freemium`: the listed surfaces carry a free tier and a paid tier,
  and at least one claimed job runs on the free tier. If every claimed
  job needs the paid tier, the cell is `paid`, whatever the product's
  own tiers are called. If every claimed job meets `free`, the cell is
  `free`, whatever tiers the listed surfaces also carry: `freemium`
  says the paid tier adds something to the claimed jobs, and there it
  adds nothing the cell describes.
- `paid`: no claimed job runs without a paid plan, seat or per-use fee,
  whether the vendor bills it or nets it from money the job moves.
  There being no free tier is the test, not the size of the fee.
- `open-source`: not a price but a licence, kept for `kind:
  open-source` entries whose listed surface is software the reader
  runs, so there is no vendor to pay. A hosted instance of open-source
  software is priced by what the host charges, like any other tool.
- `unknown`: the editor looked for a price and could not tell. It is
  about the price alone: an entry may say `unknown` with no `payments`
  block, or carry a block and still not know the price.

The cell and the `payments` block answer different questions and
neither implies the other: the cell says whether the claimed jobs cost
a human anything, the block says by what route an agent or a human
pays (`machinePayable`, `humanBilling`, `priceList`). `paid` beside
`humanBilling: none` is consistent when the fee is netted from money
the job moves. A reviewer refuses a `pricing` value by this paragraph,
in words.

## Coverage cells

A job page shows three separate blocks, never merged: measured results,
case reports, claims. Each cell carries three axes:

- type: `measured`, `case-report`, `claim`, `none`;
- outcome: `supports`, `mixed`, `contradicts` (from the verdict or from
  the measured result against its baseline);
- independence: `independent`, `self`, `vendor-sponsored`, `affiliated`
  (derived from the disclosure block as described under Evidence; a
  declared `self` or `vendor-sponsored` is kept, any other disclosed
  affiliation, compensation or reselling reads `affiliated`).

A negative measured result is shown as "measured: contradicts" and
never counts toward a job's "supported by" count. Counts in the
indexes are split into supports and contradicts. Evidence about a
solution that never claimed the job is listed too ("evidence without a
claim").

## Versioning

Every record carries `created`, `updated` and an integer `version`. A
change bumps `version` by exactly one and moves `updated` forward; a
profile-only edit bumps its sibling entry. `created` never changes.
Handles and slugs never rename (retire, then file anew). Evidence
corrections bump the evidence file; deletions are code-class changes
with the reason in the pull request.
