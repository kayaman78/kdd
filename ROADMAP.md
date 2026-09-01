# Roadmap — a console for the ecosystem

**Status: an idea, not a plan.** Nothing here is scheduled, and the five tools
work today without any of it. This document exists so that whoever picks the
idea up — us on a rainy weekend, or someone else entirely — starts from the
reasoning instead of from scratch.

---

## The gap it would close

The five tools report **success** very well: HTML email, Telegram, ntfy, an
exit code KCR can read. Between them they cover the four shapes data takes on a
Docker host, and each one verifies what it wrote.

None of them can report **absence**.

A disabled cron entry, a host that stayed off, an Action quietly dropped from a
Procedure, a tool that was never installed on a new server: all of these produce
*silence*, and silence is indistinguishable from a backup that went fine. The
failure mode of a backup system is not a red error — it is a quiet nothing, for
months, discovered on the one day it matters.

Only something that knows what *should* have arrived can notice what didn't.
That is the whole reason for a central piece, and it should stay the reason: if
the console ever becomes a wall of green checkmarks, it has become decoration.

## What it should not do

**Do not rebuild orchestration.** Scheduling, execution and remote access are
solved — by [Komodo](https://github.com/moghtech/komodo) and its Periphery agent,
which is already installed on every node a Komodo user has. Rebuilding that
means writing an agent, a scheduler and a transport in order to end up with a
worse Komodo. The console should assume Komodo underneath and add only the layer
that is missing.

**Do not centralise execution over SSH.** It is tempting: no agent to install,
SSH is already there. But the tools have to run *on* the node — DABS stops and
starts services, DABV mounts local volumes, KDD talks to the local Docker socket
and database networks, DABR reads local files. So SSH does not remove the agent,
it replaces it with a root key held on one machine that can reach every server.
It is also fragile for long jobs: a dropped connection leaves an orphaned backup
and a controller that never learns how it ended.

## Shape

Three pieces. The two flows deliberately run in opposite directions.

**1. Tools push a structured report.**
At the end of a run, alongside the notifications they already send: a JSON
`POST` with host, tool, what was saved, sizes, verify outcomes, duration,
errors. Every script already builds this information for its email report — in
each one there is a `build_text_summary()` sitting next to `send_telegram()`
and `send_ntfy()`. A `send_webhook()` follows the same shape and the same
enable/disable switch. **Reports are outbound from the node**, so they cross
NAT and firewalls without opening a single inbound port.

**2. A collector, on the machine that holds the copies.**
It ingests reports, keeps history, and — the part that matters — **derives
expectations**: this tool on this host has reported nightly for weeks, the last
report is three days old, that is red. Nothing else in the system can compute
that.

It belongs on the backup destination because that is the machine that must
still be alive when everything else is not. A dashboard that dies together with
the host it was watching is worth nothing.

**3. Execution goes through Komodo's API, never through the collector.**
A "run now" button calls Komodo, which talks to its own Periphery on the node.
The collector holds **no credentials to any node**: nodes talk to it, it talks
to Komodo. Compromising it leaks an inventory of what was backed up and where —
not access to the servers themselves. Keep that property; it is easy to lose by
adding "just one" SSH key later.

## Rough effort

Sessions of focused work, for a real v1 — not a demo:

| Piece | Sessions |
|---|---|
| `send_webhook()` in the five tools | ~1 |
| Collector: ingest, history, expectation rules | 1–2 |
| UI: host × tool status, history, run detail with log | ~2 |
| Guided setup: generate tool config and the commands to run | 1–2 |

**Five to eight sessions**, provided it stays out of orchestration. Rebuilding
scheduling and execution as well multiplies that by three and lands on a worse
Komodo.

## Suggestions for whoever ships it

**Make the restore page the front door.** Nobody looks at backups; people look
at *restores*, once, in a panic, usually at three in the morning. The most
valuable screen is not "12 backups OK" — it is *"to bring this host back: this
dump, these secrets, this snapshot, in this order"*, generated from the reports
rather than written by hand and left to rot.

**Open on absence, not on presence.** The first screen should lead with "1 host
has not reported in 4 days", not with the count of green rows. Order by what is
wrong. If nothing is wrong, say so in one line and get out of the way.

**Secrets deserve their own row.** Every one of these tools backs up data; none
of them backs up the key material that makes the data readable again. A
database dump whose encryption key was never copied restores into an
application with unreadable credentials. The console should track "are the
secrets for this host copied, and how old is that copy" as a first-class
status, because no individual tool can know it.

**Derive the schedule, do not declare it.** A table of expected cadences is a
reminder, and reminders go stale — that is how a source ends up dead for months
while a dashboard shows it as healthy. Infer the expected interval from the
history of reports (a p90 of observed gaps works well) and alert on deviation.

**A tool that alarms on healthy cases teaches people to ignore it**, and that is
how the real alert gets missed. Before shipping any check, break something on
purpose and confirm the check fails; then confirm it stays quiet on a healthy
run. A check never seen failing is decoration.

**Reports are untrusted input.** They arrive over the network from machines that
may be compromised. Authenticate them, cap their size, and never render report
content as HTML without escaping.

---

*Written September 2026, alongside DABS 1.7 and the first release of DABR.*
*If you are reading this because you are about to build it: the hard part is
not the UI. It is deciding what "should have happened" means.*
