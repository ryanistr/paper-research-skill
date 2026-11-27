# Bibliography ledger template

Keep one row per cited work. This ledger is the audit trail between an in-text citation and the verification result that produced it. Save it next to the manuscript (for example `references/bibliography.md` inside the user's project), not inside the skill directory.

```markdown
| Key | Zotero key | First author | Year | DOI / ID | Status | Access status | Checked at | In-text locations |
|---|---|---|---|---|---|---|---|---|
| kucsko2013nanometre | ABCD1234 | Kucsko | 2013 | 10.1038/nature12373 | verified | downloaded | 2026-11-25T10:15:07Z | Introduction ¶2, Methods ¶1 |
```

Rules:

- `Status` is the exact verdict from `verify_citation`: `verified`, `caution`, `retracted`, `not_found`. Only `verified` rows may support an ordinary claim. Resolve or disclose `caution`; never use `retracted` or `not_found` as claim support.
- `Access status` is one of `downloaded`, `bot_detected`, `genuinely_locked`, `bad_file`, `unverified`, from pdf-access.md. Non-`downloaded` rows cannot support full-text claims; record the exact error, attempted routes, and a verified alternative title when available.
- `Checked at` comes from `checkedAt` in the `verify_citation` result.
- `Zotero key` is the Zotero `item_key` used for the citation. It is required unless the user explicitly opted out of Zotero; record the opt-out reason in the report.
- `DOI / ID` comes from the verified paper record. Copy it verbatim; do not reconstruct it from a pattern.
- `In-text locations` lists every place the key is cited. An empty location means an uncited entry : remove it from the reference list.
- Store the final formatted reference under the same key below the table:

```markdown
## References

- **kucsko2013nanometre**: Kucsko, G., ... (2013). ... https://doi.org/10.1038/nature12373
```

Before finishing, check that the set of keys in the table equals the set of keys used in the manuscript and in the reference list. Any mismatch is a defect, not a cosmetic issue.

## DOCX claim evidence

For DOCX work, keep a companion claim map with: heading + paraId + exact claim excerpt (or table/row/column/caption), source key, supporting page/section/table/figure, support verdict (supported/partial/unsupported), and inserted marker. Record detected citation style and evidence for it. Keep source keys stable even when numeric markers change.

Keep unresolved pre-existing references in a separate audit section. Their presence in the original does not make them verified. Do not silently remove them or claim a clean manuscript audit while they remain unresolved. `retracted` and `not_found` records must never support new claims, even with a note.
