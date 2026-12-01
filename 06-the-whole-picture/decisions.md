# Decisions

Every call about the product, with its reason. The agent reads this file at the start of every session and treats it as the final word.

## Rules for this file

- Add new entries at the bottom. Never edit or delete an old one.
- To change a decision, add a new entry that names the one it replaces, and say why.
- Each entry has a date, the decision, the reason, and what would change your mind.
- If a decision isn't written here, it hasn't been made. The agent asks you instead of assuming one.
- Only calls that matter go here: who the product is for, what it does, what it costs and how it's built. Smaller rulings go in the file they belong to, such as the spec. Without this test, the log soon grows too long to read.

## Prompt: ask your agent to keep it

Put this in your agent's instructions, or paste it at the start of a working session:

> Whenever I make a call about the product in this conversation, write it as a new entry for decisions.md in the format below. If it changes an earlier entry, name that entry and say why. Before you suggest anything, check decisions.md, and if your idea goes against an entry, say which one.

## Example of the format (not a decision)

This shows how an entry looks. It is not a decision for your product, so delete it when you add your first entry.

### 2026-12-01 · Sign-in by email link only

- **Decision:** people sign in with a link sent to their email. There are no passwords.
- **Why:** most users sign in about once a month, and forgotten passwords would be most of the support work.
- **What would change my mind:** more than one in ten users asking for a password.
- **Replaces:** nothing.

## Entries

*Your first entry goes here.*
