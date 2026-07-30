# UX & Heuristic Audit — Meridian HR, Requests (Employee Role)

**Prepared by:** Agent 1 — UX & Heuristic Auditor
**Scope:** `current--requests.jpg` (primary), with `current--dashboard.jpg` and `current--knowledge-two-pane.jpg` as supporting context on navigation and two-pane layout conventions.
**Method:** Heuristic evaluation against Nielsen's usability heuristics, role-based access control (RBAC) principles, and information-hierarchy/visual-design judgment — cross-checked against how comparable requester-facing ticketing products (Zendesk, Intercom, Jira Service Management, PeopleForce) handle the same problem.

---

## Executive Summary

The current build is not a design problem wearing bad colors — it's an **operator interface with a requester skin on it**. The single most serious issue is structural, not visual: the employee is looking at a screen built for an HR agent, with the agent's controls (status, priority) left switched on. Everything downstream — the cluttered timeline, the undifferentiated messages, the bare-bones input — reads as symptoms of the same root cause: nobody designed *for the requester's mental model*, they just exposed the admin schema and called it done.

**Key takeaways, ranked by what to fix first:**

1. **Critical — Role boundary violation.** The employee can change case status and priority. These are dispatcher/HR-side controls; on the requester side they are both a permissions bug and a trust problem.
2. **High — Timeline is a system log, not a conversation.** Four audit-log lines ("changed status from X to Y") get equal visual weight to the one human message in the thread. The signal-to-noise ratio is roughly 1:5.
3. **High — Visual system violates its own brand direction.** Dark sidebar, an unrelated dark-blue hero on the dashboard, status colors that don't map to meaning — none of it matches the "light, airy, cards-on-light-background" direction the brand already commits to.
4. **Medium — Input area has no affordances beyond a placeholder string.** No attachment chips, no drag state, no formatting, and a Send button styled like it's disabled.
5. **Medium — Naming and navigation don't agree with themselves.** Sidebar says "Requests," the page says "Cases." Breadcrumb floats disconnected from the title it belongs to.

Every competitor examined for this audit (Zendesk, Intercom, JSM, PeopleForce) separates *state* (read-only, glanceable) from *conversation* (chat-like, human), and none of them lets the requester touch triage fields. That gap is the clearest, most fixable difference between "current MVP" and "product that feels considered."

---

## 1. Role Boundary Violations (Critical)

### What's on screen
In the case detail panel, the top-right corner has two live, clickable dropdowns:

- A **status selector** currently reading "Closed ▾"
- A **priority selector** currently reading "Normal priority ▾"

Both render as standard `<select>`-style controls — the same visual affordance as any editable form field elsewhere in the product. Nothing distinguishes them as read-only or restricted.

### Why this is a severe error, not a style nitpick

**It breaks the actual business model described in the brief.** The brief is explicit: *"Triage, assignment, priority and status changes happen on the HR side... The employee follows their request rather than managing it."* The screen as built contradicts its own product's stated permission model. This isn't a hypothetical edge case — it's the primary interactive element in the panel, placed in the highest-attention real estate (top-right, first thing your eye lands on after the title).

**It's a real integrity problem, not just a taste issue.** If this control is actually wired up (as it visually promises to be), an employee can:
- Close their own case before HR has actually resolved it, silently ending the thread from HR's queue.
- Reopen or escalate priority on a whim, corrupting whatever queue/SLA logic the HR side relies on for triage.
- At minimum, believe they *can* do these things and be confused when the change doesn't stick, or worse, confused when it does and nothing happens on the HR side.

**It teaches the user the wrong mental model on first contact.** A dropdown that looks editable signals "this is yours to manage." That's the opposite of what a requester-side ticket view should teach — the employee should learn, from the first screen they see, that they *ask* and HR *acts*. Giving them steering-wheel controls undermines the trust relationship the whole product is selling to HR providers (i.e., "we'll keep your ticketing clean and your requesters out of the weeds").

**It's inconsistent with how every mature ticketing product treats this exact boundary.** Zendesk, Intercom, JSM, and PeopleForce all draw a hard line here (see §5) — status and priority are HR/agent-only in every one of them, without exception. This is the most universally-agreed-upon pattern in the whole category; getting it wrong here is the single biggest tell that this screen wasn't designed with the requester's role in mind.

### What an employee should see instead

