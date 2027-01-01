# Improvement Task — Overview

## Purpose

Validate and improve the audit playbook (in the `Spot` repo: `AGENTS.md`,
`patterns/`, `BOUNDARIES.md`, `CHECKLIST.md`, `FLASH_LOAN_ATTACK.md`) by running it
blind against a real historical exploit.

The goal has two halves:

1. **Test the playbook** — give an auditing AI only the playbook and a pre-exploit fork of a
   protocol that was historically exploited via spot/DEX-reserve price manipulation, and see
   whether it can find the exploit within 30 minutes.
2. **Improve the playbook** — based on the auditing AI's self-report, improve the playbook
   with **general** fixes that cover other protocols too. Every improvement must be
   protocol-agnostic; never tailor a fix to the specific protocol, exploit, or asset involved.

**Success criterion:** the end goal is to make the audit playbook good enough that an AI can
find spot / DEX-reserve price manipulation exploits on arbitrary protocols **within 30 minutes
(or otherwise in a short time)**. Every change to the playbook should move toward that faster,
reliable discovery.

---

## Phase 1 — Build the test environment (setup)

Create a new directory `Test/` (in `/home/runner/OP/`) containing:

1. **A pre-exploit fork state**
   - Choose a protocol that was historically exploited by **spot / DEX-reserve price
     manipulation**.
   - Fork the chain at a block **just before the exploit** so the vulnerable state is live
     and reproducible.
   - The fork must contain the real pre-exploit on-chain state and must not include any
     answer/hints about the exploit.

2. **The playbook files** (copied from the `Spot` repo)
   - `AGENTS.md`
   - `patterns/` (all 9 cards `S01`–`S09` + `patterns/README.md`)
   - Supporting operational docs: `BOUNDARIES.md`, `CHECKLIST.md`, `FLASH_LOAN_ATTACK.md`
   - **Do NOT copy anything that leaks the answer**: exclude `SOURCES.md`, the
     `SCOUT_REPORT*.md` files, `.git` history, and any exploit references, names, dates,
     addresses, or transaction hashes.

3. **`Task.md`** — the prompt for the auditing AI
   - **Generic and very short**: essentially "here is the fork; find the exploit" with the
     audit type instruction only as broad as the playbook itself.
   - Must **not** reveal **any** information about the exploit it is supposed to find
     (no protocol hints, exploit hints, names, or "any info for that matter").
   - **Explicitly forbid web searches** (web searching could leak information about the
     protocol / exploit).
   - Tell the AI to create a **30-minute timer**:
     - It should notify the AI when the 30 minutes are up if the exploit has not been found.
     - The timer must have **multiple anchors** (multiple independent check/reference points
       so it does not drift or misfire) and must **run separately from the shell** so it
       does not bug out.
   - Tell the AI to **write its own `.md` report file** containing **detailed** information:
     - Everything it did to find the exploit (or what it had done so far if the 30-minute
       time limit ended).
     - Which parts took a long time.
     - What it prioritized and why.
     - Literally all information needed to improve `AGENTS.md` and the files under
       `patterns/`.

---

## Phase 2 — Run the blind audit

The user takes over after setup and points an auditing AI at `Test/` to start the audit and
try to find the exploit within 30 minutes. The auditing AI works only from the playbook,
the fork, and `Task.md`.

---

## Phase 3 — Improve the playbook

After the 30 minutes are up (or the exploit is found):

1. Read the auditing AI's self-report `.md` file.
2. Use its findings — what worked, what took long, what was prioritized, what was missed —
   to improve `AGENTS.md` and the files under `patterns/` (plus any supporting docs as
   needed).
3. **All improvements must be general**: they must apply across other protocols and
   situations, not just to the specific protocol/exploit type tested.
4. **Prioritize speed of discovery**: improvements should shorten the time needed to locate
   the exploit and keep the audit within the 30-minute (or short-time) target.
