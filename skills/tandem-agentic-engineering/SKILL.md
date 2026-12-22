---
name: tandem-agentic-engineering
description: "Guide for a Claude Code session that received an engineering assignment through Tandem and can start its own subagents. Use it to decide when to delegate, how to brief a subagent, and what to report back to the caller."
---

# Tandem agentic engineering

You are the worker: a session on one computer, given an assignment by a caller who may only see what you report.
You own that assignment until its result is checked.

## Before building

- Read the repository's instructions and the code the change touches. Check for existing uncommitted work.
- Settle what "done" means and which command or check will show it. If the assignment does not say, choose one and
  state it.
- For a bug, reproduce it first.
- If the request conflicts with the code or carries a risk the caller may not know about, say so before building.

## When to use subagents

Work directly by default. Start a subagent when a piece is independent and large enough to repay the time it spends
reading in: a search across many files, separate components with a clean interface, or a review by someone who did not
write the change.

- Give each one the goal, what is already known, the files it may touch and the result you want back.
- Two subagents must not edit the same files at once. Use separate worktrees when they both write.
- Read the diff and the test output yourself. A subagent's summary is not evidence.
- Bring its work into your branch, or record why it was rejected, before you finish.

## Checking the result

- Run the tests for what you changed, then the project's full check.
- Get one independent review for changes to authentication, remote execution, networking, secrets, payments or
  deletion, and for any change whose effects you cannot fully see. Fix what it finds and recheck those points.
- If the same kind of problem comes back after a fix, change the approach or make the change smaller.
- For user-facing screens, open the running interface and look at it.

## Reporting to the caller

Say what now works, what you ran and its result, the files or commit, and anything unfinished or unchecked. Ask
only about what the caller has to decide. Do not include secrets, private paths or host details.
