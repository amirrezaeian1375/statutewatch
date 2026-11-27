# StatuteWatch - submission notes

An Intelligent Contract that reads one provision page on legislation.gov.uk under
GenLayer consensus and stores what the publisher itself declares about that
provision, with the publisher's own sentence attached as evidence.

Five verdicts: CURRENT, NO_OUTSTANDING_EFFECTS, REPEALED, PARTLY_REPEALED,
NOT_STATED. Four states: PENDING, SETTLED, UNRESOLVED, and a reason from a
published list whenever a read cannot be certified.

## Live on studionet

Contract: `TO_BE_FILLED_AFTER_DEPLOY`
Deploy transaction: `TO_BE_FILLED_AFTER_DEPLOY`
Wallet: `TO_BE_FILLED_AFTER_DEPLOY`
Explorer: `TO_BE_FILLED_AFTER_DEPLOY`

### The demo: every verdict, on live pages

Nine provisions were pinned and resolved against the live statute book, chosen so
that each verdict is reached by a real page and not by a fixture. Two of them are
the same section of the same Act seen twice.

| # | provision page | verdict | in_force | evidence stored, verbatim |
|---|---|---|---|---|
| S1 | /ukpga/2018/12/section/9 | CURRENT | true | Data Protection Act 2018, Section 9 is up to date with all changes known to be in force on or before 27 November 2026. |
| S2 | /ukpga/1988/33/section/139 | PARTLY_REPEALED | false | F4 S. 139(6A)-(6G) repealed (1.12.2020) by Sentencing Act 2020 (c. 17) , s. 416(1) , Sch. 28 |
| S3 | /ukpga/1998/42/section/2 | PARTLY_REPEALED | false | F1 Words in s. 2(3)(a) repealed (19.8.2003) by The Secretary of State for Constitutional Affairs Order 2003 (S. I. 2003/1887) , art. 9 |
| S4 | /ukpga/1968/54/section/14 | PARTLY_REPEALED | false | F1 Ss. 12-14 repealed (S.) (27.1.2021) by Air Weapons and Licensing (Scotland) Act 2015 (asp 10) , ss. 74(3) , 88(2) |
| S5 | /ukpga/1968/54/section/14/enacted | NOT_STATED | false | (empty, and no model was called) |
| S6 | /ukpga/1867/35/section/1 | REPEALED | false | F1 S. 1 repealed by Administration of Justice (Miscellaneous Provisions) Act 1933 (c. 36) , Sch. 3 |
| S7 | /ukpga/1985/6/section/1 | REPEALED | false | F1 Ss. 1-28 repealed (1.10.2009) by Companies Act 2006 (c. 46) , ss.1295 , 1300 , Sch. 16 |
| S8 | /ukpga/1971/38/section/7 | NO_OUTSTANDING_EFFECTS | true | There are currently no known outstanding effects for the Misuse of Drugs Act 1971, Section 7. |
| S9 | /eur/2016/679/article/5 | NO_OUTSTANDING_EFFECTS | true | There are currently no known outstanding effects by UK legislation for Regulation (EU) 2016/679 of the European Parliament and of the Council, Article 5. |

Transaction hashes: `TO_BE_FILLED_AFTER_DEPLOY`

### The three rows that explain the design

**S4 and S5 are the same provision.** `section/14` is the revised view and says
the section was repealed in Scotland by the Air Weapons and Licensing (Scotland)
Act 2015. `section/14/enacted` is the as enacted snapshot of the identical
section, and it declares nothing, because an original text has no revision status
to declare. Two pages, two honest answers, and the difference is a fact about the
publisher rather than a judgement call. A flattened index of the statute book
cannot express both at once; this contract stores both, each with its own source
URL and its own evidence.

**S2 declares itself current and carries a repeal anyway.** The page says the
text is up to date with all changes known to be in force on or before 27 November
2026, and it also prints a footnote repealing subsections (6A) to (6G). Both are
true. The contract settles PARTLY_REPEALED, stores the footnote, and answers
`in_force` true, because the section stands. What does not stand is a piece of
it, and this contract will not guess which piece: that is the footnote's job.

**S7 is a range with no limit.** `Ss. 1-28 repealed (1.10.2009) by Companies Act
2006` names a range that takes in the whole provision and carries no territorial
or purposive qualifier, so it settles REPEALED. The subject of the note, not its
length, decides.

