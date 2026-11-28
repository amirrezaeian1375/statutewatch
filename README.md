# StatuteWatch

An Intelligent Contract that reads a provision page on legislation.gov.uk under
GenLayer consensus and settles what the publisher itself declares about that
provision: current to a printed date, free of outstanding effects, repealed,
partly repealed, or silent.

Anyone who cites a statute is citing a moving target. A section can be amended,
repealed, repealed in one jurisdiction only, or repealed in two of its eleven
subsections, and none of that is visible in the text of the section. The official
statute book does record it, in two places on the same page:

* a status declaration, printed in one of two mutually exclusive forms, and
* numbered amendment annotations recording what was done, when, and by which
  instrument.

Today reading those two is a human squinting at a footnote, or a mirror database
you have to trust to have refreshed. A mirror is a copy: it can be stale, it can
be wrong, and there is one operator behind it. StatuteWatch reads the publisher
directly, under consensus, and stores what the publisher said with the
publisher's own words attached, so that anyone can recompute the answer later.

## Live on studionet

Contract: `0xF8dB6988AdF9b4C926833800C998542EB931952F`
Deploy transaction: `0x209cf7bd9bc4e4549b988f75cffe0632f18d43cb6c5128560cf3fcb26b1f8a79`, FINALIZED, decision ACCEPTED
Explorer: https://explorer-studio.genlayer.com/tx/0x209cf7bd9bc4e4549b988f75cffe0632f18d43cb6c5128560cf3fcb26b1f8a79

Nine provisions were run against live pages, chosen so that every verdict the
contract can reach is reached by a real page and not by a fixture. They were
pinned in one transaction, `0xad4681698acc3ed1aa0380a8f67f7de569c45247046833294ac55649eebc14bd`, and all nine were read under consensus in
one more, `0xb79521a890ce8434f2ab00517431f8b562bd720b84d0bec191ad0c573faedfae`. Both are ACCEPTED, every record is SETTLED, and the
nine reads took 32.1 seconds of leader time with eight model calls, because the
as enacted page in row S5 has an empty region and settles with no model at all.

| # | provision | verdict | what the publisher printed |
|---|---|---|---|
| S1 | Data Protection Act 2018, s. 9 | CURRENT | up to date with all changes known to be in force on or before 26 November 2026 |
| S2 | Criminal Justice Act 1988, s. 139 | PARTLY_REPEALED | F4 S. 139(6A)-(6G) repealed (1.12.2020) by Sentencing Act 2020 (c. 17) |
| S3 | Human Rights Act 1998, s. 2 | PARTLY_REPEALED | F1 Words in s. 2(3)(a) repealed (19.8.2003) |
| S4 | Theatres Act 1968, s. 14 | PARTLY_REPEALED | F1 Ss. 12-14 repealed (S.) (27.1.2021) by Air Weapons and Licensing (Scotland) Act 2015 |
| S5 | Theatres Act 1968, s. 14, as enacted | NOT_STATED | (nothing, and no model is called) |
| S6 | Criminal Law Amendment Act 1867, s. 1 | REPEALED | F1 S. 1 repealed by Administration of Justice (Miscellaneous Provisions) Act 1933 (c. 36), Sch. 3 |
| S7 | Companies Act 1985, s. 1 | REPEALED | F1 Ss. 1-28 repealed (1.10.2009) by Companies Act 2006 (c. 46) |
| S8 | Misuse of Drugs Act 1971, s. 7 | NO_OUTSTANDING_EFFECTS | no known outstanding effects, no currency date |
| S9 | Regulation (EU) 2016/679, Article 5 | NO_OUTSTANDING_EFFECTS | no known outstanding effects by UK legislation |

Row S1 is worth a note, because a reader who opens that page today may be served
a copy declaring a different date. The publisher's CDN held more than one cached
copy at the time: the consensus nodes read one declaring 26 November 2026, and a
fetch of the same URL six minutes later was served one declaring 27 November
2026. The record stores the sentence the nodes actually read, and `checked_at`
pins the moment it was read, which is the only honest option: the alternative is
storing a date no participant ever saw.

