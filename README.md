# Build your family tree with ChatGPT

[**Open the family tree prompt**](https://github.com/tekthecreator/ai-family-tree/blob/main/prompts/ai-family-tree-prompt.md) and copy the full text into a private ChatGPT project.

This is the genealogy prompt from the video. Give Codex a few family clues, and it will work backward through accessible records, one generation at a time. The prompt asks it to build a family tree you can explore, show the evidence behind each connection, and keep track of unanswered questions.

> [!IMPORTANT]
> **Persistent mode is key to the workflow in the video.** At the time of filming (December 2026), using GPT-6.3 Astra in Persistent mode in the ChatGPT desktop app required a **paid ChatGPT subscription**. [OpenAI’s launch announcement](https://openai.com/index/introducing-gpt-6-3-astra/) lists Plus, Pro, Business, Edu, and Enterprise. Availability may change.

## Why Persistent mode matters

A marriage record might reveal a maiden name that leads to a census entry, which might identify another generation. Persistent mode lets Codex keep following those leads without waiting for you to type “keep going” after each step. The prompt also tells it to save progress after each family and switch branches when a lead runs cold.

Long searches can use your plan’s allowance faster. If a session ends, the research log gives you a place to resume.

## Get started

1. Open the **ChatGPT desktop app** and start a private project where Codex can save files.
2. In **Settings → General**, turn on **Persistent mode**. This adds the infinity button to the model picker.
3. Return to the chat and choose **GPT-6.3 Astra** from the model picker below the prompt box.
4. Click **∞** beside the reasoning slider. Check that the picker says **Persistent**.
5. Paste the [full prompt](./Family-Tree-Prompt.txt). Fill in **My starting clues** and leave unknowns blank. Keep the research and file instructions below that section.
6. Send the prompt. When the first files are ready, open `FamilyTree/index.md` to explore your research.

See [OpenAI’s Persistent mode guide](https://learn.chatgpt.com/docs/long-running-work) for the setup steps and usage limits.

## What clues should I give it?

A place, an approximate year, and a relative’s maiden name can help distinguish people who shared a name. Here’s a fictional example based on the video.

```text
Full name or private label [Sam Reed]
Grandparents’ names [Rose Hart, my grandmother. Hart was her maiden name.]
Known family locations [Madison, Wisconsin]
Family stories or documents I’ve supplied [My family says Rose married Joe around 1954.]
```

The last line gives Codex a lead to check. If it finds two women named Rose Hart, the prompt tells it to keep their records separate until the evidence supports a match.

## What the prompt asks Codex to build

An [Open Knowledge Format (OKF)](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) bundle is a folder of linked Markdown files. You can follow a link from Rose’s profile to her marriage, then open the source citation to check the date yourself.

| Where to look | What you’ll find |
| --- | --- |
| `index.md` and `log.md` | A starting page and a history of updates |
| `People/` and `Families/` | Biographies, name variants, dates, places, timelines, and family links |
| `Relationships/` | Evidence for each connection, confidence levels, and conflicting accounts |
| `Sources/`, `Events/`, and `Places/` | Citations, record locations, and the people involved in each event |
| `Diagrams/` | Ancestry charts and smaller family diagrams |
| `Research/` | Searches attempted, records still needed, and the next lead for each branch |

The prompt also requests a clickable offline tree, a GEDCOM export for genealogy software, migration maps, and a family history book. What Codex can produce depends on the records and tools it can access.

## Keep your research private and check the evidence

- **Keep personal details off GitHub.** Fill in the prompt privately. Keep your completed prompt, family documents, and generated files out of public repositories and comments.
- **Verify each generation.** Open the cited records and compare names, dates, places, and relatives before accepting a connection. AI can misread records or invent citations.
- **Expect gaps.** Some records are missing, restricted, or only available in person. The prompt asks Codex to document those gaps and suggest the next search. The family and records shown in the video are fictional.
