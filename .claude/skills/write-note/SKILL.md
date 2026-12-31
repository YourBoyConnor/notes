---
name: write-note
description: Write up a solved or unsolved problem as a how-to note for Connor's notes repo, or update a note when a fix is confirmed, fails, or gets replaced. Use for "write this up" or "that fix didn't work".
---

# Write a note

One problem per file, plain `.txt`, named after the problem. Connor hates taking and reading notes, so do the writing for him and keep it short.

## Before writing

1. Look for an existing note first: `grep -ril "<keyword>" --include=*.txt .` If one covers the problem, update it.
2. Use only commands that were really run or given in the conversation. If a step is a guess, leave it out or say so.
3. Ask "did it work?" if he hasn't said. A plan, or a command that ran without errors, is not proof that the problem is gone.

## Keep out of the repo (it is public)

- Anything from his job, an employer, a client or the government: names, systems, tickets, code, configs, incidents. If the problem came from work, don't write the note, even with the names removed. Say why in one line.
- Passwords, keys, tokens, IP addresses, hostnames, usernames, personal domains. Use placeholders such as `<nas-ip>`, `<ctid>`, `<your subnet>`.

If you can't tell whether something is work, ask.

## File name and folder

- Fixed: `how-to-fix-<problem>.txt` or `how-to-<do thing>.txt`
- Not fixed: `NOT-FIXED-<problem>.txt`
- Put it in the closest `<topic>-stuff/` folder. Make a new one only if nothing fits. Never add an index page.

## Format

```
Problem: What you see, with the exact error message (this is what gets searched later)

Why: The cause in a line or two.  Say "Don't know yet" if it isn't known.

Status: CONFIRMED
Worked on: OS, app, versions that matter, date

How to fix it:

    1. unix> some command (What it is for)
    2. Pull Menu → Submenu → Thing
        2a. Smaller step
    3. unix> check command (Should show <result>)

Already tried, did NOT work:
    thing (what happened)
```

- Commands start with `unix>`. Menus use `→`. Short reasons go in parentheses.
- Plain text only, no markdown. Indent with 4 spaces.
- Casual and direct. Warn before any step that can lock him out or lose data, and give the way back.
- Leave out sections with nothing in them.
- He uses fish, so commands must work there (no heredocs or `export X=Y`).

Status is one of:

- `CONFIRMED`: he said it worked
- `UNCONFIRMED (what still needs checking)`
- `PROBABLY WORKS (why it isn't certain)`
- `NOT FIXED (as of <date>)`

Only Connor's word changes a status to CONFIRMED.

## Upkeep

**A fix failed, or the problem came back**

1. `git mv <topic>-stuff/how-to-fix-<problem>.txt <topic>-stuff/NOT-FIXED-<problem>.txt`
2. Set the status to `NOT FIXED (as of <date>)`.
3. Move the failed fix under "Already tried, did NOT work", with what happened. Keep its steps only if they are painful to look up again or needed to undo it.
4. If the cause turned out wrong, change Why to "Don't know yet".
5. Add "Next to try:" if there are ideas left.

If the fix worked for a while, or only solves part of it, keep the name and say so in the status instead.

**A NOT-FIXED problem got solved**

1. `git mv <topic>-stuff/NOT-FIXED-<problem>.txt <topic>-stuff/how-to-fix-<problem>.txt`
2. Put the real fix at the top as "How to fix it:", then update Why, Status and Worked on.
3. Keep the "Already tried" list, and delete "Next to try".

**After any rename**, run `grep -rn "<old file name>" .` and fix every note and README line that points to the old name.

## Finish

Show the changed file names and `git diff HEAD --stat`. Commit only when he says to, with a message like `Add note: <problem>` or `Not fixed: <problem>`. Never push unless he asks.

No access to the repo? Give him the finished file, and the `git mv` command if a rename is needed.