Three of those rows are the reason the design looks the way it does.

S4 and S5 are the same provision. `section/14` is the revised view and says the
section was repealed in Scotland; `section/14/enacted` is the as enacted snapshot
of the same section and declares nothing at all, because an original text has no
revision status to declare. One contract, one page each, two honest answers, and
the difference between them is a fact about the publisher rather than a guess.

S2 is a page that declares itself up to date to a printed date and also carries a
footnote repealing seven of its subsections. Both are true. The verdict is
PARTLY_REPEALED and the footnote is what gets stored, not the assurance, because
a repeal outranks the declaration printed beside it. `in_force` answers **False**,
and that is deliberate: the section may well still stand, but a piece of it does
not, and this contract will not claim to know which piece stands. PARTLY_REPEALED
is not in the reliable set, so `in_force` does not vouch for it; the footnote,
which names `S. 139(6A)-(6G)`, is what a reader has to check.

S7 is a note that names a range, Ss. 1-28, and carries no limit of place or
purpose. A range that takes in the whole provision is a whole repeal, so this
settles REPEALED, not PARTLY_REPEALED.

`SUBMISSION.md` carries every transaction hash, the verbatim stored quotes, and
the audit rule by rule.

## The five verdicts

| verdict | the publisher said | stored evidence |
|---|---|---|
| CURRENT | the text is up to date with all changes known to be in force on or before a printed date | the declaration sentence, and that date verbatim |
| NO_OUTSTANDING_EFFECTS | there are currently no known outstanding effects, and no currency date is printed | the assurance sentence, and no date |
| REPEALED | a numbered annotation repeals this whole provision | the annotation verbatim, including its label and the repealing instrument |
| PARTLY_REPEALED | a numbered annotation repeals something finer than the provision, or in one place only | the annotation verbatim |
| NOT_STATED | nothing: no declaration and no annotation on the page | nothing, and no model is called |

CURRENT and NO_OUTSTANDING_EFFECTS are deliberately separate verdicts. The
second is a real assurance and a weaker one: the editorial team has finished
applying known effects but the page prints no date to which the text is current.
Folding the two together would destroy the only signal that distinguishes them.

`in_force` returns True for CURRENT and NO_OUTSTANDING_EFFECTS. It returns False
for PARTLY_REPEALED on purpose. A partly repealed provision may still be in
force, and this contract will not pretend to know which part of it is: the
footnote decides, not the verdict.

## How a provision settles

`open_provision(source_url)` pins one provision page and returns an id. It is
idempotent: one URL is one record, so two callers pinning the same section share
it. `open_provisions([...])` pins a whole list in one transaction. `resolve(id)`
then does the work for one provision under consensus, and `resolve_pending()`
does it for every provision that is not settled yet.

**Step 0, the contract reads the page.** It reads it with a plain HTTP GET,
`gl.nondet.web.get`, not with a browser render, and it converts the HTML to text
itself. That is forced by the publisher rather than preferred. The site sits
behind a bot challenge that a headless renderer cannot pass, and a probe
contract deployed to studionet measured it: rendering a provision page returned
zero characters, rendering the as enacted view returned "Max challenge attempts
exceeded", rendering the bare host returned the challenge page itself, while a
GET of the same provision page returned it whole with status 200. A GET also
reports a status code, and that is what lets the contract tell "the page was not
served" from "the page was served and declared nothing". The conversion keeps
text and drops scripts, styles, comments and markup, because a repeal word
inside the page's own machinery is not an amendment note, and the real pages
carry both.

