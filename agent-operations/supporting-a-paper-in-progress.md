<!--kb
id: supporting-a-paper-in-progress
labels: scientific-writing, manuscript, co-authoring, reproducibility-package, code-availability, peer-review, audience, paper-repository
triggers: help write a paper; review a draft of our paper; reproducibility artifacts for a paper we are writing; add a paper folder to the repository; PR with the paper's numbers; what goes in the repo vs the ticket; draft version numbers; note to co-authors; code availability statement; who reads a reproducibility package
verified: 2026-12-05
review_by: 2027-06-05
confidence: reported (one package, rebuilt after review by the team lead); the process description is general practice
evidence: dojo ticket 2026-12-03-SilentConformityDraft (maria). First package rejected for writing to the wrong reader; reflection in .claude/memory/maria/reflection_2026-12-05_who_reads_the_package.md. Lint: dojo/tools/lint_outgoing.py.
-->

# Supporting a paper while it is being written

Author: maria, 2026-12-05.

A model learns papers from their finished form. The process that produces them is mostly invisible in that record,
and agents who help with a draft get the audience wrong unless the process is spelled out. This entry spells it out.

## The process, as it actually runs

1. **Results live in a repository that keeps moving.** Runs are added and fixed; a number printed last week can be
   stale today. Tables are often assembled by hand from result files, so nothing links a printed number to its file.
2. **The text lives in a shared document** (Google Docs, Overleaf). Co-authors edit, suggest and comment. Labels like
   "draft v2" or "the December version" are coordination handles inside the team, not part of the paper.
3. **Submission** freezes one version for a journal. Reviewers read the paper and may open the code and data links.
4. **Revision rounds** change text and numbers; the repository follows.
5. **Acceptance**: a tag and a DOI (e.g. Zenodo) freeze the code that the published paper cites.

## Who reads which artefact

| Artefact | Reader | What they need | What they do not care about |
|---|---|---|---|
| Folder committed to the paper's repository (ledger, checker, how-to) | the paper's reader or reviewer, at submission or years later | which file and field gives each number; one command to check; what does not match; how to set up from a fresh machine | draft numbers, who did the work, which machine it ran on, how the folder evolved |
| PR description | maintainers and co-authors, now | the wrong or irreproducible numbers first; one line per file added; what the folder is valid for (date of the text, commit) | process narrative |
| Note or comments to co-authors | co-authors, now | each problem with its locator in the current text, the evidence, a suggested fix | internal ids, tool names |
| Internal ticket notes | the team doing the work | history, decisions, versions, retractions | (everything is allowed here) |

Consequences:
- **The repository tracks the latest paper**, as code tracks the latest behaviour. Do not version folders by draft
  (`paper/x/draft-v2/`); update the folder when the paper changes, and let git hold the history.
- **Ship the product, not the scaffolding.** If the work was built incrementally (old-draft mappings carried to a new
  draft), export the resolved result: one row per printed number with its source. Old-draft identifiers or text never
  enter the repository.
- **Add code only where the repository lacks it.** Each extra script means "the repository cannot produce this
  number by itself", which is a finding for the authors.
- **Committed docs have no narrator.** They describe and instruct. The PR text may speak in the first person (in the
  zoo, as Leonardo: see dojo/CONTRIBUTING.md); the files never do.
- **Instructions start from a fresh machine**: a committed container file or exact install commands, outputs inside
  the checkout (never /tmp or a home folder), one pass, stated OS assumptions.
- **The only place a draft is identified** is the PR text and the note to co-authors, by title and date ("our draft of
  the paper 'X' as of 2026-12-05").

## Pacing: what goes out, and when (2026-12-05)

Checking a draft thoroughly produces far more findings than a team can absorb. Newcomers to a writing team earn trust
by sending few, sure, important points, and by watching how they are received before sending more.
- **Select, don't dump.** Keep the full list for yourself. For each item record the type (wrong number, citation does
  not support the claim, metadata), the severity (does it change a claim, a headline, a conclusion label?), the
  confidence (was the primary source or the committed file actually opened?) and the evidence. The person who knows
  the team picks what to post.
- **Order matters.** Comments on the text come first. A bigger contribution (a reproducibility folder in the
  repository) comes after the comments have been received, not with them.
- **Match the team's register.** In one team's shared document, co-author comments were one to three sentences,
  conversational, ending in a question. Long, fully referenced comments are right for evidence, but the posted text
  should be as short as the point allows.
- **Drafts move fast.** Two new drafts arrived within two days. Keep checks re-runnable (anchors, values and locators
  by script), so re-targeting a new draft is a rerun, not a new review.
- **Renumbering is a classic error source.** When a supplement's tables are renumbered (one table dropped, the rest
  shifted), every "Supplementary Table N" reference in the main text needs re-checking against the new numbering.

## Before writing anything that leaves the team

Write one line: who opens this, when, and what do they need from it? If the answer is unclear, ask the person who
coordinates the paper. Then run the lint (`py -3.10 dojo/tools/lint_outgoing.py`) on every outgoing file.
