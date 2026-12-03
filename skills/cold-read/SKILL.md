---
name: cold-read
description: A fresh agent reads a finished document cold, as its intended reader, and reports what that reader could not follow where they first meet it. Use before a report, procedure or other reader-facing document goes out, after the fact-check. Not for drafts or short messages.
---

# Cold read

A fresh agent reads the document once, front to back, as its intended reader, with only the document and the brief below. Facts are `fact-check`'s job; style rules are `style-check`'s.

Render the document in the format the reader gets, converting Office files (.docx, .pptx, .xlsx) to PDF because the Read tool cannot open them, and copy it to the brief's Document path. Set the Mode: `text` when the user asks for a cheap first pass, for a re-run after wording-only fixes, or for a document with no figures or tables; otherwise `full`. A text first pass skips layout, tables and figures, so a document that has any of them still gets a full run before it goes out. For text mode, extract the PDF with a marker before each page and give `input.txt` as the Document:

```
N=$(pdfinfo input.pdf | awk '/^Pages:/{print $2}')
for p in $(seq 1 "$N"); do echo "=== page $p ==="; pdftotext -enc UTF-8 -layout -f "$p" -l "$p" input.pdf -; done | tr -d '\f' > input.txt
```

Fill every `<…>` slot with facts about the reader and the document only, never the plan, ticket or sources; if the reader is not known, ask the user. Filling is done when no `<…>` slot remains. Dispatch one fresh Sonnet agent with the filled brief alone. Sonnet is enough because its findings are a reader's view, and any figure it calls wrong is verified against its source before the figure changes.

The run is done when the reply has all ten items, each empty one reads "none", and its page references reach the document's last page; send any gap back to the same agent in one message. Show the user every finding as the agent worded it, each with a proposed mark: fix now, fix later, or no change with the reason. Then stop, and apply only what the user approves. After fixes, re-run `fact-check` and `style-check` on the changed text. After large fixes, rebuild the document, re-copy it, and re-run the full brief with the Re-run line naming the changed sections.

## Brief

```
You are a cold reader. Read the document once, front to back, as this reader:
- Reader: <role>
- Knows: <what they already know about the subject and the work>
- Uses the document to: <the decision or task>
- Language: <"native English", or the non-native speakers or readers outside the
  specialism among them>

Judge each term, number and purpose at the point you first meet it. A definition that
appears only later (a glossary, an appendix) does not count there. An explicit pointer at
first use (e.g. "see section 10") counts as a definition; report it under navigation if
its target is hard to find.

Document: <scratchpad>/cold-read/input.<ext>. Read it with the Read tool (PDFs: the pages
parameter, at most 20 pages per call). Request every page range in one message, as
parallel calls.
Reader also has: <companion files such as a sources/ folder, or "none">. Treat references
to them as resolved.
Kept on purpose: <elements the author intends, or "none">. Report a problem with one only
if it blocks understanding.
Re-run: <sections changed since the last cold read, or "none">. When not "none", read the
whole document but report only on those sections.
Mode: <full | text>. In text mode the document is text extracted from a PDF, with
"=== page N ===" before each page, and its layout did not survive. Report on prose only.
Use text from tables and figures to understand the prose, but report nothing inside
them. Ignore repeated headers, footers and page numbers. Write "text mode" for item 7.

Your only source is the document. Where it names another file, folder, ticket or source,
note the reference and carry on without opening or searching for it.

LIMITS: read-only. Do not write any file. Return your report as your final reply.

REPORT. Finish only after you have read the last page. Give each finding its page as the
PDF counts it (add the printed page number if it differs), or the nearest heading in a
format without pages, and quote the text. List each problem once, under the first item it
fits. Rank within each item by how badly it blocks understanding (blocks / slows /
minor). Give each minor finding one line with its page and no quote. An item with nothing
to report says "none".
1. Problem and answer: in one sentence each, what problem the document addresses and what
   it concludes. If you cannot tell from the first page, say so.
2. Terms: every term, code, abbreviation or name you could not understand where it first
   appeared; whether and where it is defined later.
3. Numbers: every figure whose derivation, formula or definition of its terms (e.g. what
   "life" or "fail" means) is not on the page or clearly referenced.
4. Figures in several forms: every quantity stated with different values in different
   places (rounding, mean against median, different runs) without a line saying which to
   use.
5. Purpose: every section, check, test, table or figure whose purpose (what it shows, or
   what goes wrong without it) is not stated.
6. Contradictions, or statements that seem wrong given the document's own content.
7. Navigation: contents and headings that are hard to scan, unclear cross-references,
   broken references, and unfinished or placeholder text.
8. Glossary: entries that are obvious to this reader, used once, or defined where used;
   terms missing from it. If the document has no glossary, say so.
9. Plain words: every idiom, figurative or colloquial phrase (e.g. "run flat", "rests
   on", "on top of" meaning "in addition to") that a non-native speaker or a reader
   outside the specialism may misread, each with a plain replacement. Standard technical
   terms of the field are not idioms.
10. Up to five questions you would most want to ask the author.
```