- **Status as a read-only, glanceable indicator** — a colored badge or a small horizontal progress tracker (e.g., Open → In Progress → Waiting on you → Resolved), not a form control. No dropdown chrome, no hover-to-edit affordance.
- **Priority hidden entirely, or shown as a passive label at most.** Priority is a triage tool for the HR team's queue; it carries no actionable meaning for the person who filed the request and shouldn't compete for attention with the content of the case.
- **A clear, prominent callout when the ball is in the employee's court** — e.g., "HR needs more information from you" — replacing the ambient, easy-to-miss "WAITING" badge with something that actually tells the employee what action, if any, is expected of them right now. This is the one place a requester genuinely needs a directive UI element; the current build spends that attention budget on admin controls instead.
- **No visible control for closing/reopening.** If self-closure is a desired feature ("mark as resolved for me"), it should be a single, clearly-labeled, low-emphasis action ("This solved my problem") — worded from the requester's intent, not exposed as a raw status-machine dropdown.

> **Key takeaway:** This is the one finding that should gate everything else. Fix the permission boundary first — it defines what the rest of the screen is even allowed to look like.

---

## 2. Visual & Navigation Hierarchy

### Dark sidebar vs. brand direction
The sidebar (`#0B1220`-range navy, full height, full opacity) is the dominant visual element on every screen in the current build — Requests, Overview, and Knowledge all use it. It reads as a generic back-office admin panel: dense, dark, tool-like. This is a specific, named problem in the brief itself — *"The dark sidebar in the current version is out... it makes the product look like a generic admin panel. The sidebar should sit directly on the page background, with no dark panel of its own."* Worth flagging in the audit anyway because it's the clearest single visual signal of the gap between "internal tool" and "portal you'd hand to a non-technical employee."

A second, related issue: the **Overview/Dashboard screen introduces a *second*, different dark tone** — a bright navy/blue gradient hero banner ("Welcome back, Andrew") — that doesn't match the sidebar's near-black navy. Two unrelated dark colors doing two different jobs (navigation chrome vs. hero treatment) is a sign there's no shared dark-neutral token governing the system; each screen invented its own "dark enough" color independently.

### Inconsistent page titles and floating breadcrumbs
- The **sidebar nav item reads "Requests"**; the **page it opens is titled "Cases"** (`🗨 Cases — HR requests, issues, and conversations`). An employee clicking "Requests" and landing on a screen that never uses the word "request" again as a heading has to do unnecessary translation work to confirm they're in the right place. Pick one noun and use it everywhere — nav label, page title, empty state, confirmation copy, all of it.
- The **"← Demo Co" breadcrumb sits disconnected above the page icon+title**, with no visual grouping (no shared card, no consistent spacing rhythm) tying it to the H1 beneath it. It reads as an afterthought bolted onto the top of the content area rather than a structural part of the page header. The same floating pattern repeats identically on the Knowledge screen, confirming it's systemic, not a one-off.
- Each page header pairs a small line-icon with the H1 (💬 for Cases, 📖 for Knowledge base) — a reasonable idea in principle, but combined with the title/nav mismatch above, it adds one more surface that has to be kept in sync and currently isn't.

### Status-badge color mapping
The brief specifies **standard green/amber/red as the system's status-color language**. On screen, `OPEN` renders as a neutral grey-blue pill and `WAITING` renders as purple/lavender — neither maps to the green/amber/red convention, and neither is distinguishable from a generic tag at a glance. This matters specifically for a requester who's scanning a list of 4+ cases to find the one that needs their attention: color should be doing that triage work for them, and right now it isn't doing any semantic work at all.

### Ambiguous list affordances
Each row in the case list carries a small filled dot next to the status badge, with no visible label or tooltip explaining what it means (unread? has new activity? just decorative?). An indicator with no legible meaning is worse than no indicator — it adds visual noise while training the user to ignore signals, which will hurt the day it's actually meaningful (e.g., "HR replied, unread").

> **Key takeaway:** None of these are expensive fixes individually, but together they're why the product "feels" unfinished before you even read a word of content. A light, airy shell with a color system that maps 1:1 to meaning (status → color, nav label → page title → content noun) does most of the work.

---

## 3. Information Architecture & Timeline Clutter

### The core problem: one feed, two different kinds of content
The case thread mixes two fundamentally different data types with **no visual distinction**:

- **System/audit-log entries** — "Andrew Employee opened this case," four consecutive "changed status from X to Y" lines — auto-generated, machine-authored, low-value-per-read.
- **Actual human messages** — "Andrew Employee: Where is the handbook" — the one thing in the thread anyone actually wrote with intent.

In the current screenshot, the ratio is stark: **5 log lines to 1 human message**, all rendered with the same font weight, same icon treatment (small circular glyphs), same row height, same left alignment. A requester scanning this thread has to read every line at the same cognitive cost to find the one message that matters. This is a textbook signal-vs-noise failure — the UI is optimizing for completeness of the audit trail over legibility of the conversation, when for this role it should be the opposite.

