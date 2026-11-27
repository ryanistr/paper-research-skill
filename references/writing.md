# Writing with verified citations

## Hard rule: em dash is prohibited

The character U+2014 EM DASH (`—`) must never appear in manuscript text written or revised under this skill. This applies to the body, headings, abstracts, captions, table and figure text, footnotes, endnotes, reference entries, and any inserted citation or comment text.

Replace it with a comma, period, semicolon, colon, parentheses, or a rewritten clause. Do not substitute it with `--` as a stylistic dash or hide it in a citation string. In verbatim quotations, choose a different excerpt rather than introducing an em dash; if no alternative exists, flag the quotation to the user instead of silently changing the source.

This is a writing rule, not a formatting preference to negotiate. When drafting or inserting any text, scan the produced text for `—` before finalizing.

## Claim–evidence alignment

For every sentence that states a fact about the literature, ask: which ledger key supports it? If there is none, either add a verified source or rewrite the sentence as the author's own reasoning/result.

- One citation can support one narrow claim. Do not attach five papers to a vague general statement and call it support.
- Distinguish what a paper *found* from what a paper *claims* or *suggests*. Use the exact verb from the abstract/full text when possible.
- If two verified sources disagree, say so explicitly and cite both. Do not pick the one that fits the argument.

## Paragraph patterns that work in a journal

**Setup → gap → this study**

> Several studies have mapped X in yeast [key1, key2], but only a subset quantified Y under condition Z [key3]. Here we measure Y directly using ..., addressing that gap.

**Method justification**

> We adopted the approach of Author [key] because it reports ... under comparable conditions. Details of the deviation are given in Methods.

**Result comparison**

> Our value (X) is consistent with Author [key], who reported Y under similar conditions, and lower than the value reported by Author [key2], whose substrate differed.

Each bracket contains a ledger key. Do not insert a citation at the end of a multi-claim paragraph where the mapping is ambiguous.

## Language and style

- Follow the target journal's style for in-text citation (numeric, author-year, or superscript). The MCP tool formats reference entries; the in-text form is chosen by the writer.
- For Indonesian-language manuscripts, keep DOI links and Latin names unchanged; translate only the surrounding prose.
- Avoid "-menurut studi" with no citation, and avoid "studi terbaru" unless the year and source are stated.
- Never write "highly cited", "seminal", or "landmark" from memory. A citation count from a tool result supports "frequently cited in [source] as of [date]", nothing stronger.

## Academic clarity, terminology, and antislop integration

- **Pair with `antislop-copywriting`:** zero *em-dash* (`—`), zero mechanical **boldface** on keywords inside `BodyText`/`ListParagraph`, zero inline-header patterns (`**Label**: description`), and break overly dense sentences (> 65 words or inline `(1)...(4)` lists) into natural short-to-medium sentences.
- **Keep standard English technical terms in English (*italicized*):** in Indonesian manuscripts, do not force stiff Indonesian translations (`jendela geser`, `ansambel pohon`, `suara mayoritas`, `luring`) or awkward loanwords (`fusi`); keep established English terms italicized (*tree-based ensemble*, *offline training*, *majority voting*, *motion artifact*, *offline-first*) and use plain Indonesian (`gabungan`, `kombinasi`) otherwise.
- **No raw code/variable shorthand or redundant parentheses:** avoid `T_c`, `T_sk`, `[f32; 9]`, `.rodata`, `(.rs)`, or compiler target triples outside formal equations/code blocks; keep math symbols only inside numbered equations with a plain-language explanation right after. Omit decorative/obvious parentheses in titles, captions, and table headers (`(Terukur)`, `(6 bulan)` when columns already list months 1–6).
- **Critical trade-off justification without meta-headings:** justify chosen technologies/methods critically (strengths, limitations, trade-offs, mitigation) in the prose, keeping headings clean and neutral (no "Evaluasi Kritis" / "Kajian Kritis" in headings). Keep all components (sensors, methods, diagrams, tables) unified end-to-end.
- **Proposal-appropriate scope & honest attribution:** for proposals (pre-implementation), keep the main body concise to the institution's page target (e.g. ≤ 10 pages excluding appendices), move large diagrams and detailed component comparison tables to Appendices, avoid locking micro-level implementation parameters in Chapter 1, and explicitly distinguish literature formulas/findings from the authors' own operational design thresholds.

## Human-readable tables

- **No semicolon clutter or symbol walls:** never cram multiple specifications into one wrapped paragraph separated by `; ; ;` or dense symbols (`MAE ≤`, `≥`, `→`, `/`, `&`). Put each item on its own bullet line (`•`) and use natural wording (`galat maks.`, `minimal`, `maks.`, `dan`).
- **Prevent orphan footer/total rows:** use `cantSplit` on all rows, `tblHeader` on header rows, and `keepNext` on header rows and short tables (≤ 6 rows).

## Final audit checklist

- [ ] Every in-text key exists in the ledger and in the reference list.
- [ ] No `retracted` or `not_found` source appears anywhere.
- [ ] Every preprint is labeled as such.
- [ ] Verdicts `caution` are either resolved or explicitly disclosed.
- [ ] Reference list order and formatting match the chosen style.
- [ ] Direct quotes include page/figure numbers from the full text, not just the abstract.
- [ ] No em dash (`—`) remains in any manuscript text written or revised under this skill.
- [ ] Provenance URLs and check timestamps are present in the ledger.
- [ ] Standard English technical terms are italicized (no stiff translations or awkward jargon), with zero raw code/variable shorthand (`T_c`, `[f32; 9]`, `(.rs)`) and zero redundant parentheses.
- [ ] Body prose passes `antislop-copywriting` (zero mechanical boldface, zero `**Label**:` inline headers, no > 65-word run-on sentences) and separates literature claims from author design choices.
- [ ] All tables are human-readable (bullet lines, zero `; ; ;` clutter, no orphan rows) and follow the exact template/guideline font size uniformly.
