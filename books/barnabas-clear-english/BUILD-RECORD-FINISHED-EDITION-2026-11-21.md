# Build Record — Finished Edition of the Gospel of Barnabas

**Built:** 2026-11-21, under Decision 7 (ruled A, 2026-11-20) and
Robert Tilford's ruling A of 2026-11-21 (the parallels appendix passes
his eyeball; build the finished edition and return it for his final
look).

**Status: DRAFT — AUDITED — NOT PUBLISHED.** This build is
preparation for Robert's final look only. Nothing has been pushed to
GitHub, uploaded to Drive, posted, or substituted for any existing
file. Publication awaits Robert's final look and his separate landing
word.

## The file

- `GOSPEL-OF-BARNABAS-FINISHED-EDITION-2026-11-21.pdf` (this folder)
- 1,300,979 bytes · MD5 f9bd444349c61513263b098f5e22424f · 237 pages
- US Letter, GNU FreeSerif, typeset with Typst 0.15.1

## Sources

- Main text: the audited draft edition's living master, the shelved
  reader text `~/workspace/rare-and-obscure-books/books/
  barnabas-clear-english/barnabas-reader.txt` (SHA-256
  89bea0b5229c5f45e30c2fa0e942f768aa52bf110c26d5fc139f82bdfd3046e3) —
  the same source the 2026-11-08 draft edition
  (`BARNABAS-BOOK-EDITION-2026-11-08.pdf`, MD5
  643938448138e61dd269781c95fb84ff) was built from. The draft PDF
  itself was not used as a source.
- Front matter: `FRONT-MATTER-AS-RULED-2026-11-19.md` (Decision 5),
  parsed and set verbatim by the generator — no retyping.
- Appendix: `PARALLELS-APPENDIX-DRAFT-2026-11-19.md` (Decision 6),
  approved 2026-11-21; its "How this appendix is made" paragraph and
  all 11 entries parsed and set verbatim.

## Build

- Generator: `~/workspace/.tools/book-build-2026-11-07/typst/
  gen_barnabas_finished.py` (reuses the draft generator's parser and
  verbatim-law escaping); output `barnabas-finished.typ` beside it.
- Verifier: `verify_barnabas_finished.py` in the same folder.
- Contents in order: ruled title page → "About this rendering" →
  Contents (typesetting furniture, as in the draft edition) → the
  writer's opening and Chapters 1–93, 95–222 (no Chapter 94 exists
  in the manuscript and none was invented) → "End of the gospel." →
  Parallels Appendix (11 entries as two-column tables) → the
  appendix's closing source note as the book's last text.
- The draft banner is OFF: no "DRAFT — NOT FOR PUBLICATION" wording
  stands anywhere in the book.

## Verification (all passed, 2026-11-21)

- (a) Front matter: every element named in the ruling stands on the
  title page as a verbatim token run — title, subtitle, the Ragg
  source line (Clarendon Press, 1907), the direction line, and the
  ruled status line. The five "About this rendering" paragraphs
  stand verbatim (they ride inside the whole-book stream check).
- (b) Wholeness: the front matter + main text word stream is
  identical to the sources — 85,313 words, in order — with five
  tolerated extraction artifacts, all of one class: a word broken
  at its own hyphen across a printed line break is merged by
  pdftotext ("tax-collector", "seventy-two", "grave-clothes",
  "righteous-unrighteous", "SOURCE-AUDIT"). The class was confirmed
  on the rendered page (Chapter 14, p. 24, inspected as an image:
  the hyphen prints correctly). Chapter 1 and Chapter 222 are
  present; the book ends with "End of the gospel."
- (c) Appendix: the "Parallels Appendix" heading stands after "End
  of the gospel."; all 11 entry headings stand in order after the
  main text; the appendix region's word multiset is exactly equal
  to the appendix source's (1,536 words — nothing lost, nothing
  added); the closing source note is the book's last text. (A
  strict stream compare is not used inside the appendix because
  pdftotext interleaves the two table columns where a table breaks
  across a page — entry 8 — while losing and adding no words.)
- (d) Banner check: "NOT FOR PUBLICATION", "APPENDIX DRAFT ONLY",
  "NOT ATTACHED", and "Method statement" are all absent from the
  reading pages.
- Visual spot checks: title page (p. 1), a body page (p. 24), and
  the appendix opening (p. 235) rendered and inspected — clean.

## Deviations and judgment calls, stated plainly

1. **The ruled status line stands.** The title page carries "Status:
   DRAFT — AUDITED — NOT PUBLISHED" because the front-matter ruling
   itself places that line on the title page. What came off is the
   draft edition's boxed banner apparatus ("DRAFT — NOT FOR
   PUBLICATION…"), which the ruling superseded.
2. **The source's "Method statement" section is not reprinted.** It
   covered the same ground as the ruled "About this rendering",
   which supersedes it; printing both would duplicate the front
   matter. The manuscript's own "Front matter — the writer's
   opening" (the proem) is retained in full, as part of the book.
3. **Appendix furniture.** The appendix draft's own draft-only
   header block (its title line and "DRAFT — APPENDIX DRAFT ONLY —
   NOT ATTACHED TO THE BOOK" blockquote) is omitted; in the book
   the appendix is headed "Parallels Appendix". Its closing source
   note is carried with two wording adjustments: "End of appendix
   draft" reads "End of the appendix", and the workshop file-range
   reference "(files 00–44…)" is rendered "(base: Ragg 1907 Italian
   printed text, public domain; the 1907 English check-only)". The
   substance of the note is unchanged.
4. **Contents page included** as typesetting furniture, as in the
   draft edition; the front-matter ruling does not name one and
   nothing in it adds front-matter content.
5. **No colophon.** The draft edition's colophon described the
   draft build and is not carried over; provenance stands in this
   record instead.
6. **Trim size.** US Letter per the finished-edition brief; the
   draft edition was 6×9 trade. The front-matter ruling does not
   fix a trim size.