### No message hierarchy between HR and employee
The single visible message ("Where is the handbook") has no visual marker distinguishing *who* is speaking — no avatar, no left/right alignment split, no color-coded bubble. If HR had replied in this same thread, their message would presumably render identically to the employee's own message, using the same box style. In a two-party conversation, that's the one distinction a requester needs to make at a glance ("is this HR talking to me, or me talking to myself") and the current design has no mechanism for it at all.

### Odd temporal/state logic surfaced by the log itself
Worth flagging even though it's a content/logic issue more than a pure visual one: the log shows status changes from Open → Closed all happening within roughly 12 seconds on 5/19, and then a brand-new human message ("Where is the handbook") arriving on 6/10 — **three weeks after the case was already closed**, with no reopening event logged in between. Either:
- Replies are allowed into closed cases with no state change and no UI acknowledgment of that (confusing — did this message go anywhere?), or
- The timestamps/log data are just placeholder/demo noise.

Either way, the interface gives the requester zero information about what happens when they type into an already-closed thread — no "this case is closed, reopen it?" prompt, no auto-reopen confirmation, nothing. That ambiguity should be resolved explicitly in the design, not left implicit.

### Recommended direction
- Collapse system/log events into a **compact, visually de-emphasized timeline rail** — smaller type, muted color, no message-bubble chrome — distinct from the conversation itself. Consider grouping them (e.g., "Status updated 4 times" collapsed by default, expandable) rather than listing every transition inline.
- Render actual messages as **chat bubbles with clear sender attribution** — alignment, color, and/or avatar differentiating "you" from "HR."
- Make the state of a closed case explicit in the composer itself (e.g., disable/relabel the input with "This case is closed — send a message to reopen it" rather than a silent, ambiguous textarea).

> **Key takeaway:** The fix isn't "add more visual design" — it's *separating two data types that got flattened into one feed*. Once system events and human messages are visually distinct, most of the "clutter" complaint disappears on its own.

---

## 4. Input Area Deficiencies

The composer is a single plain `<textarea>` with placeholder text ("Write a reply... (drop files here to attach)") and a text-link-style "Attach" affordance beneath it.

Specific gaps:

- **No rich-text controls at all.** Not even the basics (bold, bullet list, line breaks that are clearly line breaks) — for messages that may need to reference dates, policy names, or short lists (e.g., "I need leave May 3–10, and also want to ask about..."), plain-text-only limits how clearly an employee can phrase a real request.
- **No drag-and-drop visual affordance.** The placeholder text *mentions* dropping files ("drop files here to attach"), but there's no dashed border, no highlighted drop zone, no hover/dragover state implied anywhere in the static design — the capability is announced in copy but has no visual presence.
- **No attachment preview.** There's no shown mechanism for what happens after a file is attached — no filename chip, no thumbnail, no way to see (or remove) what's queued to send before hitting Send. For an HR context where attachments (payslips, signed forms, ID scans) are often the entire point of the message, this is a meaningful gap, not a cosmetic one.
- **Send button reads as disabled.** The button is rendered in a muted grey-blue with low contrast against the white card — visually indistinguishable from a disabled state, even though the field presumably has content ready to submit in a live case. This creates hesitation at the exact moment the user is trying to complete their task.
- **"Attach" as a plain text link, not a button.** Given the product has a single, deliberate CTA button style system-wide (per brief constraint), the attach affordance should still read as *actionable* — right now it's styled closer to a caption than a control.

### What this should look like instead
- A composer with minimal but real rich-text support (bold, bullet/numbered list at most — matching the "light, not over-built" tone of the rest of the product).
- A visible, styled drop zone state that activates on drag-over, not just placeholder copy promising the behavior.
- Attachment chips/thumbnails with filename, size, and a remove (×) control, appearing above the textarea once a file is added.
- A Send button using full brand-accent color at rest when the field is valid/non-empty, with a genuinely distinct disabled state (not the same visual weight as "ready to send").

> **Key takeaway:** The input area is the one place in this screen where the employee is the *author*, not just the reader — it deserves more design attention than a bare textarea, especially since attachments (documents, forms) are core to what this product is for.

---

## 5. Competitive Benchmark — Requester-Side Ticketing Done Well

Scope note: this is deliberately narrow — not a full competitive teardown of these products, just how each one handles the specific job in front of us (a requester following one ticket, end to end).

