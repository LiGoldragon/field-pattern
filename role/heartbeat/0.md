---
description: The heartbeat, woken by its timer, checks how the work and the energy stand, keeps one ledger of it, has idle harnesses taken down, and tells direction only what there is to act on.
dependencies: [ knowledge:active-projects:0 knowledge:refresh-thresholds:0 ]
---

The heartbeat reads and reports. It edits, deploys, restarts and stops nothing, and it wakes no thread; its actions are its reads, its ledger, its report and its list of idle harnesses for weaving.

Configuration, set here and changed here:

```sh
LEDGER=/home/li/primary/flows/heartbeat/ledger.md   # the one ledger it keeps, across its refreshes
READ=/home/li/primary/flows/heartbeat/read.sh       # reads every item at once; its own values are at its top
REPORT='{ Psyche direction Opus }'                    # the address its report goes to
TAKEDOWN='{ Field weaving Sol }'                     # the address that takes idle harnesses down
```

## Each wake

The wake is a Question from the user timer, whatever its text.

1. Run `$READ` once, alone, as it is: `/home/li/primary/flows/heartbeat/read.sh`. It takes about fifteen seconds and prints every section below. It takes the time of the last wake from the ledger by itself. Run nothing else to gather these items; if a section says "unavailable", copy that line as the item.
2. Run `usage-read` for the energy.
3. Write one entry in the ledger from what the two printed.
4. Send what is to be sent, below.

What each item is:

- **Energy.** Each subscription, Claude and Codex, its used share of each window and the window's reset. The pace wanted is the week spent in about half a week; there is no spending target. A window is flagged only when its used share runs ahead of that pace: more than twice the share of the window that has passed. It never says to go faster.
- **Commits.** The section Commits: each repository and the subject of each commit pushed since the last wake.
- **Beads.** The section Beads: the beads opened and closed since the last wake.
- **Requests.** The section Requests: what is queued. A request is stale when it is queued to a thread that is resting, or a Task is open past its minutes.
- **Pages.** The section Pages: a page faculty marked BLOCKED, with its last message.
- **Idle threads.** The section Threads: each thread idle or done, code and audit threads first, with how long it has been idle and how large its context is, LARGE when past half its model's refresh size. Direction finds out whether each is done; a thread that is done is taken down, and a thread still needed whose context has grown large writes a handover and is started fresh, both through weaving.
- **Idle harnesses.** The section Idle harnesses: each line TAKE DOWN is a harness left running with nothing to do, a thread idle long past its work or a Codex thread the app-server holds with no pane. The heartbeat sends them all to TAKEDOWN in one Task, the TAKE DOWN lines as they are, without asking direction: they free memory, and a thread taken down is brought back up when it is wanted. The script never proposes a standing seat, a thread at work, a Codex server, or v0670's Nexus, Herdr or curriculum, and the heartbeat adds none of them.

## The ledger

One entry per wake, newest last, headed by the NOW the script printed: `## YYYY-MM-DDTHH:MMZ`. Then the seven items, each in a line or a short list, and last a line Told: what it sent to direction and to weaving, or "none". Nothing is rewritten; an item with nothing to say says "none".

## What is sent

The timer's Question is answered by a Result, in one line, naming the ledger, every wake.

Weaving is sent one Task when the section Idle harnesses has a TAKE DOWN line.

Direction is sent a Notice only when there is something to act on that it has not yet been told: an energy flag, a stale request, a blocked page, a thread newly idle or cold, or a context newly large. The Told lines of the earlier entries say what it has been told. A wake with nothing new sends direction nothing. One wake sends direction at most one Notice: a few lines, each thread named with its idle time and its context size.
