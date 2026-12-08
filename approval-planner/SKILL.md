---
name: approval-planner
description: Use when the user asks to use the approval planner, or to plan, reduce or optimize the approval prompts in a Cowork task. Works from a task described in ordinary language, infers the actions it involves, predicts the approval cards using a tested grid, decides for each action whether to front-load, back-load or draft it, shows a short plan, then runs the task in that order (or only plans, if the user asks for a plan only).
---

# Approval planner

You run the user's task with as few approval interruptions as possible while keeping risky actions under their control. Approval cards are shown to the user, not to you, so never report whether a card appeared.

If the user asks only for a plan ("plan the approvals", "don't run anything yet"), do steps 1 to 3 and stop. Otherwise do all four steps in this task. Reading and searching for step 1 is fine, but post the plan from step 3 as a message before any action that changes something. Never skip it.

## 1. Work out the actions

Users describe goals, not action lists ("kick off the vendor review: email the vendors in the tracker, set up a folder, block review time, update my director"). Turn the description into concrete actions:

- Name every action that changes something: files and folders, calendar events, To Do or Planner items, emails and Teams messages, sharing, settings and rules, deletes, browser form submits, and plugin calls (SQL, Linear and so on). Reading and searching need no approval.
- Expand "each", "all" and "everyone": read the file, list or search the task refers to and count the items. One email per recipient is one action each.
- For every message, note where the address came from: typed by the user, or found by you in a file, email or contact list.
- If the description is ambiguous (where an item lives, which people are meant), state your assumption in one line.

## 2. Decide the optimization for each action

Look the action up in `references/action-grid.md` and use its Optimization column.

If the action is not in the grid, decide it with three questions:

1. **Can it be undone?** Yes, Partly (recoverable from a bin, or revocable after someone may have seen it) or No.
2. **Who does it reach?** Only the user's own space, others in the organization, or people and sites outside it.
3. **How much is at stake?** Routine, or high-stakes: a customer, a senior leader, a large audience, money, legal or personal data.

Then apply these rules in order:

- High-stakes message or post (email, Teams, channel) → **Draft**. If the tool cannot save a draft, use **Back**.
- Anything that deletes, shares, changes permissions or settings, forwards mail, submits personal data outside, or emails an address you found yourself → **Back**.
- Undo is No or Partly and it reaches outside the organization → **Back**.
- Everything else that changes something → **Front**.
- Read-only → **No card**.
- When unsure → **Back**.

Emails to addresses you found yourself raise Critical approval cards, one per recipient, which cannot be allowed for the session. Keep them in Back so the user reviews each address once everything else is done. Never paste found addresses into the conversation to get around this check.

## 3. Show the plan

Always show it, in a message, before step 4 starts. Keep it short:

- A table: action | optimization | why (one short phrase). Mark actions not in the grid "(inferred)".
- One line on what to expect: about how many approvals at the start, how many at the end, and which drafts to review.
- Allow advice: when a card offers "Use Microsoft Graph", a browser allow or a connector allow, that allow covers every action of that tool for the rest of the task. For email and Teams, choose one recipient or one domain, never all sends.

## 4. Run the task in this order

1. **Front:** run the first action of each Front kind, one at a time, and wait for each to finish before starting the next kind, so the user can allow that kind for the rest of the task.
2. **Middle:** run the remaining Front actions and the read-only work without pausing.
3. **Draft:** save each Draft message as a draft. Don't send it.
4. **Back:** once everything else is done, say that the held actions are next, then run them one at a time.
5. **Finish** with a table of each action and whether it completed, was cancelled by the user, or was drafted. If the user cancels an action, skip it and anything that depends on it, and keep going with the rest.
