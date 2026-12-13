---
name: project-knowledge-check
description: Checks that a claude.ai Project knowledge and instructions are current, consistent with what was decided and within size limits; consolidates documents that grew too much and adds to the instructions the rules that keep them from growing. Use after a decision that changes direction, before closing a chat, or when the user asks whether the knowledge or KB is ok ("la kb è ok?", "check the knowledge").
---

# Project knowledge check

Every new chat in a Project reads the knowledge and the Project instructions before anything else. If those contain old versions or superseded decisions, the new chat starts from the wrong place and repeats mistakes that were already fixed. If a document has grown past what the tools can read, the new chat starts from a truncated file without knowing it. This check keeps the knowledge aligned with what was decided, keeps every document readable, and makes sure the instructions say how to keep it that way.

It is designed for claude.ai Projects. Outside a Project, say so in one line and stop.

## When to run it

- Right after a decision that changes direction (a new tool, a new scope, a dropped option). This is when stale files do the most damage.
- Before closing a chat. The `recap` skill calls it.
- When the user asks whether the knowledge is ok.

## Steps

1. **List what is there.** Read the Project info: instructions, documents, uploaded files.
2. **Versions.** For every document created or changed in this chat, the latest version must be in the knowledge. Follow the versioning convention in the Project instructions. If there is none, propose one (a short progressive suffix in the file name, only the latest version kept).
3. **Superseded content.** Compare the knowledge and the instructions with the decisions taken in this chat. Look for anything that now contradicts them, such as old tools, old prices, old names, people no longer involved, options that were dropped. Search for the specific terms, do not rely on a skim. In a project that keeps an archive of superseded rules, a superseded rule left in a working document (struck through, or marked "superseded in chat N") is a defect: it goes to the archive with its reason, and the working document keeps only what holds today.
4. **Size and readability.** Measure every working document (count the bytes of what `project_read` returns, or read the size the tool reports). Thresholds:
   - **Over 150 KB**: warn, and propose a consolidation before the chat closes. Look for the usual causes: a rule written in two places, chronicle that entered a rules document (who decided what in which chat, verification counts, commit hashes), open items already closed, superseded rules still inside. If the project splits its knowledge by function (for example `stato`, `piano`, `sistema`, `domande`, `archivio`), move each kind of content to its file.
   - **Over 256 KB**: the tools truncate it and no chat can read it whole. Say so plainly: this is the first thing to fix, by splitting the document by function before anything else. Do not let the chat close with a document in this state without the user knowing.
   Also report a document that doubled since the last version, even below the thresholds: that is the trend that leads to truncation.
5. **Exit rules in the instructions.** Read the Project instructions and check that they state how documents are kept from growing. The minimum is four rules: (a) every write to a working document classifies the entry (new rule; changed rule, with the old one moved to the archive with its reason; status, which replaces the previous status; chronicle, which stays out); (b) a document that passes 150 KB is consolidated before the chat closes; (c) one chat at a time writes a document; (d) where the archive and the status live. If any of them is missing, write the paragraph in the project's own words and hand it over as text to paste (step 7). If the project has no archive at all, propose creating `archivio-<progetto>_01.md` with the format "superseded rule → what holds now (when) — why", and say that the first consolidation will fill it. Do this once per project: if the rules are already there, say nothing.
6. **Exchange with the repository.** If the project uses `docs/ponte.md`, check that its "Da Claude Code" block is empty or closed; open items there mean decisions not yet carried into the plan. If the project keeps mirrors of the knowledge in the repository (`docs/knowledge/`), check that they carry the same version numbers as the knowledge, when the user's computer is connected.
7. **Fix what you can.**
   - A working document that is out of date gets a new version that describes the current state. Rewrite it, do not patch it with strikethroughs and notes, because a patched document still reads as the old one.
   - A historical document that should stay as it is (a brief, an original offer) gets a short notice at the top saying what is superseded and which file prevails.
   - A document over the threshold gets consolidated only with the user's ok, because consolidation is a rewrite: propose what would move where and how much it would weigh after.
   - Remove previous versions of documents you versioned yourself in this Project, once the new one is saved.
8. **Hand over what you cannot do.** Claude cannot edit the Project instructions from the Projects tool. If they are out of date or miss the exit rules, write the full corrected text as a document in the knowledge, tell the user to paste it into Project instructions, and delete the document once they confirm. (From a chat linked to the user's Chrome, the instructions can be written through the project page; say so and ask before doing it.) Same for files only the user can upload.

## Rules

- Never delete a document the user uploaded without asking. Deletions cannot be undone.
- Never delete a version until its replacement is saved.
- After the user says they made a change, read the Project info again and confirm. Do not assume.
- Never consolidate silently: the report says which document, from what size to what size, and what moved where.
- The exit rules are proposed in the project's language and lexicon, not pasted from this skill.

## Output

A short report in the language of the conversation, four parts at most.

- **Fixed**, what was changed, with file names.
- **Size**, one line per document above a threshold or growing fast, with the number and the proposal; leave the part out when everything is under 150 KB.
- **For you**, what only the user can do, with the exact file or text to use (the instructions paragraph with the exit rules goes here).
- **Ok**, a one-line confirmation when nothing else is needed.

No introduction, no list of files that were already fine. When writing in Italian, follow the same style rules as `recap`.

## Example

**Fixed**
- Rewrote the project plan as `project-plan_05.md`, removing the old CMS and the dropped supplier, and deleted `project-plan_04.md`
- Added a notice at the top of `original-brief.md` saying that the budget and stack sections are superseded by the plan

**Size**
- `project-plan_05.md` is at 210 KB, up from 160 KB in `_04`. Proposal: move the superseded rules in §5 to `archive_02.md` and the chat register to `status_03.md`, about 140 KB after. With your ok I do it before the recap.

**For you**
- Paste the text of `project-instructions_02.md` into Project instructions (it adds the paragraph on how documents are kept from growing), then tell me so I can check and delete the file

---

Part of [claude-skills](https://github.com/italosan/claude-skills) by Italo Sannino. MIT license.
