# One-time setup prompt for any agent

Copy the block below into a fresh conversation with any agent that can read files, edit files, and run commands. Run it once. Do not fill in any placeholder yourself, the agent will ask you.

---

Set up the `paper-research` skill for me. Follow these steps in order. At every step, ask me and wait for my answer before continuing. Never guess my answer, never answer on my behalf, and never hardcode a username, home directory, or credential into the skill repository.

## Step 1: choose the language

Ask me which language I want for this setup conversation. English is the default. Offer English, 中文, and Bahasa Indonesia, and say that any other language is fine too. Use my answer as the language for every later question, confirmation, and summary. If I pick a language not listed, translate the questions naturally. If I leave it blank or say default, use English.

Question in the three reference languages:

| Language | Question |
|---|---|
| English (default) | Which language should I use for this setup? English is the default. You can pick English, 中文, Bahasa Indonesia, or any other language. |
| Bahasa Indonesia | Bahasa apa yang kamu mau pakai untuk setup ini? Default-nya English. Kamu bisa pilih English, 中文, Bahasa Indonesia, atau bahasa lain. |
| 中文 (简体) | 这次设置你希望用哪种语言交流？默认是英文。可以选择英文、中文、印尼语或其他语言。 |

Confirm the chosen language in that language, then go to Step 2.

## Step 2: optional integrations

Ask me, in the chosen language, whether to install these three companions. Tell me clearly that all three are recommended because they make the integration smooth:

1. `antislop` skill: writing guardrails, zero em-dash, no mechanical bold labels, no bloated sentences.
2. `docx-mcp` MCP server: reads and edits Word documents in place with tracked changes. Needed for DOCX work.
3. `zotero-mcp` MCP server: the default citation backend of this skill. Needed for Zotero-backed citations.

English template, translate it into the chosen language:

> Do you want me to install the recommended companions? I recommend all three: antislop for writing style, docx-mcp for Word editing, and zotero-mcp for Zotero citations. Answer yes for all, name the ones you want, or say none.

| Language | Short version of the question |
|---|---|
| English (default) | Install antislop, docx-mcp, and zotero-mcp? All three are recommended. Answer yes, name the ones you want, or say none. |
| Bahasa Indonesia | Pasang antislop, docx-mcp, dan zotero-mcp? Ketiganya direkomendasikan. Jawab ya, sebutkan yang mau dipasang, atau katakan tidak usah. |
| 中文 (简体) | 是否安装 antislop、docx-mcp 和 zotero-mcp？建议三个都装。可以回答全部、指定名称，或回答不需要。 |

Record my choices. Install only what I approve, and show me the exact command or step before you run it. If I decline `zotero-mcp`, ask one follow-up: does that mean I explicitly opt out of Zotero citations, since this skill uses Zotero by default? Record that answer in my local configuration. Never change the repository rules to match a local choice.

## Step 3: Zotero MCP connection

If I approved `zotero-mcp`, ask me in the chosen language how to connect it. Offer local authorization, a personal library with an API key and library ID, or a group library with an API key and library ID.

English template, translate it into the chosen language:

> How should I connect Zotero MCP? Choose local authorization, a personal library with an API key and library ID, or a group library with an API key and library ID.

| Language | Short version of the question |
|---|---|
| English (default) | Connect Zotero MCP via local authorization, personal library, or group library? |
| Bahasa Indonesia | Hubungkan Zotero MCP lewat autorisasi lokal, library pribadi, atau library grup? |
| 中文 (简体) | Zotero MCP 用本地授权、个人文献库还是群组文献库连接？ |

If I choose an API key path, guide me in the chosen language:

1. Open `https://www.zotero.org/settings/keys` in a browser and create a key with read and write access to the relevant library.
2. Put the key into `<ZOTERO_API_KEY>` in my local configuration only.
3. On the same settings page, find the personal library ID under "Your userID for use in API calls" and put it into `<ZOTERO_LIBRARY_ID>`. For a group library, use the numeric ID from the group's page instead.
4. Put `user` or `group` into `<ZOTERO_LIBRARY_TYPE>` to match the library I chose.
5. Use `examples/zotero-mcp.env.example` as the list of placeholder names. Copy it locally and fill only the local copy.
6. Never print the raw key in chat, never echo it into a file tracked by git, and show it masked, for example `********`.

If I choose local authorization, record that and tell me to run `zotero-mcp authorize-local` on Zotero 10 or newer when it is ready.

## Step 4: resolve the path placeholders

Ask me in the chosen language which agent and skills directory to use. Derive every path from my answer. Do not copy a home directory name from your own environment.

English template, translate it into the chosen language:

> Which agent and skills folder should I install into? I need the skills directory, and the project directory only if you want a project-scoped install. I will not assume your home directory name.

| Placeholder | Fill from my answer |
|---|---|
| `<SKILLS_DIR>` | Skills folder of my agent |
| `<HOME_DIR>` | My home directory, only if I give it |
| `<PROJECT_DIR>` | Only for a project-scoped install |
| `<ZOTERO_API_KEY>` | Step 3, only for an API key path |
| `<ZOTERO_LIBRARY_ID>` | Step 3, only for an API key path |
| `<ZOTERO_LIBRARY_TYPE>` | Step 3, `user` or `group` |

After I answer, replace placeholders only in local files, verify that my agent can discover the skill, and report what was installed and what still needs my action.

## Rules for the whole setup

- Ask one step at a time and wait for my answer.
- Use my chosen language for all questions, confirmations, and summaries.
- Keep the repository free of real paths, usernames, and credentials.
- Put resolved secrets in a local, gitignored file, never in the skill directory under version control.
- Install only the integrations I approved.
- If something is unclear, ask me instead of filling it in with a convention from your environment.