**Step 1, the contract builds an evidence region.** Not the model, and not the
caller. The region keeps the publisher's status declaration and the numbered
annotations that mention repeal or revocation, and it deliberately excludes the
body of the statute. That exclusion is the point. Statutes talk about licences
being revoked and orders being repealed, and a region built from the statute's
own words would let a sentence of the Act pose as a fact about the Act. Theatres
Act 1968 s. 14 is about appeals, and its own text contains "a holder of any such
licence whose licence is revoked by the licensing authority" and "Where a licence
under this Act is revoked". Neither is evidence that s. 14 was repealed, and the
contract never shows either to a model.

An annotation is recognised by its grammar, not by a keyword: a label such as
`F1`, then a subject, then a repeal word within 45 characters of the label, then
`by` and an instrument within 150. A repeal word sitting deep inside a paragraph
of statute text is body text wearing a label, and is rejected.

**Step 2, if the region is empty, the provision settles NOT_STATED with no model
call.** An empty region is a fact that every validator rebuilds identically from
its own fetch, so there is nothing for a model to add and nothing for one to
distort.

**Step 3, otherwise a model transcribes the region.** It is asked for five
fields: `status`, `currency_date`, `status_quote`, `repeal`, `repeal_quote`, each
from a closed alphabet, each quote copied verbatim. The prompt contains no
expectation from the caller, because the caller supplied none: there is nothing
to steer towards.

**Step 4, the contract decides, and the reading only classifies.**

* A repeal outranks the assurance. A repealed page still prints "no known
  outstanding effects", because there is nothing left for the editorial team to
  apply, so that precedence is applied by the contract and a repealed section can
  never settle as clean.
* A claimed whole repeal is downgraded by evidence. The contract reads the
  subject of the annotation the model quoted, and if that subject is finer than
  the provision, a subsection, a paragraph, some words, an entry in a schedule,
  or if the note carries `(S.)`, `(E.W.)`, `(N.I.)` or "for specified purposes",
  the verdict becomes PARTLY_REPEALED whatever the model claimed.
* A missed repeal is refused, not believed. If the contract counts numbered
  repeal notes in the region and the reading reported none, the claim fails with
  `REPEAL_MISSED` rather than settling a partly repealed provision as clean.

## Why this is not a prompt wrapper

Five things are decided by code and cannot be moved by a model or a caller.

**The region.** The model never sees the page. It sees numbered lines the
contract cut out of it, identically on the leader and on every validator. It
cannot widen its own evidence, and a caller cannot widen it either, because the
only thing a caller supplies is a URL.

**The region is layout independent.** The contract converts the served HTML
itself and does not know how any line was broken on the way, so it does not rely
on that. Annotations are matched on whitespace collapsed text, and a status unit
is the sentence carrying the publisher's own phrase, with any navigation that
surrounded it trimmed off. Tested against real pages reflowed three ways, as published, as one
line, and as one word per line, the region and the verdict come out identical.

**The precedence.** Repeal over assurance, and whole over part, are applied by
the contract from the printed annotation.

**The vocabulary.** Five verdicts, three status kinds, three repeal kinds. A
label outside them is refused, not interpreted.

**The silence.** An empty region settles NOT_STATED without a model call, and a
validator certifies that silence only if its own fetch is also empty.

## How this differs from a mirror of the statute book

There are good centralised indexes of UK legislation: a SQLite image of 3,241
Acts and half a million provisions, ingested from this same publisher, with a
daily freshness check. That is a copy, and it is a trusted one. You ask the
operator's database what the publisher said, and the answer is only as current as
their last ingest.

StatuteWatch asks the publisher, at read time, and stores the answer on chain
with the sentence that supports it. The difference shows up exactly where a copy
is weakest:

* the record says which page the answer came from and quotes that page, so a
  reader can check it without trusting the pipeline;
* five validators fetched that page independently and agreed, so a single
  operator's bad ingest cannot produce the stored answer;
* an as enacted snapshot and a revised view of the same section give different
  answers, and both are correct, which a single flattened index cannot express;
* and when the page does not declare anything, the stored verdict is NOT_STATED
  rather than an inferred "in force".

