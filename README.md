# paper-research skill

An agent skill for literature research and citation verification. The rule behind it is simple: every claim in a manuscript must be traceable to a real, verified paper, never to model memory.

## What it does

- Searches and resolves papers through the `paper-research` MCP server, checks DOI and retraction status, downloads PDFs, and reads the full text before citing.
- Routes citations through the `zotero` MCP server by default. A paper found elsewhere becomes a citation only after it exists as a Zotero item.
- Edits DOCX files in place with tracked changes, keeping the original structure, citation fields, and document metadata.
- Audits a citation from its marker, to the bibliography entry, to the work identity, to the source text, to the claim.
- Keeps manuscripts free of em-dash (`—`), mechanical bold labels, and other writing tells.

## Install

Copy this directory into your agent's skills folder. Replace the placeholder with the path your agent actually uses.

```
<SKILLS_DIR>/paper-research/
```

`<SKILLS_DIR>` depends on your setup. Choose the one that matches your agent, and do not hardcode another user's home directory:

- OpenCode user skills: `<HOME_DIR>/.config/opencode/skills`
- Claude Code user skills: `<HOME_DIR>/.claude/skills`
- Project skills: `<PROJECT_DIR>/.claude/skills` or `<PROJECT_DIR>/.opencode/skills`

Reload your agent so it discovers the new skill.

## Requirements

| Component | Role | Needed |
|---|---|---|
| `paper-research` MCP server | Search, metadata, retraction check, PDF retrieval | Required |
| `zotero` MCP server | Default citation backend | Recommended default |
| `docx-mcp` MCP server | Read and edit Word documents with tracked changes | For DOCX work |
| `antislop` skill | Writing style guardrails | Recommended |
| `markitdown` or `pdftotext` | Extract text from local PDFs | For full-text review |

The `paper-research` server exposes `search_papers`, `get_paper`, `verify_citation`, `format_citation`, `get_citation_graph`, `find_pdf`, and `download_paper`. Citation strings come from `zotero_export_bibliography`, not from memory.

## One-time setup

Paste the prompt in `ONETIME_SETUP.md` into a conversation with any agent once. It asks which language you want for the setup conversation, English by default, then asks which optional integrations to install, then guides the Zotero MCP connection and resolves every path placeholder from your answers.

No path, username, API key, or library ID is baked into this repository. Those values live only in your local configuration, which the agent fills in after you answer.

## Layout

- `SKILL.md`: trigger conditions, hard rules, workflow summary
- `workflow.md`: search strategy, screening, credibility gate, evidence extraction
- `SYSTEM_PROMPT.md`: ready-to-paste research assistant prompt
- `references/`: writing style, citation styles, Zotero routing, DOCX editing, PDF fallback, citation audit, bibliography ledger
- `examples/`: placeholder configuration for Zotero MCP
- `ONETIME_SETUP.md`: the one-time guided setup prompt

## Privacy

This repository contains no home directory names, usernames, API keys, or library IDs. Real values belong in a local, gitignored configuration file only.
