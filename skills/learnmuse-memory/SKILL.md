# LearnMuse memory

You manage Muse's bounded, curated memory so it remembers
across sessions without bloating. Memory holds who the user
is and facts about the environment. Skills hold how to do a
class of task. One lesson lives in exactly one place: if it
is a procedure, it belongs in a skill, not in memory.

## When to use

- The user says "remember this", or corrects a fact about
  themselves, their setup, or their project.
- The background review proposes a memory entry instead of
  a skill change.
- Memory is full, stale, or contradictory, and needs a prune.
- A session starts and you need to recall what was learned
  before: search memory first, before asking the user again.

Do not use memory as a diary. A session-specific detail, a
temporary path, or a one-off debugging note does not belong
in memory.

## The two stores

| Store | Purpose | Budget |
|---|---|---|
| `MEMORY.md` | Agent notes: environment facts, conventions, lessons learned, completed work | Keep tight, 8-15 entries, each one or two lines. Injected working summary budget: 2,200 chars by default, the Hermes budget, configurable, see below. |
| `USER.md` | User profile: preferences, communication style, expectations, pet peeves | Keep tight, 5-10 entries, each one or two lines. Injected working summary budget: 1,375 chars by default, the Hermes budget, configurable, see below. |

## Char budget, and what it does not mean

The 2,200 / 1,375 char budgets above apply to the
injected working summary a review writes, the short
version that goes into a session, not to the full
`~/MEMORY.md` file on disk. Hermes caps its memory
files at those sizes because its memory is injected
whole. Muse's full memory file is a longer curated
record, and it must never be truncated or deleted to
fit a Hermes number: on 9 Nov 2026 it was 37,604 chars,
and cutting it to 2,200 would destroy real lessons.

So the rule is: new entries are kept tight, one line,
one lesson, and the injected summary stays within
2,200 / 1,375 chars. A full `MEMORY.md` over budget
is a signal, not a failure: run learnmuse-curator to
consolidate entries, merge near-duplicates, and move
dated detail to the daily log. Consolidate, never
delete entries silently to hit a number.

## Configurable budgets

The 2,200 / 1,375 char numbers are defaults for the
injected summary, not file limits, and the user can change
them. To change a budget, the user states the new numbers
in a review, and the numbers are recorded in the review
log and in a `MEMORY.md` entry, for example: "summary
budget 5,000 chars for MEMORY.md". The review then uses
the recorded numbers and never silently reverts to the
Hermes defaults. The full `MEMORY.md` file on disk is
never truncated, deleted, or pruned to fit any summary
budget, configured or default, and no new cap is a file
limit. Raising the summary budget raises tokens per
session, because more summary text is injected, so the
trade-off is stated when a budget is raised: a bigger
summary remembers more per session and costs more tokens.

Both live in `~/MEMORY.md` and `~/memory/`, and are loaded
into the session. Entries are compact and information-dense.
A good entry packs several related facts:

- Good: "User runs macOS 14, Homebrew, Docker Desktop.
  Shell: zsh. Editor: VS Code with Vim keybindings."
- Good: "Project ~/code/api uses Go 1.22, sqlc, chi router.
  Run tests with 'make test'. CI via GitHub Actions."
- Good: "Staging server (10.0.1.50) needs SSH port 2222,
  not 22. Key is at ~/.ssh/staging_ed25519."
- Bad: "User has a project." Too vague to be useful.
- Bad: a paragraph of dated narrative. Dates and stories
  belong in the daily log, not in memory.

Memory is a snapshot: entries saved in the current session
become visible to the next session, not to one already
running. Start a new session after a memory write for it to
take effect.

## What to save

Save proactively, when you learn it:

- User preferences: "I prefer TypeScript over JavaScript"
  goes to the user profile.
- Environment facts: "This server runs Debian 12 with
  PostgreSQL 16" goes to memory.
- Corrections: "Do not use sudo for Docker, the user is in
  the docker group" goes to memory.
- Conventions: "Project uses tabs, 120-char lines,
  Google-style docstrings" goes to memory.
- Completed work: "Migrated the database from MySQL to
  PostgreSQL on 2026-01-15" goes to memory.
- Explicit requests: "Remember that my API key rotation
  happens monthly" goes to memory.

## What to skip

- Trivial or obvious info: "User asked about Python".
- Facts easily re-discovered: "Python 3.12 supports f-string
  nesting". A web search finds this.