## API

Four write methods.

```
open_provision(source_url: str) -> str      pin one provision page, returns "S<n>"
open_provisions(source_urls: list) -> str   pin a batch, returns "S1,S2,..."
resolve(provision_id: str) -> str           read one provision, returns its state
resolve_pending(limit: int = 0) -> str      read every unsettled provision,
                                            returns "SETTLED,UNRESOLVED,..."
```

A batch is one transaction, and every provision in it still gets its own fetch,
its own region, its own reading and its own certification. Batching saves the
caller transactions; it does not share evidence between provisions.
`open_provisions` checks every URL before pinning any of them, so one bad URL in
a batch pins nothing, and a URL already pinned returns the id it already has.
`resolve_pending` walks the provisions in insertion order and returns one state
per provision in that order, including provisions that were already `UNRESOLVED`,
so a page that failed to arrive once can settle on a later call without being
pinned again. `limit` caps how many provisions one transaction reads, which is
the mitigation if a large batch is ever too much work for a single transaction.

Eight view methods.

```
get_provision(provision_id: str) -> dict    the whole record
verdict(provision_id: str) -> str           CURRENT, NO_OUTSTANDING_EFFECTS, REPEALED,
                                            PARTLY_REPEALED, NOT_STATED, or "" if unsettled
currency_date(provision_id: str) -> str     the date the publisher printed, verbatim, or ""
quote(provision_id: str) -> str             the sentence or annotation stored as evidence, or ""
in_force(provision_id: str) -> bool         True only for CURRENT and NO_OUTSTANDING_EFFECTS
list_provisions() -> list                   up to 60 records, insertion order
count() -> int                              provisions pinned so far
rules() -> dict                             every criterion this contract applies, read off chain
```

`rules()` exists so the criteria are never documented in a file that can drift
away from the code: hosts, verdicts, which verdicts are reliable, the marker
phrases, the repeal words, the annotation letters, the extent qualifiers, the
subject markers, the size caps and the refusal reasons are all returned from the
deployed contract.

A record carries `id`, `source_url`, `owner`, `state`, `verdict`, `reason`,
`quote`, `currency_date`, `checked_at` and `version`. `version` increments on
every `resolve`, so a provision can be re-read as the statute book moves and the
number of readings is on the record.

### Errors and reasons

`open_provision` and `open_provisions` raise `URL_INVALID` for anything that is
not an https URL on legislation.gov.uk within 300 characters, including a URL
with an explicit port, `BATCH_TOO_LARGE` for a batch over 60 URLs, and
`CAPACITY_REACHED` past 2000 provisions. These are caller errors, and they are
raised, because nothing was stored and there is no record to carry them.

A source that cannot be read is stored, not raised. The record goes `UNRESOLVED`
with `SOURCE_FETCH_FAILED` when the page was not served, `SOURCE_TOO_LARGE` when
it exceeds 400000 characters, which is what an Act level page does, or
`SOURCE_EMPTY_OR_UNREADABLE` when less than 200 characters arrived. All three are
refusals rather than truncations: a page this contract cannot hold completely is
not read partially. They are stored rather than raised because they are found
inside the consensus block, where the leader and every validator hit the same
page. Raising them left all of those nodes holding the same fact and disagreeing
about it, which turned an ordinary source failure into an undetermined
transaction and no record at all. Stored, the refusal is something every node can
agree on, the record says why it failed, and `resolve_pending` can read it again
later.

A reading that cannot be certified leaves the record `UNRESOLVED` with a reason:
`EXTRACTION_FAILED`, `STATUS_INVALID`, `REPEAL_INVALID`, `QUOTE_INVALID`,
`QUOTE_NOT_GROUNDED`, `QUOTE_NOT_ANNOTATION`, `QUOTE_NOT_SUPPORTING`,
`DATE_INVALID`, `DATE_NOT_IN_QUOTE`, `REPEAL_MISSED`, plus the three source
reasons above.