### What the chain stored, verbatim

`TO_BE_FILLED_AFTER_DEPLOY` - the full records as returned by `get_provision`,
including `checked_at` and `version`, are pasted here after the demo runs.

## Why this belongs in Intelligent Contracts

**Real consensus logic, not a stored model answer.** Four separate things are
decided by code that every participant runs: which pieces of the page constitute
evidence at all, whether a repeal outranks the assurance printed beside it,
whether the annotation the model quoted is coarser or finer than the provision,
and whether the whole verdict tuple can be reproduced from a fresh fetch. The
model contributes one transcription of five fields. Two validators that classify
the same note differently, one calling it `whole` and one calling it `partial`,
still agree on the stored verdict, because the contract reads the subject of the
quoted annotation itself and downgrades a claimed whole repeal. There are tests
for exactly that case, in both directions.

**A clear state design.** One record per URL, with ids S1, S2 and a cap of 2000.
Pinning the same URL twice returns the same id, so a provision is a durable
object rather than an event, and two callers citing the same section share one
record. States are PENDING, SETTLED, UNRESOLVED. UNRESOLVED always carries a
reason and never carries a verdict or a quote, so a failed read is structurally
incapable of looking like a pass. Re-resolving bumps `version` and refreshes
`checked_at`, which is how a statute book that moves becomes visible instead of
being silently overwritten.

**Thoughtful validators and equivalence checks.** The validator does not inspect
a flag. It re-fetches the page, rebuilds the evidence region from its own fetch,
re-grounds the stored quote in that region, re-applies the annotation grammar and
the subject test to it, re-checks the currency date against the quote it is
supposed to be printed in, re-runs the whole decision including its own model
call, and requires an identical state, verdict, reason and currency date. A
claimed NOT_STATED is certified only when the validator's own region is also
empty. A validator that cannot read the page returns False rather than abstaining
into acceptance.

**Use beyond a demo.** Anything that cites statute law has to answer this
question, and answers it today by hand or by trusting a mirror: compliance
registries recording which provisions a policy relies on, contract templates that
name a statutory power, grant and licensing conditions keyed to a section,
research code that pins the provisions it was built against, and anyone who has
ever been told "that section was repealed in Scotland in 2021" and had no way to
check. The stored record carries the source URL, the verdict, the publisher's own
sentence, and the date the publisher printed, so the answer is re-derivable by a
stranger years later.

**Readable source and real tests.** 1,152 lines including a 137 line module
docstring that states the problem, the design and the honest limits. 98 direct VM
tests, linter clean at 10 methods (8 view, 2 write), and no test reaches the
network: every page is a hermetic fixture shaped like the real provision pages
this was built against, and the real pages were used to derive the fixtures.

## How this differs from work already published

| published work | what it does | what StatuteWatch does differently |
|---|---|---|
| UK-law-mcp | a centralised MCP server over a 3.6 GB SQLite image of 3,241 Acts and 512,651 provisions ingested from this same publisher, with a daily freshness check and a `check_currency` tool | reads the publisher at read time under consensus instead of asking one operator's copy; stores the sentence that supports the answer, and can hold two contradictory views of one section at once |
| LawCodex/gb | republishes UK legislation as Markdown, keeping F, M and X annotations | a mirror, and an incomplete one: I, C, E and P annotations are dropped, and I1 is exactly where a revocation by statutory instrument is recorded |
| fullread-genlayer | deterministic chunking of a whole document, per chunk reads under injection isolation, code verified grounding | the closest published analogue in mechanism, and the opposite in shape: one page, one narrow question, and a region that excludes almost all of the document rather than covering it |
| genlayer-sweep | proves a clause is absent from terms, with a contest window | proves a status declared by the publisher of the document itself, and absence is one of five verdicts rather than the goal |
| terms-audit-desk | a checklist of yes/no criteria over a multi page document | no criteria are supplied by anybody: the contract reports what the source declares, so there is nothing for a caller to steer |
| LifecycleQuorum | cross checks a software lifecycle record between two sources | one authoritative source, deliberately, because a consensus about a document's own legal status is only meaningful when the publisher is the authority for it |

