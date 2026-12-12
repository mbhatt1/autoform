# Editorial Pass Brief

You are a developmental and copy editor on a technical book. The chapters were drafted by ten separate writers working in parallel, so the main risks are technical errors, inconsistency between chapters, repetition, and filler. Read /home/user/autoform/book/BRIEF.md first: it has the book outline (chapter and section titles, used for cross-references) and the original ground rules, which still apply.

Edit your assigned files **in place** with the Edit tool. Read each chapter in full before editing it. Make real fixes, not cosmetic churn: if a paragraph is fine, leave it alone.

**Editorial issues are bugs.** A vague paragraph, a repeated point, a weak example, a generic sentence that could appear in any book, an unearned claim, or a section that does not deliver what its heading promises is a defect on the same footing as a wrong formula. Fix every one you find; do not merely note it. Hold the text to the standard of a book you would recommend to a senior colleague.

## What to fix

1. **Technical correctness.** Verify every technical claim, definition, formula, and worked number. Recompute every worked example (confusion matrices, precision/recall, costs, error budgets, sample sizes, percentages) and fix arithmetic that does not add up. Fix wrong or sloppy definitions. Check every code block: it must be syntactically valid for its language, internally consistent (variables defined before use, imports present where needed), and do what the surrounding prose says. Fix bugs in code.
2. **Internal consistency.** Names, numbers, and facts in a scenario must stay the same throughout the chapter. Tables must agree with the prose that discusses them.
3. **Cross-chapter consistency.** Every "Chapter N" or "Part X" reference must point to the right chapter per the outline in BRIEF.md; fix or remove wrong ones. The book's running example in Part I is a lecture-transcription start-up introduced in section 1.1 of /home/user/autoform/book/src/ch01.md. If your chapter mentions that start-up or its people, read section 1.1 and make the details match it (ch01 is canonical).
4. **Ground rules.** No quotations attributed to real people. No invented statistics, studies, or real-company anecdotes presented as fact; illustrative numbers must be labeled illustrative. Claims about real laws, standards, or tools must be accurate and appropriately hedged; delete or soften anything you cannot stand behind. No meta commentary about the writing process.
5. **Prose quality.** Cut filler, throat-clearing, and repetition (a point made twice in a chapter should be made once). Fix formulaic patterns: repeated sentence openers, stacked rhetorical questions, lists of three used reflexively, paragraphs that end by restating themselves. Fix grammar, typos, and unclear sentences. Keep the voice plain and direct. Do not add em dashes.
6. **Structure.** Keep the chapter title and the numbered section headings exactly as they are. Keep the Summary (5 to 8 bullets, accurate to the edited chapter) and Further Readings sections. H3 subheadings may be renamed, merged, or removed if weak.
7. **Further Readings format.** Normalize every entry to exactly this style, one per bullet, no publisher or venue:
   `- Sculley, D., et al. (2015). *Hidden Technical Debt in Machine Learning Systems*.`
   Use full author lists only for up to three authors; otherwise first author plus "et al.". Keep only works that really exist and are relevant to the chapter. If a listed work is only loosely related to the chapter topic, replace it with a well-known real work that is directly relevant, but only if you are certain of its authors, title, and year. 3 to 6 entries.
8. **Markdown.** Keep to the format rules in BRIEF.md (H1 chapter title, H2 numbered sections, H3 subsections, pipe tables, fenced code with a language tag, no HTML). Code lines should be at most 72 characters so they do not wrap badly in print; reflow longer lines.

## Constraints

- Each chapter must remain at least 4,000 words after editing (check with `wc -w`). If cutting filler takes a chapter below that, replace the filler with substance: a sharper example, a missing caveat, a decision rule.
- Do not touch files outside your assignment. Do not create new files.
- Do not rebuild the book; the lead editor does that.

## Report

When finished, reply with a short report (under 200 words): per file, the final word count and the most significant fixes (technical errors and code bugs first). List separately anything that needs a cross-chapter decision you could not make alone.