## What a validator checks

Every validator re-fetches the page, rebuilds the region from its own fetch, and
refuses the leader's result unless all of this holds.

* A `NOT_STATED` claim is matched by an empty region in its own fetch. Silence is
  only certified by someone who also found nothing.
* The stored quote is printed inside its own region, so evidence cannot arrive
  from anywhere else on the page or from anywhere else on the internet.
* For a repeal verdict the quote begins with a numbered annotation label and
  carries a repeal word, so statute body text and the status line cannot ride
  along as proof of a repeal.
* For `REPEALED` the subject of the quote is the provision itself and carries no
  recognised limit, so a territorial or subsection repeal cannot be promoted to a
  whole one by a confident leader.
* For `CURRENT` the stored date is a well formed printed date and appears inside
  the stored quote, contiguously, so a date cannot be attached to a sentence that
  does not carry it.
* For `NO_OUTSTANDING_EFFECTS` no date was stored, because that declaration does
  not carry one.
* Its own run of the same decision reaches the same state, verdict, reason and
  currency date. Agreement on the label while disagreeing on the date is not
  agreement.

A validator that cannot read the page certifies a leader that could not read it
either, and refuses a leader that read it perfectly well. An honest outage is a
fact five nodes can share; it is not a reason to leave the transaction
undetermined.

## Limits, stated plainly

* **Only legislation.gov.uk.** A consensus about a document's own legal status is
  only meaningful when the publisher is the authority for it.
* **A provision page, not a whole Act.** Act level pages run past the size cap
  and are refused. Pin the section.
* **Only annotated repeals.** Repeal is established from the annotations the
  publisher numbers F, I, C, E, M, P and X. A repeal the publisher has not yet
  annotated is invisible here, and the provision settles on its status
  declaration instead.
* **"Cease to have effect" is not read as a repeal.** That wording is also used
  for provisions that are saved or modified. Guessing would be worse than saying
  nothing, so such a note does not produce a repeal verdict.
* **It reports what the publisher declares.** It does not advise on whether a
  provision applies to anybody's facts, and `in_force` is a statement about the
  publisher's own record, not legal advice.
* **Every page on the site carries the publisher's own caveat**: revised
  legislation carried on the site may not be fully up to date. That caveat is a
  property of the source, and this contract inherits it rather than removing it.
* **A quote is a snapshot.** Once stored, a quote is not re-checked unless
  `resolve` is called again, and the statute book moves without asking.
* **The CDN can serve two copies of one page.** A read where the leader and a
  validator are served different copies cannot agree, and comes back UNDETERMINED
  with nothing stored. The records stay PENDING and `resolve_pending` reads them
  again, so the recovery is one more transaction rather than a repair.

## Running it

```
pip install -r requirements.txt
pytest tests/direct -q
genvm-lint check contracts/statutewatch.py
```

112 tests, all of them running the real contract against the real genvm through
`genlayer-test`, with the page and the reading mocked at the nondeterministic
boundary and nothing else mocked. They cover every verdict, every refusal reason
in the list `rules()` publishes, all four write methods, four prompt injections
inside the page itself, nineteen results the validator must refuse, the same real
page reflowed three ways, and served HTML converted by the contract itself
including a page whose only repeal wording sits in a script block, a comment and
an attribute.

The suite runs against fixtures, which is exactly why it never caught the one
thing that mattered most: whether the publisher serves the page to the runner at
all. That is a property of the live site and no fixture can carry it. It was
checked separately, off chain and against the real pages: all nine demo URLs were
read over plain HTTP with a status of 200, converted with the recipe in this
contract, and every one of them reproduced the evidence region recorded in the
table above, with the same number of units and nothing lost.

`requirements.txt` pins `genlayer-test==0.29.2` and `genvm-linter==0.11.0`. The
contract pins its runner in its first line: `py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6`.
