---
name: tax-research
description: Research U.S. federal tax law with the LawDiver Tax tools. Find the Code, regulations, IRS guidance, Tax Court opinions, treaties and forms; read the law as of the transaction year; and check every revenue ruling, procedure or notice before citing it. Do not invent citations, statuses or quotes.
---

# Tax research (LawDiver Tax)

Use the LawDiver Tax tools only. Never invent a citation, a status, or text a tool did not return.

## Tools

| Tool | Use for |
|------|---------|
| `tax_search` | Code, regs, IRS guidance, forms, IRM (not cases, not treaties). Default limit 20, max 200. |
| `tax_retrieve` | Open one non-case item. Year defaults to latest held. Forms: set `includeInstructions`. |
| `get_tax_case` | Tax caselaw search / retrieve / good-law / citing cases / IRS context. |
| `get_tax_treaty` | Treaty search or retrieve (with implementing-legislation links). |
| `check_tax_authority` | Batch-check IRS guidance cites before citing them. |

## Steps

1. **Find Code, regs, and IRS guidance.** Call `tax_search` with the issue in plain words. Add `codeSection` when the user names one, and `asOf` when the question is about a past year. Do not use `tax_search` for cases or treaties.
2. **Find and open cases.** Call `get_tax_case`. Use `mode: "search"` for a hit list; pass `caseId` or a unique cite to retrieve with good-law and citing cases. `searchType` matches the main caselaw API (`auto`, `citation`, `boolean`, `semantic`, `hybrid`, `case_name`).
3. **Read the law for the right year.** Call `tax_retrieve` with `kind: "irc"` or `"treas_reg"`. Omit `asOf` for the latest held edition; set `asOf` to the transaction year when needed. Use `compareTo` for a redline. Annual U.S. Code editions print the law as of the end of the congressional session — read effective-date notes and say which edition you used.
4. **Read the guidance.** Call `tax_retrieve` with `kind: "irs_guidance"` (or `"irm"`) for each ruling, procedure, notice or letter ruling you rely on.
5. **Check before citing.** Call `check_tax_authority` with every IRS cite in your answer, in one batch.
   - Report the status exactly as returned. "No adverse action found" is not "good law": say what was checked and through which Bulletin.
   - If `codeChangedSince` is not empty, say the Code section changed after the guidance was issued.
6. **Precedent.** Letter rulings, TAMs and CCAs cannot be cited as precedent (IRC § 6110(k)(3)). They can still be authority for the substantial-authority standard (Treas. Reg. § 1.6662-4(d)(3)(iii)), with little weight once more than 10 years old. Keep the two ideas separate.
7. **Treaties and forms.** Use `get_tax_treaty` with `asOf` for a treaty position (retrieve includes implementing legislation). Use `tax_retrieve` with `kind: "form"` and `includeInstructions: true` when the user needs the form and its instructions.

## Output

- Lead with the answer, then the authorities with their citations and statuses.
- Give the `sourceUrl` for each primary source.
- An empty result is not proof an authority does not exist. Say what was searched.