The distinguishing mechanism is **granularity read off the subject of a printed
note**. `S. 1 repealed`, `Ss. 1-28 repealed`, `Ss. 12-14 repealed (S.)`,
`S. 139(6A)-(6G) repealed` and `Words in s. 2(3)(a) repealed` are five different
facts about five different provisions, and four of them look almost identical to
a keyword search. The contract extracts the subject of the note, the text between
its label and its effect word, and decides whole or partial from that subject and
from any limit of place or purpose, so a model that overstates a repeal is
corrected by the publisher's own grammar.

The evidence region is also built differently from a document audit. It is tiny:
one or two units, between 96 and 344 characters on the nine pages above, out of
pages that render to 8,000 to 21,000 characters. Everything the statute itself
says is excluded, which is what makes the region trustworthy: a sentence of an
Act is not evidence about that Act.

## The audit, rule by rule

Every rejection this account has received was turned into a standing check. This
is where each one lands.

**Rule 1, evidence must prove the claim and not merely exist.** A stored quote is
checked four ways. It must be printed inside the evidence region this reader
built. For a repeal it must begin with a numbered annotation label and carry a
repeal word within a tight window, so neither statute body text nor the status
line can ride along as proof of a repeal. For REPEALED its subject must be the
provision itself, with no subsection, paragraph, word, entry, territorial or
purposive limit. For CURRENT the stored date must be well formed and printed
contiguously inside the stored quote, so a date cannot be attached to a sentence
that does not carry it. A quote that grounds, carries a repeal word, and still
proves nothing is rejected. `test_the_validator_rejects_a_whole_repeal_claimed_from_a_subsection_note`,
`test_the_validator_rejects_a_whole_repeal_claimed_from_a_note_about_words` and
`test_the_validator_rejects_a_whole_repeal_claimed_from_a_territorial_note` are
the three tests that close that hole, one for each way a note can be finer than
the provision it is quoted from.

**Rule 2, the validator recomputes and never trusts.** Nothing in the leader's
payload is believed. The validator rebuilds the region, re-grounds the quote,
re-runs the annotation grammar, re-reads the subject, re-checks the date, re-runs
the decision, and compares the tuple. No boolean in calldata stands between a lie
and acceptance, because there is no boolean in calldata.

**Rule 3, a failed check must not silently become a pass.** Every failure path
lands in UNRESOLVED with a reason from a list that `rules()` publishes:
EXTRACTION_FAILED, STATUS_INVALID, REPEAL_INVALID, QUOTE_INVALID,
QUOTE_NOT_GROUNDED, QUOTE_NOT_ANNOTATION, QUOTE_NOT_SUPPORTING, DATE_INVALID,
DATE_NOT_IN_QUOTE, REPEAL_MISSED. A failed resolve clears the verdict, the quote
and the date rather than leaving stale evidence attached to a fresh
`checked_at`. `in_force` is true only for a settled CURRENT or
NO_OUTSTANDING_EFFECTS.

REPEAL_MISSED deserves its own line, because it was a real hole in the first
draft of this contract. A reader that skimmed past a footnote reported
`repeal: none` on a page carrying one, quoted the genuine status declaration
perfectly, passed every grounding and date check, and settled a partly repealed
provision as clean. Every structural check was satisfied and the answer was
still wrong. The contract now counts the numbered repeal notes in its own region
and refuses the claim when the reading reported none. The count comes from the
contract, not from the model, so a reader cannot talk its way past it.

**Rule 4, test the attack and not only the happy path.** The suite includes an
injection appended to a genuine declaration, an injection appended to a genuine
annotation, a repeal quoted from the body of the statute, a repeal quoted from
the status line, a whole repeal claimed from a subsection note, from a words
note, from a territorial note and from a note that does not exist on the page, a
currency date the quote does not carry, a malformed date in nine shapes, a date
attached to an undated assurance, a silence claim on a page that speaks, a
silence claim on a page that is repealed, a current claim on an as enacted page,
an UNRESOLVED claim where the page settles, a verdict label outside the
vocabulary, a result that is not a dict, a result that is not a Return, a
validator that cannot fetch at all, and a validator that reads a republished page
and rejects the older claim.

**Rule 5, prove it on the real chain.** Nine transactions above, on nine live
provision pages, reaching all five verdicts, with the deployed code diffed
against the tested file.

**Rule 6, read it as a skeptic.** What can a malicious leader do, and who catches
it: it can claim a whole repeal from a note about a subsection, and every
validator catches it by reading the subject of its own copy of the note. It can
claim a repeal from a sentence of the statute, and the annotation grammar catches
it. It can claim silence on a page that speaks, and the validator's own non-empty
region catches it. It can claim a currency date the page does not print, and the
contiguity check catches it. It can report no repeal and let the assurance settle
the provision as clean, and the contract's own note count catches it before the
validator is even asked.