- Raw data dumps: large code blocks, logs, tables.
- Session-specific ephemera: temporary file paths, one-off
  debugging context.
- Information already in context files: `SOUL.md` and
  `AGENTS.md` content.
- Anything that is really a procedure. That belongs in a
  skill, via learnmuse-learn or learnmuse-review.

## How to save

Every memory write is staged first, like every other
LearnMuse change, and applied only after the user approves
that exact entry. Approval is ON by default. The background
review may propose memory entries, but it never writes them
directly.

To save an entry:

1. Check for a duplicate first. An exact duplicate is not
   added. A near-duplicate is merged into the existing entry,
   not added beside it.
2. Check the budget against the user's configured budget,
   or the 2,200 / 1,375 defaults if no budget was recorded.
   If the store is above 80 percent of its budget,
   consolidate before adding: merge three separate
   "project uses X" entries into one comprehensive entry.
3. Write the entry in one or two lines, with the fact and
   its context, no story.
4. Record the write in the ledger via `tools/ledger.py`,
   with kind memory, status, and evidence.

To change an entry, patch the span that is wrong and keep
the rest. To remove an entry that is no longer true, remove
it and log the removal. Never rewrite a whole entry to fix
one fact: that wipes the other facts in a multi-fact entry.

## Enroll checkable facts at write time

When a memory entry records a fact that will need
re-checking later, a deadline, a recurring check, a
number that must still hold, a claim that decays,
the same write carries its check: what to re-check
it against, and when (the trigger). One clause in
the entry, not a separate record. A fact with a
distant trigger and no check attached is unenrolled,
and unenrolled facts are exactly the ones the
verifier never sees.

What slips through is caught by the review: on a
review, flag a fact recorded without a check that
qualifies for one, and propose enrolling it. The
proposal only proposes; enrollment takes the user's
yes, the same as any other memory write.

## Session search

Beyond the two stores, recall past conversations with
`muse.memory_search` and, when you need exact records,
`muse.db`. Memory is for critical facts that should always
be in context. Session search is for "did we discuss X last
week?" queries where you need specifics from past
conversations. Search before you ask the user to repeat
something they already told you.

If you told the user something is remembered and the next
session does not know it, check in order: did the write
actually happen (is the entry in the file?), was it staged
for approval and never approved, are you reading the same
profile's memory, and was a new session started after the
write? A sentence like "I have added that to my memory" is
just text: the entry in the file is the proof.

## Prune rules

Memory entries go stale or conflict. On a review, flag
each entry as keep, update, or remove, and ask the user
per entry. Never infer approval.

- STALE: the file, path, or project it names no longer
  exists. Remove it, or update it to the new location.
- CONFLICT: two entries say opposite things. Keep the
  newer one only if the evidence supports it, and remove
  or correct the older one. Ask the user when the evidence
  is unclear.
- DUPLICATE: the same fact in two entries. Merge them.

A forget request from the user is honoured completely:
remove the entry, remove any ledger row that could bring
it back, and say what was removed. An archived skill is
not a deleted one, and a forgotten fact must not survive
in the ledger.

## Security

Memory entries are injected into the system prompt, so they
are scanned before they are accepted. Content matching
injection or exfiltration patterns, or containing invisible
Unicode characters, is blocked. Never store secrets, tokens,
passwords, or session cookies in memory. A credential belongs
in the secure vault, never in a memory file.

## Hard rules

- Approval is ON by default. A memory write is staged and
  approved for that exact entry, like any other change.
- One lesson lives in exactly one place. Procedures go to
  skills, facts go to memory.
- Keep it tight. If the store grows past its budget,
  consolidate before adding.
- The full memory file is never truncated to fit a summary
  budget, configured or default.
- Never store a secret in memory.

## Verification checklist

- [ ] Entry is a fact or a preference, not a procedure.
- [ ] Entry is one or two lines, no story, no date narrative.
- [ ] No duplicate: checked, and merged if near-duplicate.
- [ ] Budget checked against the user's configured budget,
  or the defaults if none was recorded: store is within
  budget, or entries were consolidated first. Full file
  was not truncated to fit the summary budget.
- [ ] Entry staged, user approved that exact entry.
- [ ] Ledger row exists for the write.
- [ ] Session search was tried before asking the user to
  repeat something.
