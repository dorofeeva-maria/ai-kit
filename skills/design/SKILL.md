---
name: design
description: Draw or revise interface mock-ups in one reviewable artifact. Use for visible changes during task design and when asked to sketch, compare, or show a proposed interface.
---

# Draw interface mock-ups

Read the profile's `Design`, each affected app's rules, design system and current screen. Use
the existing screen and nearby patterns as references. Use the journey outline when one exists.

**Start from the screen as it is now, not from memory.** Draw every affected screen from the base
branch's code, or from a screenshot of the running app (emulator, dev server, test environment),
and say which source you used. Each element you keep — text, icon, colour, mark, order — must match
that source. A difference from the current screen is allowed only when the request or an approved
decision asks for it; list every such difference on the board next to its frame ("now → will be,
because …"), so the reviewer can tell a change from a drawing mistake. When you cannot see the
current screen, say so on the board instead of guessing.

- Make one board for the task. Group frames by app and put them in journey order. Reuse the same
  example data across the flow. Use the device sizes, themes and input modes the profile names.
- Label each journey frame with its step ID. Show the current and proposed screen where the
  comparison helps. Draw the relevant loading, empty, error, permission and other states, plus
  what happens after each action.
- **Draw an existing component as it is.** When a frame uses a component the product already has
  (a sheet, a dialog, a picker, a button, a field), draw it the way that component renders now —
  its header, close control, handle, spacing and order — from its code or a running example, not
  from memory or a general pattern. This holds for every mock-up and canvas. A change to the
  component itself is a "now -> will be" difference with a reason, like any other.
- **Every element brings information.** An icon, label, chip, line, colour or badge goes on a
  screen only when the person needs what it says at that moment. No decoration, and no repeats
  that tell nothing new: the same icon on every row, a value shown nearby, a title repeated in a
  button. An element the current screen already has stays (the rules above win); add no new one.
- Reuse components, tokens and product terminology. Mark extensions and new components so the
  reviewer can see what the design system needs. Preserve behavior outside the agreed scope.
- Show meaningful variants together with their trade-offs. Keep the board focused on the screens
  and put detailed rationale in a linked note. List open decisions and design-system gaps.

A large board is built in parts: skeleton first, then area by area, saved after each, with a
progress note (done / next) — see the contract, "Briefs".

Follow the profile's artifact format. When no format is specified, produce one reviewable HTML
page. Save the source in the task's `design/` folder when a task exists.

Inside `ai-kit:task`, the implementer draws and returns the source and open questions. The
orchestrator publishes the artifact, arranges the combined journey and look check, and applies
the task's approval rules. For a standalone design, arrange independent review before presenting
the board and ask for a decision on unresolved choices. Update the same artifact for revisions
and record approved choices in the task file when one exists.