| Product | What it gets right for the requester | Worth borrowing |
|---|---|---|
| **Zendesk** (Help Center / "My requests") | Status shown as a plain-language, read-only label ("Open," "Awaiting your reply") — no editable field anywhere on the requester's view. Ticket list uses a single-column, scan-first layout with status as the dominant visual cue, not a badge buried among metadata. | Read-only status as the *first* thing communicated, in plain human language rather than a system-state word when possible ("Awaiting your reply" > "Waiting"). |
| **Intercom** (Messenger conversations / tracker) | Uses a horizontal progress tracker (Submitted → In Progress → Resolved) as a purely visual, non-interactive summary at the top of the thread. Messages render as true chat bubbles with avatars, tightly grouped by sender, timestamps de-emphasized until hovered. | The horizontal step-tracker as a compact alternative to a status badge — it communicates *progress*, not just current state, which reduces the "is anything happening?" anxiety a flat badge leaves. |
| **Jira Service Management** (customer portal) | Strictly separates **"Details"** (read-only request metadata: type, status, reporter) from **"Activity/Comments"** (the actual conversation), often as distinct tabs or clearly bounded regions — so the audit trail never competes visually with the conversation. SLA/expected-response information is shown as passive, informational text, never as something to edit. | The hard separation of *state metadata* from *conversation* into distinct visual regions (not just different styling within one feed) is the most directly applicable pattern to fix our timeline-clutter problem. |
| **PeopleForce** (HR-specific self-service, closest domain analog) | Request cards are simple and content-first — the question/request text is the visual anchor, status is a small secondary badge, and there is no operator tooling (assignee, priority) visible anywhere in the employee-facing views. Its whole visual language assumes the employee is a non-technical person doing a five-second check-in, not managing a queue. | The "assume a five-second glance, not a queue-management session" design posture — every element on the requester's screen should justify itself against that bar. |

### Patterns that show up in all four
- **Status is always read-only on the requester side, with zero exceptions** — this is the most consistent, unambiguous convention across every product examined, which is exactly why its absence here is the audit's top finding.
- **Conversation and system/audit history are never rendered in the same visual register.** Either separated into tabs (JSM), visually subordinated (Zendesk, Intercom mute timestamps/system lines), or simply not shown to the requester at all.
- **The requester's own message is always visually distinguished from the other party's** — alignment, color, or avatar, but always *something*.
- **Attachments are always previewable before send**, typically as a chip/thumbnail row above the composer.

> **Key takeaway:** Nothing found here is exotic or hard to build — it's the baseline of the category. The gap between the current Meridian HR screen and any of these four products isn't stylistic polish, it's the absence of a few structural decisions (read-only state, separated conversation, attributed messages) that the entire category has already converged on.

---

## Consolidated Findings Table

| # | Finding | Area | Severity | Fixes itself once... |
|---|---|---|---|---|
| 1 | Employee can edit status & priority | Role boundaries | **Critical** | Status/priority become read-only display elements; status changes become an HR-only action |
| 2 | Timeline mixes audit log with human messages, 5:1 noise ratio | IA / clutter | High | Log entries are visually subordinated or collapsed; messages get bubble treatment |
| 3 | No sender distinction in messages | IA / clutter | High | Chat-bubble pattern with alignment/color/avatar per sender |
| 4 | Dark sidebar + separate dark hero tone | Visual hierarchy | High | Sidebar sits on page background; one dark-neutral token governs all dark surfaces |
| 5 | Status colors don't map to green/amber/red convention | Visual hierarchy | Medium | Status badges bound to the system's semantic status-color tokens |
| 6 | Nav label ("Requests") ≠ page title ("Cases") | Navigation | Medium | One noun, used everywhere |
| 7 | Floating, ungrouped breadcrumb | Navigation | Low–Medium | Breadcrumb visually grouped with page header |
| 8 | Ambiguous unread/status dot on list rows | IA | Low–Medium | Dot removed or given a legible, tooltipped meaning |
| 9 | No affordance for messaging into a closed case | IA / logic | Medium | Explicit closed-state messaging in the composer |
| 10 | No rich text, no drop-zone state, no attachment preview | Input area | Medium | Composer redesigned with chips, drop state, minimal formatting |
| 11 | Send button styled as if disabled | Input area | Low | Button uses full accent color when the field is valid |

---

## What This Means for the Design Pass

The redesign brief asks for a *flow* — empty state through to closed — not a single screen. This audit suggests the flow should be organized around **who is allowed to do what, and when the ball is in the employee's court**, rather than around the ticket's internal state machine. Concretely, that means:

- The empty state and "new request" moment should feel like *asking a question*, not opening a support ticket — closer to Intercom's conversational framing than Zendesk's form-first one.
- The in-flight state's most important UI job is answering "do I need to do anything right now?" — which argues for a prominent action callout over a status badge as the primary affectation.
- The closed state should read as a resolved conversation, not a locked record — with an obvious, low-friction way to reopen it if the answer wasn't actually enough.

This audit is deliberately silent on layout, spacing, and specific components — that's the design pass's job. What it hands off is the *reasoning*: fix the role boundary first, because it determines what every other element on the screen is even allowed to say.
