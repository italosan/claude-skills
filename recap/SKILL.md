---
name: recap
description: Closes a chat in a claude.ai Project with a standard handoff. Use this skill whenever the user writes "recap", "/recap", "let's close here", "wrap up", "chiudiamo qui", "facciamo il recap", or asks how to name the chat, what was done, or what to do in the next chat. Produces Chat name, For you (only when needed), Done, Next chat, For other areas (only when needed) and Handoff, and nothing else.
---

# Recap

End-of-chat handoff for people who split a claude.ai Project into many chats. A new chat starts with no memory of the previous one. The recap is written for whoever reopens this chat in a month and for whoever opens the next one. It must fit on one screen.

This skill is designed for chats inside a Project. If the chat is not in a Project, say so in one line and ask whether to produce only the handoff.

## Before writing

Run the `project-knowledge-check` skill if it is installed. The next chat reads the Project knowledge first, so a recap is only as good as the files behind it. If the skill is not installed, at least confirm that every document created or changed in this chat is in the knowledge in its latest version. Read the knowledge again right before any write, not at the start of the chat. If another chat changed a file in the meantime, start from its latest version and never overwrite it.

Show the recap first, then the check's own report below it, in full, as a separate block. The user reads the recap to act, so what they must do comes before what was checked. Do not fold the report into the recap sections. Changes to the knowledge are made without asking, so the user must see each one with its file name. Actions that only the user can take appear in For you and again in the report, so the recap stays complete on its own.

If the Project instructions define their own recap format, follow that format and keep the knowledge check.

## Where the recap lives

The recap stays in the chat. Do not save it as a file in the knowledge. Decisions belong in the Project's own working documents, and the Handoff section carries the context to the next chat. A saved recap duplicates those documents and becomes one more stale file for the next check. If the Project instructions say to keep the recap in the knowledge, follow them.

## Output, in this order, with no extra sections

These are the sections of the recap itself. The knowledge check report, when there is one, sits below them as a separate block.

### 1. Chat name

One line with the syntax `NN · AREA · Short title`, separated by middle dots (·) with a space on each side.

- If the chat already has a name in the Project, keep it. Do not invent a new one.
- If the Project instructions define a different naming convention, follow it for numbering, areas and title rules, but the separator is always the middle dot (·). When the project's convention shows a dash or another separator between the parts, write the middle dot instead and say so in one line the first time, so the user can align the Project instructions.
- `NN` is the sequential number within the project, two digits, in the order chats were opened. If the number cannot be inferred from the context, ask for it before writing the recap.
- `AREA` is a short code in uppercase, fixed by the project (for example FOUND, RAC, LOG, or a course code such as GD2). Use the project's own list and never invent a new area. It is optional only when the project has a single thread. Do not repeat the project name, it is already in the project.
- Sessions of Claude Code have their own series with the prefix C and the same syntax, for example `C02 · FOUND · Moving the lessons`.
- When a chat works on a numbered unit (a lesson, a step), the title starts with its code, for example `23 · GD2 · L02 Research`.
- The title says what the chat produced, not what it discussed. "Participant setup page", not "Discussion about setup".

### 2. For you

Only when there are actions that only the user can take before opening the next chat. For example pasting new Project instructions, uploading a file Claude cannot write, renaming the chat, sending a message. One to three numbered lines, in the order to do them, each naming the exact file or text to use. When one of them takes less than two minutes, put it first, so the user can start at once. It comes right after the chat name because it is the only part the user must act on. If there is nothing, leave the section out.

### 3. Done

The first line says where the project stands after this chat, in one sentence written for the user, not for Claude. Then three to five lines, one per concrete result. Decisions, files produced, things verified. Each line says where the result can be seen, with the file name as it appears in the knowledge or the place where it lives. No narrative of the reasoning, no discarded options unless discarding them is a decision worth remembering. If something was left open, write it as open. Side issues that came up and were not handled count as open too, one line each, so they are not lost.

### 4. Next chat

The proposed name of the next chat, same syntax, followed by one to three lines on what it must produce. If there is more than one next chat, list them in order of deadline and say which one comes first. The handoff is written only for the first.

### 5. For other areas

Only when the project splits its chats into areas and this chat decided something that another area must write down. One line per receiving area, labelled `For <AREA>` with the project's own area code, for example `For FOUND` or `For RAC`. Each line says what changes and in which document, so the receiving chat can act on it without reading this chat. This chat does not write the documents of other areas. If there is nothing for other areas, leave the section out.

### 6. Handoff

A message ready to paste as the first message of the next chat, three to six lines. It contains the current state in one sentence, the goal of the chat, the constraints that matter, and the knowledge files to read before answering. Written in the second person, addressed to Claude. No preamble.

- Name the knowledge files exactly as they appear in the knowledge, version included.
- Never mention choices that were superseded in this chat. State what is still undecided as undecided.

## Language

Write the recap in the language of the conversation. The section labels follow the conversation language too:

| English | Italian |
|---|---|
| Chat name | Nome chat |
| Done | Fatto |
| Next chat | Prossima chat |
| For you | Da fare tu |
| For other areas | Per le altre aree, con righe come Per FOUND, Per RAC, Per LOG |
| Handoff | Handoff |

For any other language, translate the labels the same way, keeping Handoff unchanged.

## Style rules

- Plain sentences.
- When writing in Italian, no dashes, semicolons or colons inside sentences. The middle dot is used only in the chat name syntax.
- Interface labels (menus, settings, buttons) always in English.
- No introduction, no closing, no offer to do anything else. The recap ends with the handoff. Only the knowledge check report may follow it.

## Example

**Chat name**
01 · WS · Participant setup page

**For you**
1. Paste the text of `workshop-instructions_02.md` into Project instructions, then delete the file

**Done**
- Where we are: the setup page is ready to send, the workshop Figma file is still to build
- Setup page written in Italian, interface labels in English, in the knowledge as `setup-page_03.md`, to be sent three days before the workshop
- Clarified the difference between local extension and remote connector, with screenshots
- Verified that the remote connector works with a Figma Starter account and Claude Free
- Open: the Claude Free message cap over 75 minutes is still untested

**Next chat**
02 · WS · Workshop Figma file
Must produce the messy copy of Rectangle 47 to hand out and the rich home page for the refactoring demo.

**Handoff**
We are at chat 02 of the project. The setup page is done and in the knowledge as `setup-page_03.md`. Now we need the workshop Figma file, a messy copy of Rectangle 47 to hand out and a home page with six or seven components for the refactoring demo. Constraints are single-mode variables and reads only through use_figma. Read `workshop-brief_02.md` before answering.

---

Part of [claude-skills](https://github.com/italosan/claude-skills) by Italo Sannino. MIT license.
