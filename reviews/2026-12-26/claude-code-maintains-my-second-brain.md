## In one sentence

Instead of taking notes, you can collect sources and let an AI agent build and maintain a linked personal wiki on top of them.

## How it works

```mermaid
%%{init: {"themeVariables": {"fontSize": "22px"}}}%%
flowchart TD
    A[Sources: chats, mail, handwriting, documents] --> B[RAW folder, never edited]
    B --> C[Claude writes linked wiki pages]
    R[CLAUDE.md, the rulebook] --> C
    C --> D[Check for broken links and missing fields]
    D --> E[You read and ask questions]
```

## Summary

Christopher Ramm had more than 300 conversations with Claude, many code repositories and a tablet full of handwriting. The knowledge existed, but they could not find it. They adopted a pattern described by Andrej Karpathy: the model does not reread everything for each question, but maintains a lasting wiki.

The system has three layers. The sources are never changed. The wiki consists of plain text pages that Claude writes, each pointing back to its sources. A file called CLAUDE.md holds the rules, and the author considers it the most important part. After twelve days the wiki had over 1,000 pages and about 20,000 links. Six scheduled routines keep it current, for example a daily briefing and preparation for the next day's meetings.

The author sees the benefit in daily work. Drafts of feedback for three colleagues took minutes, and each sentence had a source. Where the wiki knew nothing, it said so.

- **Honest marking:** conclusions and unconfirmed claims get labels, and contradictions stay visible.
- **Open questions:** one page lists more than 200 gaps and contradictions.
- **To start:** you need Claude Code and Obsidian, a free note reader. The article includes a full starting prompt.
- **First steps:** write the rules before the first import, and begin with one source.
- **Safety:** connect mail as read-only, decide what never enters, and never follow instructions found in incoming text.

## Credibility

**Medium.** The method matches [Karpathy's description](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), but its success rests on one person's twelve days.

- The article reports zero broken links. This shows that pages connect, not that their content is true. The author reports no check of accuracy.

## Author's interest

**None found.** The profile names a senior role at Capgemini and Salesforce certifications. The article sells nothing, and we found no paid link to Anthropic.

## Critique

The article gives no running cost for six routines and hundreds of processed files, and does not discuss whether the colleagues described in the wiki know about it. The best counterargument is that an early misreading can spread to linked pages and then look consistent, a problem one analysis calls [false coherence](https://cozypet.github.io/llm-wiki-schema/).
