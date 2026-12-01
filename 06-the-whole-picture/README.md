# The whole picture: seven files for building a product with an AI agent

From the piece "The 7 files that keep an AI agent building the product you meant".

Seven files your coding agent reads before it works, so it builds the product you decided on, plus one for you. The last one, how-it-works.md, lets you follow your own product after many sessions.

Copy the seven files (everything here except this README) into your project's main folder.

**How to use the prompts.** Six of the files have a section whose heading starts with "Prompt:". Paste its prompt into ChatGPT, Claude or your coding agent, and save what it writes under that file's other headings. The prompts in how-it-works.md need a coding agent that can read your code. Leave the prompts in the files for next time: AGENTS.md tells your agent not to act on them unless you paste one.

## The map

| The part of the build | What goes wrong when the agent has to guess | Where you write it down |
|---|---|---|
| Who it's for, and why they'd pay | Features nobody asked for, and words that sell the wrong thing | `brief.md` |
| What you decided, and why | Settled questions reopened, and ideas you turned down suggested again | `decisions.md` |
| How the agent works on your project | The same mistakes in every session | `AGENTS.md` |
| What each screen and step does | Gaps filled with the most common pattern the agent has seen | `spec.md` |
| The order of the work | Sessions that start what they can't finish | `plan.md` |
| Where the last session stopped | Each session working out the state again from scratch | `handoff.md` |
| What the product does now, as built | You can no longer follow your own product | `how-it-works.md` |

How it looks, the words on every screen, the pictures, the launch and the ads don't get files of their own. The calls that matter about them go in the decision log, and the details go in the spec.

## Where to start

1. Write `brief.md` first, before any code.
2. Start `decisions.md` the same day, with the calls the brief made.
3. Have your coding agent fill in AGENTS.md's "Commands" in the first session. Claude Code reads AGENTS.md on its own when your project has no CLAUDE.md (version 2.1.277 and later). If you already have a CLAUDE.md, add the line `@AGENTS.md` to it, and Claude Code reads both. Keep AGENTS.md short: the agent has it in front of it for the whole session, and a long file gets followed less closely. Its "Rules for this project" start empty: add one line each time the agent guesses wrong in a way a rule would have stopped.
4. Write `spec.md` and `plan.md` for the first piece of work.
5. Your agent writes `handoff.md` at the end of the first session.
6. Have the coding agent write `how-it-works.md` when the first stage in `plan.md` closes, and update it at the end of every stage after that.

## A day with these files

- **At the start of a session,** the agent reads `AGENTS.md`, then the brief, the decision log and the handoff, and tells you in a few lines what it understood and what it plans to change. You correct it before any work starts.
- **During the session,** every call that matters goes into `decisions.md` as you make it, and smaller rulings go in the spec or the plan.
- **At the end,** the agent rewrites `handoff.md`, and you read it before you close the session.
- **At the end of a stage** (a batch of work in `plan.md` that closes with everything checked), the agent updates `how-it-works.md`. Then a reviewer agent in a new session, one that didn't write the file, checks it against the product. Its prompt is in `how-it-works.md`.

## If you work in ChatGPT or Claude without a coding agent

Make a project and add `brief.md` and `decisions.md` to its files. Paste the "Every session" part of `AGENTS.md` into the project's instructions, and add this line under it:

> You can't edit the project's files. When a step says to update decisions.md or handoff.md, write the new text in the conversation, and I'll paste it into the file. Skip any step about a file that isn't in the project, or about the code.

When a conversation gets long, ask for the handoff with the prompt in `handoff.md`, and start the next conversation from it.
