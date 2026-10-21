# claude-skills

Skills I use with Claude, one folder each. Take what helps you.

*Le skill che uso con Claude. Se vi aiutano, mettetele nel vostro flow.*

## Install

1. Download the folder of the skill you want, or clone the repo.
2. In Claude, open Customize > Skills > Add and upload the folder (or a zip of it).
3. Toggle it on. It triggers on the phrases listed in its description.

**Updating.** Claude keeps the version you uploaded. It does not sync from this repo. When a skill changes here, upload the new folder again, otherwise your chats keep running the old version.

Each skill is a single `SKILL.md` file with a `name`, a `description` that says when it fires, the instructions, and one complete example of the output. The instructions are in English and the output follows the language of the conversation.

## Skills

These skills are built for claude.ai Projects, where work is split across many chats that share the same knowledge.


| Skill | What it does |
|---|---|
| [italosan-recap](italosan-recap/) | Closes a chat in a claude.ai Project with a standard handoff: chat name, what was done, next chat, actions for you, and a hook to paste into it. |
| [italosan-project-knowledge-check](italosan-project-knowledge-check/) | Keeps a Project's knowledge and instructions aligned with what was decided, so the next chat does not start from stale files. `italosan-recap` calls it before writing. |

## License

MIT. See [LICENSE](LICENSE).
