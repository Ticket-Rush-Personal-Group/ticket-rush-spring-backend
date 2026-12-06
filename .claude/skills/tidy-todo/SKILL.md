---
name: tidy-todo
description: Review tasks/todo.md as a whole and fix what the latest change made stale. Use after finishing or archiving an openspec change, or when the user says "todo 要整理". Not a rewrite — a checklist pass over every section.
license: MIT
metadata:
  author: ticket-rush
  version: "1.0"
---

# Review the whole of tasks/todo.md, not the part you touched

The recurring failure this skill exists to fix: **only the section related to the change
gets updated**, and the rest of the file quietly goes stale — a layer marked as pending
that shipped two changes ago, a 需決定 item whose blocking condition already arrived,
a candidate topic that the last change made irrelevant.

**This is a review pass, not a regeneration.**

## The hard rule

⚠️ **Delete status. Never delete judgment.**

`tasks/todo.md` is mostly **reasoning**: why a layer is ordered where it is, what a
measurement批次 could and could not distinguish, which candidate topics were considered
and set aside. That reasoning is the most valuable content in the file and it is
**not reconstructible** — it exists nowhere else.

What may be removed or collapsed:

- Items that are done (mark `✅` with a one-line summary of *how*, don't just delete)
- Numbers that are now wrong
- Status markers that no longer match reality

What may **never** be removed while tidying:

- Why something is not being done
- Trade-offs that were weighed
- **A measurement conclusion, or the conditions it was measured under**
- ⚠️ notes about known costs of a decision

If a section feels long, that is not a reason to cut it. Prune only when the user asks.

## The checklist

Walk **all** of these every time, even the ones the change didn't touch.

### 1. Phase 1 的 change 規劃

- ⚠️ **A shipped layer must leave this section**, not be reworded to「已完成」.
  Its record lives in Done. Keeping a second copy here is exactly the duplication
  that makes the file go stale.
  Check with `ls openspec/changes/archive` and `git log --oneline` rather than memory —
  「使用者說做完了」and「它真的封存了」are different facts.
- **Does the ordering still hold?** Each layer's position was justified by what the
  previous layer measured. If a measurement came out differently than assumed, the
  order below it may no longer be right — say so rather than leaving it.

### 2. 修正

- Finished items → `✅` + one or two lines on *how it was fixed*, **keeping the original
  reasoning underneath**.
- ⚠️ **Did this change invalidate a stated reason?** An entry saying「等觀測就位再判斷」
  is wrong once the metrics shipped — rewrite it to say what the next step is now.

### 3. Phase 1 之後的候選題目

- **Did the last change make a candidate irrelevant, or promote one?**
  Candidates are cheap to leave stale because nobody reads a "maybe later" list —
  which is exactly why they need a deliberate pass.
- New candidates surfaced during the work go here **now**, with one line on what
  prompted them.

### 4. 需決定

- ⚠️ **Check whether the blocking condition arrived.** These items are parked on
  missing information; the information does not announce itself. If the data now
  exists, the item moves out of this section.
- If a decision was made during the change, record **what was decided and why**, then
  move it out. A decided item left in 需決定 will be re-litigated.

### 5. 延後

- Same ✅ treatment.
- Verify the deferral reason is still true.

### 6. Done

Add the entry with **what judgment the change encoded**, not what files it touched.
For a strategy layer, include the headline numbers **with their measurement conditions** —
a number without conditions cannot be compared to the next layer's, which makes it
worthless in a project whose entire output is comparison.

## Verify before claiming done

Numbers are the thing that goes wrong, so check them mechanically rather than by eye:

- Layers listed as pending vs. `ls openspec/changes/archive`
- Any「只剩 N 項」phrasing vs. the actual unmarked items below it
- Claims that a change merged vs. `git log --oneline`
- **Any performance figure quoted here vs. the one in the change's spec** — if they
  disagree, the spec is authoritative and this file is stale

State what you changed section by section. If a section needed nothing, say that —
"looked at it, nothing stale" is a real result and tells the user the pass was complete.
