# Citation styles produced by the MCP tool

Examples below are taken from `format_citation` output for a verified record (DOI `10.1038/nature12373`) and are covered by unit tests in the MCP project. Copy the structure, not the content : always regenerate from the tool result for the paper you are using.

## APA 7

```
Kucsko, G., & Maurer, P. C. (2013). Nanometre-scale thermometry in a living cell. *Nature*, *500*(7460), 54-58. https://doi.org/10.1038/nature12373
```

- Author format: `Family, A. A., & Family, B. B.` (ampersand only before the last author).
- Up to 20 authors are listed; beyond 20: first 19, ellipsis, final author.
- Journal and volume are italic; issue is not.
- Preprints receive a `(Preprint)` tag after the title.
- Title case follows the source metadata. Journal style may require sentence case; adjust only if the target journal asks for it.

## IEEE

```
[1] G. Kucsko and P. C. Maurer, "Nanometre-scale thermometry in a living cell," *Nature*, vol. 500, no. 7460, pp. 54-58, 2013. doi: 10.1038/nature12373
```

- Numbering is supplied via the `index` argument; match the order of first appearance in your manuscript.
- More than six authors: list six, then `et al.` (no `and` before it).
- References section must be ordered by first citation, not alphabetically.

## Vancouver

```
Kucsko G, Maurer PC. Nanometre-scale thermometry in a living cell. Nature. 2013;500(7460):54-58. doi:10.1038/nature12373
```

- Initials have no periods or internal spaces.
- More than six authors: first six, then `et al`.
- Year and volume/issue/pages are separated by semicolons and colons.

## BibTeX

```bibtex
@article{kucsko2013nanometre,
  author = {Kucsko, Georg and Maurer, Peter C.},
  title = {Nanometre-scale thermometry in a living cell},
  journal = {Nature},
  year = {2013},
  volume = {500},
  number = {7460},
  pages = {54-58},
  doi = {10.1038/nature12373},
  url = {https://doi.org/10.1038/nature12373}
}
```

- Key: lowercase first-author family + year + first significant title word.
- Preprints use `@misc` with `howpublished` and `note = {Preprint}`.
- LaTeX special characters are escaped; braces inside titles are preserved via escaping.

## When the tool warns

- `No DOI found` → resolve the paper again by title or PMID; if still absent, cite from a verified source with an explicit note.
- `Paper has no publication year` → do not guess a year from a citation count or URL.
- `RETRACTED WORK` → remove from the manuscript entirely.
- `This is a preprint` → either find the published version or label it explicitly in text and reference list.