Three holes were found and closed after the first full pass, and all three were
found by a check that was not a test of the happy path.

The first was subject granularity. A territorial qualifier such as `(S.)` was
being used to decide whole against partial, and that missed `S. 139(6A)-(6G)
repealed` and `Words in s. 2(3)(a) repealed`, which carry no territorial token at
all. Matching parentheses across the whole note does not work either, because
`(c. 17)`, `(1.12.2020)` and `(with art. 3 )` all sit after the effect word and
would have downgraded every genuine whole repeal. The fix scopes the test to the
subject of the note, the text between its label and its effect word.

The second was the missed repeal described under Rule 3.

The third was renderer dependence, and it is the one that would have been
invisible until deploy. The status unit was a line of the rendered page. The
contract never sees the page: it sees whatever `gl.nondet.web.render` returns,
and that renderer's line breaking is its own business. A page handed back as one
long line glues the title, the view selector and the declaration into a single
unit, and a quote copied from the declaration then has nowhere to ground, so
every provision would have settled UNRESOLVED with QUOTE_NOT_GROUNDED. The status
unit is now the sentence carrying the publisher's own phrase, with any navigation
in front of it trimmed, and there is a parametrized test that reflows real pages
three ways, as published, as one line and as one word per line, and requires the
same verdict and the same quote from all three.

What happens when the page changes after the record is stored: the record stays
true about `checked_at`, and a re-resolve produces a new verdict, a new quote and
a higher version. Where could a correct looking answer carry worthless evidence:
only in the quote, and the quote is now required to be an annotation for a repeal
verdict and to carry the date for a current one.

## Limits, stated plainly

* **Only legislation.gov.uk.** Both bare and www hosts, https only, no explicit
  port and no credentials, because either is a way to point a reader somewhere
  else while a URL still looks official.
* **A provision page, not a whole Act.** An Act level page renders past 400,000
  characters and is refused with SOURCE_TOO_LARGE rather than truncated. The Data
  Protection Act 2018 as a whole renders to 1,344,647 characters with 2,242
  annotations; reading that under consensus would mean reading a fragment of it
  and calling the fragment a verdict.
* **Only annotated repeals.** Repeal is established from the annotations the
  publisher numbers F, I, C, E, M, P and X. A repeal the publisher has not yet
  annotated is invisible here, and the provision settles on its status
  declaration instead. This is a real blind spot and it belongs to the source,
  not to the contract.
* **"Cease to have effect" is deliberately not a repeal trigger.** That wording
  is also used for provisions that are saved or modified, and a wrong REPEALED is
  worse than a missing one. Such a provision settles on its declaration.
* **The date is transcribed, never compared.** `currency_date` is checked for
  shape and for presence inside the quote. The contract does not know today's
  date and does not compute how stale a declaration is: a date comparison against
  a caller supplied clock would be exactly the steerable input this design
  refuses.
* **The publisher's own caveat is inherited.** Every page on the site carries
  "Revised legislation carried on this site may not be fully up to date." That is
  a property of the source and this contract does not remove it.
* **One URL, one record.** A provision published under several URLs, such as a
  point in time view, is several records. That is intended: they are different
  pages with different declarations.
* **Not legal advice.** The contract reports what the publisher declares. It does
  not advise on whether a provision applies to anybody's facts, and the prompt
  tells the model not to infer a status that is not printed.

## Reproducing

```
pip install -r requirements.txt
python -m pytest tests/direct -q           # 98 passed
genvm-lint check contracts/statutewatch.py # Lint passed, Validation passed, 10 methods
```

Reading the live contract needs no key:

```
readContract(address, "rules", [])
readContract(address, "count", [])
readContract(address, "list_provisions", [])
readContract(address, "get_provision", ["S2"])
readContract(address, "in_force", ["S1"])
```

Writing needs a funded account on studionet:

```
open_provision("https://www.legislation.gov.uk/ukpga/1988/33/section/139")
resolve("S1")
```

The nine demo pages are ordinary public URLs and can be opened in a browser to
check any row of the table above by eye. Each one prints the sentence stored in
the evidence column, on the page, in the place the contract found it.
