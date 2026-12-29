# StarPort Scanner

A standalone Android app for encoders and rewinders. It talks to Job Manager, which is a separate repo.

- Read `docs/handoff.md` before anything else. It holds the goal, what the user decided, the open questions and the order of work.
- No design is approved. Ask the open questions one at a time, write a short design, and get the user's approval before app code.
- Only Android code goes here. Server changes go in `Nima-Mohammadzadeh/StarPort-JobManager`, following its own `CLAUDE.md`.
- Never run the real Job Manager or touch live jobs or serials. Use its demo sandbox and tests.
- Never commit the signing key, passwords or the shop's network addresses.
- Ask before pushing or opening a pull request. Leave the "Generated with Claude Code" line off pull request descriptions.
- Use short, plain words with the user. Say what was tested and what wasn't.
