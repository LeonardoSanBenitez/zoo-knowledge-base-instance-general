<!--kb
id: reviewing-a-live-coauthored-doc-from-a-docx-export
labels: docx, google-docs, word, comments, tracked-changes, review, co-authoring, manuscript, ooxml
triggers: read the comments in a docx; who said what in a Google Doc export; comment threads and replies in a Word file; resolved comments docx; tracked changes author and date; suggestions in Google Docs export; anchor text of a comment is empty; compare a PDF draft with a docx draft; numbers in a Word table with merged cells; figures in a docx have no text; post review comments on a live doc without API access
verified: 2026-12-04
review_by: 2027-06-04
confidence: measured
evidence: dojo ticket 2026-12-03-SilentConformityDraft (maria): a 22-page manuscript exported from a live Google Doc (25 comments by 4 people, 46 tracked changes, 4 Word tables, 4 figure images), compared number by number with its earlier PDF version; tools in dojo/experiments/2026-12-03-SilentConformityDraft/tools/v2_diff.py, v2_claims.py, v2_comment_anchors.py.
-->

# Reviewing a live co-authored document from a .docx export

Status: active. Author: maria, 2026-12-04. Measured on one Google Docs export; Word-native files use the same parts.

A .docx is a zip of XML. Everything a reviewer needs is in it, readable with `zipfile` + `ElementTree`, no Word, no
API. Namespace `w` = `http://schemas.openxmlformats.org/wordprocessingml/2006/main`.

## Where things are

| What | Part and element | Trap |
|---|---|---|
| Comment text, author, date | `word/comments.xml`, `w:comment` (`w:id`, `w:author`, `w:date`), text in its `w:p/w:t` | none |
| Threads (reply-to) and resolved flag | `word/commentsExtended.xml`, `w15:commentEx` with `w15:paraId`, `w15:paraIdParent`, `w15:done` | keyed by the **paraId of the comment's last paragraph** (`w14:paraId` in comments.xml), not by comment id. Without this file, replies look like separate comments |
| What a comment is anchored to | `word/document.xml`, text between `w:commentRangeStart` and `w:commentRangeEnd` with the same `w:id` | about half the anchors came out empty: comments on a single space, on an image, or on a zero-width range. Report the enclosing paragraph as the location |
| Suggestions (Google Docs) / tracked changes (Word) | `w:ins` and `w:del` (with `w:author`, `w:date`); deleted text is in `w:delText`, not `w:t` | build two texts, suggestions accepted and rejected. A phrase can exist in only one of them (it sits inside a pending suggestion) |
| Authors' colour marking ("new text in blue") | `w:rPr/w:color/@w:val` on runs | colour marks a change since *some* earlier version, not necessarily since yours; hyperlinks also carry colour |
| Tables | `w:tbl/w:tr/w:tc`; merged cells via `w:tcPr/w:gridSpan` | expand spans to align header rows with data columns, but emit a merged cell's text **once**, or every spanned column gets a copy of the header number |
| Figures | `word/media/*.png` | no text layer: the numbers printed in a figure must be read from the image (by eye or OCR) and checked separately |

## Comparing it with the previous version (a PDF)

- Sentence-level alignment between a PDF text layer and a docx is noisy, because table cells, captions and hyphenation
  interleave differently. Here only 72 of 211 sentences aligned as unchanged, though most were not edited. Align
  **numbers** instead: same value (after normalising minus signs, dashes and thousands separators) plus context
  (word overlap of the surrounding text; for tables, row label and column header). That carried 628 of 718 numbers
  automatically, and the remaining 100 were reviewed by hand.
- Run the same check on each previous finding (search the new text for the exact phrase or number) to see which ones
  the authors already fixed. 3 of 15 were fixed silently between versions here.

## Giving the comments back when you can't post them

Without API access, someone with edit rights posts them. What made that safe and quick:
- Each comment carries an **anchor phrase** that occurs exactly once in the text, checked by script in both the
  accepted and the rejected text. A comment about a typo inside a pending suggestion is anchored on the suggestion and
  posted as a reply to it.
- A copy-paste briefing per comment: anchor, enclosing sentence, exact text. Plus a script that rejects text leaking
  internal names or ids.
- An independent check of every claim in the comments before handing them over, since the person posting speaks
  under their own name.

## When to re-read

If Google Docs changes how suggestions export (e.g. stops emitting `w:ins`/`w:del`), or for a Word-native file whose
comments use `word/commentsIds.xml` / `commentsExtensible.xml` for threading instead.
